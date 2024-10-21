

### Microsoft Exchange Online Transport Overview

## Introduction
Microsoft Exchange Online is a cloud-based email service that provides robust and secure email transport capabilities. This document highlights the key aspects of Exchange Online transport, including mail flow rules, centralized mail transport, and transport options in hybrid deployments.

## Mail Flow Rules (Transport Rules)
Mail flow rules, also known as transport rules, allow you to identify and take action on messages as they pass through your organization. These rules are similar to the Inbox rules in Outlook but are applied to messages in transit rather than after delivery. Key components of mail flow rules include:
- **Conditions**: Criteria that identify the messages to which the rule applies.
- **Exceptions**: Criteria that identify messages to which the rule should not apply.
- **Actions**: The actions to take on messages that match the conditions and do not match any exceptions.

For more detailed information, you can refer to the official Microsoft documentation on [[Mail flow rules in Exchange Online](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/mail-flow-rules)](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/mail-flow-rules).

## Centralized Mail Transport (CMT)
Centralized Mail Transport is a feature that allows you to route all mail from Exchange Online through your on-premises organization. This can be useful for scenarios where you have on-premises solutions for DLP, encryption, journaling, etc. However, it's important to understand the complexities and potential bandwidth implications of using CMT.

For a deep dive into CMT and Criteria Based Routing, you can check out the [[Microsoft Community Hub article](https://techcommunity.microsoft.com/t5/exchange-team-blog/demystifying-centralized-mail-transport-and-criteria-based/ba-p/2927777)](https://techcommunity.microsoft.com/t5/exchange-team-blog/demystifying-centralized-mail-transport-and-criteria-based/ba-p/2927777).

## Transport Options in Hybrid Deployments
In hybrid deployments, messages sent between recipients in either organization are authenticated, encrypted, and transferred using Transport Layer Security (TLS). These messages appear as "internal" to Exchange components such as transport rules, journaling, and anti-spam policies.

For more information, you can visit the official Microsoft documentation on [[Transport options in Exchange hybrid deployments](https://learn.microsoft.com/en-us/exchange/transport-options)](https://learn.microsoft.com/en-us/exchange/transport-options).

## Transport Agents
Transport agents are custom software components that can be installed on Exchange servers to process messages as they move through the transport pipeline. They can be used to implement custom transport behavior.

For more details, you can refer to the official Microsoft documentation on [[Transport agents in Exchange Server](https://learn.microsoft.com/en-us/exchange/mail-flow/transport-agents/transport-agents?view=exchserver-2019)](https://learn.microsoft.com/en-us/exchange/mail-flow/transport-agents/transport-agents?view=exchserver-2019).

## Mail Flow Best Practices
Microsoft provides a set of best practices for mail flow in Exchange Online, which includes testing mail flow, troubleshooting, and managing accepted domains.

For a comprehensive list of best practices, you can visit the official Microsoft documentation on [[Mail flow best practices for Exchange Online](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/mail-flow-best-practices)](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/mail-flow-best-practices).

