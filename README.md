# Security Cartographer ICM Module 3.0.1

This is the clean deployment package for adding Security Cartographer to an existing
Instructions–Context–Memory (ICM) agent.

It contains two coordinated parts:

```text
Security_Cartographer_ICM_v3.0.1/
├── instructions/      Merge into the existing agent's Instructions layer
├── context/           Merge into the existing agent's Context layer
├── memory/            Merge into the existing agent's Memory layer
├── control-plane/     Install and run this outside the agent-readable ICM
├── INSTALL.md         Deployment procedure
└── ICM_MODULE_MANIFEST.json
```

## Why the package has two parts

The three ICM folders tell the agent how to consume verified Instructions, treat Context and Memory as data,
produce strict action proposals, and fail closed.

The control plane performs the security work: mapping, sealing, verification, exact-hash bundle
materialization, quarantine, action decisions, approvals, handoff authentication, and audit chaining.

The policy, integrity key, approved manifest, verification process, and action gate must remain outside
the ICM. An agent cannot be allowed to rewrite the controls that determine its own authority.

## Start here

Follow `INSTALL.md`. After installation, complete
`control-plane/DEPLOYMENT_GUIDE.md` before production use.

## Clean-package statement

This package does not include the contest narrative, pantry demonstration, attack laboratory, fictional
data, generated demo output, or a preapproved policy. It contains only the reusable ICM package,
enforcement runtime, neutral templates, documentation, and self-contained smoke test.
