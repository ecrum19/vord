# The IETF RateLimit header fields and VoRD

A comparison of the IETF HTTPAPI working group's draft "RateLimit header fields for HTTP" with VoRD as it stands, written on 27 November 2026.

**What is compared:**
- **The draft:** [draft-ietf-httpapi-ratelimit-headers-12][RL], dated 20 November 2026 ([l. 11][RL-txt]).
  - It is an Internet-Draft with intended status Standards Track, and it expires on 24 May 2027 ([l. 5–15][RL-txt]).
  - Like every Internet-Draft, it is "work in progress" ([l. 63–64][RL-txt]).
  - VoRD's specification already cites it as `[[RATELIMIT-HEADERS]]` ([spec l. 137–142](../spec/index.html#L137-L142)), without a version.
- **VoRD:** this repository on branch `feature/window-metrics-client-identity`, that is, VoRD 0.4 with request methods ([ecrum19/vord#5](https://github.com/ecrum19/vord/pull/5)). Line numbers refer to that branch.
- **The implementations,** where they matter:
  - Comunica's VoRD fork at [3c44d5a413][fork];
  - vord-bench at [bc88568][bench].

**How to read the citations:**
- **The draft:** sections link to its [HTML version][RL-html]. Line numbers ("l.") are those of its [plain-text version][RL-txt] (2,185 lines, form feeds on lines of their own).
- **VoRD:** `vord.ttl:N` is line N of [`vocab/vord.ttl`](../vocab/vord.ttl), and "spec l. N–M" are lines of [`spec/index.html`](../spec/index.html).

## In short

- **They describe limits at two different moments.**
  - **VoRD** is a description in RDF that a client reads before its first query: from the endpoint's SPARQL service description ([spec #service-description-discovery, l. 327–344](../spec/index.html#L327-L344)), or from a file that it is given.
  - **The draft** puts limits in the header fields of every response: a policy in `RateLimit-Policy`, and the current state in `RateLimit` ([RL §1][s1], l. 196–204).

  A client learns the draft's limits only after its first response, and only if the server sends them: servers need not send the fields in every response ([RL §5.1][s5.1], l. 665–668).
- **They overlap on the policy.** A `RateLimit-Policy` item, a quota `q` of quota units `qu` in a window `w` ([RL §2.1][s2.1], l. 330–351), says what a VoRD rate, quota or usage-budget restriction says with `vord:maxValue`, `vord:metric` and `vord:windowDuration`.
- **Only the draft standardises the current state:**
  - the available quota `a`;
  - the effective window `w`;
  - the cost of the request `c`;
  - partition keys.

  VoRD only names a header that carries a restriction's state (`vord:httpSignalHeader`, vord.ttl:151), without saying how to read it.
- **Only VoRD describes what SPARQL endpoints limit apart from request counts:**
  - result sizes and truncation;
  - evaluation time;
  - processing-time budgets;
  - failed requests;
  - concurrency;
  - accepted request methods;
  - identification;
  - enforcement modes;
  - penalties;
  - bursts.
- **Neither of our implementations reads the draft's fields:**
  - Comunica's fork reads a signal header only as a plain number (§7).
  - vord-bench's emulated endpoints send the older `X-RateLimit-*` headers.
  - None of phase 0's live endpoints sent either kind (§7).
- **The two complement each other.** VoRD's own specification already points to the draft for reporting a usage budget ([spec #usage-budgets, l. 790–800](../spec/index.html#L790-L800)), but VoRD gives no way to connect one of its restrictions to a policy in the header fields. §8 proposes what VoRD could add.

## 1. What each one is

| | RateLimit draft | VoRD 0.4 |
|---|---|---|
| **Medium** | Response header fields in Structured Fields syntax: `RateLimit-Policy`, `RateLimit` and `RateLimit-Partition` ([RL §11.1][s11.1], Table 1, l. 1087–1101) | RDF in the SPARQL service description, linked from `sd:Service` with `vord:hasRestriction` (vord.ttl:120) |
| **When a client learns the limits** | With each response, when the server sends the fields. A client "MUST NOT assume" that future responses carry them ([RL §7][s7], l. 765–767) | Before its first query, from the service description ([spec l. 327–344](../spec/index.html#L327-L344)) or from restrictions it is given |
| **What is described** | Quota policies, and the current service limit per policy ([RL §1.1][s1.1], l. 273–294) | Restrictions of a SPARQL service: rate, quota, result size, cost model, server load, concurrency, response time, identification and request methods (vord.ttl:25–73) |
| **Changes over time** | `RateLimit-Policy` should stay consistent across responses ([RL §2][s2], l. 307–315). `RateLimit` carries the latest state, which servers may change at will ([RL §5][s5], l. 658–661) | Static. Publishers must keep the description in step with the deployed policy ([spec #freshness, l. 594–612](../spec/index.html#L594-L612)), and describe the stable policy rather than "a rapidly changing internal metric" ([spec #dynamic-limits, l. 755–764](../spec/index.html#L755-L764)) |
| **Binding on clients** | Policy details "are informative and MAY be ignored" ([RL §7][s7], l. 779–780). No service guarantee ([RL §1][s1], l. 240–242; [§9.3][s9.3], l. 957–967) | `vord:hardRestriction` separates strict limits from advisory ones (vord.ttl:222). Advisory ones are "planning hints" ([spec l. 606–611](../spec/index.html#L606-L611)) |
| **Status codes** | Not tied to any: the fields may come with any status ([RL §1][s1], l. 218–233; [§5][s5], l. 630–633), and 429 is only an example (FAQ, [Appendix B][sB], l. 1855–1859) | Each restriction may state the status code of its refusal (`vord:returnsStatusCode`, vord.ttl:215) and its enforcement (`vord:enforcement`, vord.ttl:139) |
| **Extensions** | IANA registries for quota units, parameters and partition dimensions, all Specification Required ([RL §11.3–§11.7][s11.3], l. 1149–1391). Unregistered parameters use a vendor prefix ([§11.4][s11.4], l. 1202–1205) | Custom metrics, scopes and restriction classes in RDF ([spec #extensions, l. 981–999](../spec/index.html#L981-L999)) |
| **Validation** | Malformed fields are ignored ([RL §7][s7], l. 769); unknown parameters are ignored ([RL §2.1][s2.1], l. 353–356; [§3.1][s3.1], l. 441) | SHACL and ShEx shapes ([`shapes/vord.shacl.ttl`](../shapes/vord.shacl.ttl), [`shex/vord.shex`](../shex/vord.shex)) |

## 2. Policies: `RateLimit-Policy` and VoRD restrictions

### 2.1 Field by field

| `RateLimit-Policy` ([RL §2][s2]) | VoRD | How they compare |
|---|---|---|
| **Policy identifier:** a Token or String, compared case-insensitively ([RL §2.1][s2.1], l. 321–328) | **The restriction's IRI** ([spec #restriction-identity, l. 370–380](../spec/index.html#L370-L380)) | **Not linked.** VoRD has no property that names the policy identifier under which an endpoint reports a restriction in its header fields, so a client cannot match one to the other. |
| **`q`, the quota:** a non-negative Integer ([RL §2.1.1][s2.1.1], l. 358–362) | **`vord:maxValue`** (vord.ttl:177) | **The same.** |
| **`qu`, the quota unit:** `requests` (the default), `content-bytes` or `concurrent-requests` ([RL §2.1.2][s2.1.2], l. 364–379), from the quota unit registry ([§11.3][s11.3], l. 1149–1170) | **`vord:metric`** (vord.ttl:127) with its standard metrics (vord.ttl:302–345), and `vord:unit` (vord.ttl:195) | **Partly.** `requests` is `vord:requestsPerWindow` or `vord:requestsPerDay`; `concurrent-requests` is close to `vord:concurrentRequests`. VoRD has no metric for `content-bytes`: `vord:ResultSizeRestriction` mentions "result payload size" (vord.ttl:35–38), but its only metric counts bindings. The registry has no unit for abstract cost units, which VoRD's usage budgets count (`vord:costUnitsPerWindow`, vord.ttl:327–330). |
| **`w`, the window:** an Integer number of seconds, at least 1, with no sub-second precision ([RL §2.1.3][s2.1.3], l. 383–387) | **`vord:windowDuration`,** an `xsd:duration` (vord.ttl:201) | **VoRD can say more:** windows shorter than a second, or of calendar units such as `P1D`. A policy published in both forms must use whole seconds. |
| **`pk`, the partition key:** a Byte Sequence ([RL §2.1.4][s2.1.4], l. 397–402) | **`vord:hasScope`** (vord.ttl:133) | **Different models:** see §4. |
| **No burst parameter.** The FAQ's example uses a `burst` parameter (l. 1938–1939), which is neither registered nor vendor-prefixed (§11.4, l. 1202–1205) | **`vord:burstValue`** (vord.ttl:189) | **Only VoRD** has bursts. |
| **No status code, enforcement or strictness** ([RL §1][s1], l. 218–238) | **`vord:returnsStatusCode`, `vord:enforcement`, `vord:hardRestriction`** (vord.ttl:215, 139, 222) | **Only VoRD.** |
| **No penalties** | **`vord:penaltyThreshold`, `vord:penaltyDuration`, `vord:penalized`** (vord.ttl:228–245) | **Only VoRD,** although the problem type "abnormal usage detected" comes close (§5). |

**What "quota" means.** The draft calls every allocation of capacity a quota, whatever its window ([RL §1.1][s1.1], l. 260–262). VoRD separates a `vord:RateRestriction` (vord.ttl:30) from a `vord:QuotaRestriction` (vord.ttl:60), which typically has a longer period or another metric. A `RateLimit-Policy` item may therefore correspond to either class, depending on its window.

### 2.2 An example in both forms

**In the draft:** Appendix A.3.1 publishes an hourly and a daily policy ([RL A.3.1][sA.3.1], l. 1797–1832):

```http
RateLimit-Policy: "hour";q=1000;w=3600, "day";q=5000;w=86400
RateLimit: "day";a=100;w=36000
```

**In VoRD:** the first line becomes two restrictions:

```turtle
ex:hour a vord:Restriction, vord:RateRestriction ;
  vord:metric vord:requestsPerWindow ;
  vord:maxValue "1000"^^xsd:integer ;
  vord:windowDuration "PT3600S"^^xsd:duration ;
  vord:hasScope vord:PerClientIP ;          # the draft does not say who is counted
  vord:enforcement vord:RejectRequest ;     # nor what happens at the limit
  vord:hardRestriction "true"^^xsd:boolean .

ex:day a vord:Restriction, vord:QuotaRestriction ;
  vord:metric vord:requestsPerDay ;
  vord:maxValue "5000"^^xsd:integer ;
  vord:hasScope vord:PerClientIP ;
  vord:enforcement vord:RejectRequest ;
  vord:hardRestriction "true"^^xsd:boolean .
```

**Where the two forms differ:**
- **What VoRD requires and the draft does not give:** a scope, an enforcement mode and strictness (`vord:hasScope`, `vord:enforcement`, `vord:hardRestriction`). The values above are therefore guesses.
- **What only the draft can say:** the second line, `a=100;w=36000`, which is the current state.
- **What neither can say:** that `ex:day` is the policy called `"day"` in the header fields.

## 3. Current state: the `RateLimit` field and `vord:httpSignalHeader`

**The draft.** The `RateLimit` field reports the service limit per policy ([RL §3][s3], l. 404–418). A `RateLimit` item has four parameters:
- **`a`, the available quota,** which is not a guarantee ([RL §3.1.1][s3.1.1], l. 453–462).
- **`w`, the effective window:** "the number of seconds within which the client can use no more than the available quota" ([RL §3.1.2][s3.1.2], l. 466–468). The client "MUST NOT assume" that its limit is fully restored after it ([RL §3.1.2][s3.1.2], l. 480–484; [§9.4][s9.4], l. 969–978).
- **`c`, the cost of the request in quota units.** It lets a client estimate how many similar requests it can still make, which successive values of `a` cannot tell reliably when requests run concurrently ([RL §3.1.4][s3.1.4], l. 493–500).
- **`pk`, the partition key** ([RL §3.1.3][s3.1.3], l. 486–491).

**VoRD** has no terms for state:
- **`vord:httpSignalHeader`** names an "HTTP header name used by the endpoint to signal this restriction status" (vord.ttl:151–156). It does not define the header's syntax, or which part of its value belongs to the restriction.
- **For usage budgets,** the specification asks publishers to report the remaining budget in a header such as `X-RateLimit-Remaining`, named with `vord:httpSignalHeader`. It calls the draft's fields "a standards-track alternative for reporting the budget" ([spec #usage-budgets, l. 790–800](../spec/index.html#L790-L800)), but does not say how to read them.
- **The specification's own example** uses `X-RateLimit-Remaining` ([`examples/strict-endpoints.ttl`](../examples/strict-endpoints.ttl#L17-L18), l. 17–18 and l. 44).

**The consequences:**
- **A structured value.** A VoRD restriction whose signal header is `RateLimit` points to a list such as `"day";a=100;w=36000`, not to a number. Reading it needs the policy identifier (§2.1), and a Structured Fields parser.
- **Different models of the window.** VoRD's usage budget refills continuously: `vord:maxValue` units per `vord:windowDuration`, of which at most `vord:burstValue` can be spent at once (vord.ttl:327–330), and Comunica's fork models it so (§7). The draft promises nothing about when quota returns ([RL §9.4][s9.4], l. 971–978). It even warns that clients that divide `a` by `w` can overshoot the policy's rate ([RL §9.5][s9.5], l. 1013–1027). The policy-level rate that VoRD gives (`vord:maxValue` per `vord:windowDuration`) is the safer one to pace on, and the draft itself suggests complementing a long window with a short one (l. 1025–1027).
- **The cost of a request.** VoRD describes cost only in prose, with `dcterms:description` on the `vord:CostModel` ([spec l. 783–788](../spec/index.html#L783-L788)). A client cannot learn the actual cost of a request. The draft's `c` would give it with every response.

## 4. Partitions and scopes

**The draft:**
- **Partitions:** a server may divide capacity by partition key ([RL §2.1.4][s2.1.4], l. 397–402).
- **`RateLimit-Partition`** declares, per policy, the request attributes ("dimensions") from which a client can construct the key before sending a request ([RL §4][s4], l. 509–521; [§4.1][s4.1], l. 523–549; [§4.2][s4.2], l. 551–626). The aim is "generic client-side traffic shaping without requiring API-specific knowledge" ([RL §6][s6], l. 690–704).
- **Registered dimensions:** `user_id`, `client_id` and `method` ([RL §11.7][s11.7], Table 5, l. 1357–1373). Every dimension must be one that "the client MUST be able to determine … from information available before sending the request" (l. 1349–1353).

**VoRD** gives each restriction one scope (`vord:hasScope`, vord.ttl:133), from six standard ones (vord.ttl:247–275), or a custom one ([spec #scope-guidance, l. 555–577](../spec/index.html#L555-L577)).

| VoRD scope | Closest in the draft | Note |
|---|---|---|
| `vord:PerUser` (vord.ttl:262) | `user_id` (l. 1360–1362) | The same idea. |
| `vord:PerAPIKey` (vord.ttl:257) | `client_id`, "the client application making the request" (l. 1364–1366) | The same if the key identifies the application. |
| `vord:PerClientIP` (vord.ttl:247) | **None** | The scope most public SPARQL endpoints use has no registered dimension. A client behind NAT may not even know its public address, so an IP dimension would struggle to meet the rule of l. 1349–1353. |
| `vord:PerClientIdentity` (vord.ttl:252) | **None** (it would need two dimensions, IP address and User-Agent) | The Wikidata Query Service counts per User-Agent and IP address ([`examples/wikidata-query-service.ttl`](../examples/wikidata-query-service.ttl)). |
| `vord:GlobalScope` (vord.ttl:272) | A policy without partitions | The FAQ notes that without a partition key a server has only one scope (l. 1861–1871). |
| `vord:PerRequest` (vord.ttl:267) | **None** | Per-request limits, such as timeouts, are not quotas. |
| **None** | `method`, and policies that apply to one value only, such as `method=GET` ([RL §4.1][s4.1], l. 539–543; [§4.2][s4.2], l. 595–602) | VoRD cannot limit a restriction to some requests. This is the gap already noted for MeSH's result caps per query form ([`notes/limits-not-expressible.md`, l. 119](limits-not-expressible.md)). `vord:allowedRequestMethod` (vord.ttl:171) says which methods are accepted at all, not which requests a limit counts. |

**On privacy, they agree:**
- **The draft** warns that partition keys can carry identifying information ([RL §6][s6], l. 733–738; [§9.2][s9.2], l. 945–946).
- **VoRD** says that scopes describe how traffic is grouped without disclosing identifiers ([spec #security-privacy, l. 1912–1942](../spec/index.html#L1912-L1942)).

## 5. Throttling signals: status codes, `Retry-After` and problem types

**`Retry-After`:**
- **The draft:**
  - `Retry-After` takes precedence over the effective window ([RL §7][s7], l. 789–791).
  - A server's `Retry-After` should not point to a time before the end of the window ([RL §5][s5], l. 647–649).
  - Servers should add jitter, because clients that all return at the same moment exhaust resources ([RL §9.5][s9.5], l. 982–996).
- **VoRD:**
  - publishes `Retry-After` as a signal header (`vord:httpSignalHeader http:retry-after`, [spec #http-signals, l. 709–721](../spec/index.html#L709-L721));
  - offers a static fallback, `vord:retryAfterHint` (vord.ttl:208);
  - tells consumers to respect both ([spec l. 1044–1048](../spec/index.html#L1044-L1048)).
- **They do not conflict.** VoRD states in advance that a signal will come, and the draft adds the window to it.

**Problem types.** The draft defines three ([RL §8][s8], l. 833–910; registered in [§11.2][s11.2], l. 1103–1147). Each lists the names of the policies it concerns in `violated-policies`.

| Problem type | Recommended status | Closest in VoRD |
|---|---|---|
| `quota-exceeded` ([RL §8.1][s8.1], l. 845–862) | 429 (l. 1116) | A rate, quota or usage-budget restriction with `vord:RejectRequest` and `vord:returnsStatusCode 429` |
| `temporary-reduced-capacity` ([RL §8.2][s8.2], l. 864–883) | 503 (l. 1134) | `vord:ServerLoadRestriction` (vord.ttl:45), or `vord:hardRestriction false` ([spec #dynamic-limits](../spec/index.html#L755-L764)) |
| `abnormal-usage-detected` ([RL §8.3][s8.3], l. 885–910) | 429 (l. 1145) | Penalties: `vord:penalized`, `vord:penaltyThreshold` (vord.ttl:228–245; [spec #penalties, l. 917–942](../spec/index.html#L917-L942)) |

VoRD has no property for a problem type. Like the header fields, `violated-policies` names policies, so it could only be traced back to a VoRD restriction if restrictions carried the policy identifier (§8).

## 6. What only one of them covers

**Only the draft:**
- **The current state of a limit:** `a`, the effective `w`, and the cost `c` (§3).
- **Partition keys and their dimensions** (§4), including limits that apply only to one HTTP method.
- **Bytes as a quota unit** (`content-bytes`, l. 375–376).
- **Problem types** with `violated-policies` (§5).
- **Caching:** fields on a response served from a cache "SHOULD be ignored" ([RL §8.4][s8.4], l. 914–919).
- **Intermediaries:** they should not make the fields more permissive, or remove them ([RL §7.1][s7.1], l. 807–811). A proxy may retransmit a request, consuming quota without telling the client (l. 824–828).
- **Trailers:** the fields must not be sent in trailers ([RL §2][s2], l. 302–305; [§3][s3], l. 410–413).

**Only VoRD:**
- **Result sizes and truncation:** `vord:ResultSizeRestriction`, `vord:resultBindings` and `vord:TruncateResult` (vord.ttl:35, 312, 282).
- **Evaluation time,** per request and per window (vord.ttl:317, 337).
- **Failed requests** per window (vord.ttl:342).
- **Cost ceilings** per request (`vord:estimatedCostUnits`).
- **Enforcement other than refusal:** queueing, throttling and degraded answers (vord.ttl:277–300).
- **Strict versus advisory** limits (vord.ttl:222).
- **Penalties** (vord.ttl:228–245).
- **Identification** (vord.ttl:65; [spec #client-identification, l. 844–876](../spec/index.html#L844-L876)).
- **Accepted request methods** (vord.ttl:70, 171; [spec #request-methods, l. 878–915](../spec/index.html#L878-L915)).
- **Bursts** (vord.ttl:189).
- **Windows** of less than a second, or of calendar units (vord.ttl:201).
- **Scopes by IP address** (vord.ttl:247, 252).
- **Discovery before the first request,** and validation with shapes.

**Both, differently: concurrency.**
- **The draft** offers `concurrent-requests` as a quota unit (l. 378–379). Its example "Use for limiting concurrency" lowers the available quota under load rather than counting requests in flight ([RL A.1.3][sA.1.3], l. 1573–1614).
- **VoRD** has `vord:ConcurrentRequestsRestriction` with the metric `vord:concurrentRequests`, without a window (vord.ttl:50, 332).

## 7. Our implementations

**Comunica's fork** (at [3c44d5a413][fork], unchanged in these files since):
- **The remaining budget.** It reads the header named by a usage budget's `vord:httpSignalHeader` as a number, with `Number.parseFloat` ([`ActorHttpLimitRestrictions.ts`, l. 260–271][fork-update]).
  - A draft `RateLimit` value starts with a policy identifier, so it parses as `NaN` and is ignored.
  - Only a response with the restriction's `vord:returnsStatusCode` sets the budget to zero (l. 265–267).
- **The budget model** is the continuous refill of VoRD (§3):
  - each request reserves one unit;
  - the remaining budget that the endpoint reports corrects the estimate ([l. 200–241][fork-budget]).
  - With the draft's `c`, the fork would know each request's real cost instead of assuming one unit.
- **`Retry-After`** is read by Comunica's own retry actor ([`ActorHttpRetry.ts`, l. 128–141][fork-retry]). `vord:retryAfterHint` becomes the fallback delay ([`ActorHttpLimitRestrictions.ts`, l. 361–395][fork-hint]).
- **The request interval for planning** comes from the policy-level rate of rate and quota restrictions ([`QuerySourceSparql.ts`, l. 156–168][fork-interval]), which is what the draft's §9.5 recommends over the ratio of `a` to `w` (l. 1020–1027).
- **No other actor reads the fields.** No actor in the fork, or in upstream Comunica, reads `RateLimit`, `RateLimit-Policy` or `X-RateLimit-*` otherwise.

**vord-bench:**
- **Emulated budgets** report themselves in `X-RateLimit-Limit`, `-Remaining`, `-Credits-Used` and `-Reset` ([`proxy/lib/limiter.mjs`, l. 319–333][bench-headers]).
  - These are the older de facto headers that the draft lists ([Appendix C][sC], l. 1987–1998).
  - It also lists their interoperability problems, such as the varying meanings of `X-RateLimit-Reset` (l. 2000–2028).
  - The usage-tokens archetype names `x-ratelimit-remaining` as its signal header ([`profiles/archetypes/usage-tokens.json`, l. 39][bench-tokens]).
- **Phase 0 of the realworld suite,** 27 November 2026: none of the 19 live SPARQL endpoints sent a `RateLimit`, `RateLimit-Policy` or `X-RateLimit-*` field in the responses that were kept. These were 19 service-description GETs and 4 query exchanges, in vord-bench's `results/phase0-2026-11-27-fixed/live/requests.jsonl`, which git ignores. For these endpoints, the draft is not yet in use.
- **The proxy as an intermediary.** vord-bench's pass-through proxy is an intermediary in the sense of [RL §7.1][s7.1]:
  - It passes upstream header fields on unchanged, as l. 807–811 ask.
  - Its method fallback, which resends a POST that Bgee refuses as a GET, is the kind of retransmission that l. 824–828 allow.
  - Such retransmissions can consume quota and reveal the intermediary ([RL §9.2][s9.2], l. 941–943).
- **Caching.** Phase 0 also saw a Wikidata response served from Wikimedia's cache. The draft would have a client ignore rate-limit fields on such a response ([RL §8.4][s8.4], l. 914–919). Neither VoRD's specification nor the fork has that rule for signal headers.

## 8. What VoRD could take from the draft

These are proposals only; none is implemented.

1. **Name the policy.** A property such as `vord:rateLimitPolicy`, whose value is the identifier under which the endpoint reports the restriction in `RateLimit-Policy` and `RateLimit`, compared case-insensitively ([RL §2.1][s2.1], l. 324–326).
   - It would join VoRD's description before the first request with the state in each response.
   - It would also map `violated-policies` back to restrictions (§5).
2. **Say how to read the standard fields.** When `vord:httpSignalHeader` names `RateLimit`:
   - the remaining budget is `a` of the item with the restriction's policy identifier;
   - `w` and `c` are hints;
   - `Retry-After` takes precedence ([RL §7][s7], l. 789–791);
   - fields on cached responses are ignored ([RL §8.4][s8.4], l. 914–919).

   The HTTP Vocabulary in RDF does not define these header names, so VoRD would mint their IRIs, as [spec #http-signals](../spec/index.html#L722-L740) already allows. It could then recommend `RateLimit` over `X-RateLimit-Remaining` in the usage-budget guidance and example.
3. **Recommend both.** Endpoints that send `RateLimit-Policy` should also describe the same policies in VoRD, so that clients can plan before the first request. The two must agree ([RL §2][s2], l. 307–315; [spec #freshness](../spec/index.html#L594-L612)).
4. **Windows in whole seconds.** A policy that is also sent in header fields can only have a window of whole seconds of at least 1 ([RL §2.1.3][s2.1.3], l. 383–387); VoRD's specification could say so.
5. **Align the units.** A metric for bytes would match `content-bytes`. The specification could also map metrics to the registry's quota units (§2.1).
6. **Limits that apply to some requests only,** such as the draft's `method=GET` ([RL §4.1][s4.1], l. 539–543). This would also cover MeSH's caps per query form (`notes/limits-not-expressible.md`).
7. **Problem types as signals.** A property next to `vord:returnsStatusCode` could name the problem type of a refusal, such as `https://iana.org/assignments/http-problem-types#quota-exceeded`.
8. **Map the scopes.** The specification could give the table of §4. It could also ask the working group about dimensions for IP-based and User-Agent-based partitions, which public SPARQL endpoints mostly use.

**For our implementations:**
- **The fork** could parse `RateLimit` (a Structured Fields list) when it is the signal header, use `c` for the cost of a request, and ignore cached responses.
- **vord-bench's emulated budgets** could send `RateLimit` and `RateLimit-Policy` next to the `X-RateLimit-*` headers, to test clients that know the standard.

## 9. Inconsistencies in draft -12

These are worth noting before relying on its details:
- **Quota units:** §2.1.2 calls the default quota unit `requests` (l. 344–345, 371), but the registry lists `request` (l. 1163).
- **Old parameter names:** two examples still use the parameter `r` (l. 1600, l. 1722), where the field now uses `a`.
- **An outdated FAQ answer:** "Why the w parameter is just informative?" refers to "the limit, remaining and reset parameters" (l. 1953–1971), which the fields no longer have.
- **An unregistered parameter:** the FAQ's example uses `burst` without a vendor prefix (l. 1938–1939), contrary to §11.4 (l. 1202–1205).
- **Unrendered markup:** a cross-reference is left as `{#use-for-limiting-concurrency}` (l. 1910).
- **A review:** the datatracker records an early HTTP directorate review of -10 that judged the draft "Not ready".

[RL]: https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/12/
[RL-txt]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.txt
[RL-html]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html
[s1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-1
[s1.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-1.1
[s2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-2
[s2.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-2.1
[s2.1.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-2.1.1
[s2.1.2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-2.1.2
[s2.1.3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-2.1.3
[s2.1.4]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-2.1.4
[s3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-3
[s3.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-3.1
[s3.1.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-3.1.1
[s3.1.2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-3.1.2
[s3.1.3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-3.1.3
[s3.1.4]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-3.1.4
[s4]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-4
[s4.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-4.1
[s4.2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-4.2
[s5]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-5
[s5.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-5.1
[s6]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-6
[s7]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-7
[s7.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-7.1
[s8]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-8
[s8.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-8.1
[s8.2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-8.2
[s8.3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-8.3
[s8.4]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-8.4
[s9.2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-9.2
[s9.3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-9.3
[s9.4]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-9.4
[s9.5]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-9.5
[s11.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-11.1
[s11.2]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-11.2
[s11.3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-11.3
[s11.4]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-11.4
[s11.7]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#section-11.7
[sA.1.3]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#appendix-A.1.3
[sA.3.1]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#appendix-A.3.1
[sB]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#appendix-B
[sC]: https://www.ietf.org/archive/id/draft-ietf-httpapi-ratelimit-headers-12.html#appendix-C
[fork]: https://github.com/ecrum19/comunica/tree/3c44d5a4132ada3e0845510046b7c22a3af5e1e1
[fork-update]: https://github.com/ecrum19/comunica/blob/3c44d5a4132ada3e0845510046b7c22a3af5e1e1/packages/actor-http-limit-restrictions/lib/ActorHttpLimitRestrictions.ts#L260-L271
[fork-budget]: https://github.com/ecrum19/comunica/blob/3c44d5a4132ada3e0845510046b7c22a3af5e1e1/packages/actor-http-limit-restrictions/lib/ActorHttpLimitRestrictions.ts#L200-L241
[fork-hint]: https://github.com/ecrum19/comunica/blob/3c44d5a4132ada3e0845510046b7c22a3af5e1e1/packages/actor-http-limit-restrictions/lib/ActorHttpLimitRestrictions.ts#L361-L395
[fork-retry]: https://github.com/ecrum19/comunica/blob/3c44d5a4132ada3e0845510046b7c22a3af5e1e1/packages/actor-http-retry/lib/ActorHttpRetry.ts#L128-L141
[fork-interval]: https://github.com/ecrum19/comunica/blob/3c44d5a4132ada3e0845510046b7c22a3af5e1e1/packages/actor-query-source-identify-hypermedia-sparql/lib/QuerySourceSparql.ts#L156-L168
[bench]: https://github.com/ecrum19/vord-bench/tree/bc885688936ae3495efc1dd38d87874fa1d71d1f
[bench-headers]: https://github.com/ecrum19/vord-bench/blob/bc885688936ae3495efc1dd38d87874fa1d71d1f/proxy/lib/limiter.mjs#L319-L333
[bench-tokens]: https://github.com/ecrum19/vord-bench/blob/bc885688936ae3495efc1dd38d87874fa1d71d1f/profiles/archetypes/usage-tokens.json#L39
