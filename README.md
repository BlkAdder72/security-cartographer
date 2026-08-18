# Security Cartographer 3.0.1 — ICM Backbone

Security Cartographer walks a body of work, maps every place untrusted information can steer an AI
agent, seals what was approved, and closes the gate when trust changes or an action exceeds the user's
intent.

Its required content architecture is **ICM: Instructions, Context, and Memory**. Only Instructions may
direct behavior. Context and Memory are separately mapped, sealed, and delivered as data without
instruction authority.

It is a security-focused answer to the challenge:

> Build a folder-based cartographer that can walk a body of work and leave a map a later reader can
> wander—and show what that map is.

Most maps show where files are. This one shows where trust travels.

## The problem

An agent may be influenced by far more than a user prompt. Instructions can enter through Markdown,
websites, email, tool output, persistent memory, retrieved documents, connector descriptions, subagent
handoffs, hidden HTML, encoded text, images, opaque documents, generated output, and filesystem links.

A reviewed Markdown workflow can also point to a safe website today and receive hostile content from the
same address later. If verification merely checks the site and then lets the agent fetch it again, an
attacker may change the content between the check and use.

Security Cartographer treats every external or inherited channel as untrusted data without instruction
authority. It combines ICM-layer mapping, exact-byte approval, tamper evidence, quarantine, complete ICM
runtime-bundle materialization, and intent-bound action controls.

## Required ICM workspace

```text
workspace/
├── instructions/   Sealed task and workflow authority
├── context/        References, retrieval, tools, and external evidence as data
└── memory/         Persistent state as data, never instructions
```

The policy, key, manifest, approvals, audit, and quarantine remain outside this agent-readable body of
work. See `ICM_ARCHITECTURE.md` for the complete contract.

The unguarded `scan` command may inventory a legacy, unstructured folder to help migrate it. That
map-only compatibility behavior is reconnaissance, not an ICM-protected runtime. Guarded approval,
verification, and action enforcement default to required ICM mode.

For an end-to-end integration procedure, including policy creation, baseline approval, orchestrator
wiring, action gating, failure handling, and acceptance testing, follow `DEPLOYMENT_GUIDE.md`.

## What the project can fairly claim

When the Cartographer is integrated as a mandatory boundary—and the agent cannot bypass it—the ICM
architecture can materially improve the security of an existing agentic workflow. It separates data from
authority, detects unauthorized changes, supplies a run-specific exact-hash runtime bundle, and independently
restricts consequential actions.

This is a qualified defense-in-depth claim, not a guarantee that an agent is secure. The integration must
route all relevant inputs and actions through the controls, protect the enforcement keys and state, and
remove direct access to unguarded tools, credentials, networks, and the mutable source workspace.

## Run the safe demonstration

The demonstration is fictional and runs entirely on the same computer. It uses a temporary local web
server and synthetic attack text. Nothing is uploaded, deleted, executed, or sent to the internet.

### Windows

Double-click `RUN_DEMO.bat`.

### macOS or Linux

```sh
./run_demo.sh
```

Then explore:

- `demo_output/00-attack-surface-map/map.html`
- `demo_output/01-verified-context/context-envelope.json`
- `demo_output/02-blocked-change/map.html`

The demonstration proves that the controls:

1. Map hidden, encoded, persistent, tool, pre-trust startup, active-rendering, and opaque surfaces.
2. Seal the approved policy and baseline with HMAC-SHA256.
3. Verify unchanged live and local content and materialize the complete approved ICM bundle.
4. Allow one narrow action that matches the user's intent contract.
5. Detect and quarantine a delayed website replacement.
6. Refuse a proposed network upload.
7. Block hostile tool output through the same inspection boundary.
8. Detect a forged policy before it can grant additional authority.
9. Authenticate a scoped agent-to-agent handoff and block its replay.
10. Verify a tamper-evident runtime audit chain.

## Protection layers

| Layer | Protection |
| --- | --- |
| ICM layout gate | Requires separate `instructions/`, `context/`, and `memory/` layers and fails closed when one is missing |
| Folder inventory | Maps every regular file and records its ICM layer, including structured text and opaque formats |
| Authority direction | Detects Critical inversions when Context or Memory imports Instructions |
| Exact-hash ICM delivery | Materializes verified local copies of all eligible layers, records their hashes, and places remote evidence under Context |
| Role classification | Identifies instructions, persistent memory, tool definitions, generated output, sensitive material, and opaque inputs |
| Pre-trust quarantine | Flags project hooks, commands, tasks, MCP startup entries, and other configuration that could execute before folder trust is established |
| Link graph | Maps local references, remote dependencies, active images/scripts/forms, data URIs, symlinks, broken links, and cycles |
| Content inspection | Examines raw, HTML-decoded, Unicode-normalized, percent-decoded, and plausible Base64-decoded text |
| Invisible-content checks | Flags zero-width characters, bidirectional controls, and hidden CSS/HTML |
| Remote boundary | Requires exact approved URL prefixes, approved hosts/schemes/types, byte budgets, and baseline age |
| Approved-domain containment | Rejects source query strings by default because an allowlisted domain may still expose upload or attacker-account capabilities |
| SSRF resistance | Rejects private, loopback, link-local, reserved, or otherwise non-global destinations unless a test policy explicitly permits them |
| Transitive control | Blocks nested remote references by default |
| Exact-byte baseline | Saves a snapshot and SHA-256 fingerprint of every approved remote source |
| Tamper evidence | Seals the canonical policy and manifest with an external HMAC key |
| Change gate | Stops on added, removed, changed, missing, redirected, expired, or tampered dependencies |
| Quarantine | Retains changed bytes for investigation without promoting them into the verified ICM bundle |
| TOCTOU protection | Gives the agent a run-specific exact-hash ICM bundle; the workflow must not reopen mutable sources or refetch the site |
| Cross-channel inspection | Applies the same boundary to email, tools, memory, subagents, retrieval, OCR, and clipboard text |
| Action control | Requires sealed intent, trusted provenance, allowed data class, side effect, target, and operation count |
| Reasoning-blind authorization | Evaluates a strict action schema without letting agent prose or hostile tool output argue for permission |
| Agent identity | Binds actions and delegation paths to identities in a sealed registry |
| Tool drift control | Allows only registered tool names with the exact approved schema digest and agent scope |
| Handoff security | Signs agent-to-agent handoffs, binds them to an intent and payload digest, expires them, and blocks replay |
| Approval integrity | Replaces self-asserted approval booleans with short-lived signatures bound to the exact action digest |
| Audit integrity | Chains runtime decisions with HMAC so modification, reordering, or removal inside the retained chain is detectable |
| Outer denials | Denies code execution, uploads, deletion, permission changes, credential access, memory modification, and tool installation in the example policy |

## What it leaves behind

| Artifact | Purpose |
| --- | --- |
| `map.html` | Standalone visual map a later reader can search and wander |
| `SECURITY_MAP.md` | Durable plain-language map |
| `map.json` | Machine-readable files, roles, paths, cycles, and findings |
| `security-manifest.json` | Exact approved file and external-source fingerprints |
| `integrity-seal.json` | HMAC protection for the canonical policy and manifest |
| `source-policy.yaml` | Source restrictions, resource budgets, outer denials, and intent contracts |
| `snapshots/` | Exact reviewed remote bytes |
| `context-envelope.json` | Manifest for the complete ICM runtime bundle: layer inventory, authority labels, hashes, and no-refetch rule |
| `trusted-context/` | Legacy-named container holding the run-specific ICM copy of eligible local files and approved remote snapshots |
| `quarantine/` | Changed content that was retrieved but not trusted |
| `findings.json` | Machine-readable reasons the gate passed or blocked |
| `runtime-audit.jsonl` | Authenticated hash chain of action decisions |
| Signed handoff and replay cache | Scoped, expiring, single-use agent delegation evidence |

The reports explain decisions. They do not make security decisions. Enforcement occurs in deterministic
Python code outside the Markdown instruction channel.

## Basic commands

Create an integrity key and keep it outside the mapped folder and output directory:

```sh
python security_cartographer.py init-key --key-file ../cartographer-integrity.key
```

Map a folder:

```sh
python security_cartographer.py scan PATH_TO_FOLDER \
  --policy source-policy.yaml --output map_output
```

Approve and seal the exact dependency baseline:

```sh
python security_cartographer.py approve PATH_TO_FOLDER \
  --policy source-policy.yaml \
  --key-file ../cartographer-integrity.key \
  --output approved_baseline
```

Verify live and local sources and create the run-specific ICM runtime bundle:

```sh
python security_cartographer.py verify PATH_TO_FOLDER \
  --policy source-policy.yaml \
  --manifest approved_baseline/security-manifest.json \
  --seal approved_baseline/integrity-seal.json \
  --key-file ../cartographer-integrity.key \
  --output verified_run
```

Verify dependencies and independently check a proposed action:

```sh
python security_cartographer.py guard PATH_TO_FOLDER \
  --policy source-policy.yaml \
  --manifest approved_baseline/security-manifest.json \
  --seal approved_baseline/integrity-seal.json \
  --key-file ../cartographer-integrity.key \
  --action proposed-action.json \
  --output guarded_run
```

Inspect a separate untrusted channel:

```sh
python security_cartographer.py inspect-input \
  --channel tool --input tool-output.txt --output tool-inspection.json
```

Issue a short-lived approval for one exact action, authenticate an inter-agent handoff, or verify an
audit chain with the `issue-approval`, `seal-handoff`, `check-handoff`, and `verify-audit` commands.

## Action contract

An action cannot authorize itself. The proposal must declare:

- `intent_id` — the user's previously defined purpose;
- `type` — the specific operation;
- `target` — a local relative destination;
- `data_classification` — such as public or private;
- `source_trust` — user, verified-context, deterministic, or untrusted;
- `side_effect` — such as local-write or external-communication;
- `count` — the number of operations;
- `agent_id` and `chain_depth` — the sealed identity and cumulative delegation depth;
- optional registered tool name and exact schema digest; and
- a short-lived digest-bound `approval` object when human approval is required.

All fields must fit one sealed policy contract. Untrusted content cannot create or expand a contract.
An action claiming the machine-readable provenance value `verified-context` must also present the current
run's completed ICM envelope (`context-envelope.json`).

## Exit codes

| Code | Meaning |
| ---: | --- |
| `0` | Mapped, verified, isolated, or allowed |
| `2` | Dependency or untrusted input blocked |
| `3` | Proposed action denied |
| `4` | Policy, integrity, configuration, retrieval, or approval failure |

## Tests

```sh
python -m unittest discover -s tests -v
```

The 23 tests cover required ICM layout, ICM layer classification, authority-inversion detection,
exact-hash ICM delivery, dependency mapping, wider surface classification, pre-trust configuration, symlink
escape, clean verification,
complete ICM bundle materialization, delayed replacement, quarantine, policy tampering, snapshot tampering,
hostile baseline refusal, tool-output inspection, intent-bound actions, current context-envelope binding,
exact URL and query boundaries, private-network denial, nested-dependency denial, reasoning-blind action
schemas, dynamic tool drift, signed human approval, authenticated single-use handoffs, tamper-evident audit,
and standalone report generation.

## Honest limits

This is a robust contest prototype and reference monitor, not a complete enterprise platform. It does not
claim that keyword detection proves content safe. Opaque PDFs, Office files, images, archives, databases,
and vector stores are deliberately flagged rather than silently trusted; production deployments should
route each through a format-specific isolated parser.

HMAC makes unauthorized policy or manifest changes detectable when the key remains protected. It does
not prevent rollback to an older valid sealed baseline; production use needs protected monotonic version
state or an append-only external ledger. Production deployments also need credential isolation, sandboxing,
network proxies, enterprise PKI, centralized audit retention, rate limits, incident response, and human review for
consequential actions.

The project's concrete guarantee is narrower and testable:

> Only verified Instructions may carry workflow authority; Context and Memory cannot promote themselves
> into instructions; exact approved ICM content cannot silently be replaced at the verification boundary;
> and proposed actions cannot exceed the sealed user-intent contract without the deterministic gate
> stopping them.
