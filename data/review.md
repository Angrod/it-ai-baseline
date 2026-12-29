# Weekly refresh: 2026-12-29

Review the changes below. To change a score, tag or note, edit `curation/overrides.yaml` in this PR; overrides beat Claude's first pass.

| Candidates | IT-relevant | Passed gate | Scored by Claude this run | Needs review |
|---|---|---|---|---|
| 1659 | 727 | 230 | 20 | 0 |

## IT Ops lens changes

- ⬆️ **crowdsecurity/crowdsec** entered at #11
- ⬇️ prowler-cloud/prowler left the top 15

## Scored by Claude this run

| Repo | Fit | Tags | Trust | Why for sysadmins |
|---|---|---|---|---|
| [ASCIT31/Dark-Moon](https://github.com/ASCIT31/Dark-Moon) | 1 | security | production | Autonomous AI offensive pentesting framework for web/AD/cloud/K8s. Could help a security-minded admin test their own infrastructure, but it's an offensive red-team tool needing significant setup, expertise and caution. |
| [nimbra-mail/desktop](https://github.com/nimbra-mail/desktop) | 1 | saas | production | A desktop email client for Gmail, Microsoft 365, IMAP and JMAP. It is an end-user productivity app rather than an admin tool, though IT may need to evaluate it for OAuth app consent and supported-client policy. |
| [drduh/macOS-Security-and-Privacy-Guide](https://github.com/drduh/macOS-Security-and-Privacy-Guide) | 2 | endpoint, security | pilot | Reference guide for hardening individual macOS machines (FileVault, firewall, pf, Gatekeeper, SIP). Useful background for Mac admins writing baselines, but aimed at single users; it points orgs to NIST mSCP. |
| [2hjaito/davish](https://github.com/2hjaito/davish) | 2 | security, network, automation | pilot | Agentless SSH desktop for managing Linux servers: services, logs, Docker, cron, packages, nginx and disk over SSH, with a command log it can export as a script. Aimed at Linux server ops rather than identity, MDM or SaaS stacks. |
| [botpress/botpress](https://github.com/botpress/botpress) | 1 | helpdesk, agent | pilot | SDK and integrations for building AI support agents on Botpress Cloud, with connectors for Zendesk, Freshdesk, Slack and Teams. Aimed at customer support, but could underpin an internal IT helpdesk bot. |
| [kathaleenprahm/Sentinel-edr-lite](https://github.com/kathaleenprahm/Sentinel-edr-lite) | 0 | security | pilot | Claims to be a Python process-monitoring EDR for Windows, but the repo has no detected source language and pushes prebuilt MSI/PS1 release downloads. That pattern is common in malware lures, so treat it as untrusted. |
| [reconmap/reconmap](https://github.com/reconmap/reconmap) | 2 | security, automation, agent | production | Self-hosted pentest and vulnerability-scanning platform that runs Nmap, Nuclei, Trivy and others, consolidates findings and generates reports. Useful for in-house security teams, less so for core sysadmin work. |
| [wmcparla/dragoman](https://github.com/wmcparla/dragoman) | 2 | network, automation | pilot | Emulates UniFi switches so Cisco, MikroTik, OpenWrt and other switches can be adopted and monitored, with VLAN and port changes on some models, from a UniFi Network controller. |
| [Bestbow35/rackward](https://github.com/Bestbow35/rackward) | 2 | network, helpdesk | pilot | Self-hosted discovery tool that maps network topology to the switch port, tracks config changes, checks services, disks and backups, and alerts per root cause. It is aimed at homelabs but usable for small-office network inventory. |
| [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat) | 2 | endpoint, security, automation | pilot | PowerShell script that removes preinstalled Windows apps, disables telemetry/ads/Copilot, and configures settings; CLI, Sysprep mode and config export help standardize Windows images. |
| [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) | 2 | security, agent | pilot | Autonomous AI pentesting tool for web apps and REST/GraphQL APIs that exploits and proves vulnerabilities with PoCs; useful for security teams doing authorized app testing, also available as an MCP server. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | 1 | security | production | Scans LLMs and LLM-backed apps for prompt injection, jailbreaks and data leakage. Useful mainly if IT security is assessing internal chatbots or AI tools before rollout, not for day-to-day admin. |
| [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) | 1 | security, automation, agent | production | Policy enforcement and audit logging layer for AI agent tool calls. Useful if IT is putting guardrails around agents that touch admin systems, but it is a developer framework, not an admin tool. |
| [semaphoreui/semaphore](https://github.com/semaphoreui/semaphore) | 2 | network, automation | production | Self-hosted web UI and API for running and scheduling Ansible playbooks, Terraform/OpenTofu, PowerShell and Bash scripts with access control and failure notifications. Useful for centralizing IT runbooks. |
| [armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client) | 0 | network | pilot | Unofficial consumer VPN client that routes personal traffic through Mozilla's Firefox VPN servers. It does not manage corporate VPN, firewalls or endpoints, so it has no real use for IT administration. |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | 2 | identity, security | production | Self-hosted IAM server providing SSO via OIDC/SAML, user federation (LDAP/AD), MFA and user management. An alternative or broker for internal apps where Okta/Entra aren't used or don't fit. |
| [pulumi/pulumi](https://github.com/pulumi/pulumi) | 2 | network, automation | production | General IaC engine for codifying cloud infrastructure in TypeScript, Python, Go, or C#. Its registry includes providers for some IT platforms, such as Okta and Azure AD, but it is mainly aimed at cloud and DevOps work. |
| [chocolatey-community/chocolatey-packages](https://github.com/chocolatey-community/chocolatey-packages) | 2 | patching, automation | pilot | Source for community-maintained Chocolatey packages with auto-update scripts; useful as reference when packaging or internalizing Windows apps for software deployment. |
| [dexidp/dex](https://github.com/dexidp/dex) | 2 | identity, network | production | Federated OIDC provider that brokers logins from LDAP/AD, Entra ID, Google or GitHub to apps like Kubernetes and internal tools. Useful for adding SSO to apps lacking native IdP integration. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 0 | security, agent | pilot | A pre-submission scanner and playbook for iOS and Android app developers checking App Store and Google Play rejection risks. It does not cover identity, endpoint management or SaaS administration tasks. |
