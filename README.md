# Hossein Zafari

**AI security engineering · Cloud security · Security architecture**

I build controls for the point where an AI system turns a suggestion into an action. Can the agent use this tool on behalf of this user, for this tenant, right now? What evidence will an incident responder have afterwards?

## Start with [AgentShield](https://github.com/HoZafari/AgentShield)

Consider an agent asked to summarise a customer record. Reading the record and sending it to someone else require separate permissions. AgentShield explores how to enforce that distinction at the execution boundary, even when the model proposes an unexpected action.

[Try the seven synthetic scenarios](https://hozafari.github.io/AgentShield/) · [Inspect the RC1 release and checksums](https://github.com/HoZafari/AgentShield/releases/tag/v0.4.0-rc.1) · [Browse milestones](https://github.com/HoZafari/AgentShield/milestones)

## Explore the security controls

| Engineering question | Project |
| --- | --- |
| Which documents may enter the model’s context? | [RAGShield](https://github.com/HoZafari/RAGShield) — retrieval authorisation and tenant isolation |
| Can we trust the tools an agent discovers? | [MCP-Guardian](https://github.com/HoZafari/MCP-Guardian) — manifest validation and tool provenance |
| Which incident response actions need human approval? | [SentinelOps-AI](https://github.com/HoZafari/SentinelOps-AI) — triage and response workflows |
| Which cloud misconfigurations should we fix first? | [CloudSentinel-AI](https://github.com/HoZafari/CloudSentinel-AI) — cloud and infrastructure-as-code assessment |

I welcome reproducible test cases using synthetic data. For sensitive findings, please follow the relevant repository’s security policy and keep details out of public issues.
