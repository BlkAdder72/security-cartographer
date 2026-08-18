# Security References

Security Cartographer's threat model and defense-in-depth design are grounded in the following public,
authoritative materials. Links were last checked on August 18, 2026.

The sources do not prescribe the project's folder names. Security Cartographer operationalizes their
shared themes through its ICM backbone: Instructions isolate bounded authority; Context contains
retrieved and tool-supplied data; Memory contains persistent state without instruction authority; and an
external deterministic gate limits what effects may follow. This mapping is the project's design
interpretation, not a claim that any source endorses or certifies the implementation.

1. **NIST, _Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations_
   (NIST AI 100-2e2025).** NIST describes indirect prompt injection as resource control over documents,
   webpages, and other material ingested into a model at runtime. It also explains that hostile context can
   hijack an agent into attacker-specified actions.  
   https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf

2. **OWASP GenAI Security Project, _LLM01:2025 Prompt Injection_.** OWASP identifies websites and files as
   indirect prompt-injection sources and recommends deterministic validation, least privilege, and human
   approval for high-risk actions. It cautions that no single prompt-level measure is foolproof.  
   https://genai.owasp.org/llmrisk/llm01-prompt-injection/

3. **Anthropic, _How we contain Claude across products_ (May 25, 2026).** This engineering discussion
   distinguishes auditable local dependencies from remote resources that can change after approval. It
   also identifies tool output and persistent agent-readable files as prompt-injection surfaces.  
   https://www.anthropic.com/engineering/how-we-contain-claude

4. **Anthropic, _How we built Claude Code auto mode: a safer way to skip permissions_ (March 25, 2026).**
   The described action monitor evaluates the user's request and executable action without allowing
   contaminated tool output to justify the action. Security Cartographer follows the same structural idea
   in simplified, deterministic form.  
   https://www.anthropic.com/engineering/claude-code-auto-mode

5. **OWASP GenAI Security Project, _Top 10 for Agentic Applications for 2026_.** This framework treats
   agent security as an operational system problem spanning autonomous planning, tools, identity,
   memory, and multi-step actions.  
   https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/

6. **NIST, _SP 800-228A Initial Public Draft: Guidelines for the Secure Deployment of RESTful Web APIs_
   (May 2026).** Section 4.7 describes the confused-deputy and indirect-prompt-injection risks that arise
   when an agent makes a valid authenticated API request because hostile natural language manipulated it.  
   https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-228A.ipd.pdf

7. **OpenAI, _Designing AI agents to resist prompt injection_ (March 11, 2026).** This source frames the
   problem as source-to-sink social engineering and emphasizes limiting the impact of successful
   manipulation rather than relying only on malicious-string classification.  
   https://openai.com/index/designing-agents-to-resist-prompt-injection/

8. **OpenAI API Documentation, _Safety in building agents_.** The guidance recommends keeping untrusted
   data out of high-authority instruction channels, constraining inter-node data with structured outputs,
   and retaining tool approvals.  
   https://developers.openai.com/api/docs/guides/agent-builder-safety

9. **Google Cloud, _AI security and safety for MCP servers_ (last updated August 11, 2026).** Google
   recommends distinct agent identities, least privilege, separation of data from instructions, tenant
   isolation, input/output screening, specific tool allowlists, periodic tool review, and denial of
   read-write production access. It expressly identifies dynamic tools and insecure tool chaining as
   risks. Security Cartographer adds a sealed agent registry, tool-schema fingerprints, and chain-depth
   limits in response.  
   https://docs.cloud.google.com/mcp/ai-security-safety

10. **Google Cloud, _Envoy: A future-ready foundation for agentic AI networking_ (April 3, 2026).** This
    architecture treats the network as a protocol-aware policy boundary, keeps user credentials out of
    the agent, and authorizes MCP calls using agent identity, method, and exact tool name. It supports the
    project's reasoning-blind authorization boundary and the requirement for an external production
    gateway.  
    https://cloud.google.com/blog/products/networking/the-case-for-envoy-networking-in-the-agentic-ai-era

11. **Australian Signals Directorate's ACSC, CISA, NSA, Canadian Centre for Cyber Security, NCSC-NZ,
    and NCSC-UK, _Careful adoption of agentic AI services_ (May 1, 2026).** The joint guidance recommends
    distinct cryptographically anchored agent principals, authenticated inter-agent calls, trusted
    registries, per-invocation authorization, replay resistance, unified audit logs, fail-safe defaults,
    rollback, progressive deployment, and human control points. The project implements a contest-scale
    subset: sealed identities, authenticated single-use handoffs, strict action schemas, and authenticated
    audit chaining.  
    https://www.cyber.gov.au/business-government/secure-design/artificial-intelligence/careful-adoption-of-agentic-ai-services

12. **NIST NCCoE, _Accelerating the Adoption of Software and AI Agent Identity and Authorization_
    concept paper (February 5, 2026, draft).** NIST frames identification, authorization, auditing,
    non-repudiation, and prompt-injection controls as linked requirements for agent deployments. The
    document is a concept paper, not a final mandatory standard.  
    https://www.nccoe.nist.gov/publications/other/accelerating-adoption-software-and-ai-agent-identity-and-authorization-concept

13. **UK National Cyber Security Centre, _Prompt injection is not SQL injection (it may be worse)_
    (December 8, 2025).** NCSC cautions that current models do not enforce a reliable internal boundary
    between instructions and data and that design should reduce likelihood and impact rather than promise
    perfect detection. This supports keeping deterministic capability containment outside the model.  
    https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection

These references support the threat model and architecture; they do not endorse or certify this contest
entry.
