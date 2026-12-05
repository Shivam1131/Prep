# System Design Study Notes

**Day 24: Case Study, Payments and Wallet**

## Syllabus for Day 24: Case Study, Payments and Wallet

Today's case study is a **digital wallet with payments**: users top up their wallet from a card, pay merchants, send money to friends, and withdraw to a bank account. Unlike the news feed or ride sharing, the hard part isn't scale: it's **correctness**. Every penny must be accounted for, nothing can be charged twice, balances must never go negative by accident, and you must be able to **prove** what happened years later. It pulls together Day 11 (idempotency, Sagas, safe retries), Day 18 (security, PCI), and Day 20 (concurrency).

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Double-entry ledger: every debit has a matching credit, and the ledger is append-only
- Idempotency keys end to end, including safe retries when a response is lost
- Payment state machine and webhooks from payment providers
- Reconciliation: comparing your records with the provider's
- Consistency over availability: why this is where you choose correctness
- Preventing negative balances and double spending
- Audit trail and security

### You're done when

You can explain why you never update a balance in place without a ledger entry behind it (the key trade-off).

## Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design

### The idea in one line

A wallet is a set of **accounts** whose balances change only through **recorded movements of money**. The design has two halves: an **internal ledger** that you fully control (moving money between accounts inside your system, strongly consistent), and **external payment flows** that you don't control (card networks, banks, payment providers), which are slow, can fail halfway, and must be handled with **idempotency, state machines and reconciliation**.

### Simple example: a bank passbook

In the past, a bank account came with a **passbook**: a small book where every deposit and withdrawal was **written as a new line**, never rubbed out. The balance at the bottom was simply the **sum of all the lines**.

- If a teller made a mistake, they didn't erase it; they wrote a **correcting line** underneath.
- If you disputed your balance, the bank could show you **every line** that produced it.
- When money moved between two customers, **both** passbooks got a line: one minus, one plus.

That's a **ledger**, and a modern wallet works exactly the same way, just with millions of passbooks.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "What operations: **top up**, **pay a merchant**, **peer-to-peer transfer**, **withdraw**, **refund**?" | Each is a different money flow |
| "Single **currency** or many? Currency conversion?" | FX adds rates, rounding and extra accounts |
| "Do we hold the money ourselves, or is it **stored at a partner bank**?" | Regulation (e-money licence), and who the ledger must reconcile with |
| "How many **users** and **transactions per day**? Peak events?" | Sizing, hot accounts |
| "Which **payment providers** (card acquirer, bank transfers)?" | External flows, webhooks, reconciliation files |
| "Required **latency** for P2P transfers? Can top-ups be asynchronous?" | Sync vs async flows |
| "**Compliance**: KYC, AML limits, PCI, audit retention?" | Limits, checks, data handling |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| **Top up** the wallet from a card (via a payment provider) | **Correctness first**: no money created or lost, **no double charges or double spends** |
| **Pay a merchant** from the wallet | **Strong consistency** for balances (choose consistency over availability, Part 2) |
| **P2P transfer** between users, instant | **Durable** and **auditable**: every change traceable for years |
| **Withdraw** to a bank account | **Idempotent** APIs: retries are always safe |
| **Refunds** and **reversals** | Latency: internal transfers **< 1 s**; external flows can be async |
| **Transaction history** and **balance** | Security: strong auth, fraud checks, PCI scope minimised |

**Out of scope (say it):** credit/lending, FX trading, card issuing, full fraud/AML models (mention hooks for them).

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Users** | 50 million, **10 million** active daily |
| **Transactions per day** | **20 million** (top-ups, payments, transfers, withdrawals) |
| **Average rate** | 20M ÷ 86,400 ≈ **230 transactions/s** |
| **Peak** (sales, salary day, ×10) | **~2,500/s** |
| **Ledger entries** | At least **2 per transaction** (debit + credit), often more (fees) → **~5,000 to 7,500 entries/s** at peak |
| **Entry size** | ~300 bytes → 20M × 3 × 300 B ≈ **18 GB/day** → **~6.5 TB/year** |
| **Balance reads** | App opens, checks: ~**10,000/s** at peak |
| **External calls** | Top-ups and withdrawals (maybe 30% of transactions) → **~750/s** to providers at peak |

**Conclusions to say out loud:**

- The **volume is modest** compared with feeds or chat: a well-designed, **strongly consistent relational database** can handle it (sharded later by account).
- The difficulty is **correctness**: concurrency on the same account, partial failures with external providers, retries, and auditability.
- **Hot accounts** exist: a big merchant receiving thousands of payments per second, or the platform's own fee account. They need special handling (Part 2).
- History grows steadily and must be kept for **years** (regulation): plan **partitioning and archiving**, not deletion.

### Step 3: High-level design (10 to 20 minutes)

#### APIs

```
POST /v1/topups      {walletId, amount, currency, paymentMethodToken}   Idempotency-Key
POST /v1/transfers   {fromWallet, toWallet, amount, currency, note}     Idempotency-Key
POST /v1/payments    {walletId, merchantId, amount, currency, orderRef}  Idempotency-Key
POST /v1/withdrawals {walletId, bankAccountId, amount, currency}        Idempotency-Key
POST /v1/refunds     {paymentId, amount}                                Idempotency-Key
GET  /v1/wallets/{id}/balance
GET  /v1/wallets/{id}/transactions?cursor=...
POST /v1/webhooks/{provider}          ← payment provider callbacks (signed)
```

Every money-moving call **requires an** **`Idempotency-Key`** (Day 11).

#### The diagram

```
Clients ──→ API gateway (auth, MFA step-up, rate limits)
              │
              ▼
        [ Wallet API ] ── idempotency store ── [ Risk / fraud / limits checks ]
              │
     ┌────────┴──────────────────────────┐
     ▼                                   ▼
[ Ledger Service ]                [ Payment Orchestrator ]  (external money flows)
  double-entry, append-only         state machine per payment, Saga (Day 11)
  balances derived/cached           │  outbox → Kafka
  PostgreSQL (strongly consistent)  ▼
     ▲                         [ Provider adapters ] ──→ card acquirer / PSP, bank rails
     │                                   ▲
     │                                   └── webhooks (signed) ── [ Webhook handler ]
     │
[ Reconciliation jobs ] ←── provider settlement reports / bank statements
[ Audit log (append-only, WORM) ]   [ Notifications ]   [ Reporting / data warehouse ]
```

#### The two kinds of flow

| Flow | Example | Nature |
|---|---|---|
| **Internal** (only our ledger) | P2P transfer between two wallets; paying a merchant who also has a wallet with us | **One database transaction**: debit A, credit B, all or nothing. **Synchronous**, fast |
| **External** (involves a provider or bank) | Top-up from a card; withdrawal to a bank; refund to a card | **Multi-step, asynchronous**: call the provider, wait for confirmation (often a **webhook**), then post ledger entries. Needs a **state machine**, **idempotency**, **reconciliation** |

#### The main flows, briefly

```
P2P transfer (internal):
  1. POST /transfers (Idempotency-Key) → validate, risk check, limits
  2. ONE DB transaction: check A's available balance, insert ledger entries
     (debit A, credit B), update cached balances conditionally → COMMIT
  3. Return success; notify both users (outbox)

Top-up (external):
  1. POST /topups (Idempotency-Key) → payment record PENDING
  2. Charge the card via the provider with our idempotency key (Day 11 safe retry)
  3. Provider says SUCCEEDED (response or webhook) →
     ledger: debit "provider clearing" account, credit user's wallet → balance available
  4. Later: settlement file arrives → reconciliation matches it
```

### Before/after: how an answer sounds

**Before**

> "We'll have a wallets table with a balance column, and update it when money comes in or goes out."

The interviewer will ask, "How do you prove a balance is correct, and what happens if two transfers hit the same wallet at once?"

**After**

> "The scale is modest, about 2,500 transactions a second at peak, so the challenge is correctness, not throughput. Money only moves through an append-only, double-entry ledger in a strongly consistent PostgreSQL database: an internal transfer is one transaction that writes a debit and a matching credit and updates cached balances conditionally, so a balance can never go negative or be spent twice. External flows, card top-ups and bank withdrawals, run through a payment orchestrator with a state machine per payment, idempotency keys end to end, signed webhooks, and daily reconciliation against provider settlement reports. Every money-moving API requires an idempotency key."

### Remember this

- Clarify: **operations, currencies, who holds the funds, scale, providers, latency, compliance**.
- Estimates: **~230 tx/s average, ~2,500 peak**, **2 to 3 ledger entries per transaction**, **~6.5 TB/year**: modest volume; **correctness** is the challenge; watch **hot accounts**.
- Two halves: **internal ledger** (one DB transaction, synchronous) and **external flows** (state machine, async, webhooks, reconciliation).
- Components: **Wallet API + idempotency store, Ledger Service, Payment Orchestrator, provider adapters, webhook handler, reconciliation, risk/limits, audit log**.

### Quick self-check

Why is a P2P transfer between two wallets on the same platform simpler than a top-up from a card?

*(Answer: A P2P transfer only touches **our own ledger**: debiting A and crediting B can happen in **one ACID database transaction**, so it either fully happens or not at all, synchronously, in milliseconds. A top-up involves an **external system** (the card provider) that we can't include in our transaction: the call can **time out with an unknown result**, the confirmation may arrive later by **webhook**, money settles days later, and our records must be **reconciled** with the provider's. So it needs a **state machine**, **idempotency keys** on both sides, safe retries, and reconciliation, which is Day 11's distributed-transaction problem.)*

## Concept 1 (Part 2 of 3): The Double-Entry Ledger, Preventing Negative Balances and Double Spending, and Choosing Consistency

### The idea in one line

Every movement of money is recorded as a **transaction** made of **ledger entries** that **sum to zero**: what leaves one account **enters** another. Entries are **append-only**: never updated or deleted, only reversed by new entries. Balances are **derived** from entries (and cached with conditional updates), which makes them **provable**. Concurrency rules make sure a balance can't go negative and money can't be spent twice. This is the core of today's key trade-off.

### Simple example: moving sweets between jars

Imagine every account is a **jar of sweets**, and the platform keeps a **notebook**.

- When Asha gives Ben 5 sweets, the notebook gets **two lines**: "Asha −5" and "Ben +5". The total number of sweets in the world **didn't change**.
- Nobody is allowed to **open a jar and quietly change the count**. If the count is wrong, you add **correcting lines** in the notebook.
- At any time, you can **recount**: each jar's count must equal the **sum of its lines** in the notebook, and all lines together must add up to **zero** movement.

If someone could just change a jar's number without a notebook line, sweets could appear or vanish, and nobody could prove what happened.

### Double-entry bookkeeping, in plain terms

| Term | Meaning |
|---|---|
| **Account** | Anything that holds money: each user's wallet, each merchant, plus **internal accounts** (provider clearing, fees revenue, bank settlement, refunds payable) |
| **Transaction (journal entry)** | One business event ("Asha pays Ben £5"), made of **two or more entries** |
| **Entry (posting)** | One line: account, **amount** (debit or credit), currency, transaction ID |
| **The rule** | For every transaction, **sum of debits = sum of credits** (or signed amounts sum to **zero**), per currency |
| **Balance** | The sum of an account's entries |

#### Examples

```
P2P: Asha sends Ben £5
  txn t-1   wallet:asha   −5.00
            wallet:ben    +5.00                        sum = 0 ✓

Top-up: Asha adds £20 from her card (provider confirmed)
  txn t-2   provider_clearing:stripe   −20.00          (money the provider owes us)
            wallet:asha                +20.00          sum = 0 ✓

Merchant payment with a 2% fee: Asha pays Café £10
  txn t-3   wallet:asha          −10.00
            merchant:cafe        + 9.80
            revenue:fees         + 0.20                 sum = 0 ✓

Refund of £10 to Asha (a NEW transaction reversing t-3, not an edit)
  txn t-4   merchant:cafe        − 9.80
            revenue:fees         − 0.20
            wallet:asha          +10.00                 sum = 0 ✓
```

(Accountants use "debit" and "credit" with rules that depend on the account type; in software, **signed amounts that sum to zero** express the same idea and are easier to reason about.)

#### The data model

```
accounts
  account_id | owner_type (USER/MERCHANT/INTERNAL) | owner_id | currency | status
  | allow_negative (false for user wallets) | created_at

ledger_transactions
  txn_id | type (TRANSFER/TOPUP/PAYMENT/REFUND/WITHDRAWAL/REVERSAL)
  | idempotency_key (UNIQUE)
  | external_ref | status | created_at | created_by | metadata

ledger_entries                      -- APPEND-ONLY: no UPDATE, no DELETE
  entry_id | txn_id | account_id | amount (signed, integer minor units) | currency
  | created_at
  CHECK: per txn, SUM(amount) = 0 per currency  (enforced in the service + verified by jobs)

account_balances        -- a CACHE of SUM(entries), updated in the same transaction
  account_id | balance | available_balance | version | updated_at
```

| Rule | Why |
|---|---|
| **Integers in minor units** (pence/cents), or fixed-point decimals. **Never floats** | `0.1 + 0.2 ≠ 0.3` in floating point. Money must be exact |
| **Currency on every entry**; transactions balance **per currency** | Never add pounds to euros. FX uses separate accounts for each currency leg |
| **Append-only entries** | Permissions forbid UPDATE/DELETE on the table; corrections are **reversal transactions** |
| **Every transaction linked to its cause** (`idempotency_key`, `external_ref`, user/request ID) | Traceability and dedup |
| **Internal accounts** for everything outside user wallets | Money arriving from providers, fees, money in transit: nothing "appears from nowhere" |

### The key trade-off: why you never update a balance in place without a ledger entry

```
The tempting shortcut:     UPDATE wallets SET balance = balance + 20 WHERE id = 'asha';
The right way:             INSERT ledger entries (provider_clearing −20, wallet:asha +20)
                           and update the cached balance IN THE SAME TRANSACTION
```

| Problem with "balance only" | What the ledger gives you |
|---|---|
| **No history**: you know the balance is £37.50, but not **why** | Every penny traced to a transaction, a request, a person, an external reference |
| **Can't prove correctness**: a bug or a bad deploy that adds £10 is **invisible** | **Invariants** you can check at any time: each balance = sum of its entries; all entries sum to zero; ledger totals match the bank |
| **Money can be created or destroyed** silently (a one-sided update) | **Double entry** forces every change to have a counterpart: money is only **moved**, never conjured |
| **Lost updates** under concurrency overwrite each other with no trace | Every change is a new row; even a wrong cached balance can be **recomputed** |
| **Can't reconcile** with providers or banks | Ledger entries carry external references matched line by line |
| **Can't answer auditors, regulators, or disputes** ("show me what happened on 3 March") | Append-only history, kept for years |
| **Corrections destroy evidence** (overwrite the wrong value) | Corrections are **new reversing entries**, so the mistake and its fix are both visible |
| **Point-in-time balances** impossible | Balance as of any date = sum of entries up to that date |

**The rule:** the **ledger is the source of truth**; the balance is a **derived, cached number** that must always equal the sum of entries. Updating the balance **without** an entry breaks that equality and every guarantee built on it.

#### How to say it in an interview

> "A balance is a summary, not a fact. The facts are the ledger entries: append-only, double-entry, each transaction summing to zero, each linked to the request and any external reference. If I update a balance in place without an entry, I lose the history, money can appear or vanish through a one-sided bug with no trace, I can't prove the balance or reconcile it with the provider and the bank, and corrections overwrite the evidence. So every change is a ledger transaction, and the cached balance is updated in the same database transaction, with jobs that continuously check that balances equal the sum of entries and that every transaction nets to zero."

### Preventing negative balances and double spending

#### The race (Day 20)

```
Asha has £50. Two £40 payments arrive at the same moment on two servers.
Both read "£50 ≥ £40 ✓", both debit → balance −£30. Money spent twice.
```

#### The fix: check and update atomically, in the same transaction as the entries

```
BEGIN;
  -- 1. Idempotency: claim the key (unique constraint), or return the earlier result
  INSERT INTO ledger_transactions (txn_id, type, idempotency_key, ...) VALUES (...);

  -- 2. Debit only if enough AVAILABLE balance (atomic conditional update)
  UPDATE account_balances
     SET balance = balance - 4000, available_balance = available_balance - 4000,
         version = version + 1
   WHERE account_id = 'wallet:asha' AND available_balance >= 4000;
  -- 0 rows → insufficient funds → ROLLBACK

  -- 3. Credit the other side
  UPDATE account_balances SET balance = balance + 4000, ... WHERE account_id = 'merchant:x';

  -- 4. Append the entries
  INSERT INTO ledger_entries (...) VALUES (txn, 'wallet:asha', -4000, 'GBP'),
                                          (txn, 'merchant:x',  +4000, 'GBP');
COMMIT;
```

| Technique | Detail |
|---|---|
| **Conditional update** `WHERE available_balance >= amount` | The database serialises the two debits; the second sees £10 and fails (Day 20) |
| Or **`SELECT ... FOR UPDATE`** on the account rows | Lock in a **consistent order** (by account ID) to avoid deadlocks between A→B and B→A |
| **CHECK constraint** `available_balance >= 0` for accounts with `allow_negative = false` | A last line of defence even if code is wrong |
| **Idempotency key** with a unique constraint | A retried request can't debit twice (Part 3) |
| **Same transaction** for entries + balance updates | They can never disagree |

#### Available vs current balance (holds)

| Balance | Meaning |
|---|---|
| **Current (ledger) balance** | Sum of posted entries |
| **Available balance** | Current balance **minus holds** (pending card authorisations, pending withdrawals) |

Pending operations create a **hold** (reduce `available_balance`, or post entries to a "held" sub-account), so the money can't be spent twice while the external step is in progress. On success, the hold becomes a real debit; on failure, it's **released**.

#### Hot accounts

A large merchant (or the platform's fee account) may receive thousands of credits per second: every transaction updates **the same balance row**, which becomes a lock bottleneck (Day 20).

| Technique | Detail |
|---|---|
| **Sub-accounts / sharded balances** | Split `merchant:x` into 16 sub-accounts; credits go to a random one; the real balance is their sum |
| **Credits don't need the check** | Only **debits** need "enough funds." Credits can be **appended as entries** and **aggregated** into the balance asynchronously (batched every second) |
| **Batching** | A single writer applies many credits in one transaction (Day 20, Concept 7) |

### Consistency over availability: why this is where you choose correctness

From Day 4 and Day 10: during a network partition or a database failover, a system must choose between **staying available** (accept writes on both sides, reconcile later) and **staying consistent** (refuse some writes until it's safe).

| For a news feed or a chat | For a wallet |
|---|---|
| A stale or slightly wrong view for a few seconds is acceptable | **A wrong balance is money lost**: double spending, overdrafts, regulatory breaches |
| Prefer **availability** (AP), reconcile later | Prefer **consistency** (CP): refuse or delay the operation rather than risk it |

| What it means in the design | Detail |
|---|---|
| **One strongly consistent database** for the ledger (PostgreSQL, or a consensus-based distributed SQL like CockroachDB/Spanner/YugabyteDB at larger scale) | Serializable or carefully designed transactions; synchronous replication to a standby for **RPO ≈ 0** |
| **Each account has one home** (shard/region) | All its debits go through one place; **never** multi-leader writes with last-writer-wins for balances (Day 17) |
| **Fail closed** for money movement | If the ledger is unavailable, **reject** transfers ("please try again") rather than queueing debits on a replica |
| **Degrade gracefully elsewhere** | Show cached balances and history (marked "as of"), accept requests as **pending** where the flow is asynchronous anyway (withdrawals), keep login and support working |
| **Reads can be relaxed** where safe | Transaction history from a replica is fine; **the check before a debit** must read the primary |

**How to say it:** "This is where I choose consistency over availability. A few seconds of 'please try again' is far cheaper than a double spend, so money movements go to the account's single, strongly consistent home and fail closed; non-critical reads can come from replicas and caches."

### Before/after: how an answer sounds

**Before**

> "We keep a balance per wallet and update it inside a transaction, so it's consistent."

The interviewer will ask, "How would you know if a bug had added £10 to 1,000 wallets? And how do you stop two payments spending the same money?"

**After**

> "Balances are a cache of an append-only, double-entry ledger: every transaction's entries sum to zero, use integer minor units, and link to the request and external reference; corrections are reversing transactions. A debit inserts the entries and updates the cached balance in the same database transaction, with a conditional update on available balance and a CHECK constraint, so concurrent payments can't overdraw; accounts are locked in ID order to avoid deadlocks. Jobs continuously verify that each balance equals the sum of its entries and that the whole ledger nets to zero, so a bug that added £10 would show up immediately as a mismatch. For hot merchant accounts, credits go to sub-accounts and are aggregated, since only debits need the funds check. And here I choose consistency over availability: if an account's home database is unavailable, money movements fail closed."

### Remember this

- **Double entry:** every transaction's entries **sum to zero** per currency; money is only **moved**. Include **internal accounts** (clearing, fees, in transit).
- **Append-only** entries; corrections are **reversal transactions**. **Integer minor units**, never floats.
- **Key trade-off:** the **ledger is the truth**, the **balance is a cache**. Updating a balance without an entry loses **history, provability, reconciliation, audit**, and lets money appear or vanish.
- **No negative balances / double spending:** idempotency key claim + **conditional debit** (`available >= amount`) + entries + balance update in **one transaction**; **CHECK** constraint; consistent lock order; **holds** for pending operations.
- **Hot accounts:** sub-accounts, async aggregation of credits, batching.
- **Consistency over availability:** single home per account, strongly consistent DB, **fail closed** for money movement; relaxed reads elsewhere.

### Quick self-check

An engineer proposes a quick fix for a customer who was wrongly charged £12: `UPDATE account_balances SET balance = balance + 1200 WHERE account_id = 'wallet:c-42'`. What's wrong, and what should happen instead?

*(Answer: It's a **one-sided balance change with no ledger entry**: the cached balance no longer equals the **sum of entries**, so the integrity check fails; £12 has been **created from nowhere** (no counterpart account); there's **no record** of why, who did it, or which charge it fixes, so audit and **reconciliation** break; and a later rebuild of balances from entries would **undo** it. Instead, post a **reversal/refund transaction**: a new ledger transaction (with an idempotency key and a reference to the original charge and the support ticket) that credits `wallet:c-42` +1200 and debits the account that received the wrong charge (or a "customer compensation" expense account), updating balances in the same transaction, approved through a controlled admin flow with **separation of duties** and an **audit log**.)*

## Concept 1 (Part 3 of 3): Idempotency End to End, the Payment State Machine, Webhooks, Reconciliation, Audit and Security

### The idea in one line

External money flows can fail **halfway** and **unknowingly** (a timeout after the card was charged), so every step carries an **idempotency key** from the client all the way to the provider; each payment moves through a strict **state machine**; asynchronous results arrive by **signed webhooks** that are handled **idempotently**; **reconciliation** compares your ledger with the provider's and the bank's records every day; and everything is **audited** and **secured**. Day 11 introduced these ideas; today assembles them into one payments design.

### Simple example: sending a registered parcel

You post an important parcel by **registered mail**:

- It gets a **tracking number** at the counter (idempotency key). If you're unsure the first attempt went through, you ask "**what happened to parcel 4471?**" instead of posting a second parcel.
- The parcel moves through **stages**: accepted → in transit → delivered (state machine). It can't be "delivered" before it's "accepted."
- The courier **texts you** when it's delivered (webhook), maybe twice by mistake, and you don't celebrate twice.
- At the end of the month, you **compare** your list of parcels with the courier's invoice line by line (reconciliation), and investigate anything that doesn't match.

### Idempotency end to end

```
Client       ──Idempotency-Key: K──→  Wallet API      (same K on every retry)
Wallet API   ──→ idempotency table, K is the primary key
Orchestrator ──→ payment row with UNIQUE key K
Orchestrator ──key: K:charge──→ Provider   (provider dedups on its idempotency key)
Ledger       ──→ posting for this payment has UNIQUE idempotency_key = K:posting
Webhooks     ──→ deduped by provider event ID; consumers dedup by event ID
```

| Layer | Key | Protects against |
|---|---|---|
| **Client → API** | Client-generated `Idempotency-Key` per user action (one per "Pay" tap) | Double taps, client retries after timeouts |
| **API** | Idempotency table: key (PK), request hash, status, saved response | Concurrent duplicates; returns the **same** result on replay |
| **Payment record** | Unique `idempotency_key` on `payments` | Creating two payment attempts for one action |
| **Provider call** | Our stable key (e.g. `paymentId:capture`) sent as the provider's idempotency key | **Double charge** when a response is lost |
| **Ledger posting** | Unique key per posting (`paymentId:settle`) on `ledger_transactions` | Posting the same money movement twice (e.g. webhook + response both "succeed") |
| **Webhooks / events** | Provider event ID, our event ID in a processed-events table | Redelivered callbacks and messages |

#### Safe retry when a response is lost (Day 11, applied)

```
1. Payment row PENDING with key K is written BEFORE calling the provider
2. Call provider with idempotency key K:charge
3. Timeout / connection lost → status UNKNOWN
   (don't fail, and don't blindly retry with a new key)
4. Retry with the SAME key (backoff + jitter, a few attempts): the provider returns the
   ORIGINAL result if it had succeeded, instead of charging again
5. Still unknown → reconcile: query provider status by our reference; wait for the webhook
6. Only a DEFINITIVE answer moves the payment to SUCCEEDED or FAILED
   and posts ledger entries
```

### The payment state machine

For a **card top-up** (similar shapes for withdrawals and refunds):

```
CREATED ──→ AUTHORISING ──→ AUTHORISED ──→ CAPTURING ──→ SUCCEEDED ──→ SETTLED
   │             │               │              │            │
   │        DECLINED        (void) CANCELLED     │        REFUND_PENDING → REFUNDED
   │        FAILED                               │
   └─ any "in flight" state can become UNKNOWN → resolved by retry/webhook/reconciliation
      (3-D Secure adds REQUIRES_ACTION → user completes the challenge → AUTHORISING)
```

| Rule | Implementation |
|---|---|
| **Only legal transitions** | Conditional updates: `UPDATE payments SET status='SUCCEEDED' WHERE id=? AND status IN ('CAPTURING','UNKNOWN')` |
| **Ledger posted exactly once, on the right transition** | The `SUCCEEDED` transition and the ledger posting happen in **one DB transaction** with a unique posting key |
| **Transition history** | `payment_events` table: from, to, cause (API response, webhook, reconciliation, admin), timestamp |
| **Timeouts** | Stuck in AUTHORISING/CAPTURING/UNKNOWN beyond N minutes → active status check with the provider |
| **Holds** | During AUTHORISED, the amount is held (cards) or reserved (wallet withdrawals) so it can't be spent twice |
| **Terminal states are final** | SUCCEEDED can't go back to FAILED; corrections are **refunds/reversals** (new transactions) |
| **Orchestration** | A payment orchestrator (or a workflow engine like Temporal) drives the steps and saves state after each one (Day 11) |

#### The wallet-side Saga for a withdrawal

```
1. Hold funds:   ledger: wallet:asha −100 → pending_withdrawals +100
                 (the funds can't be spent)
2. Send payout to the bank via the provider (idempotency key)
3a. Bank confirms (webhook/report): pending_withdrawals −100 → bank_settlement +100
3b. Bank rejects: REVERSE the hold: pending_withdrawals −100 → wallet:asha +100
```

Each step is a **balanced ledger transaction**: money is always **somewhere** in the ledger, including "in transit."

### Webhooks from payment providers

Providers report many outcomes **asynchronously**: 3-D Secure completion, captures, refunds, **disputes/chargebacks**, payouts, settlement.

```
Provider ──POST /v1/webhooks/stripe  (signature header)──→ Webhook handler
  1. Verify the SIGNATURE (shared secret / public key) and timestamp (reject replays)
  2. Store the raw event (event ID UNIQUE) → return 200 quickly
  3. Publish to an internal queue → consumer applies it to the payment state machine
     (conditional transition + ledger posting, idempotent)
  4. If our state is "ahead" or the event is out of order → ignore or fetch current status
```

| Practice | Why |
|---|---|
| **Verify signatures**, use HTTPS, check timestamps | Anyone can POST to a public URL; forged webhooks could credit wallets (Day 18) |
| **Acknowledge fast, process asynchronously** | Providers retry if you're slow; heavy work in the handler causes duplicate deliveries |
| **Dedup by event ID** | Webhooks are delivered **at least once** |
| **Handle out-of-order events** | A "succeeded" may arrive before "processing"; use the state machine and timestamps, or **fetch the object** from the provider's API as the truth |
| **Don't trust the payload blindly for amounts** | Re-read critical fields from the provider's API when needed |
| **Replay tooling** | Re-process stored events after a bug fix |
| **Monitor** webhook failures and lag | Missing webhooks mean stuck payments: reconciliation is the safety net |

### Reconciliation

Your ledger says one thing; the provider and the bank say another. **Reconciliation** proves they agree, and finds where they don't.

| Level | Compares | Frequency |
|---|---|---|
| **Internal integrity** | Each balance = sum of its entries; every transaction nets to zero; no orphan entries | Continuously / hourly |
| **Payment-level** | Each of our payments vs the provider's record (status, amount, currency, fees) | Hourly to daily (provider APIs, reports) |
| **Settlement** | Provider **settlement reports** (what they paid out, minus fees, plus refunds and chargebacks) vs our `provider_clearing` account | Daily |
| **Bank** | Bank statements vs our `bank_settlement` / cash accounts | Daily |

```
Daily job:
  load provider settlement file (SFTP/API) → normalise
  → match against our payments by reference
  ├─ matched, amounts equal            → mark RECONCILED
  ├─ in provider, missing in ours      → e.g. a lost webhook: resolve it, alert
  ├─ in ours, missing in provider      → we think it succeeded but it didn't: investigate
  ├─ amount/fee mismatch               → post an ADJUSTMENT ledger transaction after review
  └─ chargebacks/disputes              → post dispute transactions, notify merchant/risk
  then: provider_clearing balance should match money still owed by the provider
```

| Principle | Detail |
|---|---|
| **Breaks are expected** | Timing differences (settlement takes days), fees, FX: classify and track them |
| **Fix with ledger entries, never edits** | Adjustments are new, approved transactions |
| **Alert on unexplained differences** | Money is either missing or extra; both matter |
| **Close the books** | At period end, balances are frozen and signed off for finance and auditors |

### Audit trail and security

#### Audit trail

| What | How |
|---|---|
| **The ledger itself** | Append-only, with transaction metadata: who/what initiated it (user, service, admin), request ID, IP/device, idempotency key, external refs |
| **State machine histories** | Every payment transition with its cause |
| **Admin and support actions** | Manual adjustments, refunds, limit changes, account freezes: **who**, **why** (ticket), **approved by whom** (four-eyes / maker-checker) |
| **Tamper evidence** | Write-once storage (S3 Object Lock), hash-chained records, restricted DB permissions (no UPDATE/DELETE grants on ledger tables), separate audit access |
| **Retention** | Typically **5 to 10 years** for financial records (depends on country and regulation) |

#### Security

| Area | Measures |
|---|---|
| **Card data** | Use the provider's **hosted fields / tokens**: no card numbers on our servers, minimal PCI scope (Day 18) |
| **Authentication** | Strong login, **MFA**, **step-up authentication** for risky actions (large transfers, new payee, withdrawal to a new bank account) |
| **Authorization** | Object-level checks: you can only move money **from your own** wallet; merchants only refund their own payments |
| **Limits** | Per-transaction and daily limits, velocity checks, new-account limits (fraud and AML) |
| **Fraud and risk** | Risk scoring before money moves (device, location, behaviour), holds for review, sanctions screening |
| **Service security** | mTLS between services; only the Ledger Service can write ledger tables; secrets in Vault; encryption at rest and in transit (Day 18) |
| **Admin tooling** | Least privilege, maker-checker approvals, full audit, no direct DB access in production |
| **Regulation** | KYC/AML, e-money or banking licences, safeguarding customer funds at partner banks, data protection |

### Before/after: how an answer sounds

**Before**

> "We call Stripe to charge the card, and when it returns success we add the money to the wallet."

The interviewer will ask, "What if the response is lost after Stripe charged the card? What if the webhook arrives twice?"

**After**

> "The top-up gets the client's idempotency key, which creates a payment row in PENDING with a unique key before we call the provider, using our own stable key as the provider's idempotency key, so a retry after a lost response returns the original charge instead of a new one. Unknown outcomes are resolved by retrying with the same key, querying the provider, or the webhook. The webhook handler verifies signatures, stores events by event ID, and the state machine applies only legal transitions; the move to SUCCEEDED and the ledger posting, which debits provider clearing and credits the wallet, happen in one transaction with a unique posting key, so the money is credited exactly once however many confirmations arrive. Daily reconciliation matches every payment against the provider's settlement report, and differences are fixed with approved ledger adjustments, never edits."

### Remember this

- **Idempotency end to end:** client key → API idempotency table → unique payment key → **provider idempotency key** → unique **ledger posting key** → webhook/event dedup.
- **Lost response:** PENDING first, retry with the **same key**, then **status query / webhook / reconciliation**; only definitive answers change state.
- **State machine:** legal, conditional transitions; ledger posting **in the same transaction** as the success transition; history; timeouts; **terminal states final**, corrections are refunds/reversals.
- **Withdrawals as Sagas** with **holds** in the ledger; money is always somewhere, including "in transit."
- **Webhooks:** **verify signatures**, ack fast, process async, **dedup by event ID**, handle out-of-order, re-fetch from the provider when unsure.
- **Reconciliation:** internal integrity, payment-level, **settlement**, bank. Fix with **ledger adjustments**.
- **Audit and security:** append-only ledger with metadata, maker-checker admin actions, tamper-evident storage, **provider tokens**, MFA/step-up, limits, fraud checks, mTLS, least privilege.

### Quick self-check

The provider's settlement report shows a successful £50 charge for payment p-881, but in your system p-881 is stuck in UNKNOWN and the wallet was never credited. How did this happen, and what should the reconciliation process do?

*(Answer: Likely the **response was lost** (timeout) and the **webhook** never arrived or failed processing, so our state machine never received a definitive "succeeded," and retries/status checks didn't run or failed. Reconciliation should **match** the provider record to p-881 by our reference, confirm amount and currency, then drive the **state machine** with the reconciliation as the cause: transition UNKNOWN → SUCCEEDED and **post the ledger transaction** (provider_clearing −£50, wallet +£50) with the **unique posting key**, so it can't double-post if a late webhook also arrives; notify the user; and **alert** on the root cause (stuck UNKNOWN payments should trigger active status checks within minutes, not wait for the daily file).)*

## Concept 2: The 40-Minute Payments Answer, Comparing with References, and the One-Page Summary

### The idea in one line

In a payments interview, the interviewer is mostly checking **one thing**: do you design for **correctness** under retries, partial failures and concurrency? A strong answer puts the **ledger** at the centre, uses **idempotency end to end**, treats external payments as **state machines** with **reconciliation**, and explicitly **chooses consistency over availability**.

### Simple example: an accountant's checklist

A good accountant closing the month doesn't start with "how fast can I type?" They check: does **every transaction balance**, do my records **match the bank**, can I **explain** every number, and has anything been **counted twice**? A payments design is judged on the same checklist.

### The pacing plan (45-minute interview)

| Time | Step | What you do |
|---|---|---|
| **0 to 5 min** | Clarify | Operations (top-up, pay, P2P, withdraw, refund), currencies, who holds funds, scale, providers, latency, compliance |
| **5 to 10 min** | Estimate | Transactions/s (avg, peak), ledger entries/s, storage per year, hot accounts. **Conclusion: correctness, not scale** |
| **10 to 20 min** | High-level design | APIs with idempotency keys, diagram, **internal** (one DB transaction) vs **external** (state machine) flows |
| **20 to 35 min** | Deep dives | **Double-entry ledger + key trade-off**, **no negative balances / double spending**, **idempotency end to end + lost responses**, webhooks |
| **35 to 45 min** | Trade-offs | **Consistency over availability**, reconciliation, audit and security, hot accounts, failures, monitoring |

### What reference solutions usually emphasise

| Point | Why it matters |
|---|---|
| **Double-entry, append-only ledger** as the source of truth | Provability and audit |
| **Idempotency keys** on every money-moving API and every provider call | Exactly-once effects |
| **Payment state machine** and **asynchronous** provider flows | External systems fail halfway |
| **Webhooks** handled securely and idempotently | At-least-once delivery, forgery risk |
| **Reconciliation** with provider and bank records | The safety net for everything else |
| **Strong consistency / ACID** for balances | No double spending |
| **Distributed transactions avoided** (Saga with compensations instead of 2PC) | External providers can't join 2PC (Day 11) |
| **Retries with backoff**, and **exactly-once** posting via unique keys | Lost responses |
| **Security and compliance** (PCI via tokenization, audit) | Regulation |

**Commonly missed:** **internal accounts** (provider clearing, fees, in transit), **integer minor units**, **available vs current balance (holds)**, **hot accounts**, **out-of-order webhooks**, **reversals instead of edits**, and **maker-checker** for manual adjustments.

### The model answer, in short

**Minutes 0 to 5:**

> "I'll clarify, estimate, sketch the design, go deep on the ledger and idempotency, then trade-offs. I'll assume a single-currency wallet where users top up from cards, pay merchants, send money to friends instantly, withdraw to bank accounts and receive refunds; funds are safeguarded at a partner bank; card payments go through a payment provider. Correctness matters most: no money created or lost, no double charges or double spends, and a full audit trail for years. Internal transfers should take under a second; external flows can be asynchronous."

**Minutes 5 to 10:**

> "With 10 million daily users making 20 million transactions a day, that's about 230 a second, maybe 2,500 at peak, so 5,000 to 7,500 ledger entries a second, about 6.5 TB a year. That's well within a strongly consistent relational database, sharded by account later. So the difficulty isn't throughput; it's correctness under concurrency, retries and partial failures, plus hot merchant accounts."

**Minutes 10 to 20:** APIs (all with idempotency keys), the diagram, internal vs external flows.

**Minutes 20 to 35:** the ledger and the key trade-off; preventing double spending; idempotency end to end with the lost-response scenario; webhooks.

**Minutes 35 to 45:** consistency over availability, reconciliation, audit and security, hot accounts, failures and monitoring.

### The key trade-off, in one breath

> "The ledger is the source of truth and the balance is just a cache of it. If you update a balance in place without a ledger entry, you lose the history, can't prove or reconcile the number, let one-sided bugs create or destroy money invisibly, and overwrite evidence when correcting mistakes. So every change is a balanced, append-only ledger transaction, and the cached balance is updated in the same database transaction, with continuous checks that balances equal the sum of their entries."

### Failures to discuss

| Failure | Handling |
|---|---|
| **Provider timeout after charging** | Same idempotency key on retry; status query; webhook; reconciliation (Part 3) |
| **Webhook lost or duplicated** | Active status checks for stuck payments; event-ID dedup; unique posting keys |
| **Ledger database primary fails** | Synchronous standby (RPO ≈ 0), failover with fencing; money movements **fail closed** during failover; reads from replicas marked "as of" |
| **Bug posts wrong amounts** | Integrity checks catch it (balances ≠ entries, or reconciliation breaks); fix with **reversal transactions**; freeze affected accounts if needed |
| **Fraud burst** (stolen cards topping up) | Risk scoring, limits, holds before funds are withdrawable, chargeback handling in the ledger |
| **Hot merchant during a sale** | Sub-accounts, asynchronous credit aggregation |

### What breaks first at 10×

| Pressure | Mitigation |
|---|---|
| Single ledger database write throughput | **Shard by account** (each account's entries on one shard); cross-shard transfers become a **Saga** with a clearing account per shard, or move to distributed SQL (CockroachDB/Spanner/YugabyteDB) |
| Hot accounts | Sub-accounts, batching |
| History size | Partition entries by month, archive old partitions to cheaper storage (still queryable for audit) |
| Reconciliation volume | Stream-based matching instead of one nightly batch |

### What to monitor

| Metric | Why |
|---|---|
| **Ledger integrity checks** (balance vs sum of entries, transactions net to zero): **must be zero breaks** | Correctness |
| **Payments stuck** in UNKNOWN/PENDING beyond thresholds | Money in limbo |
| **Reconciliation breaks** by type and age | Missing or extra money |
| **Duplicate detections** (idempotency replays, duplicate webhooks) | Retries working as intended |
| Provider success rate, latency, webhook lag | External health |
| Transfer latency p99, error rate (SLO) | User experience |
| Negative-balance attempts blocked, fraud declines | Risk |

### Self-review checklist

Score yourself (1 point each).

**Clarify and estimate (6)**

- [ ] Listed the operations (top-up, pay, P2P, withdraw, refund)
- [ ] Asked about currencies, who holds funds, providers, compliance
- [ ] Transactions/s and ledger entries/s
- [ ] Storage and retention
- [ ] Named hot accounts
- [ ] Concluded: correctness, not scale

**Design (8)**

- [ ] Every money API has an idempotency key
- [ ] Clear diagram: Wallet API, Ledger, Orchestrator, providers, webhooks, reconciliation
- [ ] Internal flow as one DB transaction
- [ ] External flow as a state machine
- [ ] Double-entry model with internal accounts
- [ ] Integer minor units, currency per entry
- [ ] Append-only entries, reversals for corrections
- [ ] Available vs current balance (holds)

**Correctness (10)**

- [ ] The key trade-off (never update a balance without an entry), with reasons
- [ ] Conditional debit / locking for double spending
- [ ] CHECK constraint and consistent lock order
- [ ] Idempotency end to end (client → provider → ledger posting)
- [ ] Lost response handled (same key, status query, webhook, reconciliation)
- [ ] Webhooks: signatures, dedup, out-of-order
- [ ] Reconciliation levels and how breaks are fixed
- [ ] Consistency over availability, fail closed
- [ ] Saga for withdrawals (hold, payout, confirm or reverse)
- [ ] Hot accounts

**Delivery (6)**

- [ ] Finished within 40 minutes
- [ ] Said the plan first
- [ ] Audit and security covered
- [ ] Failures discussed
- [ ] Monitoring named
- [ ] Clean diagram

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Parts 1 to 3 and redo the run.

### The one-page summary (model)

```
PAYMENTS & WALLET: ONE-PAGE SUMMARY
Scale:    20M tx/day (~230/s, ~2.5k peak); 2-3 entries/tx; ~6.5 TB/yr → CORRECTNESS problem
Ledger:   double-entry, APPEND-ONLY; entries per txn sum to 0 per currency; integer minor
          units; internal accounts (provider_clearing, fees, pending_withdrawals, bank);
          corrections = reversal txns; balance = CACHE of SUM(entries), updated in same txn
KEY TRADE-OFF: never update a balance without a ledger entry → else no history, no proof,
          no reconciliation, invisible money creation/loss, corrections destroy evidence
No double spend: claim idempotency key (UNIQUE) + conditional debit
          (available_balance >= amt) + entries + balances in ONE transaction;
          CHECK >= 0; lock accounts in ID order; holds for pending ops; hot accounts →
          sub-accounts + async credit aggregation
Idempotency end to end: client key → API table → payment key → provider key →
          UNIQUE posting key → webhook/event dedup
External: state machine CREATED→AUTHORISING→AUTHORISED→CAPTURING→SUCCEEDED→SETTLED
          (+DECLINED/FAILED/UNKNOWN/REFUNDED); success + ledger posting in one txn;
          lost response → same key retry → status query → webhook → reconciliation
Webhooks: verify signature, ack fast, dedup by event ID, handle out-of-order
Recon:    integrity (continuous), payment-level, settlement (daily), bank;
          fix by adjustments
CP choice: one strongly consistent home per account; FAIL CLOSED for money movement
Audit/sec: metadata on every txn, maker-checker admin, WORM audit, provider tokens (PCI),
          MFA/step-up, limits, fraud checks, mTLS, least privilege
Monitor:  integrity breaks (0), stuck payments, recon breaks, provider health, SLOs
```

### Before/after: how an answer sounds

**Before**

> "We need a payments system, so we'll use Stripe and a wallets table, and make it highly available."

The interviewer will ask, "Highly available even if that means two servers approve debits from the same account during a partition?"

**After**

> "For money movement I'd choose consistency: each account has one strongly consistent home, and if it's unavailable we fail closed with 'please try again' rather than risk a double spend. Everything else is built on that: a double-entry, append-only ledger as the source of truth, idempotency keys from the client through to the provider and the ledger posting, state machines for external payments, and daily reconciliation as the safety net."

### Remember this

- Interviewers judge payments on **correctness**: ledger, idempotency, state machines, reconciliation, consistency.
- Pace: **5, 5, 10, 15, 10** minutes. Deep dives: **ledger + key trade-off**, **double spending**, **idempotency + lost responses**, **webhooks**.
- Commonly missed: **internal accounts, minor units, holds, hot accounts, out-of-order webhooks, reversals, maker-checker**.
- Keep the **key trade-off** as one memorised paragraph.

### Quick self-check

A reference solution splits the system into a "**Payment Service**" (talks to providers) and a "**Ledger Service**" (owns balances), communicating through events. What's the benefit, and what must you be careful about?

*(Answer: **Benefit:** separation of concerns: the Ledger Service is the **only** writer of money records (smaller, simpler, easier to audit and secure), while the Payment Service handles messy external integrations, retries and webhooks; they can scale and deploy independently. **Care needed:** the hand-off is a **distributed flow**: use the **outbox** (Day 9) so a "payment succeeded" event can't be lost, make the Ledger Service's consumer **idempotent** with a **unique posting key** per payment so redelivered events don't post twice, keep the **payment state machine** and ledger postings linked by references, and **reconcile** payments against ledger postings (every SUCCEEDED payment has exactly one posting, and vice versa). For **internal transfers**, keep debit and credit in **one** ledger transaction rather than splitting across services.)*

## Day 24 Wrap-up

### Day 24 is complete

You've covered the payments and wallet case study:

1. Requirements, estimates and the high-level design (internal ledger vs external flows)
2. The double-entry ledger, the key trade-off, preventing negative balances and double spending, hot accounts, and consistency over availability
3. Idempotency end to end, the payment state machine, withdrawals as Sagas, webhooks, reconciliation, audit and security
4. The 40-minute answer, comparing with references, failures, a self-review checklist, and a model one-page summary

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read the problem again and write down your own requirements and numbers.
- **45 min:** design the payments and wallet system **on paper, without looking**, covering:
    - The double-entry ledger: every debit has a matching credit, append-only
    - Idempotency keys end to end, including safe retries when a response is lost
    - The payment state machine and webhooks from payment providers
    - Reconciliation with the provider's records
    - Consistency over availability, and why
    - Preventing negative balances and double spending
    - Audit trail and security
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 and 2 here. List what you **missed**.
- **30 min:** write your own **one-page summary** with the key trade-offs.

### You're done with Day 24 when

You can explain why you never update a balance in place without a ledger entry behind it.
