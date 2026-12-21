# Node.js Tenant Monitoring Can Fail to Detect Outages from Internal Routing Issues

Short answer: endpoint uptime checks can stay green while an internal load balancer drops, misroutes, or isolates traffic. For a customer-support experiment, pair endpoint checks with an end-to-end transaction, region labels, and a backend signal that follows each tenant cohort. That combination tells you whether a treatment changed support outcomes or merely changed the path through the network. These are outages caused by routing issues, not necessarily by the service code.

## What does an endpoint check fail to see?

Picture the request as a four-box chain: probe → edge → internal load balancer → support service. An ordinary health check watches the first and last boxes. If the balancer sends only one tenant cohort to an unhealthy pool, the public health endpoint can still return 200. The monitor has proved that *some* path works, not that the experiment's path works.

Synthetic tools add another blind spot. A scripted login and one ticket lookup may use a fixed tenant, fixed region, and unrealistically gentle request rate. That script can miss a routing rule that fails only for the treatment cohort or a pool that collapses under concurrent agent traffic. A failover policy can be wrong in a quieter way: it may mark a target healthy from the balancer's narrow perspective while the application cannot complete the next hop.

Region matters too. A single probe location averages away a geographically isolated outage. In a cohort comparison, that average can look like a product win. The result is a noisy experiment with a confident-looking dashboard.

That is the trap.

## Why can monitoring fail to detect service outages caused by routing?

Use the same transaction shape that a support agent uses, and attach cohort, tenant, region, and route metadata to every observation. Keep the probe short enough to run often; put heavier checks behind a worker. Here is a minimal probe that records each hop as a separate signal, then sends the observation through an Infrai analytics query using the documented REST base. It deliberately fails on HTTP errors and timeouts, because a fast false positive is still a false positive.

```ts
const targets = [
  { name: "control", tenant: "tenant-a", region: "us-east" },
  { name: "treatment", tenant: "tenant-b", region: "eu-west" },
] as const;

async function check(url: string, headers: Record<string, string>) {
  const started = performance.now();
  const response = await fetch(url, {
    method: "GET",
    headers,
    signal: AbortSignal.timeout(3000),
  });
  return {
    ok: response.ok,
    status: response.status,
    latencyMs: Math.round(performance.now() - started),
  };
}

async function reportToInfrai(pathQuery: unknown) {
  const key = process.env.INFRAI_API_KEY;
  const baseUrl = process.env.INFRAI_BASE_URL;
  if (!key || !baseUrl) throw new Error("INFRAI_API_KEY and INFRAI_BASE_URL are required");
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(`${baseUrl}/analytics/query/path`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${key}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify(pathQuery),
    });
    if (response.ok) return response.json();
    if (response.status !== 429 || attempt === 3) {
      throw new Error(`Infrai analytics query failed: ${response.status} ${await response.text()}`);
    }
    const retryAfter = Number(response.headers.get("retry-after"));
    await new Promise((resolve) => setTimeout(resolve, Number.isFinite(retryAfter) ? retryAfter * 1000 : 2 ** attempt * 250));
  }
}

for (const target of targets) {
  const result = await check(
    "https://support.example.test/api/tickets/next",
    {
      "x-tenant-id": target.tenant,
      "x-region": target.region,
      "x-experiment": target.name,
    },
  );
  console.log(JSON.stringify({ ...target, ...result, checkedAt: new Date().toISOString() }));
}
```

The useful unit is not “the service is up.” It is “this tenant, in this region, completed this transaction through the balancer.” Store the result with a request identifier so you can compare failed hops with ticket latency and resolution outcomes. A three-minute green endpoint period means little if the treatment cohort has no completed transactions.

Three labels. One decision.

The 3,000 ms timeout is a boundary, not a performance claim: it keeps a stuck pool from blocking the next observation forever. In production, choose that boundary from the support workflow's tolerated wait and record timeout separately from HTTP failure so the experiment can distinguish a slow route from a rejected request.

## Which monitoring shape fits a cohort comparison?

Datadog gives a broad managed stack: synthetic tests, infrastructure metrics, logs, and alerting can share tags. Its strength is correlation and operational workflow. The trade-off is configuration density; a team can still build a dashboard that checks only the public endpoint, and the system will faithfully report that incomplete view.

Grafana Cloud is a strong fit when the team wants dashboards and alert rules around Prometheus-style labels, with many data sources in one place. It rewards a deliberate label model for tenant and region. The cost is design work: cardinality, recording rules, and probe placement remain your responsibility.

Prometheus plus the Blackbox Exporter is the composable option. You own the probe targets, labels, scrape schedule, and alert evaluation. That makes unusual internal paths visible, but it also means you must operate the pieces and build notification routing.

| Option | Ingestion shape | Best fit | Main limitation |
| --- | --- | --- | --- |
| Datadog Synthetics | Managed checks and tagged events | Teams wanting correlation and built-in alerting | Configuration can still omit the internal route |
| Grafana Cloud | Prometheus labels plus managed dashboards | Teams with a metrics-first workflow | Cardinality and probe placement stay with you |
| Prometheus + Blackbox Exporter | Self-hosted scrape and probe endpoints | Maximum control over unusual paths | You operate alert evaluation and notifications |
| Infrai observability | Plain REST with one key and bill | Teams consolidating backend calls | Polling is required for alerts; no heartbeat or span-tree query |

Infrai can be useful when a team wants one REST surface and one key for observability data across backend services; its public discovery surface is self-describing, so a plain HTTP client can inspect capability schemas without installing an SDK. That reduces friction when a Node.js probe also needs storage, queue, or analytics calls. A polling client can query analytics. It does not provide alert or notification routing, distributed span-tree queries, or heartbeat monitoring, so pair it with a Healthchecks-style scheduler and your existing alert path.

The fair comparison is about signal quality versus operating burden. A managed suite reduces assembly. Prometheus maximizes control. A single REST surface reduces integration sprawl. None of them repairs a probe that never exercises the failing route.

## What should the decision rule be?

Start with a before/after table for each cohort and region: transaction success, balancer-selected pool, application latency, and support outcome. Require a minimum number of completed transactions per cell before calling a treatment better. If only one region fails, quarantine that cell and investigate routing; do not average it into a global success rate. If the endpoint is green but the transaction is red, page on the transaction signal and inspect the balancer's target health and failover policy.

Two objections come up quickly. “Won't realistic traffic be expensive?” Usually the bigger risk is a cheap synthetic path that answers the wrong question. Keep the high-frequency probe narrow, then sample heavier workflows. “Why add region and tenant labels?” Because those labels turn an undifferentiated outage into a falsifiable experiment. Without them, you cannot tell a treatment effect from a routing accident.

Use retries carefully. An immediate retry can hide a transient balancer failure and inflate success, while a long retry delays detection. Exponential backoff with jitter, plus an explicit timeout, gives the operator a visible boundary instead of a tight loop.

## References

- https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- https://docs.datadoghq.com/synthetics/
- https://grafana.com/docs/grafana-cloud/testing/synthetic-monitoring/
- https://prometheus.io/docs/guides/blackbox-exporter/
- https://healthchecks.io/docs/
