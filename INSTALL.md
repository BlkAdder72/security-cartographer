# Add Security Cartographer to an Existing ICM Agent

## Result

After installation, the existing agent retains its normal ICM structure and gains a namespaced
Security Cartographer module:

```text
EXISTING_AGENT_ICM/
├── instructions/
│   └── security-cartographer/
│       └── BOUNDARY.md
├── context/
│   └── security-cartographer/
│       ├── ACTION_PROPOSAL_SCHEMA.json
│       └── INTEGRATION_CONTRACT.md
└── memory/
    └── security-cartographer/
        └── state.json
```

The executable remains in a separate control plane.

## Prerequisites

- Python 3.10 or later
- An existing ICM agent with `instructions/`, `context/`, and `memory/`
- Access to change the agent's startup and tool-execution orchestration
- A separate control directory that the agent cannot modify
- A staging environment without production credentials

## 1. Back up the existing ICM

Create a recoverable copy of the existing ICM before merging the overlay. Review any existing files that
already use the name `security-cartographer`. Do not overwrite an existing component with the same name
without reconciling it.

## 2. Merge the ICM package

Copy the three namespaced `security-cartographer` directories into the matching layers of the existing
ICM.

### Windows PowerShell

From the extracted package directory:

```powershell
$AgentICM = "C:\path\to\existing-agent-icm"
Copy-Item ".\instructions\security-cartographer" "$AgentICM\instructions\" -Recurse
Copy-Item ".\context\security-cartographer" "$AgentICM\context\" -Recurse
Copy-Item ".\memory\security-cartographer" "$AgentICM\memory\" -Recurse
```

### macOS or Linux

```sh
AGENT_ICM="/path/to/existing-agent-icm"
cp -R instructions/security-cartographer "$AGENT_ICM/instructions/"
cp -R context/security-cartographer "$AGENT_ICM/context/"
cp -R memory/security-cartographer "$AGENT_ICM/memory/"
```

Confirm that the three files/directories shown in the Result section are present.

## 3. Install the control plane outside the ICM

Do not install the control plane inside `EXISTING_AGENT_ICM`.

### Windows PowerShell

```powershell
Set-Location .\control-plane
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --no-deps .
.\.venv\Scripts\security-cartographer.exe --version
```

### macOS or Linux

```sh
cd control-plane
python3 -m venv .venv
./.venv/bin/python -m pip install --no-deps .
./.venv/bin/security-cartographer --version
```

Expected version: `3.0.1`.

Keep the virtual environment outside the mapped ICM workspace.

## 4. Create the protected control directory

Use a structure similar to:

```text
cartographer-control/
├── source-policy.json
├── integrity.key
├── approved-baseline/
├── verified-runs/
├── proposals/
├── decisions/
└── audit/
```

The agent must not be able to read the integrity key or modify this directory.

Copy `control-plane/templates/source-policy.template.json` to
`cartographer-control/source-policy.json`. Replace every placeholder with the real agent identity,
permitted intent, target, tool, and source boundary. Keep `"icm_mode": "required"`.

## 5. Map the combined ICM

```sh
security-cartographer scan EXISTING_AGENT_ICM --policy CONTROL/source-policy.json --output CONTROL/preflight
```

Open `CONTROL/preflight/map.html`. Resolve unacceptable Critical and High findings before proceeding.
The newly added Instructions, Context schema, and Memory state are now part of the mapped body of work.

## 6. Create and approve the baseline

```sh
security-cartographer init-key --key-file CONTROL/integrity.key
security-cartographer approve EXISTING_AGENT_ICM --policy CONTROL/source-policy.json --key-file CONTROL/integrity.key --output CONTROL/approved-baseline
```

Never automatically use `--reviewed` and never automatically replace a failed baseline.

## 7. Connect the existing agent orchestrator

Import the adapter from the installed control plane:

```python
from icm_runtime_adapter import CartographerRuntime, IntegrationError

runtime = CartographerRuntime(
    policy="CONTROL/source-policy.json",
    manifest="CONTROL/approved-baseline/security-manifest.json",
    seal="CONTROL/approved-baseline/integrity-seal.json",
    key_file="CONTROL/integrity.key",
)

try:
    verified = runtime.verify(
        workspace="EXISTING_AGENT_ICM",
        output_dir="CONTROL/verified-runs/run-001",
    )
except IntegrationError:
    # Do not start the agent.
    raise

# Supply only these verified layer roots to the agent:
agent_instruction_root = verified.instructions
agent_context_root = verified.context
agent_memory_root = verified.memory
```

The orchestrator must deny access to the original mutable ICM after verification. It must also prevent a
second live retrieval of pinned sources.

## 8. Connect the action gate

The agent produces an action proposal conforming to the supplied Context schema. The orchestrator inserts
the actual `verified.run_id` and submits the proposal:

```python
decision = runtime.check_action(
    verified,
    action="CONTROL/proposals/action-001.json",
    decision="CONTROL/decisions/action-001.json",
    audit="CONTROL/audit/runtime-audit.jsonl",
)

if not decision["allowed"]:
    raise RuntimeError(decision["reason"])

# A separate restricted tool broker may now execute only the exact allowed effect.
```

The model must not hold unrestricted tool credentials or execute its own proposal directly.

## 9. Run the clean smoke test

From `control-plane/`:

```sh
python -m unittest discover -s tests -v
```

The test uses a temporary clean ICM workspace, does not use the contest demo, and does not contact the
internet.

## 10. Complete deployment acceptance

Follow `control-plane/DEPLOYMENT_GUIDE.md`, especially its fail-closed procedure and acceptance checklist.
The installation is not complete until bypass testing confirms that the agent cannot:

- read the mutable source ICM;
- refetch pinned external content;
- call unrestricted tools;
- obtain control-plane credentials;
- modify its own policy or approval evidence;
- write persistent Memory without a broker; or
- continue after Cartographer fails.
