# Java Interview Answers

**Category 29: Frontend Development (10 Questions)**

# Questions

This set has **10 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** How does a frontend application communicate with backend services in a microservices architecture, and what role can an API gateway play?

**Q2.** What are Observables and subscribers in Angular, and how are they used to receive asynchronous data?

**Q3.** What is a JavaScript closure, and how does a function retain access to variables from its surrounding scope?

**Q4.** How does the JavaScript event loop coordinate synchronous code, promises, and timer callbacks?

## Intermediate questions

**Q5.** A React component keeps re-rendering indefinitely. How would you investigate state updates and effect dependencies?

**Q6.** Why might a React useEffect execute multiple times or an API call fire twice after page load? How would you distinguish development behavior from an application bug?

**Q7.** React state appears to change, but the UI does not update. What would you investigate about state mutation, object identity, and component rendering?

**Q8.** Write a JavaScript function that returns the length of the longest substring without repeating characters. Explain your sliding-window approach and its time and space complexity.

## Advanced and scenario-based questions

**Q9.** How can closures and asynchronous callback ordering cause stale values or unexpected behavior in a frontend application? Give an example and explain how you would diagnose and fix it.

**Q10.** How would you design a scalable frontend architecture, including component boundaries, state ownership, API integration, and performance as the application grows?

---

# Part 1: Basic Questions

Versions used in this file: **modern JavaScript (ES2024+)** and **TypeScript 5.x**, **React 19** (function components and hooks, Strict Mode), **Angular 20+** with **RxJS 7** (and Angular signals where relevant), and browser APIs as of late 2026. Running example: a banking web app (accounts, transactions, payments) talking to Spring Boot microservices through an API gateway.

## Q1. How does a frontend application communicate with backend services in a microservices architecture, and what role can an API gateway play?

### Meaning

The browser or mobile app sends **HTTP requests** (usually JSON over HTTPS, sometimes WebSockets/SSE for live updates) to the backend. In a microservices system there are many services, but the frontend should not need to know all of them, their addresses, or their internal APIs.

```text
Browser (React/Angular SPA)
   |  HTTPS: /api/accounts, /api/payments ...  (Authorization: Bearer <token>)
   v
API gateway / BFF  --routes-->  accounts-service
                   --routes-->  payments-service
                   --routes-->  notifications-service (WebSocket/SSE)
```

### Communication options

| Option | How | Notes |
|---|---|---|
| **Direct calls to each service** | Frontend calls `accounts.example.com`, `payments.example.com` | Exposes internal structure, many CORS/auth configurations, chatty |
| **API gateway** | One entry point routes `/api/accounts/**` to accounts-service, etc. | Common default |
| **Backend for Frontend (BFF)** | A backend per client type (web BFF, mobile BFF) aggregates and shapes data | Fewer round trips, client-specific APIs |
| **GraphQL gateway** | One query fetches data from several services | Flexible, needs careful performance and authorisation design |

### What an API gateway does

| Responsibility | Example |
|---|---|
| **Routing** | `/api/payments/**` → payments-service |
| **Authentication** | Validates the JWT/session before forwarding; with a BFF, tokens stay on the server and the browser uses a secure HTTP-only cookie |
| **Cross-cutting concerns** | CORS, TLS termination, rate limiting, request size limits, WAF integration |
| **Aggregation** | One call returns account summary + recent transactions (or done by a BFF) |
| **Protocol translation** | REST to gRPC, WebSocket handling |
| **Versioning and canary routing** | `/v2` routes, percentage-based routing during releases |
| **Observability** | Trace IDs, access logs, metrics in one place |

### Example (frontend side)

```typescript
const res = await fetch("/api/accounts/A-1/transactions?limit=20", {
  credentials: "include",                // send the session cookie to the BFF
  headers: { Accept: "application/json" },
});
if (!res.ok) throw new ApiError(res.status, await res.json());
const page: TransactionPage = await res.json();
```

Because the frontend talks to one origin (`/api` on the same domain), CORS problems disappear and the backend can change service boundaries without changing the frontend.

## Q2. What are Observables and subscribers in Angular, and how are they used to receive asynchronous data?

### Meaning

- An **Observable** (from RxJS) represents a **stream of values over time**: zero, one or many values, then possibly completion or an error. It is **lazy**: nothing happens until someone subscribes.
- A **subscriber** (observer) receives the values through callbacks: `next` (each value), `error` (failure), `complete` (end).
- **Operators** (`map`, `filter`, `switchMap`, `debounceTime`, `catchError`) transform streams.

Angular uses Observables for `HttpClient`, router events, reactive forms value changes and more.

### Example: loading transactions

```typescript
@Injectable({ providedIn: "root" })
export class TransactionService {
  private http = inject(HttpClient);

  getTransactions(accountId: string): Observable<Transaction[]> {
    return this.http.get<Transaction[]>(`/api/accounts/${accountId}/transactions`);
  }
}
```

```typescript
@Component({
  selector: "app-transactions",
  template: `
    @if (transactions$ | async; as txs) {
      @for (t of txs; track t.id) { <app-tx-row [tx]="t" /> }
    } @else { <app-spinner /> }
  `,
})
export class TransactionsComponent {
  private service = inject(TransactionService);
  transactions$ = this.service.getTransactions("A-1").pipe(
    catchError(() => of([]))            // show empty list instead of breaking the view
  );
}
```

The **`async` pipe** subscribes when the component renders and **unsubscribes automatically** when it is destroyed.

### Search-as-you-type example (operators)

```typescript
results$ = this.searchControl.valueChanges.pipe(
  debounceTime(300),                    // wait until typing pauses
  distinctUntilChanged(),
  switchMap(term => this.api.search(term)),   // cancel previous request
);
```

### Manual subscription and cleanup

```typescript
constructor() {
  this.service.getTransactions("A-1")
    .pipe(takeUntilDestroyed())          // unsubscribe on destroy
    .subscribe({
      next: txs => this.txs = txs,
      error: err => this.error = err.message,
    });
}
```

Forgetting to unsubscribe from long-lived streams (intervals, WebSockets, store selections) causes memory leaks and duplicate processing. Newer Angular code often converts Observables to **signals** (`toSignal(...)`) for template state, while RxJS remains the tool for asynchronous event streams.

## Q3. What is a JavaScript closure, and how does a function retain access to variables from its surrounding scope?

### Meaning

A **closure** is a function **together with the variables from the scope where it was created**. Even after the outer function has returned, the inner function can still read and update those variables, because it keeps a reference to that scope (its lexical environment).

### Example

```javascript
function createCounter() {
  let count = 0;                 // lives in createCounter's scope
  return function increment() {
    count += 1;                  // still accessible later: closure
    return count;
  };
}

const next = createCounter();
next(); // 1
next(); // 2
const other = createCounter();
other(); // 1  (separate scope, separate count)
```

### How it works

```text
createCounter() call #1 -> creates scope { count: 0 } -> returns increment
increment keeps a reference to that scope -> scope is not garbage-collected
Each call to createCounter() creates a NEW scope, so each counter is independent
```

JavaScript uses **lexical scoping**: a function sees variables based on **where it is written**, not where it is called.

### Practical uses

| Use | Example |
|---|---|
| Private state | Module patterns, counters, caches |
| Function factories | `const withTax = rate => amount => amount * (1 + rate)` |
| Event handlers and callbacks | A click handler that remembers the item ID it was created for |
| Debounce/throttle | The timer ID lives in the closure |
| React hooks | Event handlers and effects close over props/state of a render |

```javascript
function debounce(fn, ms) {
  let timer;                                  // remembered between calls
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
```

### Pitfalls

- **Stale values**: a closure captures variables from when it was created; in React, an effect or timer may keep using old state (Q9).
- **`var` in loops**: all callbacks share one variable; `let` creates a new binding per iteration.

```javascript
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i));  // 3 3 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j));  // 0 1 2
```

- **Memory**: closures keep referenced objects alive (e.g. a large array referenced by a long-lived handler).

## Q4. How does the JavaScript event loop coordinate synchronous code, promises, and timer callbacks?

### Model

JavaScript runs your code on **one main thread** with a **call stack**. Long-running work (network, timers) is handled by the browser/runtime, which queues callbacks when they're ready. The **event loop** decides what runs next.

```text
1. Run synchronous code until the call stack is empty
2. Run ALL microtasks (promise callbacks, queueMicrotask, MutationObserver), including
   microtasks added while running microtasks
3. Browser may render (style, layout, paint; requestAnimationFrame callbacks before it)
4. Take ONE macrotask (timer callback, I/O event, user event, message) and run it
5. Go to step 2
```

### Example

```javascript
console.log("1 sync start");

setTimeout(() => console.log("5 timeout (macrotask)"), 0);

Promise.resolve()
  .then(() => console.log("3 promise then (microtask)"))
  .then(() => console.log("4 second then (microtask)"));

queueMicrotask(() => console.log("3b queueMicrotask"));

console.log("2 sync end");
```

Output:

```text
1 sync start
2 sync end
3 promise then (microtask)
3b queueMicrotask
4 second then (microtask)
5 timeout (macrotask)
```

`setTimeout(fn, 0)` doesn't run immediately: it waits until the stack is empty **and** all microtasks are done.

### `async`/`await`

`await` pauses the async function and schedules the rest as a microtask when the awaited promise settles; the caller continues synchronously.

```javascript
async function load() {
  console.log("A");
  await fetchAccounts();      // rest of function resumes later as a microtask
  console.log("C");
}
load();
console.log("B");             // prints A, B, then C
```

### Practical consequences

- Long synchronous work (big loops, JSON parsing of huge payloads) **blocks rendering and input**: split work, use Web Workers.
- An endless chain of microtasks can starve rendering.
- Order of state updates and network responses isn't guaranteed: handle race conditions (Q9).

# Part 2: Intermediate Questions

## Q5. A React component keeps re-rendering indefinitely. How would you investigate state updates and effect dependencies?

### Typical causes

| Cause | Example |
|---|---|
| **State update during render** | `setCount(count + 1)` in the component body |
| **Effect updates a value it depends on** | `useEffect(() => setFilters({...filters}), [filters])` creates a new object each time |
| **Unstable dependencies** | Objects, arrays or functions created during render used in dependency arrays: new identity every render |
| **Event handler invoked instead of passed** | `onClick={handleClick()}` calls it during render, which sets state |
| **Parent re-renders and passes new props** | New object/callback props each render trigger child effects |
| **Context value recreated each render** | `<Ctx.Provider value={{ user, setUser }}>` with no memoisation |

### Example and fix

```jsx
// Bug: infinite loop
function Transactions({ accountId }) {
  const [txs, setTxs] = useState([]);
  const query = { accountId, limit: 20 };          // new object every render

  useEffect(() => {
    api.getTransactions(query).then(setTxs);         // setTxs -> re-render -> new query
  }, [query]);                                       // -> effect runs again -> forever
  // ...
}
```

```jsx
// Fix: depend on primitive values (or memoise the object)
useEffect(() => {
  let ignore = false;
  api.getTransactions({ accountId, limit: 20 }).then(data => {
    if (!ignore) setTxs(data);
  });
  return () => { ignore = true; };
}, [accountId]);
```

### Investigation steps

1. **React DevTools Profiler** with "Highlight updates" and "Record why each component rendered": which component, which props/state/hooks changed.
2. **Console errors**: "Too many re-renders" (state set during render) or "Maximum update depth exceeded" (effect loop).
3. **Inspect dependency arrays**: are any values objects/functions recreated each render? Follow the `react-hooks/exhaustive-deps` lint rule and fix the root cause rather than removing dependencies.
4. **Temporarily log** in the effect which dependency changed (compare with the previous value via a ref, or a `useWhyDidYouUpdate`-style hook).
5. **Check parents and context providers** for unstable props.

### Fix patterns

- Depend on primitives; move object creation inside the effect.
- `useMemo`/`useCallback` for values that must be stable (or let the React Compiler memoise).
- Derive values during render instead of copying props into state with effects.
- Use a data-fetching library (TanStack Query, RTK Query) that handles caching and dependencies.

## Q6. Why might a React useEffect execute multiple times or an API call fire twice after page load? How would you distinguish development behavior from an application bug?

### Development behaviour: Strict Mode

In development, **`<StrictMode>` intentionally mounts components, unmounts them, and mounts them again**, running effects (and their cleanups) twice. It's done to expose effects that don't clean up properly. **This doesn't happen in production builds.**

```text
Dev with StrictMode:  mount -> effect -> cleanup -> effect   (two API calls)
Production:           mount -> effect                         (one API call)
```

### Application bugs that also cause duplicate calls

| Bug | Example |
|---|---|
| Unstable dependencies | Effect depends on an object/function recreated each render (Q5) |
| Component mounted twice | Rendered in two places, or remounted because its `key` changes, or a parent conditionally unmounts/remounts it |
| Multiple components fetching the same data | Header and page both load the user profile |
| Effect used for event-driven logic | Submitting a form in an effect that reacts to state, causing repeats |
| Router behaviour | Route changes remount the page |
| Double click / retries | User submits twice; client retry logic |

### How to distinguish

1. **Build and run production mode** (`npm run build && npm run preview`): if the duplicate disappears, it's Strict Mode.
2. **Network tab**: look at the request initiators (stack traces) and timing; Strict Mode duplicates appear immediately one after another at mount.
3. **Log mount/unmount** with an effect that logs in setup and cleanup: Strict Mode shows mount → unmount → mount once.
4. **React DevTools**: check whether the component really remounts (key changes) on later interactions.

### Making effects correct (instead of hiding the double call)

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/accounts/${accountId}`, { signal: controller.signal })
    .then(r => r.json())
    .then(setAccount)
    .catch(err => { if (err.name !== "AbortError") setError(err); });
  return () => controller.abort();          // cleanup cancels the first request
}, [accountId]);
```

- Don't disable Strict Mode to "fix" it; write effects that are safe to run twice.
- Use a data-fetching library that deduplicates and caches requests.
- For writes (payments!), never trigger them from effects on mount; trigger them from user events, and make the backend **idempotent** (idempotency key per submission).

## Q7. React state appears to change, but the UI does not update. What would you investigate about state mutation, object identity, and component rendering?

### How React decides to re-render

`setState(newValue)` schedules a re-render **only if the new value is a different reference** from the old one (`Object.is` comparison). Memoised components (`React.memo`) and hooks (`useMemo`, effects) also compare by reference.

### Most common cause: mutating state

```jsx
// Bug: same array reference, React sees no change
const [txs, setTxs] = useState([]);
function addTx(tx) {
  txs.push(tx);          // mutation
  setTxs(txs);           // same reference -> no re-render
}
```

```jsx
// Fix: create new references
setTxs(prev => [...prev, tx]);
setAccount(prev => ({ ...prev, balance: prev.balance - amount }));
setAccounts(prev => prev.map(a => a.id === id ? { ...a, nickname } : a));
```

Nested objects need copying at each changed level (or use Immer, which lets you "mutate" a draft and produces new objects).

### Other things to investigate

| Issue | Explanation |
|---|---|
| **Stale closure** | Handler uses an old state value captured earlier (`setCount(count + 1)` twice gives +1); use functional updates `setCount(c => c + 1)` |
| **Reading state immediately after setting it** | State updates are applied on the next render; logging right after `setX` shows the old value |
| **`React.memo` child with mutated props** | Parent mutated an object; child compares old and new reference, sees "same", skips rendering |
| **Copying props into state** | `useState(props.value)` only uses the initial value; later prop changes don't update state |
| **Wrong `key` usage** | Index keys cause wrong items to keep their state when lists reorder |
| **External mutable stores** | Values in module variables or refs (`useRef`) don't trigger renders; use state or `useSyncExternalStore` |
| **State updated on another component instance** | Two separate instances; updating one doesn't change the other (lift state up or use context/store) |

### Investigation

React DevTools: inspect the component's state/props after the action (did the value change? is the reference the same?), Profiler to see whether a render happened; check for mutations with `Object.freeze` in development or lint rules.

## Q8. Write a JavaScript function that returns the length of the longest substring without repeating characters. Explain your sliding-window approach and its time and space complexity.

### Understand the problem

Given a string `s`, find the length of the longest **contiguous** substring in which **no character repeats**.

- `"abcabcbb"` → `3` (`"abc"`)
- `"bbbbb"` → `1` (`"b"`)
- `"pwwkew"` → `3` (`"wke"`; `"pwke"` is not contiguous)
- `""` → `0`

### Approach: sliding window with last-seen positions

1. Keep a **window** `[left, right]` that always contains unique characters.
2. Move `right` one character at a time.
3. Remember the **last index** where each character was seen (a `Map`).
4. If the current character was seen **inside the current window** (its last index ≥ `left`), move `left` to one position after that last index, which removes the duplicate from the window.
5. Update the character's last index to `right`.
6. The window length is `right - left + 1`; keep the maximum.

Each character is visited once by `right`, and `left` only moves forward, so the work is linear.

### Picture: `s = "abcabcbb"`

```text
Step 1: right=0 'a'  last={}        -> window [0,0] "a"        len 1  best 1
        a b c a b c b b
        L
        R
Step 2: right=1 'b'                 -> window [0,1] "ab"       len 2  best 2
        a b c a b c b b
        L R
Step 3: right=2 'c'                 -> window [0,2] "abc"      len 3  best 3
        a b c a b c b b
        L   R
Step 4: right=3 'a' seen at 0 >= L  -> L = 0+1 = 1, window [1,3] "bca"  len 3  best 3
        a b c a b c b b
          L   R
Step 5: right=4 'b' seen at 1 >= L  -> L = 2, window [2,4] "cab"   len 3  best 3
        a b c a b c b b
            L   R
Step 6: right=5 'c' seen at 2 >= L  -> L = 3, window [3,5] "abc"   len 3  best 3
Step 7: right=6 'b' seen at 4 >= L  -> L = 5, window [5,6] "cb"    len 2  best 3
Step 8: right=7 'b' seen at 6 >= L  -> L = 7, window [7,7] "b"     len 1  best 3
Answer: 3
```

### Why "seen inside the window" matters: `s = "abba"`

```text
right=2 'b' seen at 1 >= L         -> L = 2, window [2,2] "b"    len 1
right=3 'a' seen at 0, but 0 < L   -> L stays 2 (old 'a' is outside the window)
                                     window [2,3] "ba"   len 2
Without the check, L would jump BACK to 1 and the window would contain "bba" (wrong).
```

### Solution

```javascript
/**
 * Length of the longest substring without repeating characters.
 * @param {string} s
 * @returns {number}
 */
function lengthOfLongestSubstring(s) {
  const lastIndex = new Map();   // character -> last index where it appeared
  let left = 0;
  let best = 0;

  for (let right = 0; right < s.length; right++) {
    const ch = s[right];
    if (lastIndex.has(ch) && lastIndex.get(ch) >= left) {
      left = lastIndex.get(ch) + 1;          // drop everything up to the duplicate
    }
    lastIndex.set(ch, right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}

console.log(lengthOfLongestSubstring("abcabcbb")); // 3
console.log(lengthOfLongestSubstring("bbbbb"));    // 1
console.log(lengthOfLongestSubstring("pwwkew"));   // 3
console.log(lengthOfLongestSubstring(""));         // 0
console.log(lengthOfLongestSubstring("abba"));     // 2
```

### Edge cases

- Empty string → 0.
- All same characters → 1.
- All unique → `s.length`.
- Unicode outside the Basic Multilingual Plane (emoji): `s[i]` works on UTF-16 code units; to treat each code point as one character, iterate with `Array.from(s)` or `for...of`.

### Complexity

- **Time: O(n)**: `right` visits each character once; `left` only moves forward.
- **Space: O(min(n, k))**: the map stores at most one entry per distinct character (k = alphabet size).

### Alternative

A `Set` with a shrinking window (remove `s[left]` and increment `left` while the duplicate exists) is also O(n) overall but moves `left` one step at a time; the map version jumps directly.

# Part 3: Advanced and Scenario-Based Questions

## Q9. How can closures and asynchronous callback ordering cause stale values or unexpected behavior in a frontend application? Give an example and explain how you would diagnose and fix it.

### Two related problems

1. **Stale closures**: a callback (timer, effect, event handler, promise callback) captured variables from an **earlier render** and keeps using those old values.
2. **Out-of-order responses (race conditions)**: several async requests are in flight; a slower, **older** response arrives last and overwrites newer data.

### Example 1: stale closure in an interval

```jsx
function SessionTimer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds(seconds + 1);     // 'seconds' captured from the first render: always 0
    }, 1000);
    return () => clearInterval(id);
  }, []);                          // effect never re-runs -> display stuck at 1
  return <span>{seconds}s</span>;
}
```

Fix: use a functional update (no need to read the captured value):

```jsx
setSeconds(s => s + 1);
```

Or, when the callback needs the latest props/state without re-subscribing, keep them in a ref (or `useEffectEvent` where available).

### Example 2: race condition in search

```text
User types "pay" -> request A sent (slow: 900 ms)
User types "payroll" -> request B sent (fast: 200 ms)
B returns -> results for "payroll" shown
A returns -> results for "pay" overwrite them  (UI shows wrong results for the input)
```

```jsx
// Fix: ignore or cancel outdated requests
useEffect(() => {
  const controller = new AbortController();
  searchApi(term, { signal: controller.signal })
    .then(setResults)
    .catch(e => { if (e.name !== "AbortError") setError(e); });
  return () => controller.abort();     // new term -> previous request cancelled
}, [term]);
```

In Angular, `switchMap` does the same: it unsubscribes from the previous inner request when a new value arrives.

### Example 3: async handler using stale form state

A "Pay" button handler awaits a confirmation dialog, then submits `amount` captured before the user edited it in the dialog. Fix: read the final values at submit time (from the form state passed into the function), not from a closure created earlier.

### Diagnosis

| Technique | What it shows |
|---|---|
| Log values with timestamps and a request ID inside callbacks | Which render's values a callback sees; order of responses |
| Network tab with throttling (Slow 3G) | Reproduces out-of-order responses |
| React DevTools | Current state vs what callbacks used |
| `react-hooks/exhaustive-deps` lint warnings | Missing dependencies that cause stale values |
| Tests with fake timers and controlled promise resolution | Deterministic reproduction of orderings |

### Fix patterns

- Functional state updates; correct dependency arrays.
- Cancel (`AbortController`) or ignore stale responses (request IDs, `ignore` flags).
- Use libraries that handle ordering and caching (TanStack Query, RxJS `switchMap`).
- Disable or debounce actions while a submission is pending; make backend operations idempotent.

## Q10. How would you design a scalable frontend architecture, including component boundaries, state ownership, API integration, and performance as the application grows?

### Step 1: Clarify requirements

- **Functional**: a banking web app with accounts, transactions, payments, cards, statements, settings; later more products (loans, investments).
- **Organisation**: 6 frontend teams working in parallel, each owning product areas; shared design system.
- **Non-functional**:
  - Fast first load (LCP < 2.5 s on mid-range mobile), responsive interactions (INP < 200 ms).
  - Accessibility (WCAG 2.2 AA), security (XSS protection, secure token handling), i18n.
  - Independent releases per team without breaking others.

### Step 2: Estimate scale

- 500k daily users; 200+ screens over time; 6 teams, ~40 engineers.
- Main bundle grows ~20% per year if unmanaged; transaction lists up to thousands of rows.
- **What this tells us:** boundaries by business domain, code splitting per route/domain, shared but versioned design system, clear state ownership so teams don't create a tangled global store, and performance budgets enforced in CI.

### Step 3: High-level design

```text
App shell (routing, auth session, layout, error boundaries, feature flags)
 |- Domain modules (lazy-loaded per route), owned by teams:
 |    accounts/   payments/   cards/   statements/   settings/
 |    each: pages, components, hooks/services, API client, tests
 |- Shared:
 |    design-system (versioned package: buttons, forms, tables, tokens, a11y)
 |    platform libs (http client, auth, i18n, telemetry, feature flags)
State: server state (TanStack Query / RxJS services) | local UI state (component)
       | URL state (filters, pagination) | small global client state (session, prefs)
API: BFF/gateway with typed clients generated from OpenAPI
Delivery: monorepo (Nx/Turborepo) with module boundaries, or micro-frontends
          (Module Federation) if teams need fully independent deploys
```

### Step 4: Deep dive

**Component boundaries**

- Organise by **feature/domain**, not by technical type (`payments/` contains its components, hooks, API calls and tests).
- Layers: design-system primitives → domain components (`PaymentForm`) → pages (route-level composition).
- Container/presentational split where useful: presentational components receive props and are easy to test and reuse.
- Lint rules enforce boundaries (e.g. `payments` can't import from `cards` internals; only via public APIs).

**State ownership**

| State type | Where | Example |
|---|---|---|
| **Server state** | Data-fetching cache (TanStack Query, Angular services with RxJS/signals) | Accounts, transactions |
| **Local UI state** | The component that uses it | Dialog open, input values |
| **URL state** | Query parameters and routes | Filters, page, selected account (shareable, back button works) |
| **Global client state** | Small store/context | Session user, theme, language |
| **Form state** | Form library (React Hook Form, Angular reactive forms) | Payment form with validation |

Rule: keep state as **close as possible** to where it's used; avoid putting server data into a global store and hand-syncing it.

**API integration**

- Typed API clients generated from the backend's OpenAPI specs; contract changes caught at compile time.
- One HTTP layer handles auth (cookie-based BFF session or token refresh), correlation IDs, error mapping (Problem Details → user messages), retries for idempotent GETs only.
- Caching and invalidation via the data-fetching layer (`invalidateQueries(["accounts"])` after a payment).
- Real-time updates (payment status) via WebSocket/SSE integrated into the cache.

**Performance**

- Route- and domain-level **code splitting**; lazy-load heavy components (charts, PDF viewers).
- **Performance budgets** in CI (bundle size, Lighthouse/Core Web Vitals), real-user monitoring.
- Virtualised long lists, memoisation where profiling shows it, image optimisation, HTTP caching/CDN for static assets.
- Server-side rendering or streaming for content-heavy public pages; SPA for authenticated app areas (or a framework that supports both).

**Quality and delivery**

Design system with Storybook and visual regression tests, unit tests (Vitest/Jest + Testing Library), E2E tests (Playwright) for key journeys, accessibility checks (axe) in CI, feature flags for gradual releases, error tracking and RUM per domain.

**Monorepo vs micro-frontends**

| | Modular monorepo | Micro-frontends |
|---|---|---|
| Independence | Shared build, one deployment (or affected-only builds) | Independent deploys per team |
| Consistency | Easy: one version of dependencies | Harder: duplicated dependencies, version drift |
| Complexity | Lower | Higher (runtime integration, shared state, routing) |
| Choose when | Most organisations, up to many teams | Very large orgs with strong need for independent release cycles |

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Feature-based modules | Team ownership, scalable codebase | Requires boundary enforcement |
| Server-state library instead of global store | Less boilerplate, correct caching | Learning curve; discipline on query keys |
| Generated API clients | Type safety across frontend/backend | Build step, spec quality matters |
| Micro-frontends | Independent deploys | Runtime complexity, performance overhead |
| Performance budgets | Prevents gradual slowdown | Occasional friction on features |

**Bottlenecks**: shared design-system changes (version and release carefully), bundle growth (budgets), cross-team state coupling (clear ownership), slow CI for a growing monorepo (affected-only builds, caching).

### Before/after: how an answer sounds

**Before**

> "We'll use React with Redux for all state and put components in a components folder."

**After**

> "I'd organise the app by business domain: each team owns lazy-loaded modules with their pages, components, hooks and typed API clients, on top of a versioned design system and shared platform libraries. State is split by kind: server state in a caching data layer, UI state local to components, filters in the URL, and only session-level data in a small global store. The API layer is generated from OpenAPI, handles auth and errors centrally, and invalidates caches after mutations. Performance budgets and Core Web Vitals checks run in CI, and I'd choose a modular monorepo over micro-frontends unless teams truly need independent deployments."

### Remember this

**Scale a frontend by domain boundaries and clear state ownership, protect it with budgets and automated checks, and add micro-frontends only when independent deployment is worth the complexity.**

### Quick self-check

Why is putting all server data into a global Redux store often a problem at scale?

*(Answer: You end up writing caching, invalidation, loading and error states by hand for every resource, and many unrelated components become coupled to one store. A server-state library handles caching and freshness per query.)*
