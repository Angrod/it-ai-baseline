# Weekly refresh: 2026-12-21

Review the changes below. To change a score, tag or note, edit `curation/overrides.yaml` in this PR; overrides beat Claude's first pass.

| Candidates | IT-relevant | Passed gate | Scored by Claude this run | Needs review |
|---|---|---|---|---|
| 1488 | 716 | 217 | 6 | 0 |

## IT Ops lens changes

- ⬆️ **glpi-project/glpi** entered at #7
- ⬆️ **prowler-cloud/prowler** entered at #15
- ⬇️ macadmins/nudge left the top 15
- ⬇️ cisofy/lynis left the top 15

## Scored by Claude this run

| Repo | Fit | Tags | Trust | Why for sysadmins |
|---|---|---|---|---|
| [fleetdm/fleet](https://github.com/fleetdm/fleet) | 3 | identity, endpoint, patching, security, automation | production | Open-source MDM and osquery-based device management for macOS, Windows, Linux, iOS and Android, covering software deployment, patching, CIS benchmark checks, vulnerability reporting and GitOps configuration. |
| [Bytedesk/bytedesk](https://github.com/Bytedesk/bytedesk) | 1 | helpdesk | pilot | Self-hosted omnichannel customer-service platform with ticketing, SLA tracking and a knowledge base; aimed at external customer support rather than internal IT, but could serve as an IT helpdesk. |
| [kamalyes/ransom-guard](https://github.com/kamalyes/ransom-guard) | 1 | endpoint, security | pilot | Standalone Rust anti-ransomware EDR for Windows/macOS with honeypot canaries, behavior rules, and auto-suspend. It has no central management or MDM integration, and it is a trial-licensed single-vendor tool, so its value for fleet security is limited. |
| [liuxiaomingskm/cloud-sec-auditor](https://github.com/liuxiaomingskm/cloud-sec-auditor) | 2 | security, network, automation | experimental | Audits Terraform plans and AWS/GCP/Azure CLI exports for public exposure (open security groups, public buckets, admin IAM policies) with CIS references and SARIF output for CI gating. |
| [SagarBiswas-MultiHAT/penetration-testing-roadmap](https://github.com/SagarBiswas-MultiHAT/penetration-testing-roadmap) | 1 | security | pilot | A pentest learning curriculum with lab guides, including Active Directory attack/defense and blue-team telemetry. It is useful for security upskilling but does not automate any admin task. |
| [V-T-V/reins](https://github.com/V-T-V/reins) | 2 | endpoint, security, network, automation, agent | pilot | Self-hosted RMM for Windows/Linux fleets: remote PowerShell, batch dispatch, file transfer and service control over outbound-only agents, with RBAC, audit chain and an MCP server for AI agents. |
