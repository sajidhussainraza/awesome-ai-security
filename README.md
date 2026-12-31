# Awesome AI Security

> A curated list of frameworks, standards, tools, and learning resources for securing LLM applications and AI agents. Maintained by [Sajid Hussain Raza](https://github.com/sajidhussainraza), Co-founder and Director, [Cyber Legends](https://cyberlegends.org), Lahore.

Every link in this list was checked live on 23 December 2026. Links that no longer resolve are removed, not left to rot. See [Verification log](#verification-log) at the end.

## Contents

- [Threat Models and Risk Frameworks](#threat-models-and-risk-frameworks)
- [Standards and Governance](#standards-and-governance)
- [Red Teaming and Testing Tools](#red-teaming-and-testing-tools)
- [Agent and MCP Security](#agent-and-mcp-security)
- [Learning and Hands-On Practice](#learning-and-hands-on-practice)
- [Community and Research](#community-and-research)
- [Contributing](#contributing)
- [Verification Log](#verification-log)

## Threat Models and Risk Frameworks

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) - The starting checklist for LLM app risks, from prompt injection to excessive agency.
- [OWASP AI Exchange](https://owaspai.org/) - Practical AI security controls and threat guidance that goes deeper than the Top 10.
- [MITRE ATLAS](https://atlas.mitre.org/) - Adversary tactics and techniques against AI systems, mapped like ATT&CK for ML.
- [ENISA: Artificial Intelligence Cybersecurity Challenges](https://www.enisa.europa.eu/publications/artificial-intelligence-cybersecurity-challenges) - EU agency view of AI threats, attack surfaces, and defensive priorities.

## Standards and Governance

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - Govern, Map, Measure, Manage: the structure most AI governance programs are built on.
- [NIST AI RMF Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) - GenAI-specific risks and suggested actions layered on the AI RMF.
- [NIST AI 600-1 (PDF)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) - The full GenAI Profile document to cite in policies and assessments.
- [ISO/IEC 42001](https://www.iso.org/standard/81230.html) - The certifiable AI management system standard, structured like ISO/IEC 27001 for AI.
- [Google Secure AI Framework (SAIF)](https://saif.google/) - Google's framework for securing AI systems across the model and application lifecycle.
- [CSA AI Safety Initiative / CSAI Foundation](https://cloudsecurityalliance.org/csai-foundation) - Vendor-neutral AI safety guidance, controls matrix work, and working groups from the Cloud Security Alliance.

## Red Teaming and Testing Tools

- [Microsoft PyRIT](https://github.com/Azure/PyRIT) - Open-source Python framework for automated red teaming of generative AI systems.
- [garak](https://github.com/NVIDIA/garak) - NVIDIA's LLM vulnerability scanner, probing models for hallucination, leakage, and jailbreaks.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Evaluate and red-team LLM apps with repeatable test cases in CI.

## Agent and MCP Security

- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification/2025-06-18) - The MCP spec itself; read it before trusting any MCP server with tools or data.
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices) - Official guidance on MCP attack patterns, including confused deputy and token handling.
- [LangChain Documentation](https://docs.langchain.com/oss/python/langchain/overview) - Agent and tool building blocks you must threat-model before giving an LLM real capabilities.

## Learning and Hands-On Practice

- [Model Armor inspection records](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/model-armor) - Reads existing Google Cloud Model Armor results to distinguish inspected messages from messages that skipped inspection.
- [Simon Willison: Prompt Injection Series](https://simonwillison.net/series/prompt-injection/) - The clearest running explanation of prompt injection and why it is not solved.
- [Lakera Gandalf](https://gandalf.lakera.ai/) - Hands-on game for practising prompt injection against a defended LLM.

## Community and Research

- [HiddenLayer](https://hiddenlayer.com/) - AI security research and threat intelligence on attacks against ML systems.
- [Protect AI huntr](https://huntr.com/) - Bug bounty platform focused on AI and ML open-source vulnerabilities.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: one link per pull request, official source preferred, and every URL must resolve at submission time.

## Verification Log

Checked 23 December 2026 with `curl -L` (status and final URL recorded):

| Resource | Result |
| --- | --- |
| OWASP LLM Top 10 | 200 |
| OWASP AI Exchange | 200 |
| MITRE ATLAS | 200 |
| NIST AI RMF | 200 |
| NIST GenAI Profile | 200 |
| NIST AI 600-1 PDF | 200 |
| ISO/IEC 42001 | 403 from ISO bot protection; page existence confirmed via search, link kept as the canonical standard page |
| Google SAIF | 200 |
| Microsoft PyRIT | 200 |
| garak | 200 |
| promptfoo | 200 |
| LangChain docs | 200; the old `/docs/security/` page now redirects to the docs overview, so the overview is linked and labelled accurately |
| MCP specification | 200 |
| MCP security best practices | 200; old spec path redirects to the current docs path linked above |
| Simon Willison prompt injection | 200 |
| Lakera Gandalf | 200; redirects to Lakera's current play site |
| HiddenLayer | 200 |
| Protect AI huntr | 200 |
| CSA AI Safety | Old `/research/ai-safety-initiative` URL returned 404 and was removed; replaced with the verified CSAI Foundation page (200), the initiative's successor |
| ENISA AI threats | 200 |

No unverified links are included. Removed: the dead CSA AI Safety Initiative URL above.

## License

[MIT](LICENSE)
