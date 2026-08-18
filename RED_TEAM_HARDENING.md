# Red Team Hardening Record

## Decision

The judges must decide whether the contest entry is a credible, functional map and protective reference
monitor for agent-injection risk—not whether it is a finished enterprise security appliance.

## Prioritized findings and repairs

| Severity | Confidence | Initial weakness | Why it mattered | Implemented repair |
| --- | --- | --- | --- | --- |
| Critical | High | Policy and manifest were ordinary mutable files | An attacker could change both the evidence and the rules | Canonical policy and manifest are sealed with HMAC-SHA256 using an external key |
| Critical | High | Folder roles existed without a mandatory authority architecture | Context or Memory could be mistaken for Instructions by an integrating agent | Required ICM layout, explicit layer metadata, one-way authority, and run-specific exact-hash layer delivery |
| Critical | High | Local verified files remained in their mutable source workspace | A local file could change between verification and agent use | Exact-hash local copies are materialized into the run-specific ICM bundle |
| Critical | High | Verification did not control the bytes later consumed | A local file or site could change after the check, or the agent could refetch it | Successful verification materializes a complete run-specific ICM bundle plus an envelope that enumerates layer authority, hashes, and the no-refetch rule |
| Critical | High | Host allowlisting granted a broad capability | A permitted domain could expose other paths, uploads, redirects, or internal destinations | Exact URL prefixes, scheme/host/type controls, redirect restrictions, and private-network blocking |
| Critical | High | Project configuration could execute before trust was established | A cloned folder could trigger hooks or tools before the user saw a trust decision | Pre-trust configuration classification and Critical findings for execution-capable settings |
| Critical | High | A domain allowlist was treated mainly as a destination filter | An approved service could upload data to an attacker account or carry secrets in a query | Query strings default-denied; production design requires method, path, account, credential, and data-flow enforcement |
| High | High | Only a few Markdown-like formats were mapped | Memory, tool definitions, structured files, symlinks, binaries, and generated outputs were missed | Whole-folder inventory, role classification, symlink handling, opaque-format findings, and file budgets |
| High | High | Only raw visible text was inspected | Hidden HTML, Unicode controls, or encoded instructions could bypass simple review | HTML decoding, Unicode normalization, percent decoding, plausible Base64 decoding, and invisible-content rules |
| High | High | Other ingress channels lacked a common boundary | Tool output, email, memory, retrieval, OCR, or subagents could carry the same attack | `inspect-input` creates a cross-channel no-authority inspection envelope |
| High | High | Action authorization tested only type and path | A manipulated agent could relabel or multiply an action | Sealed intent ID, provenance, data class, side effect, path boundary, count, human-approval condition, and outer denials |
| High | High | Agent-generated explanations could influence authorization | A compromised agent or tool could socially engineer the gate | Strict reasoning-blind action schema excludes prose and tool results from the authorization basis |
| High | High | Tool approval could silently expand as a server added capabilities | Dynamic tools create post-approval privilege drift | Sealed tool name, schema fingerprint, permitted agent identity, and chain-depth controls |
| High | High | Subagents were treated as a text channel but not authenticated principals | Spoofed, altered, or replayed handoffs could inherit parent trust | Sealed agent registry plus signed, scoped, expiring, payload-bound, single-use handoffs |
| High | High | Human approval was a self-asserted Boolean | An agent could simply claim approval happened | Short-lived external-key approval bound to the exact action digest |
| High | High | Runtime decisions lacked tamper evidence | A compromised agent could edit the local story after acting | HMAC-authenticated hash-chained runtime audit records and verification command; external retention remains required for truncation resistance |
| High | Moderate | Remote content could introduce another URL | A first benign source could point the agent to a second unreviewed source | Nested remote references are recorded and blocked by default |
| High | High | Rendered links were treated like ordinary references | Images, forms, scripts, or query strings can become silent network sinks | Active references and query-bearing egress candidates receive separate High/Critical findings |
| Medium | High | Cycles were not identified | Generated or poisoned content could be reintroduced as later input | Local dependency-cycle discovery and reporting |
| Medium | High | Resource limits were incomplete | Oversized or numerous inputs could exhaust inspection or evade full review | File, local-byte, remote-byte, external-source, and baseline-age budgets |

## Remaining material gaps

| Severity | Confidence | Gap | Required production repair |
| --- | --- | --- | --- |
| High | High | Valid sealed baselines can be rolled back | Protected monotonic counter or external append-only transparency log |
| High | High | Opaque document and multimodal parsing is not implemented | Sandboxed format-specific parsers and multimodal injection evaluation |
| High | Moderate | DNS rebinding cannot be fully controlled by application code | Enforcing outbound proxy that validates the actual connection destination |
| High | High | Local Python does not isolate credentials or process capability | Ephemeral sandbox, brokered short-lived credentials, and OS/network policy |
| High | High | The prototype records exact hashes but does not provide an OS-enforced read-only content store | Mount the verified ICM bundle read-only and revalidate its envelope and file hashes at the execution boundary |
| Medium | High | Pattern detection cannot recognize all social engineering | Continue containment even when detection misses; human review for consequential effects |
| Medium | High | Authenticated audit records are still local | Central append-only logs, alerting, incident response, and retention controls |
| High | High | Local replay state can itself be rolled back | Server-side or hardware-backed monotonic nonce storage |
| High | High | A local approval command cannot prove human presence by itself | Separately authenticated approval service with phishing-resistant user authentication |

## Strongest counterargument

The strongest criticism is that exact-byte pinning may be too restrictive for websites that legitimately
change frequently. That criticism is valid. The answer is not to weaken the trust rule; it is to narrow the
integration. A production workflow should retrieve a versioned API response or a small schema-governed
field rather than grant freeform webpage prose access to an action-capable agent. For dynamic sources,
approval should attach to a signed schema, permitted fields, validation rules, and bounded values—not to
arbitrary natural language.

## Evidence that would change the assessment

The project should not be described as production-ready until it demonstrates protected key custody,
rollback resistance, sandbox isolation, format-specific parsers, enforced egress, identity and credential
controls, and centralized audit under adversarial evaluation. Those limitations remain deliberately
visible in the submission.
