# Start Here

You do not need to install a programming project or connect an AI account to judge this entry.

1. Make sure Python 3.10 or later is installed.
2. On Windows, double-click `RUN_DEMO.bat`. On macOS/Linux, run `./run_demo.sh`.
3. Open `demo_output/02-blocked-change/map.html` when the demonstration finishes.
4. Read `ICM_ARCHITECTURE.md`, then inspect the `icm_backbone` section of
   `demo_output/01-verified-context/context-envelope.json`; despite its legacy filename, it describes the
   complete Instructions–Context–Memory runtime bundle.
5. Inspect `demo_output/05-agent-handoff.json` and run the 23-test suite if you want to verify the
   identity, replay, tool-drift, approval, and audit protections.

The demonstration creates a harmless website on the same computer, approves its original bulletin,
changes only that bulletin, and shows the resulting block. It does not access private information, send
anything over the internet, or execute the synthetic malicious instructions.

The submission's central claim is deliberately qualified: mandatory integration of the ICM boundary can
materially improve an existing agentic workflow's security, but it remains one layer of defense in depth.

For the contest explanation, read `SUBMISSION.md`. For implementation and command details, read
`README.md`. For the exact assumptions and limitations, read `THREAT_MODEL.md`. The adversarial review
and resulting repairs are documented in `RED_TEAM_HARDENING.md`. To deploy the project into an existing
ICM agentic workflow, follow `DEPLOYMENT_GUIDE.md` from beginning to end.
