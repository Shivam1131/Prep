# Java Interview Answers

**Category 33: Banking & Payment Domain Knowledge (15 Questions)**

# Questions

This set has **15 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** Explain a banking or payments project you worked on, including its business purpose, main workflows, and your responsibilities.

**Q2.** How does a UPI payment work, and which participants are involved from initiation to confirmation?

**Q3.** How does NEFT work, and how does it differ from RTGS?

**Q4.** How does FASTag payment processing work, and which systems participate in a toll transaction?

**Q5.** How would you distinguish accepting a payment request, confirming its outcome, and settling the payment?

## Intermediate questions

**Q6.** Walk through a payment or RTGS workflow in your application, including downstream API calls and transaction-status updates.

**Q7.** How would you integrate UPI, card, and net-banking payment methods while preserving their different processing requirements?

**Q8.** How would you validate and process payment-provider webhooks, including authenticity checks, duplicate notifications, and delayed updates?

**Q9.** How would you make a payment or RTGS API idempotent so retries do not create multiple financial transactions?

**Q10.** How would you test a critical banking workflow end to end, including successful payments, failures, timeouts, and recovery?

## Advanced and scenario-based questions

**Q11.** A payment succeeds at the provider, but your application times out before receiving confirmation. How would you determine the outcome and avoid charging the customer again?

**Q12.** Money is debited from the source account, but the corresponding credit fails. How would you track, recover, and communicate the incomplete transfer?

**Q13.** Two concurrent withdrawal requests target the same account balance. How would you prevent an incorrect balance or an unauthorized overdraft across application instances?

**Q14.** How would you design a payment or NEFT processing system that handles high transaction volume while preserving correctness, auditability, and recoverability?

**Q15.** A banking application becomes slow during a payment workflow. How would you identify the bottleneck while checking whether transactions are delayed, failed, or left in an uncertain state?

---

# Part 1: Basic Questions

Context used in this file: the **Indian payment systems** (UPI and IMPS operated by **NPCI**; NEFT and RTGS operated by the **Reserve Bank of India**; FASTag under NPCI's **National Electronic Toll Collection (NETC)** programme), plus card and net-banking flows through payment gateways. Limits, timings and rules change through RBI and NPCI circulars, so quote current numbers carefully in an interview and say they should be confirmed against the latest circular. Java examples assume **Spring Boot 3.5/4.0**, **PostgreSQL** and **Kafka**. Questions about **your own** project (Q1, Q6) include a structure and a sample answer: replace every detail in square brackets with your real experience.

## Q1. Explain a banking or payments project you worked on, including its business purpose, main workflows, and your responsibilities.

### What the interviewer is checking

Domain understanding (not just code), the main money flows, how correctness and compliance shaped the design, and what **you** owned.

### Structure

1. **Business purpose** (one or two sentences: who uses it, what problem it solves).
2. **Main workflows** (2–4 flows, each in one line: initiation → validation → processing → status → settlement/reconciliation).
3. **Architecture in brief** (main services, integrations, data stores).
4. **Your responsibilities** (design, build, own in production, lead people) with one measurable result.
5. **A key challenge** (idempotency, reconciliation, timeouts), to invite follow-up questions you are ready for.

### Sample answer (replace bracketed details with your own)

"I worked on the **[corporate payments hub]** of **[a private-sector bank]**. Corporate customers upload salary and vendor payment files or call our APIs, and the hub routes each payment to the right rail, NEFT, RTGS, IMPS or internal transfer, based on amount, urgency and beneficiary bank.

The main workflows are:

- **Initiation**: file or API intake, validation of IFSC and account format, duplicate detection, and maker-checker approval.
- **Processing**: fund blocking in the core banking system, then sending messages to the RTGS/NEFT gateway.
- **Status handling**: acknowledgements, UTR numbers, credits confirmed or returns from the beneficiary bank, and status updates to customers through APIs and webhooks.
- **Reconciliation**: end-of-day matching of our records with settlement reports and the core banking ledger.

It's built as Spring Boot microservices on Kubernetes, with PostgreSQL per service, Kafka for status events, and adapters for the core banking system and the payment gateway.

I was the tech lead for the processing and status services. I designed the payment state machine and the idempotency layer, and introduced the outbox pattern for status events. I also led a team of **[6]** developers. One result I'm proud of: we cut payments stuck in 'unknown' status from about **[300]** a day to under **[10]** by adding status-enquiry jobs and automated reconciliation."

### Tips

Use correct terms (UTR, IFSC, maker-checker, return, reversal, settlement), don't reveal confidential client names or numbers, and be ready to draw the flow.

## Q2. How does a UPI payment work, and which participants are involved from initiation to confirmation?

### Participants

| Participant | Role |
|---|---|
| **Payer** and **payee** | Customers or merchants with bank accounts linked to UPI IDs (VPAs), e.g. `asha@okbank` |
| **Payer PSP** (Payment Service Provider app) | The UPI app the payer uses (a bank app or a third-party app working with a sponsor bank) |
| **Payee PSP** | The payee's UPI app/bank, which resolves the payee's UPI ID to an account |
| **Remitter (payer's) bank** | Holds the payer's account; verifies the UPI PIN and debits the account |
| **Beneficiary (payee's) bank** | Credits the payee's account |
| **NPCI UPI switch** | Central switch that routes messages between PSPs and banks, and handles clearing and settlement |
| **RBI** | Regulator; inter-bank settlement happens in banks' accounts with the RBI |

### Push payment flow (pay to a UPI ID or scanned QR)

```text
1 Payer opens PSP app, enters payee UPI ID (or scans QR) and amount
2 Payer PSP -> NPCI: payment request
3 NPCI -> Payee PSP: resolve UPI ID -> payee account details (address resolution)
4 Payer enters UPI PIN in the NPCI common library on the device (encrypted)
5 NPCI -> Remitter bank: debit request -> bank verifies PIN, checks balance, debits
6 NPCI -> Beneficiary bank: credit request -> bank credits payee account
7 Responses flow back: NPCI -> Payer PSP and Payee PSP -> both users notified
   Each transaction has a unique reference (RRN / UPI transaction ID)
8 Later: NPCI computes net positions between banks in settlement cycles,
   and settlement happens in the banks' RBI accounts
```

A **collect (pull) request** works the other way: the payee requests money and the payer approves it with their PIN. NPCI has restricted person-to-person collect requests to reduce fraud, so merchant use cases mainly rely on QR, intent and verified merchant collect flows.

### Important engineering points

- **Two-step money movement**: debit and credit are separate legs. If the debit succeeds and the credit fails or times out, the transaction must be **reversed**. RBI's turnaround-time rules require automatic reversal of failed transactions (for UPI, by T+1), with compensation to the customer if the reversal is late.
- **Timeouts and status checks**: a request can time out with an unknown outcome. PSPs and banks use **status-check APIs** and must not simply retry the payment (Q11).
- **Limits**: per-transaction and daily limits are set by NPCI and the banks. The common P2P limit has been ₹1 lakh, with higher limits for certain categories (tax, hospitals, education, capital markets); confirm current values.
- **Security**: device binding, an encrypted PIN that the PSP app never sees in clear text, and risk checks.

## Q3. How does NEFT work, and how does it differ from RTGS?

### NEFT (National Electronic Funds Transfer)

- Operated by the **RBI**. Settlement is **deferred net settlement (DNS)** in **half-hourly batches**, available **24×7, 365 days** since December 2019.
- No minimum amount and no RBI-set maximum (banks may set their own limits).

```text
1 Customer submits transfer (beneficiary name, account number, IFSC, amount)
2 Remitter bank validates, debits the customer, sends the NEFT message to the NEFT system
3 At the next batch, the RBI nets all transactions between banks and settles net positions
4 Beneficiary bank receives the credit messages and credits beneficiaries
   (RBI requires credit within 2 hours of the batch settlement)
5 If the credit can't be made (wrong account, closed account), beneficiary bank RETURNS it
   in a later batch, and the remitter bank credits the customer back
6 Each transfer is identified by a UTR (Unique Transaction Reference)
```

### RTGS (Real Time Gross Settlement)

- Operated by the **RBI**. Each transaction is settled **individually** (gross), **continuously** in real time, with **finality**: once settled, it is irrevocable. Available **24×7** since December 2020.
- **Minimum ₹2 lakh**, no upper limit; meant for high-value payments.
- The beneficiary bank must credit the customer within 30 minutes of receiving the funds (or return them).

### Differences

| Aspect | NEFT | RTGS |
|---|---|---|
| Settlement | Deferred **net**, in half-hourly batches | Real-time **gross**, one by one |
| Speed | Up to the next batch plus crediting time | Near-instant |
| Amount | No minimum | Minimum ₹2 lakh |
| Typical use | Retail and smaller transfers, salaries | High-value corporate and interbank transfers |
| Liquidity for banks | Lower (netting reduces funds needed) | Higher (each payment needs full funds; intraday liquidity facilities) |
| Finality | At batch settlement | Immediately on settlement |

IMPS (NPCI) is the instant, 24×7 retail alternative for amounts up to its limit (₹5 lakh at the time of writing).

### Engineering view

NEFT processing is **batch-oriented**: status moves through accepted, sent in batch N, credited or returned. Returns can arrive hours later, so a payment isn't "final" when it is sent. RTGS needs low-latency processing, careful liquidity checks, and handling of queued or rejected messages.

## Q4. How does FASTag payment processing work, and which systems participate in a toll transaction?

### What FASTag is

**FASTag** is a passive **RFID tag** stuck on a vehicle's windscreen and linked to a **prepaid wallet or bank account** with an **issuer bank**. It enables electronic toll payment without stopping, under NPCI's **National Electronic Toll Collection (NETC)** programme, with the highway authority (for national highways, NHAI through IHMCL) as the toll authority.

### Participants

| Participant | Role |
|---|---|
| **Customer / vehicle** | Owns the FASTag; keeps the wallet funded; KYC-linked to the vehicle registration |
| **Issuer bank** | Issues the tag, holds the customer's FASTag wallet or account, and approves the debit |
| **Acquirer bank** | Bank that the toll plaza works with; acquires the toll transactions and pays the toll operator |
| **Toll plaza system** | Lane RFID readers, cameras, automatic vehicle classification (AVC), lane controller, plaza server |
| **NETC switch (NPCI)** | Routes transactions between acquirer and issuer banks; clearing, settlement and dispute management |
| **NETC mapper** | Central registry mapping tag IDs to issuer banks, vehicle class and tag status |
| **Toll authority / operator** | Defines tariffs; receives the toll proceeds |

### Toll transaction flow

```text
1 Vehicle enters the lane; RFID reader reads the tag ID (and camera captures the plate)
2 Plaza system checks the tag status against the exception list synced from NETC
   (blacklisted, low balance, hotlisted) and determines the toll by vehicle class
3 If OK, the barrier opens (decision in well under a second)
4 Plaza server -> acquirer bank -> NETC switch -> issuer bank: debit request
5 Issuer bank debits the FASTag wallet and responds; customer gets an SMS
6 NPCI settles net amounts between issuer and acquirer banks; acquirer pays the operator
7 Disputes (double deduction, wrong vehicle class, not travelled) via chargeback process
```

### Engineering points

- **Offline-tolerant decisions**: the lane decides from a **locally cached exception list**, not from a real-time call to the issuer bank, because vehicles can't wait.
- **Asynchronous debit**: the money movement happens after the vehicle passes, so issuers must handle late transactions and low balances.
- **Duplicate reads**: the same tag can be read several times in a lane, so deduplication by tag, plaza, lane and time window is essential to avoid double charging.
- **Mismatches**: tag class versus actual vehicle class, and cloned or misused tags, are checked with AVC and number-plate recognition.
- **Reconciliation and disputes**: plaza transactions, acquirer records, NETC reports and issuer debits must match.

## Q5. How would you distinguish accepting a payment request, confirming its outcome, and settling the payment?

### Three different moments

| Stage | Meaning | Example (card / NEFT / UPI) | What the system can say |
|---|---|---|---|
| **Accepted** | Request received, validated and recorded for processing. No money movement is confirmed yet | API returns `202 Accepted` with a payment ID; NEFT request queued for the next batch; UPI request sent to NPCI | "We have your request; it is being processed" |
| **Confirmed (outcome known)** | The payment system has given a definitive result: authorised/debited and credited, or failed/declined | Card authorisation approved; UPI success response with RRN; RTGS settled; NEFT credited (or returned) | "Payment successful" or "Payment failed" |
| **Settled** | Funds have actually moved between the banks/institutions involved, with finality | Card clearing and settlement to the merchant's bank (often T+1 or later); NPCI UPI settlement cycles; NEFT batch settlement; RTGS immediately | Merchant receives funds; ledger entries final |

Additional states often exist: **authorised** versus **captured** (cards), **pending/unknown** (timeout), **returned** (NEFT/RTGS credit failed later), **reversed** or **refunded**, and **charged back** (disputes, weeks later).

### Why the distinction matters

- **Customer communication**: don't tell a customer a payment "succeeded" when it was only accepted.
- **Business actions**: ship goods after confirmation, not acceptance; recognise revenue and release funds after settlement where required.
- **Reconciliation**: settlement reports confirm what actually moved; differences reveal errors.
- **Status design**: a payment has a lifecycle, not a boolean.

### Example state machine

```text
RECEIVED -> VALIDATED -> SUBMITTED -> PENDING_CONFIRMATION
   -> CONFIRMED_SUCCESS -> SETTLED
   -> CONFIRMED_FAILED
   -> UNKNOWN (timeout) -> (status enquiry / webhook / reconciliation) -> SUCCESS or FAILED
CONFIRMED_SUCCESS -> RETURNED / REFUNDED / CHARGEBACK (later events)
```

```java
public enum PaymentStatus {
    RECEIVED, VALIDATED, SUBMITTED, PENDING_CONFIRMATION, UNKNOWN,
    SUCCESS, FAILED, SETTLED, RETURNED, REFUNDED;

    public boolean isFinalForCustomer() {
        return this == SUCCESS || this == FAILED || this == SETTLED
                || this == RETURNED || this == REFUNDED;
    }
}
```

The API exposes the status and its timestamps, and allowed transitions are enforced in code so that a late "pending" message can never overwrite "success".

# Part 2: Intermediate Questions

## Q6. Walk through a payment or RTGS workflow in your application, including downstream API calls and transaction-status updates.

### What the interviewer is checking

That you know the real flow end to end: validations, the order of calls, where money is blocked or debited, how status changes, and how failures and unknown outcomes are handled. Describe **your** system. The sample below shows the level of detail expected; replace it with your own.

### Sample walkthrough: corporate RTGS payment

```text
Client (corporate API / portal)
 -> payment-api: POST /payments (Idempotency-Key)
     1 Validate: amount >= 2 lakh, IFSC format and bank active (IFSC master),
       beneficiary account format, cut-off/holiday rules, duplicate check
     2 Maker-checker: payment waits in PENDING_APPROVAL until an authorised checker approves
     3 Save payment (status VALIDATED) + outbox event, return 202 with paymentId
 -> payment-processor (Kafka consumer, keyed by paymentId)
     4 Sanctions/AML screening service (sync, timeout 2 s) -> CLEARED / HOLD
     5 Core banking: block/debit customer account (idempotent reference = paymentId)
        -> FUNDS_RESERVED (or FAILED: insufficient funds)
     6 Build RTGS message (ISO 20022 pacs.008 style) -> RTGS gateway adapter
        -> SUBMITTED, UTR assigned
     7 Gateway acknowledgement / settlement confirmation -> SETTLED
        or rejection -> FAILED -> unblock/reverse debit in core banking
 -> status updates
     8 Each transition: update payment row (state machine) + outbox -> Kafka payment.status
     9 Notification service: webhook to corporate client, SMS/email
    10 Return from beneficiary bank (account closed) -> RETURNED -> credit customer back
 -> End of day: reconciliation with RTGS settlement report and core banking ledger
```

### Status model

```text
RECEIVED -> VALIDATED -> PENDING_APPROVAL -> APPROVED -> SCREENING -> FUNDS_RESERVED
  -> SUBMITTED -> SETTLED -> (RETURNED)
  any step -> FAILED (with reason code); SUBMITTED + timeout -> UNKNOWN -> status enquiry
```

### Points to highlight in the interview

- **Idempotency** at intake (Idempotency-Key) and towards core banking (paymentId as the reference) so retries never debit twice (Q9).
- **Outbox pattern**: status changes and events are written in one database transaction, so a status update is never lost.
- **Timeouts with downstream systems** lead to UNKNOWN, never to blind retries. A **status enquiry** (using the UTR or our reference) resolves them (Q11).
- **Compensation**: if submission fails after funds were reserved, release or reverse the funds (Q12).
- **Ordering**: Kafka keyed by paymentId so status events for one payment are processed in order; the state machine rejects invalid transitions.
- **Audit**: every transition stored with timestamp, actor and source message.

## Q7. How would you integrate UPI, card, and net-banking payment methods while preserving their different processing requirements?

### Their differences

| Aspect | UPI | Card | Net banking |
|---|---|---|---|
| Customer action | Approve in a UPI app (intent, QR or collect) with UPI PIN | Enter card details or use a token; authenticate with 3-D Secure/OTP (India requires additional factor authentication for most online transactions) | Redirect to the bank's login page and approve |
| Flow | Asynchronous: request sent, customer approves in another app, result via callback/status check | Authorisation (synchronous after authentication), then **capture**; refunds; chargebacks weeks later | Redirect and return; result via return URL and server-to-server callback; can stay pending |
| Typical timeout | Minutes (customer approval) | Seconds to minutes (3DS) | Minutes; delayed confirmations possible |
| Compliance | NPCI rules, PSP/sponsor bank | **PCI DSS**; RBI rules forbid merchants from storing card numbers, so **card-on-file tokenisation** is used | Bank-specific integrations through a gateway |
| Refunds | Refund API through the gateway/PSP | Refund to card; partial refunds; chargeback disputes | Refund through the gateway |

### Design

```text
Checkout API -> PaymentOrchestrator (common lifecycle, idempotency, state machine)
                  |-> PaymentMethodHandler (strategy per method)
                  |     UpiHandler      (intent/QR/collect, VPA check, polling + webhook)
                  |     CardHandler     (gateway tokenised card, 3DS redirect, auth/capture)
                  |     NetBankingHandler (bank selection, redirect URL, callback)
                  |-> GatewayAdapter(s) (PSP/payment aggregator APIs, signatures, retries)
                  |-> Webhook receiver (verify, dedupe, route to orchestrator) (Q8)
                  |-> Reconciliation job (gateway settlement reports vs our records)
```

```java
public interface PaymentMethodHandler {
    PaymentMethod method();
    InitiationResult initiate(Payment payment);        // returns redirect URL, intent or QR
    StatusResult checkStatus(Payment payment);         // used for pending/unknown payments
    RefundResult refund(Payment payment, Money amount);
}
```

### Principles

- **One common lifecycle and data model** (payment, attempts, status history, refunds) with **method-specific details** in separate tables or JSON fields.
- Each method keeps its **own timeouts, polling schedules and status mapping**: a UPI payment can stay pending for minutes, while a card authorisation usually resolves quickly.
- **Multiple attempts per order**: the customer can retry with a different method, and the order must not be paid twice (one successful attempt; refund extras automatically).
- **Security**: card data never touches our servers (the gateway's hosted fields/SDK and network tokens) to keep PCI DSS scope small; only tokens and masked numbers are stored.
- **Status sources**: redirect/return URLs are **never trusted alone** (users can tamper with them). Confirm via server-to-server webhook or a status API call.
- **Routing and resilience**: more than one gateway for failover, success-rate-based routing, and circuit breakers per gateway.
- **Reconciliation** per method and gateway, daily.

## Q8. How would you validate and process payment-provider webhooks, including authenticity checks, duplicate notifications, and delayed updates?

### Processing pipeline

```text
Provider -> POST /webhooks/psp
  1 Read RAW body (before JSON parsing)
  2 Verify authenticity: HMAC signature with shared secret, timestamp tolerance
  3 Store raw event (event_id unique) -> duplicate? return 200 and stop
  4 Respond 2xx quickly (provider retries on non-2xx / timeout)
  5 Async processing: map to our payment, verify status with provider API if needed,
    apply state transition (state machine), publish event
  6 Missing or delayed webhooks: polling job + daily reconciliation
```

### Authenticity

```java
@PostMapping("/webhooks/psp")
ResponseEntity<Void> receive(@RequestBody byte[] rawBody,
                             @RequestHeader("X-Signature") String signature,
                             @RequestHeader("X-Timestamp") String timestamp) {
    if (!verifier.isValid(rawBody, timestamp, signature)) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
    }
    boolean isNew = inbox.saveIfAbsent(rawBody);     // unique constraint on event_id
    return ResponseEntity.ok().build();              // processed asynchronously
}
```

```java
boolean isValid(byte[] body, String timestamp, String signature) {
    long age = Math.abs(Instant.now().getEpochSecond() - Long.parseLong(timestamp));
    if (age > 300) return false;                                    // replay protection
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret, "HmacSHA256"));
    mac.update((timestamp + ".").getBytes(StandardCharsets.UTF_8));
    byte[] expected = mac.doFinal(body);
    // constant time
    return MessageDigest.isEqual(expected, HexFormat.of().parseHex(signature));
}
```

The exact scheme (which headers, whether the timestamp is signed) follows the provider's documentation. Additional measures: allow-list provider IPs or use mTLS where offered, HTTPS only, and secret rotation with support for two active secrets.

### Duplicates

Providers deliver **at least once**, so the same event can arrive many times.

- Store the event in an **inbox table** with a unique `provider_event_id`; duplicates are acknowledged and ignored.
- Make the business processing **idempotent** as well: applying "payment SUCCESS" twice causes no second order fulfilment (state machine: SUCCESS → SUCCESS is a no-op).

### Delayed and out-of-order updates

- Events can arrive late or out of order (a "pending" after a "success"). The **state machine** only allows forward transitions, and final states can't be overwritten by earlier states.
- Use event timestamps and provider status versions where available.
- **Don't rely only on webhooks**: for payments still pending after N minutes, call the provider's **status API**; daily **reconciliation** with settlement reports catches anything missed.
- For high-value actions, **confirm the status via the provider's API** before acting, instead of trusting webhook content alone.

### Operations

Monitor webhook volume, signature failures (possible attack or secret mismatch), processing lag and DLQ size. Keep raw events for audit and reprocessing.

## Q9. How would you make a payment or RTGS API idempotent so retries do not create multiple financial transactions?

### The problem

A client sends `POST /payments`. The network times out, so the client doesn't know whether the payment was created, and it retries. Without idempotency, two RTGS transfers go out.

### Design

**1. Client-supplied idempotency key**

```text
POST /payments
Idempotency-Key: 7c1d3c1e-2f0a-4c55-9a7b-0d2a3c4e5f60
{ "debitAccount": "...", "beneficiaryIfsc": "...", "amount": "500000.00", ... }
```

Corporate files use a client reference per instruction (e.g. a unique `clientRef` per row) for the same purpose.

**2. Store the key atomically with the payment**

```sql
CREATE TABLE payment (
  id               UUID PRIMARY KEY,
  client_id        TEXT NOT NULL,
  idempotency_key  TEXT NOT NULL,
  request_hash     TEXT NOT NULL,
  status           TEXT NOT NULL,
  response_body    JSONB,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (client_id, idempotency_key)
);
```

**3. Request handling**

```java
@Transactional
public PaymentResponse create(String clientId, String key, PaymentRequest req) {
    String hash = sha256(canonicalJson(req));
    Optional<Payment> existing = repo.findByClientIdAndIdempotencyKey(clientId, key);
    if (existing.isPresent()) {
        Payment p = existing.get();
        if (!p.requestHash().equals(hash)) {
            throw new IdempotencyConflictException();           // same key, different body
        }
        return p.storedResponse();                              // same answer as before
    }
    Payment p = Payment.received(clientId, key, hash, req);
    repo.saveAndFlush(p);       // unique constraint wins if two retries race
    outbox.publish(new PaymentReceived(p.id()));
    return p.toResponse();
}
```

- If two identical requests arrive at the same time, the **unique constraint** ensures only one insert succeeds; the other catches the violation and returns the stored result.
- A different body with the same key returns **409/422** (client bug).
- A request that is still being processed returns the current status (`202`, `PROCESSING`).

**4. Idempotency downstream**

- Calls to core banking and the RTGS gateway use **our payment ID or a unique transaction reference**, so a retried debit or message is recognised as a duplicate by the downstream system.
- **Never resend** an RTGS message after a timeout without first doing a **status enquiry** (Q11).
- Kafka consumers are idempotent (processed-message table or state machine checks).

**5. Key retention**

Keep keys at least as long as clients may retry (for payments, often days or permanently as part of the payment record). Document the behaviour in the API contract.

### Also detect business duplicates

Separate from technical retries, flag **suspected duplicates** (same debtor, beneficiary and amount within a short time) for user confirmation, because a customer may genuinely want two identical payments.

## Q10. How would you test a critical banking workflow end to end, including successful payments, failures, timeouts, and recovery?

### Test strategy layers

| Layer | Focus | Tools |
|---|---|---|
| **Unit** | State machine transitions, validation rules (IFSC, limits, cut-offs), fee calculation, status mapping | JUnit, property-based tests for state machines |
| **Integration** | Database (constraints, idempotency, locking), Kafka (outbox, ordering), adapters | Testcontainers (PostgreSQL, Kafka), WireMock for downstream APIs |
| **Contract** | APIs with clients; messages with gateways/core banking | Spring Cloud Contract/Pact, schema validation (ISO 20022 XSDs) |
| **End-to-end (staging)** | Full flow with simulators and bank/PSP sandboxes | Simulators for core banking, RTGS/NEFT gateway, UPI switch |
| **Resilience/chaos** | Timeouts, crashes mid-flow, duplicate messages | Toxiproxy, fault injection, killing pods |
| **Performance** | Peak volumes (salary days, month end), latency | Gatling/JMeter |
| **Reconciliation** | End-of-day matching | Generated settlement files with discrepancies |
| **Certification/UAT** | Scheme or bank certification test cases | Provider sandboxes, certification test packs |

### Scenario catalogue (examples)

| Category | Scenarios |
|---|---|
| **Success** | Normal payment; maximum and minimum amounts; holiday/24×7 behaviour; different banks |
| **Business failures** | Insufficient funds; invalid IFSC or account; closed beneficiary account → return; limit exceeded; sanctions hold |
| **Technical failures** | Core banking 500/timeout; gateway rejection; Kafka unavailable; database failover |
| **Timeouts with unknown outcome** | Debit times out but actually succeeded; RTGS message ack lost; status enquiry returns success/failure/not found |
| **Duplicates** | Client retries with the same idempotency key; duplicate webhook; duplicate gateway response |
| **Ordering** | Late "pending" after "success"; return arriving after settlement |
| **Recovery** | Service crash after debit, before submission → restart resumes or compensates; replay of events; manual repair tool |
| **Concurrency** | Two payments from the same account racing for the balance (Q13) |
| **Reconciliation** | Missing record on either side, amount mismatch, duplicate in report |

### How to test timeouts and recovery concretely

```java
@Test
void debitTimeoutThatActuallySucceededIsResolvedByStatusEnquiry() {
    // > timeout
    coreBanking.stubFor(post("/debits").willReturn(ok().withFixedDelay(5_000)));
    coreBanking.stubFor(get(urlPathMatching("/debits/.*/status"))
            .willReturn(okJson("{\"status\":\"DEBITED\"}")));

    UUID id = api.createPayment(validRtgsRequest());

    await().atMost(Duration.ofSeconds(30)).untilAsserted(() ->
            assertThat(repo.status(id)).isEqualTo(PaymentStatus.SUBMITTED));
    coreBanking.verify(1, postRequestedFor(urlEqualTo("/debits")));   // never debited twice
}
```

### Verifying correctness after each test

Assert not only API responses but also **ledger balances**, the number of downstream debit and credit calls, emitted events, audit records, and reconciliation results. Test data is synthetic, and environments never use real customer data.

# Part 3: Advanced and Scenario-Based Questions

## Q11. A payment succeeds at the provider, but your application times out before receiving confirmation. How would you determine the outcome and avoid charging the customer again?

### Key principle

A timeout means **"unknown"**, not "failed". Treating it as failed and retrying with a **new** request is how customers get charged twice.

### Steps

**Step 1: Record the uncertainty.** Mark the payment `UNKNOWN` (or `PENDING_CONFIRMATION`) with the provider reference that was sent. Tell the customer "payment is being confirmed", not "failed", and block new payment attempts for the same order while it's unknown.

**Step 2: Resolve the outcome from the provider.**

- **Status enquiry API** using our unique reference or idempotency key: UPI and gateway status-check APIs, the bank's transaction enquiry using the UTR or reference.
- **Webhooks/callbacks** from the provider may arrive later (Q8).
- Schedule enquiries with backoff (after 30 s, 2 min, 10 min...), following the provider's guidance for how long a status may remain pending.

```java
@Scheduled(fixedDelay = 30_000)
void resolveUnknownPayments() {
    for (Payment p : repo.findByStatusAndNextCheckBefore(UNKNOWN, Instant.now())) {
        ProviderStatus s = provider.status(p.providerReference());
        switch (s) {
            case SUCCESS   -> paymentService.markSuccess(p, s);        // fulfil order once
            case FAILED    -> paymentService.markFailed(p, s);         // allow new attempt
            case PENDING, NOT_FOUND_YET -> p.scheduleNextCheck(backoff(p.attempts()));
        }
    }
}
```

**Step 3: If the customer retries,** reuse the **same idempotency key/reference** for the same order, so the provider returns the original transaction instead of creating a new charge. Where the provider supports it, idempotency keys on payment creation make retries safe by design.

**Step 4: Reconcile at the end of the day.** Settlement reports catch anything still unresolved. If a duplicate charge did happen (two successful attempts for one order), **refund automatically** and notify the customer.

**Step 5: Apply timeout policy.** If the provider confirms failure, or the status is still unknown after the scheme's defined window, follow the scheme rules. In UPI, failed transactions with a debit are auto-reversed under RBI's TAT rules.

### Design improvements to reduce the problem

- Timeouts that are **longer for the provider call** than typical processing time, while the user-facing request returns `202` and polls, so the HTTP request isn't the limiting factor.
- Asynchronous design: initiate payment → wait for webhook/poll, instead of blocking.
- Monitor the share of payments ending in UNKNOWN and the time to resolve them.

### Example

A UPI collect payment for an order timed out at our gateway call after 30 s. The order was marked `PAYMENT_UNKNOWN`, and the app showed "confirming payment". A status check 60 s later returned SUCCESS with an RRN, so the order was confirmed once. The customer's "retry" button had been disabled during the unknown state, which prevented a second charge.

## Q12. Money is debited from the source account, but the corresponding credit fails. How would you track, recover, and communicate the incomplete transfer?

### First: design so the state is visible and recoverable

A transfer across systems (our bank → another bank, or core banking → wallet) can't be one database transaction, so it is a **saga**: debit, then credit, with **compensation** if the credit can't happen. (Within one ledger, both legs should be posted **atomically** as one double-entry transaction, so this situation can't arise.)

```text
INITIATED -> DEBITED -> CREDIT_IN_PROGRESS -> COMPLETED
                         |-> CREDIT_FAILED (definitive) -> REVERSAL_IN_PROGRESS -> REVERSED
                         |-> CREDIT_UNKNOWN (timeout)   -> status enquiry
                                                   -> COMPLETED / CREDIT_FAILED
```

### Track

- Each transfer has a persistent state with timestamps; every leg has a unique reference (for idempotent retries and enquiries).
- Debited funds sit in a **suspense/intermediate GL account** until the credit is confirmed, so the books always balance and open items are visible.
- Monitoring: count and **age** of transfers in `DEBITED`/`CREDIT_UNKNOWN`/`CREDIT_FAILED`, with alerts (e.g. any transfer older than 30 minutes in an intermediate state).

### Recover

| Situation | Action |
|---|---|
| Credit failed **temporarily** (timeout, 503) | Retry the credit with the **same reference** (idempotent), with backoff; enquire status first if the outcome is unknown |
| Credit failed **definitively** (account closed, invalid) | **Compensate**: reverse the debit (credit the source account from suspense) with a linked reversal entry |
| Credit outcome unknown for long | Status enquiry with the beneficiary system; manual investigation queue |
| Inter-bank (NEFT/IMPS/UPI) | Follow the scheme's return/reversal processes; the beneficiary bank returns funds |

- Recovery is automated through a **process manager / saga orchestrator** that survives restarts (state in the database, steps idempotent), plus an operations console for exceptions with audit trails and maker-checker for manual actions.
- **Daily reconciliation** between the source ledger, suspense account and the destination's records catches anything missed.

### Communicate

- Show the customer an honest status: "Amount debited; credit to beneficiary is pending. If it can't be completed, the amount will be returned to your account by [date]."
- Notify when completed or reversed (SMS/app/email) with references (UTR/RRN).
- Follow **regulatory timelines**: RBI's TAT framework for failed transactions requires auto-reversal within defined days (T+1 for UPI/IMPS) and **compensation** (₹100 per day of delay) if missed. Support teams see the same status and references.
- For corporate clients, status APIs or webhooks and return files.

### Prevent recurrence

Root-cause analysis (validate beneficiary details before debit, e.g. account validation/name enquiry; check beneficiary system availability), and track the failed-credit rate per destination.

## Q13. Two concurrent withdrawal requests target the same account balance. How would you prevent an incorrect balance or an unauthorized overdraft across application instances?

### The race

```text
Balance 1,000. Request A withdraws 800, request B withdraws 700, on different instances.
A reads 1,000 -> OK          B reads 1,000 -> OK
A writes 200                 B writes 300        -> final 300 (lost update), 1,500 paid out
```

Application-level locks (`synchronized`) don't help across instances. The **database (the system of record)** must enforce the rule.

### Option 1: Atomic conditional update (simple and fast)

```sql
UPDATE account
SET balance = balance - :amount, version = version + 1
WHERE account_id = :id
  AND balance - :amount >= -overdraft_limit;      -- business rule enforced atomically
```

```java
@Transactional
public void withdraw(String accountId, BigDecimal amount, String txnRef) {
    ledger.insertEntry(accountId, amount.negate(), txnRef);   // unique txnRef: idempotent
    int updated = accountRepo.debitIfSufficient(accountId, amount);
    if (updated == 0) {
        throw new InsufficientFundsException(accountId);     // transaction rolls back
    }
}
```

The row update is atomic: the second request sees the updated balance and fails the condition.

### Option 2: Pessimistic locking

```sql
SELECT balance, overdraft_limit FROM account WHERE account_id = :id FOR UPDATE;
-- check rules in code (limits, holds, daily limits), then
UPDATE account SET balance = :newBalance WHERE account_id = :id;
```

This is good when several rules must be checked together. Keep transactions short, lock accounts in a consistent order for transfers between two accounts (avoid deadlocks), and set lock timeouts.

### Option 3: Optimistic locking

A version column (JPA `@Version`): a conflicting update fails with `OptimisticLockException`, and the request is retried with fresh data. This works when conflicts are rare; hot accounts cause many retries.

### Option 4: Single writer per account

Route all commands for an account to one partition (Kafka key = accountId) and process them sequentially. This serialises updates without database contention for very high volumes, but needs careful design for read-your-writes and latency.

### Banking-grade additions

- **Ledger-based model**: balances derived from immutable double-entry entries (or a balance row updated in the same transaction as the entry); never edit history.
- **Holds/authorisations**: available balance = ledger balance − holds; card authorisations create holds that are later captured or released.
- **Idempotency** (unique transaction reference) so retries don't double debit.
- **Isolation**: the default READ COMMITTED isolation is enough with atomic updates or `FOR UPDATE`. Plain read-then-write needs SERIALIZABLE or locking.
- **Testing**: concurrent tests (many threads/instances withdrawing simultaneously) asserting the balance never goes below the limit and total debits equal the balance change.

Distributed locks (Redis) are **not** recommended as the primary protection for money: the database constraint is the source of truth, and lock expiry or failover can still let two writers in.

## Q14. How would you design a payment or NEFT processing system that handles high transaction volume while preserving correctness, auditability, and recoverability?

### Step 1: Clarify requirements

- **Scope**: a bank's outward and inward NEFT processing (plus the same platform for IMPS/RTGS later) for retail and corporate customers.
- **Functional**:
  - Accept payments from channels (mobile, internet banking, corporate files and APIs, branches).
  - Validate, screen (AML/sanctions), debit customers, and build and send NEFT messages to the RBI NEFT system for each half-hourly batch.
  - Process inward credits to our customers, returns (both directions), and status updates (UTR, credited, returned).
  - Reconcile with RBI settlement reports and the core banking ledger; meet return and credit timelines.
- **Non-functional**:
  - **Correctness**: no duplicate or lost payments; every rupee accounted for.
  - **Auditability**: complete history of each payment (who, what, when, which message) for regulators and disputes.
  - **Recoverability**: survive crashes mid-batch; replay and repair without double processing.
  - Peak volume handled within batch deadlines; 24×7 availability.

### Step 2: Estimate scale

- Outward: 3 million NEFT payments/day on peak days (salary day, month end); inward similar.
- 48 batches/day → average ~62,000 per batch, but peaks of **250,000 payments in a single batch window** (corporate salary files submitted together).
- Each payment needs: validation, screening, core banking debit, message generation: assume ~10 ms of work across services if parallelised.
- To process 250,000 payments within ~20 minutes before the cut-off: ~210 payments/s sustained, plus headroom → design for **1,000 payments/s**.
- Inward credits: similar volumes must be credited within 2 hours of settlement.
- Storage: ~6 million payment records/day × ~3 KB with history ≈ 18 GB/day, kept for years (regulatory retention), so partitioning and archival are needed.
- **What this tells us:** throughput is moderate for modern systems, but **bursty** and **deadline-driven** (batch cut-offs), so work must be queued, parallelised by account, and prioritised; the core banking system is the most likely bottleneck; correctness (idempotency, state machine, reconciliation) matters more than raw speed.

### Step 3: High-level design

```text
Channels (mobile, IB, corporate API/files, branch)
  -> payment-intake (validation, idempotency, maker-checker for corporate)
       PostgreSQL: payment, status_history, outbox (partitioned by date)
  -> Kafka: payments.accepted (key = debit account)
  -> processing workers (scaled horizontally)
       sanctions/AML screening -> core banking debit (idempotent ref) -> READY_FOR_BATCH
  -> batch-builder (per NEFT batch window)
       selects READY payments, creates batch record, generates messages (ISO 20022),
       signs and sends via SFMS/participant gateway -> SENT (UTRs recorded)
  -> inward-processor: inward credit messages -> credit customer accounts (idempotent)
       -> failures -> generate returns in a later batch
  -> response/return handler: RBI acks, settlement, returns -> status updates
  -> status events (outbox -> Kafka) -> notifications, channels, corporate webhooks
  -> reconciliation service: RBI settlement reports vs our batches vs core banking GL
  -> audit store (append-only), ops console (exceptions, repair with maker-checker)
```

### Step 4: Deep dive

**Correctness**

- **Idempotent intake** (client reference / idempotency key with a unique constraint; Q9) and **duplicate detection** for files (file hash, record-level references).
- **State machine** with allowed transitions enforced in code and database (status + version, conditional updates); final states can't regress.
- **Transactional outbox**: status change and event in the same transaction.
- Core banking debit with a **unique reference**; on timeout → status enquiry, never blind retry.
- **Batch assignment** is atomic: `UPDATE payment SET batch_id = :b, status = 'IN_BATCH' WHERE status = 'READY' AND ...` so no payment is placed into two batches; a batch is built from a frozen list stored with it.
- **Amount integrity**: `DECIMAL` amounts, control totals per batch (count and sum) checked before sending and against the RBI acknowledgement.

**Throughput and deadlines**

- Kafka partitions keyed by **debit account** preserve per-account ordering while parallelising across accounts; worker pools scale with lag.
- Corporate bulk files are split into chunks processed in parallel, with per-file progress tracking.
- **Priority**: payments closest to the cut-off first; back-pressure to channels if the core banking system slows (queue rather than fail).
- Bulk interfaces to core banking (batch debit APIs) for large files, to reduce per-call overhead.
- The database is partitioned by date, indexed by status and next-action time; hot tables are kept small by archiving final payments.

**Auditability**

- `status_history` with every transition (timestamp, actor or system, reason, source message ID); raw inbound and outbound messages stored immutably (WORM storage) with checksums.
- Maker-checker for manual actions; ops console actions logged with before and after values.
- Each payment linked to its UTR, batch ID, core banking reference and settlement report line, for **end-to-end traceability**.

**Recoverability**

- Every step is **idempotent and resumable**: workers pick up payments by state, so after a crash they continue where they stopped.
- Batch building and sending are checkpointed: a batch is either fully recorded as sent (with an RBI acknowledgement) or re-sendable under the same batch reference; duplicate sends are prevented by checking acknowledgement status first.
- Exception queues for payments that can't progress automatically (unknown statuses, mismatches), with ageing alerts.
- **Reconciliation** at every batch and end of day: RBI settlement totals vs our batch totals vs the core banking GL suspense account; differences become investigation cases.
- Disaster recovery: synchronous replication within the region, asynchronous to the DR site; tested failover runbooks; message replay from Kafka and stored raw messages.

**Observability**

Metrics per stage (counts, latency, lag), batch readiness against the cut-off ("80,000 payments still not READY with 6 minutes left" → alert), the age of payments in each status, return rates per bank, and tracing with the payment ID as correlation ID.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Asynchronous pipeline with Kafka | Absorbs bursts, scales horizontally, resumable | More moving parts; eventual status updates |
| Partition by debit account | Ordering per account, safe balance handling | Hot accounts (large corporates) limit parallelism → split by sub-account or batch debit |
| Outbox + state machine | No lost or contradictory statuses | Extra tables and relay processes |
| Debit before batching | Funds guaranteed for the batch | Returns/failures need reversals |
| Immutable audit and raw messages | Regulatory compliance, disputes | Storage cost; retention management |
| Bulk core banking APIs | Higher throughput | More complex partial-failure handling |

**Bottlenecks**: core banking capacity at peaks (bulk APIs, rate limiting, early processing of files), batch cut-off pressure (start processing when files arrive, prioritise), database hot spots on status updates (partitioning, short transactions), and reconciliation exceptions growing with volume (automation of common cases).

### Before/after: how an answer sounds

**Before**

> "We'll use microservices and Kafka so the NEFT system can scale to millions of transactions."

**After**

> "Payments enter through an idempotent intake with unique constraints, move through a database-enforced state machine with an outbox, and are processed by workers partitioned by debit account so ordering and balances stay correct while bursts are absorbed. Batches are assigned atomically with control totals, debits use unique references with status enquiry instead of blind retries, and every transition and raw message is stored immutably for audit. Steps are idempotent and resumable after crashes, and reconciliation at every batch and at end of day matches RBI settlement, our batches and the core banking ledger, with alerts on cut-off readiness and ageing exceptions."

### Remember this

**In payments, scale comes second to correctness: idempotency, an enforced state machine, immutable audit and continuous reconciliation make high volume safe.**

### Quick self-check

Why store control totals (count and sum) with each NEFT batch?

*(Answer: They let you verify that the batch sent, the acknowledgement received and the settlement reported all contain exactly the same payments and amounts, so a missing or duplicated payment is detected immediately.)*

## Q15. A banking application becomes slow during a payment workflow. How would you identify the bottleneck while checking whether transactions are delayed, failed, or left in an uncertain state?

### Two tracks in parallel

1. **Protect money and customers**: find out the state of the transactions affected.
2. **Find and fix the bottleneck**.

### Track 1: Transaction state assessment

```sql
-- distribution and age of in-flight payments in the last hour
SELECT status, COUNT(*) AS cnt,
       MAX(now() - updated_at) AS oldest_age
FROM payment
WHERE created_at > now() - INTERVAL '1 hour'
GROUP BY status
ORDER BY cnt DESC;
```

- **Delayed**: growing counts in intermediate states (`SUBMITTED`, `FUNDS_RESERVED`) with increasing age, but still progressing.
- **Failed**: increase in `FAILED` by reason code (timeouts from core banking? declined by the gateway?).
- **Uncertain**: `UNKNOWN`/timeout states. These need status enquiries and reconciliation **before** any retry, and customers must be told "being confirmed".
- Compare with downstream records (core banking debits, gateway reports) for a sample: were customers debited without a corresponding status on our side?
- **Don't restart or redeploy blindly** in the middle of a payment flow unless steps are idempotent and resumable; capture evidence first (thread dumps, metrics).
- Communicate: status page/banner, support scripts, and holding new submissions if correctness is at risk.

### Track 2: Locate the bottleneck

**Step 1: Scope.** Which flow (UPI, NEFT, card), which step, all instances or some, since when, and what changed (deployment, configuration, a batch job, traffic spike such as salary day)?

**Step 2: Traces and metrics per step.** Where does the time go?

| Suspect | Evidence |
|---|---|
| **Core banking / downstream latency** | HTTP client spans, timeouts, circuit breaker states; downstream's own status |
| **Database** | Slow queries, **lock waits on hot account rows** (many payments from one corporate account), connection pool exhaustion (pending threads, Q24 of File 27) |
| **Thread pools / queues** | Tomcat or executor saturation, Kafka consumer lag on payment topics |
| **Application** | CPU, GC pauses, contention (thread dumps showing BLOCKED threads) |
| **External rails** | Gateway/NPCI/RBI connectivity, acknowledgement delays |
| **Batch jobs** | Reconciliation or reporting jobs competing for the same database |

**Step 3: Confirm with targeted evidence.** Thread dumps (threads waiting on `HikariPool.getConnection` or on socket reads to core banking), database lock views (`pg_locks`, blocked queries), and queue lag per partition (a hot partition for one large account).

**Step 4: Mitigate safely.** Scale the consumers if downstream has capacity, rate-limit intake, pause non-critical batch jobs, open circuit breakers to fail fast with clear statuses, and divert large bulk files to off-peak processing. Every mitigation must keep idempotency (no re-submissions without status checks).

### After recovery

- Run status enquiries and reconciliation for all payments created during the incident window; resolve every `UNKNOWN`.
- Confirm that no duplicates and no debits without credit remain (or are being reversed within regulatory timelines).
- Post-incident review: root cause (for example, a hot-account lock contention during a salary file, fixed with batch debits and per-account sequencing), alerts on the age of in-flight payments, and capacity tests for peak days.

### Example

On a salary day, UPI and NEFT payment latency rose from 1 s to 20 s. The state query showed 4,000 payments in `FUNDS_RESERVED` and 120 in `UNKNOWN`. Traces showed core banking debits waiting 15 s; core banking was slowed by our own end-of-month reconciliation job running heavy queries on its read replica, which shared storage. The job was paused, latency recovered in 10 minutes, the 120 unknown payments were resolved through status enquiries (98 successful, 22 failed and reversed), and the reconciliation job was moved to a dedicated replica and scheduled outside peak hours.
