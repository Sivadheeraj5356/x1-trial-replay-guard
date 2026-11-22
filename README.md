# X1 Trial Replay Guard

An independent, offline proof of work inspired by X1 Race LLP's full-stack internship, especially end-to-end checks and event-day support for trial registrations.

## Run

Open `index.html` directly in a current browser. No build step, credentials or network access are needed. Click **Simulate 100 retries**, then **Run contract tests**.

The demonstration sends 100 concurrent synthetic requests with mixed retry keys. Within one process, these share one injected writer call and one receipt. Twelve contract tests cover sequential/concurrent duplicates, different retry keys for the same participant, conflicting payloads, independent participants/events, failed-writer retry, invalid fields and isolation from caller mutation.

The browser-independent `TrialReplayGuard` and `runContractTests()` are in the same HTML source. To run the exact tests in Node.js 18+ without a browser:

```sh
node - <<'JS'
const fs = require('node:fs');
const vm = require('node:vm');
const html = fs.readFileSync('index.html', 'utf8');
const source = html.match(/<script id="proof-source">([\s\S]*?)<\/script>/)[1];
const context = { structuredClone, console };
vm.createContext(context);
vm.runInContext(source, context);
context.runContractTests().then(results => {
  console.log(results);
  if (results.some(result => !result.pass)) process.exitCode = 1;
});
JS
```

## Limits

This is an in-memory replay-handling prototype, not a deployed registration service. It does not integrate Supabase, MSG91, Hostinger, payments or OTP verification. There is no real participant data.

Restarting the process loses all state. Multiple workers do not share state. The injected writer must be atomic and must not commit a row and then report failure. This is not a distributed exactly-once guarantee. Real deployment needs database transactions/uniqueness constraints, durable idempotency records, authentication, authorization, rate limits, retention controls and verified OTP handling. It is not production authentication, a production load test or evidence that X1 Race's existing systems have a bug.

Desktop and mobile layouts were inspected, and both the browser and Node test runs passed all 12 tests on 22 November 2026.

## Source and independence

Listing checked 22 November 2026:
https://internshala.com/internship/detail/work-from-home-full-stack-development-internship-at-x1-race-llp1795241354

This independent exercise is not affiliated with X1 Race. It does not submit a job application or commit anyone to event-day support.
