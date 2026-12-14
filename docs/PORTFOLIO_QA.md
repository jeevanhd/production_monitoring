# Portfolio QA: Production Monitoring Service

**Reviewed:** `2b0e9ab558315db61cc07f26b388359afe6543a1`. Small runnable Express observability demo: health endpoint, request/error logging, Prometheus counters and latency histogram, human-authored runbook. No database or frontend in this repository; Grafana/Prometheus server and alert wiring are documented, not supplied as a runnable stack.

## What was verified

Clean lockfile install (`npm ci`, lifecycle scripts disabled) under Node 24.24.0. Local requests yielded `/` 200, `/health` 200, built-in simulation `/error` 500 and unmatched route 404. `/metrics` exported request counts, a 5xx error count, histogram observations and Node default metrics. Winston emitted a parseable JSON error log. `npm test` exits 1 with the placeholder message. No live system, dashboard, alert delivery or load benchmark was tested.

## Fix order and acceptance checks

1. **P1 · Error-rate panel understates low-traffic failures (arithmetic verified).** `README.md:82–93` clamps total requests/sec to at least 1. With 0.2 requests/sec and 0.1 errors/sec, it displays 10% instead of the true 50%. Separate denominator protection and alert minimum-volume policy; distinguish no traffic, no 5xx series, and zero error rate. **Accept:** rule tests for 0.1/0.2 → 50%, error-free traffic → 0%, and no traffic → an explicitly chosen no-data policy. Align alert threshold and runbook escalation wording instead of implying their 5% and 20% examples represent the same trigger.
2. **P1 · Core telemetry behavior has no regression test.** `package.json:6–8` contains a failing placeholder; `app.js:58–62` binds a port when imported. `app.js:12–15` also puts request instrumentation after JSON parsing, so rejected bodies bypass those middleware handlers. Give tests independent control over server and registry lifecycle, and install request instrumentation before parser middleware. **Accept:** tests cover health, one simulated error, one unmatched route, a normal invalid JSON validation case, logger output and exact expected changes to counters; `npm test` passes from a clean checkout without a fixed port.
3. **P2 · The monitoring loop cannot be demoed from one checkout.** `README.md:78–105` provides PromQL and alert prose rather than provisioned resources. Add an optional reproducible local stack or a clearly importable dashboard, validated rules, and a small deterministic traffic fixture. Exclude scrape/health traffic from product reliability panels so probes do not wash out failures. **Accept:** on a second machine, follow the README, observe an alert go pending/firing/resolved from demo traffic, and use the runbook to diagnose it. Keep notifications pointed at a disposable local receiver.
4. **P2 · Memory runbook names a metric not observed in the service.** `runbook.md:78–86` gives `process_heap_used_bytes`; on the reviewed scrape the heap sample was `nodejs_heap_size_used_bytes`. Update the query and differentiate JS heap growth from RSS/process memory. **Accept:** every sample query returns the expected series on the checked-in demo stack.
5. **P2 · Health semantics should be made explicit.** `routes/health.js:5–10` checks process response/uptime only. Name/document this as liveness; introduce readiness only if the demo later adds dependencies or needs startup/shutdown gating. **Accept:** deployment docs clearly say what 200 does and does not establish.

## Résumé framing

“Instrumented an Express service with Prometheus request-rate/error/latency metrics, Winston JSON logs and a high-error-rate incident runbook.” After verifying the optional stack, add dashboard provisioning and a repeatable alert drill. Do not claim production monitoring deployment, measured MTTR reduction or scale.
