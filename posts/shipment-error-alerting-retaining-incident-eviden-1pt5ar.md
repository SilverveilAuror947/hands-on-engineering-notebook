# Shipment Error Alerting: Retaining Incident Evidence Through Rate-Limited API Polling

| Decision | Pick this when | Boundary to preserve |
| --- | --- | --- |
| Prometheus with Alertmanager | Metric thresholds and notification routing drive the response. | A threshold crossing still needs supporting incident evidence. |
| Grafana | Operators need dashboards to investigate the signals together. | A dashboard view is not your shipment evidence archive. |
| Sentry | Investigation starts with an application error and its diagnostic context. | Keep shipment business history alongside the error investigation. |
| Healthchecks | The question is whether a scheduled shipment reconciliation ran. | A heartbeat alone does not explain a failed shipment update. |
| Infrai query APIs with your worker | You want HTTP-based evidence collection inside an existing recovery workflow. | Your worker owns polling, retries, alert decisions, and delivery. |

Short answer: use a cron-triggered Node.js worker to poll metrics or error search, back off on HTTP 429, and retain the evidence before notifying anyone. For logistics incident reconstruction, record what the poll actually observed and when; a failed query must never become an apparent all-clear. Pair scheduled-job monitoring with a heartbeat tool.

Start with recovery.

If a customer asks why a delivery update disappeared, a page saying that errors increased is only the beginning. You need the query window, the observation time, the evidence returned, and the gaps during which your collector could not observe anything. Those are different timestamps and different questions.

The examples below describe a proposed design, not a measured customer incident. A five-minute notification window is a policy choice. It is not an evidence-retention policy.

## How should a cron worker poll a metrics API for error alerting after HTTP 429?

Keep the observation separate from the decision. A successful HTTP response means the query completed; it doesn't mean the shipment pipeline is healthy. Likewise, HTTP 429 describes the collector's access to the query API. It does not establish that a shipment worker failed. Teach the alert rule those distinctions before tuning its threshold.

Diagram in words: cron tick → one evidence worker → query response → durable observation → incident decision → notification destination. A second path carries collector failures to an operational signal. A heartbeat watches the scheduled job itself. Each arrow needs an owner.

Logistics makes this distinction practical. Consider a hypothetical shipment reconciliation job: the customer-facing question concerns a missing status transition, while the operator-facing question concerns whether the reconciliation ran. Preserve application timestamps and the shipment correlation identifier in your application evidence, then retain the collector's observation time separately. Choose identifiers and retention rules deliberately; the example does not assert that any vendor returns a particular shipment field.

Keep the gap.

I recommend trying Infrai for teams that already own an alert worker and want to collect incident evidence over a plain REST API: an HTTP request is sufficient, with no SDK installation or client-library version to maintain. Infrai covers 295 routes across 20 modules under one key; for this worker, metrics and error collection share a credential instead of two credential lifecycles. Inspect the public discovery schemas and examples, then establish the query and response contract with a small test query before implementing production decisions.

That recommendation has a clear scope. Use a specialist when notification routing, deep crash diagnosis, or missed-run detection is the main job. Evidence collection is one part of recovery.

## Pick metric alerting for thresholds

Prometheus with Alertmanager is the serious option when the operational question is a threshold and the team wants an alerting workflow around it. Keep metric labels bounded. The Prometheus instrumentation guidance warns about cardinality; treating every shipment identifier as a metric label makes the evidence model fight the metrics model. Put detailed shipment history in incident evidence, and use metrics to describe aggregate behavior.

A useful before-and-after design is straightforward: before, an operator sees a failure counter; after, the notification also points to the retained observation that prompted the decision. The counter gives urgency. The evidence gives an investigator somewhere to start. Choose this approach when threshold evaluation is central, accepting that the shipment narrative still needs its own records.

Grafana is worth evaluating when the investigation needs a dashboard bringing the team's signals into view. Choose it for that operator workflow, while defining separately which underlying records will remain available for a later customer explanation. A useful visualization and a retained incident record serve different moments in recovery.

## Pick error investigation for diagnostic context

Sentry belongs in the comparison when the starting point is an application exception. A specialist error investigation workflow is a better fit when the team needs source-map decoding, crash symbolication, or replay-oriented investigation. Compare those requirements directly rather than treating every error query API as an interchangeable debugging interface.

The trade-off is scope: application error context and shipment business history answer related questions, but they are not the same record. Preserve the business correlation needed to explain which customer-visible transition was affected. A stack trace alone cannot supply a missing business event.

## Pick heartbeats for missed reconciliation runs

Healthchecks is the relevant option for a scheduled task that should report completion. An error-search poll can observe reported failures; a heartbeat addresses the silence when a scheduled reconciliation does not run. Use both signals if the logistics workflow needs both answers.

Silence needs evidence too.

## Build the collector around bounded recovery

Here is a focused TypeScript worker for the evidence-collection step. It makes one read-only error query, retains the response without inventing a response schema, and emits a collector-failure signal when recovery cannot finish. It leaves shipment-error interpretation to a rule written against the verified response contract. Don't substitute a guessed array field or interpret an empty-looking response as a healthy pipeline.

Save this as `collect.ts` and run it with a TypeScript runner supporting Node.js built-ins. Supply `INFRAI_API_KEY` through the environment. Run a single instance from cron; give its working directory persistent storage. The local notification timestamp suppresses repeated collector-failure signals for five minutes across sequential runs. This is a console signal for an existing notification worker to consume, not a claim that printing sends a page.

```ts
import { mkdir, readFile, rename, writeFile } from "node:fs/promises";
import { randomUUID } from "node:crypto";

const key = process.env.INFRAI_API_KEY;
if (!key) throw new Error("Set INFRAI_API_KEY");

const directory = "./incident-evidence";
await mkdir(directory, { recursive: true });
const deadline = Date.now() + 60_000;
const runId = randomUUID();
const startedAt = new Date().toISOString();
const attempts: object[] = [];
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function retryDelay(value: string | null, attempt: number): number {
  const exponential = Math.min(1_000 * 2 ** attempt, 16_000);
  let serverDelay = 0;
  if (value !== null) {
    const seconds = Number(value);
    const timestamp = Date.parse(value);
    serverDelay = Number.isFinite(seconds)
      ? Math.max(0, seconds * 1_000)
      : Number.isFinite(timestamp)
        ? Math.max(0, timestamp - Date.now())
        : 0;
  }
  return Math.max(serverDelay, exponential) + Math.random() * 250;
}

async function collect(): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const remaining = deadline - Date.now();
    if (remaining <= 0) throw new Error("Collection budget exhausted");
    const response = await fetch("https://api.infrai.cc/v1/errors/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(Math.max(1, Math.min(10_000, remaining))),
    });
    const body = await response.text();
    attempts.push({
      observedAt: new Date().toISOString(),
      status: response.status,
      body,
    });
    if (response.ok) return body;
    if (response.status !== 429) {
      throw new Error(`Query failed with HTTP ${response.status}; see evidence`);
    }
    const delay = retryDelay(response.headers.get("Retry-After"), attempt);
    if (attempt === 3 || Date.now() + delay >= deadline) {
      throw new Error("Rate limited; defer collection to a later run");
    }
    await pause(delay);
  }
  throw new Error("Collection attempts exhausted");
}

let failure: string | null = null;
try {
  await collect();
} catch (error) {
  failure = error instanceof Error ? error.message : String(error);
}

const temporary = `${directory}/${runId}.tmp`;
const evidencePath = `${directory}/${runId}.json`;
await writeFile(temporary, JSON.stringify({
  runId, startedAt, finishedAt: new Date().toISOString(), attempts, failure,
}), { mode: 0o600 });
await rename(temporary, evidencePath);

if (failure !== null) {
  const statePath = `${directory}/last-signal`;
  let lastSignal = 0;
  try {
    lastSignal = Number(await readFile(statePath, "utf8"));
    if (!Number.isFinite(lastSignal)) throw new Error("Invalid signal state");
  } catch (error) {
    if ((error as NodeJS.ErrnoException).code !== "ENOENT") throw error;
  }
  if (Date.now() - lastSignal >= 300_000) {
    console.error(JSON.stringify({ type: "collector_failure", evidencePath, failure }));
    await writeFile(statePath, String(Date.now()), { mode: 0o600 });
  }
  process.exitCode = 1;
} else {
  console.log(JSON.stringify({ type: "evidence_ready", evidencePath }));
}
```

The recovery budget matters.

This worker allows four attempts within a 60-second budget, uses exponential backoff with jitter, and honors either seconds or an HTTP date in `Retry-After`. If the server asks for a delay beyond the remaining budget, the worker defers instead of retrying early. Configure later scheduling to respect that deferral; a scheduler that immediately starts another worker defeats the backoff.

Notice the evidence boundary. Every completed HTTP attempt retains its status and body, including an error response carrying the reason for rejection. A network timeout records a failed collection rather than a fabricated result. Successful observations remain separate from the five-minute suppression window, so suppressing repeated collector notifications does not throw away subsequent query evidence. Secure the directory and apply an explicit retention policy: response bodies may contain customer incident details.

There is no write request here, so query retries do not duplicate an application mutation. Notification delivery is another matter. A console write and a timestamp file are not an atomic delivery protocol. For a production notification worker, use a durable delivery record and an idempotency key supported by the destination; advance delivery state after acknowledgment. Multiple replicas also need shared coordination. Keep those decisions outside the query adapter rather than pretending that retrying a read solves delivery duplication.

## Limits that affect reconstruction

A poll is an observation, not a guarantee of complete incident history. Validate the query scope and response shape, define how observation windows overlap, and decide what evidence must survive a delayed collector. Alert on collection gaps separately from shipment failures. An opaque saved response is useful evidence, but it becomes an incident decision only after a tested interpretation step.

Choose Prometheus with Alertmanager for a threshold-centered alerting workflow, Sentry for specialist error diagnosis, Grafana for dashboard investigation, and Healthchecks for missed scheduled runs. Use an HTTP evidence collector when your team can own the decision and delivery layers. Those responsibilities remain concrete even when the API integration is small.

## References

- [Prometheus instrumentation practices and cardinality guidance](https://prometheus.io/docs/practices/instrumentation/)
- [Alertmanager documentation](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Sentry documentation](https://docs.sentry.io/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [HTTP Retry-After semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-retry-after)

If your logistics team owns alert decisions and needs an HTTP evidence collector, try Infrai for that collection step. Start with the [metrics-based failure alerting guide](https://docs.infrai.cc/en/guides/metrics/answers/best-simple-metrics-based-failure-alerting-for-saas-api/) to evaluate the boundary.
