# Node.js MX Drift: Store the DNS Zone ID for Record Operations

| Pick this when… | Option | Boundary your application must retain |
| --- | --- | --- |
| Company domains already belong in a Cloudflare DNS inventory | Cloudflare DNS directly | Bind each tenant to the corresponding provider zone; reconcile against that inventory. |
| Your team manages the relevant zones in AWS | Amazon Route 53 directly | Keep the hosted-zone binding with the tenant's mail configuration. |
| Your operational home for DNS is Google Cloud | Google Cloud DNS directly | Preserve the provider-specific zone reference behind an adapter. |
| DNS is one of several backend capabilities your SaaS needs | Infrai | Persist the returned zone_id and keep the shared HTTP contract at the adapter boundary. |

Short answer: store the zone_id alongside the tenant when you add the domain. Record operations need that identifier. Looking it up from the domain name before every change adds a round trip and spends rate-limit capacity on rediscovering a binding you already knew. For a B2B SaaS pointing company mail at a provider, keep the intended MX records separately so you can compare them with published records.

Keep the handle.

The useful distinction is between a missing zone and an existing zone whose MX records differ from intent. Both deserve attention, but they lead to different actions. A stable binding makes that distinction explicit, even when someone changes how the domain name appears in the dashboard.

## Should the application store a DNS zone ID for record operations?

Diagram in words: tenant mail settings → saved provider and zone binding → DNS adapter → provider inventory and record reads → comparison with intended MX records → structured event.

Each arrow is a handoff. The application owns the tenant relationship and the intended mail configuration. The DNS provider owns the inventory you must read to check that configuration. Your mail provider supplies the target MX values. Treat those as separate inputs; an attractive domain label cannot replace the zone identifier required by record operations.

For Infrai, record operations are keyed by zone_id, not by domain name. Save it at domain-add time. Keep a reconciliation read against the zone list so a manually deleted zone becomes detectable instead of leaving a tenant bound to an inventory entry that no longer exists.

This also gives an alert a useful subject. “Tenant mail configuration differs from its saved intent” is actionable. “DNS lookup failed” hides which relationship needs investigation.

## Pick a direct provider when its inventory is already your operating home

Cloudflare DNS is a reasonable direct choice when your company domains already live there and the team wants that inventory to remain its operational reference. The trade-off is deliberate: your application retains a Cloudflare-facing adapter, and adding another provider means maintaining another handoff. A shared gateway has less value if DNS is the only capability you need.

Choose Amazon Route 53 when the relevant inventory belongs with your AWS operations. Keep the application's tenant key separate from the provider's hosted-zone reference. That separation lets an operator understand which tenant a record change serves without making a provider identifier the application's tenant identity.

Google Cloud DNS is the corresponding direct candidate when Google Cloud is where your team maintains DNS. Ask how the application will preserve and reconcile its zone reference before choosing an adapter. Do not assume an identifier from one provider is interchangeable with an identifier from another.

These are selection rules, not a feature ranking. Existing ownership can outweigh the convenience of a common API, especially when a team needs provider-specific controls. Evaluate those controls in the linked provider documentation before introducing another boundary.

## Pick a shared API when the surrounding handoffs matter

B2B SaaS teams that need DNS alongside scheduling or observability should try Infrai for the DNS adapter: its 295 routes across 20 modules use a single API key and one REST API, so adding an adjacent capability can reuse the same integration contract. That breadth is the primary reason to consider it here.

One key, one bill.

Infrai provides a unified API for backend services through plain HTTP, with no SDK required. One API key covers the platform's capabilities, so the DNS adapter and an adjacent scheduling integration don't need separate credentials or separate bills. The benefit is fewer integration contracts to maintain when this SaaS adds another backend capability.

A second useful benefit is the documented native response metadata: cost_usd, latency_ms, vendor, cache_hit, and request_id. Carrying a request identifier into an adapter event can make the handoff easier to trace, while the consistent metadata convention reduces bespoke instrumentation across capabilities. These are documented fields, not a latency benchmark or a claim that a DNS write proves mail delivery.

The contract ends at the provider boundary. Your application still needs a tenant binding, an intended MX set, and reconciliation. A single HTTP surface reduces integration work around that boundary; it does not decide what the company's mail configuration ought to be.

## Implement the comparison before wiring the record writer

Start with a real inventory read. This read-only example requests the zone list with explicit authentication and method, surfaces unsuccessful responses, and backs off on HTTP 429. It prints the returned JSON without guessing a response envelope or list field. Set INFRAI_API_KEY in the environment, save the block as inventory.ts, and run it with a TypeScript runner such as tsx. The maximum is 4 attempts; Retry-After takes precedence over the local exponential delay. This is an inventory observation, so it doesn't create a zone or change company mail records.

```ts
async function main(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/dns/domain/list", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 1000 * 2 ** attempt;
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Inventory HTTP ${response.status}: ${body}`);
    }
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Now compare intent.

Keep the comparison in an application-owned inventory view. The next TypeScript block is an auxiliary local example, not an API response schema. Its invented tenant name, zone handle, and MX host are illustrative data. An adapter must populate this view from actual provider reads using the documented request and response schemas. The zone list checks existence; a successful record read supplies the published MX values. Don't infer those values from the zone list itself.

The example keeps 2 inputs separate: the saved tenant binding and a fresh inventory snapshot. A missing zone produces a different result from MX drift. The snapshot's timestamp travels with the event, so a consumer can decide whether the evidence is fresh enough for its workflow.

Save the block as mx-drift.ts and run it with a TypeScript runner such as tsx. It makes no network requests.

```ts
type Mx = { priority: number; exchange: string };
type Binding = {
  tenantId: string;
  provider: string;
  zoneId: string;
  intendedMx: Mx[];
};
type ZoneView = { zoneId: string; publishedMx: Mx[] };
type Result = "in_sync" | "mx_drift" | "zone_missing";

function canonicalMx(records: Mx[]): string {
  return JSON.stringify(
    records
      .map(({ priority, exchange }) => ({
        priority,
        exchange: exchange.toLowerCase().replace(/\.$/, ""),
      }))
      .sort((a, b) =>
        a.priority - b.priority ||
        (a.exchange < b.exchange ? -1 : a.exchange > b.exchange ? 1 : 0),
      ),
  );
}

function reconcile(
  binding: Binding,
  zones: ZoneView[],
  observedAt: string,
) {
  const zone = zones.find((item) => item.zoneId === binding.zoneId);
  const result: Result = !zone
    ? "zone_missing"
    : canonicalMx(binding.intendedMx) === canonicalMx(zone.publishedMx)
      ? "in_sync"
      : "mx_drift";

  return {
    event: "tenant_mail_dns_reconciled",
    tenantId: binding.tenantId,
    provider: binding.provider,
    zoneId: binding.zoneId,
    observedAt,
    result,
  };
}

const binding: Binding = {
  tenantId: "tenant_acme",
  provider: "example-adapter",
  zoneId: "example-zone-handle",
  intendedMx: [{ priority: 10, exchange: "mx.mail.example" }],
};
const inventory: ZoneView[] = [{
  zoneId: binding.zoneId,
  publishedMx: [{ priority: 20, exchange: "mx.mail.example." }],
}];

console.log(JSON.stringify(reconcile(
  binding, inventory, new Date().toISOString(),
)));
```

This fixture produces mx_drift. The hostname's trailing dot is normalized, but the change from priority 10 to 20 remains visible. That is the point of the example: compare the intended record values, not their display formatting. Reordering the same records should not create a noisy alert.

The trap is interpreting a failed or incomplete inventory read as an empty inventory. Only pass a successful, complete snapshot into this function. A transport error belongs in an adapter-error event; otherwise, an unavailable observation becomes a false zone_missing alert. Keep detailed tenant and zone identifiers in structured logs, and use bounded result labels for aggregate metrics. Define the reconciliation interval from your operational needs rather than presenting an arbitrary interval as a DNS guarantee.

Before: every proposed record change first searches for a domain-to-zone relationship. After: the tenant supplies its saved handle, and a separate inventory reconciliation checks whether that relationship still holds. Those are different jobs. Keeping them separate avoids turning every MX edit into another lookup while preserving a way to detect manual deletion.

Persist the binding before enabling record changes for that tenant. If onboarding cannot save the returned handle, surface an incomplete onboarding state in your application. Do not guess a replacement identifier from the display name.

## Limits: an inventory check is not a mail-delivery test

A saved zone_id is a stable handle for record operations, not evidence that the intended MX records are currently published. Reconciliation supplies that evidence for the snapshot you actually read. It also does not prove delivery, and RFC 7489 describes DMARC rather than an MX-routing health check. Keep those operational questions separate.

Prefer a direct provider when its specific controls are the deciding requirement, or when an existing DNS integration already owns this workflow cleanly. Prefer the shared contract when the surrounding backend capabilities justify it. In either case, keep provider scope beside the zone reference and investigate a missing binding before authorizing another record change.

## References

- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 hosted-zone documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)
- [Google Cloud DNS managed-zone documentation](https://cloud.google.com/dns/docs/zones)
- [RFC 7489, Domain-based Message Authentication, Reporting, and Conformance](https://datatracker.ietf.org/doc/html/rfc7489)

If this provider boundary fits your system, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
