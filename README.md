# Hossein Zafari

**AI security engineering · Cloud security · Security architecture**

I build controls for the point where an AI system turns a suggestion into an action. Can the agent use this tool on behalf of this user, for this tenant, right now? What evidence will an incident responder have afterwards?

## [AgentShield](https://github.com/HoZafari/AgentShield)

Consider an agent asked to summarise a customer record. Reading the record and sending it to someone else are different acts. AgentShield enforces that difference at the tool boundary, even after the model has been talked into something it should not do.

It labels every tool result with confidentiality, integrity and tenant, and checks those labels before any call that sends data out or changes something. On real open models, undefended agents emailed a customer's IBAN to an attacker, deleted a finance folder and paid 4,800 EUR to the wrong account after reading injected text. A pattern filter stopped 1 of those 9 actions. Flow control stopped all 9. In the larger scripted benchmark, the pattern filter let 14 of 19 attacks through and flow control let none run without a human approving that exact call.

Two results I think are worth a look. When the agent itself is the attacker (a hidden goal in its own system prompt, clean data, an ordinary request), data-flow rules alone are not enough: the agent paid an attacker from a clean session. A separate rule, a mandate derived from the user's request, is what stops that, and it did. And run as a defence inside [AgentDojo](https://github.com/ethz-spylab/agentdojo), the public prompt-injection benchmark, it takes the banking attack from 12.5% to 0% with utility unchanged. It only takes slack from 29.5% to 17%, and that gap is documented rather than hidden: the policy models who chose an action's target, not yet how sensitive the data is.

[Read the method and limits](https://github.com/HoZafari/AgentShield/blob/main/docs/FLOW_CONTROL.md) · [AgentDojo results](https://github.com/HoZafari/AgentShield/blob/main/docs/AGENTDOJO.md) · [Memory poisoning](https://github.com/HoZafari/AgentShield/blob/main/docs/MEMORY_POISONING.md) · [How it was built, step by step](https://github.com/HoZafari/AgentShield/blob/main/docs/JOURNAL.md) · [Try the offline browser lab](https://hozafari.github.io/AgentShield/) · [Formal models](https://github.com/HoZafari/AgentShield/tree/main/formal)

## Engineering questions it covers

| Question | Module |
| --- | --- |
| May this data reach this tool, given where it came from? | [`agentshield.flow`](https://github.com/HoZafari/AgentShield/tree/main/src/agentshield/flow) |
| Is this the exact call a human approved, and has it already run? | [`agentshield.proof`](https://github.com/HoZafari/AgentShield/blob/main/src/agentshield/proof.py) |
| Which documents may enter the model's context? | [`agentshield.rag`](https://github.com/HoZafari/AgentShield/tree/main/src/agentshield/rag) |
| Can we trust the tools an MCP server advertises? | [`agentshield.mcp`](https://github.com/HoZafari/AgentShield/tree/main/src/agentshield/mcp) |
| Which incident response actions need human approval? | [`agentshield.integrations.soc`](https://github.com/HoZafari/AgentShield/tree/main/src/agentshield/integrations/soc) |
| Is this infrastructure change safe to apply? | [`agentshield.integrations.terraform`](https://github.com/HoZafari/AgentShield/tree/main/src/agentshield/integrations/terraform) |

I welcome reproducible test cases using synthetic data. For sensitive findings, please follow the repository's security policy and keep details out of public issues.
