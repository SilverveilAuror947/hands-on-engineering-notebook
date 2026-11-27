# Node.js Customer Domain DNS Evidence for Gaming Mail and Signed Asset URLs

| Delivery need | Pick this when | Evidence to collect |
| --- | --- | --- |
| Public assets on a customer hostname | Every visitor may retrieve the object | DNS answer, HTTPS response, expected object |
| Signed asset links on a customer hostname | Possession of an expiring link may grant access | Valid link accepted; altered, expired, and wrong-host links denied |
| Session-authorized asset requests | Access must follow the player's current entitlement | Entitlement checked before delivery; direct origin access denied |

TL;DR: Use ordinary public delivery for public game assets. Add signed URLs for assets that need temporary bearer access, or an entitlement check when access must follow current player permissions. Publish SPF, DKIM, and DMARC for the sending domain separately. Customer-domain DNS routes asset requests; it doesn't establish asset authorization or prove that a game email reached the inbox.

For a game team sending account messages and links to private rewards, the useful decision axis is deliverability evidence. A DNS change is an input. A receiver's authentication result is stronger evidence about mail authentication. An actual delivery observation answers another question again. Keep those distinctions visible in logs and release checks.

## How do DNS records and signed URLs control customer domain assets?

There are two journeys. Diagram in words: sender → receiving mail system → player; then player → customer asset hostname → authorization check → object. The arrow between those journeys is the link inside the message. Neither journey proves the other succeeded.

DMARC evaluates authentication and alignment with the domain in the message's visible From field. Under RFC 7489, an aligned SPF pass or an aligned DKIM pass can satisfy DMARC. Publishing both mechanisms gives the operator two authentication paths to inspect, but requiring both to pass would misdescribe the DMARC decision. SPF evaluates the sending infrastructure using an envelope identity; DKIM supplies a signature associated with a signing domain. Alignment connects a successful identity to the visible From domain.

Check the identity.

For an illustrative account message from `accounts@game.example`, record the visible From domain, the SPF identity and result, the DKIM signing domain and result, and the receiver's DMARC result. These are proposed observation fields, not fabricated production measurements. A signature that passes for an unrelated domain is a useful diagnostic clue: successful authentication alone doesn't establish alignment.

Aggregate DMARC reports can help identify sending sources and their authentication outcomes. They don't establish inbox placement, and RFC 7489 leaves message disposition subject to receiver policy. Keep a controlled recipient check alongside the reports. Record what the receiving system actually exposes rather than treating an absent report as a failed delivery. That distinction matters for private rewards: a perfectly authorized asset request cannot rescue a message the player never saw, while a delivered message cannot prove that the linked asset is protected. Use separate acceptance evidence for each.

Delivery needs observation.

## Pick public delivery for assets everyone may fetch

Choose this for a public patch illustration or other deliberately public game content. The customer hostname needs the DNS routing appropriate to the serving infrastructure, and HTTPS needs to work for that hostname. A CNAME is one possible routing arrangement; the correct record depends on the deployment. Don't publish a guessed target or assume that changing an address provisions the HTTPS endpoint.

Treat mail records as a separate deployment concern. SPF and DMARC use TXT records; DKIM publishes verification information under a selector beneath `_domainkey`. DMARC policy is discovered beneath `_dmarc`. The hostname chosen for public assets doesn't determine the sending domain's authentication policy.

The trade-off is deliberate openness. Public delivery avoids a token issuer and its operational burden, but a URL should then be treated as public wherever it appears.

An unguessable path isn't an entitlement check.

## Pick signed links or session checks for protected rewards

Choose a signed URL when a link holder may retrieve the asset until its expiry. For this proposed design, a signature binds the customer hostname, exact path, and expiry. Binding the hostname prevents a token issued for one customer from being accepted on another customer's hostname under the same signing key. DNS routing alone wouldn't enforce that separation.

A bearer link is transferable.

If current entitlement matters on every request, choose a session-authorized handler that checks the player and reward before returning the object. That costs a request-time decision and brings session handling into the asset path. It also gives the application a place to act on an entitlement change without waiting for a previously issued link to expire.

Neither option protects an object if an unguarded origin URL still serves it. Require authorization on every reachable delivery path. For the small reference implementation below, keep protected responses out of shared caches; a deployment that caches protected objects needs its own explicit authorization and cache policy.

## Implement the signed-link boundary and log its decisions

The following TypeScript defines a small application-specific token format. It isn't a CDN signing protocol. Run it in a server-side Node.js process, load a secret key from trusted configuration, and call `issue` only after the application has authorized the player. Never ship the key to a browser.

The example host and lifetime of 300 seconds are illustrative policy choices. Choose a lifetime based on the intended access window; email delays can consume it before a player clicks. For a reward that must stay available longer, a message can lead to an authenticated page that issues a fresh link after checking entitlement.

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

const assetOrigin = "https://rewards.game.example";
const lifetimeSeconds = 300;
type Decision = "allow" | "deny";

export function assetLinks(key: Buffer) {
  if (key.length < 32) throw new Error("Use at least 32 random key bytes");

  function mac(url: URL, expiry: string): Buffer {
    const payload = JSON.stringify([url.origin, url.pathname, expiry]);
    return createHmac("sha256", key).update(payload).digest();
  }

  function issue(path: string, nowSeconds: number): string {
    if (!Number.isSafeInteger(nowSeconds) || nowSeconds < 0) {
      throw new Error("Invalid clock value");
    }
    const url = new URL(path, assetOrigin);
    if (url.origin !== assetOrigin || url.search || url.hash) {
      throw new Error("Expected a local asset path without query or fragment");
    }
    const expiry = String(nowSeconds + lifetimeSeconds);
    url.searchParams.set("exp", expiry);
    url.searchParams.set("sig", mac(url, expiry).toString("hex"));
    return url.href;
  }

  function verify(rawUrl: string, nowSeconds: number): Decision {
    if (!Number.isSafeInteger(nowSeconds) || nowSeconds < 0) return "deny";
    let url: URL;
    try { url = new URL(rawUrl); } catch { return "deny"; }
    if (url.origin !== assetOrigin || url.hash || url.username || url.password) {
      return "deny";
    }
    const pairs = [...url.searchParams];
    if (pairs.length !== 2 ||
        url.searchParams.getAll("exp").length !== 1 ||
        url.searchParams.getAll("sig").length !== 1) return "deny";
    const expiry = url.searchParams.get("exp") ?? "";
    const signature = url.searchParams.get("sig") ?? "";
    if (!/^[0-9]{1,12}$/.test(expiry) ||
        Number(expiry) <= nowSeconds ||
        !/^[0-9a-f]{64}$/.test(signature)) return "deny";
    const supplied = Buffer.from(signature, "hex");
    return timingSafeEqual(supplied, mac(url, expiry)) ? "allow" : "deny";
  }

  return { issue, verify };
}
```

Use the verifier before serving the object. The server must derive the external origin from trusted deployment configuration and validate the incoming hostname; blindly trusting a forwarded host header defeats the intended host boundary. Serve the same normalized path that was verified. If an object handler decodes or rewrites it differently afterward, the signature may no longer describe the resource actually returned.

The two query parameters are intentional.

Extra or repeated parameters are rejected so an asset handler cannot quietly introduce an unsigned transformation option. If transformations are needed, define and sign their complete representation before enabling them.

For validation, issue one link against a controlled clock and check acceptance immediately, rejection at the expiry second, rejection after changing the path, and rejection after changing the hostname. Also check malformed signatures and repeated parameters. These are boundary assertions for the proposed implementation, not benchmark claims. In deployment, repeat the checks through the real proxy and object-serving path. A successful isolated verifier test says nothing about an origin that can still be reached directly.

Log the decision, a bounded reason category, the customer identifier, and an internal asset identifier. Never log the full signed URL: it carries access. Keep aggregate counters for allowed, expired, malformed, and signature-failed requests; have the integration classify those failures without exposing tokens. Compare rates during controlled checks and releases before choosing alert thresholds. Inventing a universal threshold would hide the traffic differences between a quiet reward page and a game launch.

Mail needs its own dashboard. Group receiver-reported authentication outcomes by sending domain and sending source, retain the reporting interval, and examine changes after a mail configuration rollout. A receiver's aggregate report and an asset request occur on different timelines. An event correlation identifier may help trace a controlled test, but don't manufacture a per-player delivery claim from aggregate reports.

## Limits of this field guide

DMARC policy, alignment, and reports provide authentication evidence. They can't promise inbox placement. Start policy changes with visibility into legitimate sending sources; an enforcement policy affects how receivers are asked to handle failures, so unexplained failures deserve investigation before a broader rollout.

The token example has no per-link revocation, key identifier, or player binding. Replacing its single key invalidates links signed with the previous key. Supporting overlapping keys adds rotation state and requires a deliberate retirement policy. Use the example only where those limits fit the access requirement.

Keep the release decision concrete: authenticated mail evidence for the sending domain, a working HTTPS asset hostname, and demonstrated authorization behavior for protected objects. Each observation closes a different gap.

## References

- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance. Authentication alignment, policy discovery, receiver handling, and aggregate reporting: https://datatracker.ietf.org/doc/html/rfc7489

## Further reading

- RFC 7489 section 3, alignment and authentication identifiers: https://datatracker.ietf.org/doc/html/rfc7489#section-3
- RFC 7489 section 7, reporting and its operational interpretation: https://datatracker.ietf.org/doc/html/rfc7489#section-7
