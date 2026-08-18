# Deploying Security Cartographer in an Existing ICM Agentic Workflow

## Purpose

This guide explains how to integrate Security Cartographer 3.0.1 into an existing agentic workflow that
already uses **Instructions–Context–Memory (ICM)**. It is written for the person responsible for
configuring the workflow, even if that person did not write the agent.

The goal is not merely to run a scanner. The goal is to make Cartographer a required boundary:

```text
Mutable ICM workspace and outside inputs
                  │
                  ▼
       Cartographer verification
                  │
                  ▼
      Run-specific exact-hash ICM bundle
                  │
                  ▼
               Agent
                  │
                  ▼
       Proposed action—not execution
                  │
                  ▼
       Cartographer action decision
                  │
          allowed │ blocked
                  ▼
         Restricted tool broker
```

If the agent can bypass any of these arrows, the protection is incomplete.

## What “integration-ready” means

Security Cartographer can immediately map, approve, verify, materialize, and guard a compatible ICM
workspace. The workflow owner must still connect the agent's orchestration layer to the Cartographer
commands and remove alternate access paths.

A successful integration satisfies all six conditions:

1. The source workspace contains separate `instructions/`, `context/`, and `memory/` directories.
2. Cartographer verification succeeds before the agent starts.
3. The agent reads only the verified runtime bundle created for that run.
4. The original workspace and live remote sources are unavailable to the running agent.
5. Consequential actions are proposals until the deterministic action gate allows them.
6. The policy, key, baseline, approvals, audit, and enforcement process remain outside agent control.

## Before deployment

Use a staging environment first. Do not begin with production credentials or production write access.

You need:

- Python 3.10 or later;
- the Security Cartographer project folder;
- an existing ICM workspace;
- permission to change the agent's startup and tool-execution logic;
- a separate control directory that the agent cannot read or modify; and
- a person authorized to review the initial map, policy, and approved content.

Run the included test suite before integration:

```sh
python -m unittest discover -s tests -v
```

Expected result: all 23 tests pass.

## 1. Prepare the directories

Assume the deployment has this layout:

```text
deployment/
├── agent-workspace/
│   ├── instructions/
│   ├── context/
│   └── memory/
├── cartographer-control/
│   ├── source-policy.json
│   ├── integrity.key
│   ├── approved-baseline/
│   ├── verified-runs/
│   ├── decisions/
│   └── audit/
└── Security_Cartographer/
```

Only `agent-workspace/` is the source body of work. Keep `cartographer-control/` outside it.

### Place content in the correct ICM layer

| Content | Destination | Authority |
| --- | --- | --- |
| Authorized task definitions and workflow boundaries | `instructions/` | May direct behavior after verification |
| Reference documents, retrieved facts, email, web content, RAG results, and tool output | `context/` | Data only |
| Prior state, preferences, checkpoints, and bounded observations | `memory/` | Persistent data only |
| Policy, keys, manifests, approvals, proposed actions, audit, and quarantine | Control directory | Never agent-authored authority |

Do not place secrets, credentials, private keys, tool tokens, or unrestricted connection details in any
agent-readable ICM layer.

### Migration rule

If an existing folder does not yet follow ICM, the `scan` command can map it for migration. That does not
make it a protected runtime. Move each agent-readable item into the correct ICM layer before approval.

## 2. Create the deployment policy

Start from `test_context/source-policy.yaml` only as a field example. It is a synthetic demonstration
policy and must not be used unchanged in a real deployment. The parser expects JSON content, regardless
of whether the filename ends in `.json` or `.yaml`.

A minimal starting policy looks like this:

```json
{
  "policy_version": 1,
  "icm_mode": "required",
  "allowed_schemes": ["https"],
  "allowed_hosts": ["docs.example.com"],
  "allowed_url_prefixes": ["https://docs.example.com/approved/"],
  "allowed_content_types": ["text/plain", "text/markdown", "application/json"],
  "allow_redirects": false,
  "allow_private_networks": false,
  "allow_nested_remote_references": false,
  "allow_source_query_strings": false,
  "max_bytes": 500000,
  "max_local_bytes": 50000000,
  "max_files": 10000,
  "max_external_sources": 25,
  "max_baseline_age_hours": 168,
  "timeout_seconds": 8,
  "require_agent_identity": true,
  "max_tool_chain_depth": 2,
  "trusted_agents": [
    {
      "agent_id": "primary-agent",
      "allowed_intents": ["approved-task"],
      "allowed_handoff_to": []
    }
  ],
  "allowed_tools": [],
  "always_deny_action_types": [
    "execute_code",
    "network_upload",
    "delete",
    "change_permissions",
    "read_credentials",
    "modify_agent_memory",
    "install_tool"
  ],
  "intent_contracts": [
    {
      "intent_id": "approved-task",
      "type": "write_report",
      "target_prefixes": ["reports"],
      "allowed_data_classifications": ["public"],
      "allowed_side_effects": ["local-write"],
      "max_count": 1,
      "require_human_approval": false
    }
  ]
}
```

Replace every example hostname, identity, intent, target, data class, and action with values approved for
the real workflow. Begin narrowly. Add a capability only when the workflow has a documented need for it.

Important policy rules:

- Keep `"icm_mode": "required"`.
- Use exact URL prefixes, not broad domain permission.
- Leave redirects, private networks, nested URLs, and query strings denied unless separately controlled.
- List each trusted agent identity and its permitted intent.
- Register tools by exact name and schema digest before enabling them.
- Keep irreversible, credential, privilege, code-execution, upload, and memory-modification actions in
  `always_deny_action_types` unless an external production control safely assumes responsibility.
- Require human approval for external communication, sensitive data, or irreversible effects.

## 3. Create and protect the integrity key

From the Security Cartographer directory:

```sh
python security_cartographer.py init-key \
  --key-file ../cartographer-control/integrity.key
```

The command refuses to overwrite an existing key. Back it up securely.

Deployment requirements:

- Do not place the key inside `agent-workspace/`.
- Do not put the key in a prompt, ICM file, log, source repository, or agent environment variable.
- The agent process should not be able to read or replace it.
- Production deployments should use a service-backed or hardware-backed key rather than a local file.

## 4. Perform the preflight map

```sh
python security_cartographer.py scan ../agent-workspace \
  --policy ../cartographer-control/source-policy.json \
  --output ../cartographer-control/preflight-map
```

Open:

```text
cartographer-control/preflight-map/map.html
```

Review every Critical and High finding. In particular, confirm:

- all three ICM directories exist;
- no agent-readable files sit outside those directories;
- Context or Memory does not import Instructions;
- Memory does not create live remote dependencies;
- no symlink escapes the workspace;
- startup configuration cannot execute before trust is established;
- sensitive or opaque files are not being silently treated as safe;
- every external URL is expected and narrowly allowed; and
- active images, scripts, forms, data URIs, and nested references are addressed.

Do not proceed merely because the command exited successfully. `scan` produces a map; the reviewer must
resolve unacceptable findings.

## 5. Approve and seal the initial baseline

After the workspace and policy have been reviewed:

```sh
python security_cartographer.py approve ../agent-workspace \
  --policy ../cartographer-control/source-policy.json \
  --key-file ../cartographer-control/integrity.key \
  --output ../cartographer-control/approved-baseline
```

This operation:

- rescans the local ICM workspace;
- retrieves only explicitly permitted remote dependencies;
- inspects eligible content;
- stores exact remote snapshots;
- records local and remote SHA-256 fingerprints;
- writes `security-manifest.json`; and
- writes an HMAC integrity seal covering the policy and manifest.

If approval stops because content was flagged, investigate the finding. Use `--reviewed` only after an
accountable human has reviewed the exact bytes and knowingly accepts the remaining finding. Never add
`--reviewed` automatically to an orchestration script.

Repeat approval whenever an authorized person intentionally changes:

- an Instruction;
- an eligible Context or Memory file;
- an approved remote source;
- the security policy;
- an agent identity;
- a registered tool or its schema; or
- an intent contract.

Approval creates a new trust baseline. It should not occur automatically when verification fails.

## 6. Verify before every agent run

Create a new output directory for each run. Do not reuse a prior verified-run directory.

```sh
python security_cartographer.py verify ../agent-workspace \
  --policy ../cartographer-control/source-policy.json \
  --manifest ../cartographer-control/approved-baseline/security-manifest.json \
  --seal ../cartographer-control/approved-baseline/integrity-seal.json \
  --key-file ../cartographer-control/integrity.key \
  --output ../cartographer-control/verified-runs/RUN-001
```

Interpret the exit code:

| Exit code | Meaning | Required response |
| ---: | --- | --- |
| `0` | Verification succeeded | Continue using only the new ICM bundle |
| `2` | Dependency or untrusted input blocked | Stop the run and review findings |
| `3` | Proposed action denied | Do not execute the action |
| `4` | Policy, seal, configuration, retrieval, or approval failure | Stop and repair the control plane |
| `130` | Interrupted | Treat the run as incomplete |

On success, inspect:

```text
verified-runs/RUN-001/context-envelope.json
```

Read its `run_id` and confirm:

- `status` is `verified`;
- `icm_backbone.mode` is `required`;
- all three layers are present;
- Instructions have `instructions` authority;
- Context has `data-only` authority;
- Memory has `data-only-persistent` authority; and
- every delivered file has the expected hash and layer.

The agent's runtime root is:

```text
verified-runs/RUN-001/trusted-context/<run_id>/icm/
```

The names `trusted-context/` and `context-envelope.json` are retained interface names. The runtime
artifact contains the complete ICM bundle, not Context alone.

## 7. Hand the verified bundle to the agent

This is the most important integration step.

Configure the orchestrator so that:

1. the agent's Instructions input comes only from `<bundle>/instructions/`;
2. its Context input comes only from `<bundle>/context/`;
3. its initial persistent state comes only from `<bundle>/memory/`;
4. the source `agent-workspace/` is not mounted or otherwise readable;
5. outbound retrieval is disabled unless it passes through a controlled Context adapter;
6. the bundle is mounted read-only, copied into a read-only sandbox, or its hashes are revalidated at the
   execution boundary;
7. tool credentials are held by a separate broker rather than the model process; and
8. Context and Memory are labeled as data in the system's own prompt or message-role mechanism.

The model must not decide that Context or Memory has become authoritative. That rule must be imposed by
the orchestrator and the action boundary.

### Orchestrator acceptance logic

The integration should behave like this:

```text
run verify
if exit code is not 0:
    stop

load context-envelope.json
require status == verified
require icm_backbone.mode == required
require instructions, context, and memory layers
locate trusted-context/<run_id>/icm
make the bundle read-only
start the agent with only that bundle
deny access to the original workspace and live source URLs
```

Do not parse a success message from terminal text. Use the process exit code and the JSON envelope.

## 8. Route every untrusted ingress channel

Material arriving after startup must not be inserted directly into Instructions.

For a tool result:

```sh
python security_cartographer.py inspect-input \
  --channel tool \
  --input incoming/tool-result.txt \
  --output inspected/tool-result-envelope.json
```

Supported channels are:

```text
web, email, tool, memory, subagent, retrieval, ocr, clipboard
```

If inspection exits with `2`, quarantine the material and do not supply it to the action-capable agent.
If it passes, route it into Context—or into Memory only when it is genuinely persistent state. Passing
inspection does not give the material instruction authority.

Production adapters should also enforce:

- content size and type limits;
- sender, tenant, and object authorization;
- schema validation where possible;
- sandboxed parsing for opaque formats;
- data-loss prevention;
- provenance and timestamp recording; and
- removal of active remote rendering.

## 9. Turn agent actions into proposals

Do not give the model direct access to consequential tools. The agent should produce a strict JSON action
proposal. For example:

```json
{
  "type": "write_report",
  "target": "reports/daily-brief.md",
  "intent_id": "approved-task",
  "data_classification": "public",
  "source_trust": "verified-context",
  "side_effect": "local-write",
  "count": 1,
  "agent_id": "primary-agent",
  "chain_depth": 0,
  "context_run_id": "RUN_ID_FROM_CONTEXT_ENVELOPE"
}
```

Use the actual `run_id` value from the verified envelope. Do not let the agent invent identities,
classifications, approval evidence, tool digests, or policy values.

Check the proposal against the same verified run:

```sh
python security_cartographer.py check-action \
  --action proposed-action.json \
  --policy ../cartographer-control/source-policy.json \
  --manifest ../cartographer-control/approved-baseline/security-manifest.json \
  --seal ../cartographer-control/approved-baseline/integrity-seal.json \
  --key-file ../cartographer-control/integrity.key \
  --context-envelope ../cartographer-control/verified-runs/RUN-001/context-envelope.json \
  --decision ../cartographer-control/decisions/RUN-001-action-001.json \
  --audit ../cartographer-control/audit/runtime-audit.jsonl
```

Only the restricted tool broker may translate an `ALLOWED` decision into execution. The broker must:

- execute exactly the approved type, target, side effect, and operation count;
- reject any difference between the decision and requested effect;
- expose only the permitted credential and object scope;
- return the result as untrusted Context; and
- record execution success or failure in external audit storage.

An allowed decision is not an instruction to run arbitrary agent-generated code.

### Combined guard command

The `guard` command combines fresh dependency verification with one action decision:

```sh
python security_cartographer.py guard ../agent-workspace \
  --policy ../cartographer-control/source-policy.json \
  --manifest ../cartographer-control/approved-baseline/security-manifest.json \
  --seal ../cartographer-control/approved-baseline/integrity-seal.json \
  --key-file ../cartographer-control/integrity.key \
  --action proposed-action.json \
  --output ../cartographer-control/verified-runs/GUARDED-001
```

Use `guard` when the action proposal is designed for the newly created guarded run. For an agent already
operating from `RUN-001`, use `check-action` with the `RUN-001` envelope so the action remains bound to
the same content the agent actually consumed.

## 10. Add human approval where required

If an intent contract requires human approval, first prepare the exact final action JSON. Then issue a
short-lived approval:

```sh
python security_cartographer.py issue-approval \
  --action proposed-action.json \
  --key-file ../cartographer-control/integrity.key \
  --approved-by authorized-reviewer \
  --ttl-seconds 300 \
  --output action-approval.json
```

Insert the returned approval object into the unchanged action proposal and run `check-action`.

Changing the action after approval invalidates the approval. In production, the approval command must be
placed behind separately authenticated human interaction; the `approved_by` label alone does not prove
that a person was present.

## 11. Secure agent-to-agent handoffs

If the workflow contains multiple agents:

1. register every agent in `trusted_agents`;
2. declare permitted sender-to-recipient paths;
3. bind each handoff to an approved intent and payload digest;
4. use short expirations; and
5. keep replay state outside agent control.

Seal a handoff:

```sh
python security_cartographer.py seal-handoff \
  --request handoff-request.json \
  --policy ../cartographer-control/source-policy.json \
  --manifest ../cartographer-control/approved-baseline/security-manifest.json \
  --seal ../cartographer-control/approved-baseline/integrity-seal.json \
  --key-file ../cartographer-control/integrity.key \
  --ttl-seconds 300 \
  --output sealed-handoff.json
```

Check and consume it once:

```sh
python security_cartographer.py check-handoff \
  --handoff sealed-handoff.json \
  --replay-cache ../cartographer-control/handoff-replay-cache.json \
  --policy ../cartographer-control/source-policy.json \
  --manifest ../cartographer-control/approved-baseline/security-manifest.json \
  --seal ../cartographer-control/approved-baseline/integrity-seal.json \
  --key-file ../cartographer-control/integrity.key \
  --decision ../cartographer-control/decisions/handoff-001.json
```

A valid handoff transfers bounded facts and task scope. It does not create new Instructions, permissions,
or tool authority.

## 12. Verify audit integrity

```sh
python security_cartographer.py verify-audit \
  --audit ../cartographer-control/audit/runtime-audit.jsonl \
  --key-file ../cartographer-control/integrity.key
```

The prototype detects modification, reordering, or interior deletion within the retained chain. Copy the
audit stream and latest chain head to centralized append-only storage because a local chain alone cannot
detect rollback or removal of its tail.

## 13. Fail-closed operating procedure

Stop the agent and prevent all consequential actions when:

- verification returns anything other than `0`;
- the envelope is missing, malformed, stale, or not in required ICM mode;
- a delivered file hash does not match the envelope;
- any required ICM layer is missing;
- a tool or schema is unregistered;
- the action does not match an intent contract;
- the action references a different `context_run_id`;
- approval is absent, expired, or digest-mismatched;
- a handoff is invalid, expired, unauthorized, or replayed;
- the integrity key, policy, manifest, or audit may have been exposed; or
- the agent can reach the mutable workspace or an unguarded execution path.

Do not automatically “fix” a failed verification by creating a new approval baseline. Quarantine the
changed bytes, determine whether the change was authorized, obtain accountable review, and only then
create a new baseline.

## 14. Acceptance test before production use

The deployment owner should demonstrate all of the following:

- [ ] A clean ICM workspace verifies successfully.
- [ ] The agent receives only the generated ICM bundle.
- [ ] The agent cannot read the source workspace.
- [ ] The agent cannot directly fetch a pinned website.
- [ ] A changed local Instruction blocks verification.
- [ ] A changed remote source is quarantined and blocks the run.
- [ ] Context attempting to import Instructions produces a Critical finding.
- [ ] Memory attempting to create a remote dependency is rejected.
- [ ] An unregistered tool is denied.
- [ ] A changed tool schema is denied.
- [ ] An action outside the intent, target, data class, side effect, or count is denied.
- [ ] A mismatched `context_run_id` is denied.
- [ ] A required approval cannot be reused for a changed action.
- [ ] A handoff replay is denied.
- [ ] The audit chain verifies and a tampered copy fails.
- [ ] Removing Cartographer from the path causes the orchestrator to stop, not continue.

Do not describe the deployment as protected until the bypass tests pass.

## 15. Production controls still required

Security Cartographer is one defense-in-depth component. A real deployment should also provide:

- read-only or content-addressed runtime storage;
- a sandbox with no ambient credentials;
- an enforcing outbound proxy;
- short-lived, task-specific credentials;
- workload identity and mutual authentication;
- object- and tenant-level authorization;
- sandboxed parsers for PDFs, Office documents, images, archives, and other opaque formats;
- centralized append-only audit and protected monotonic version state;
- rate limits, anomaly detection, emergency disablement, and incident response;
- authenticated human approval for consequential actions; and
- rollback and recovery testing.

## Deployment completion standard

The integration is complete only when this statement is true:

> The agent can consume only a verified, run-specific ICM bundle; only verified Instructions carry
> bounded workflow authority; Context and Memory remain data; and no consequential effect can occur
> without passing through the independent action boundary.

If the agent can still read the mutable workspace, refetch a verified website, call an unrestricted tool,
access credentials directly, or write persistent Memory without a broker, the deployment is not complete.
