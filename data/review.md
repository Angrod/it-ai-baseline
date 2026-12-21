# Weekly refresh: 2026-12-15

Review the changes below. To change a score, tag or note, edit `curation/overrides.yaml` in this PR; overrides beat Claude's first pass.

| Candidates | IT-relevant | Passed gate | Scored by Claude this run | Needs review |
|---|---|---|---|---|
| 1460 | 723 | 222 | 9 | 0 |

## IT Ops lens changes

- ⬆️ **macadmins/nudge** entered at #12
- ⬆️ **CISOfy/lynis** entered at #15
- ⬇️ crowdsecurity/crowdsec left the top 15
- ⬇️ prowler-cloud/prowler left the top 15

## Scored by Claude this run

| Repo | Fit | Tags | Trust | Why for sysadmins |
|---|---|---|---|---|
| [xxh/xxh](https://github.com/xxh/xxh) | 1 | automation | pilot | Carries your preferred shell, dotfiles and tools (including osquery) to remote Linux hosts over SSH without root, which is handy when troubleshooting servers interactively. |
| [nimbra-mail/desktop](https://github.com/nimbra-mail/desktop) | 0 | saas | pilot | A personal desktop email client for Gmail, Microsoft 365 and IMAP/JMAP. It is an end-user productivity app, not a tool for administering tenants, devices or users. |
| [kesslernity/awesome-copilot-studio-agents](https://github.com/kesslernity/awesome-copilot-studio-agents) | 1 | saas, agent | experimental | Prompt instruction sets for M365 Copilot declarative agents, mostly end-user writing and business roles. Useful to M365 admins as sample agents when piloting Copilot, but they automate no admin task. |
| [VoltiusApp/voltius](https://github.com/VoltiusApp/voltius) | 2 | security, network, automation, agent | production | Cross-platform SSH/SFTP/RDP/VNC client with encrypted vault, team credential sharing, jump hosts and MDM-pushable policy for day-to-day remote server and desktop administration. |
| [borgbase/vykar](https://github.com/borgbase/vykar) | 1 | security, network | pilot | Encrypted, deduplicated file backup tool for servers and workstations with scheduling, retention and append-only storage. It is explicitly not production-ready yet, so treat it as a tool to evaluate alongside Restic or Borg. |
| [cloudposse/terraform-aws-iam-s3-user](https://github.com/cloudposse/terraform-aws-iam-s3-user) | 1 | identity, automation | pilot | Terraform module that creates an AWS IAM user with an inline S3 policy and an optional access key stored in SSM, for CI/CD or external systems that need bucket access. Cloud-infra focused, not core IT admin. |
| [safing/portmaster](https://github.com/safing/portmaster) | 1 | security, network | pilot | Desktop application firewall for Windows/Linux with per-app network rules, secure DNS and connection monitoring; aimed at individual privacy, with no documented fleet management, so it is mainly useful for testing or investigating single hosts. |
| [pocket-id/pocket-id](https://github.com/pocket-id/pocket-id) | 2 | identity, security | production | Self-hosted, passkey-only OIDC/OAuth2 identity provider that offers a simpler alternative to Keycloak for SSO into internal or self-hosted apps. It is useful for small orgs or labs, and is not a replacement for Okta or Entra ID. |
| [Cloud-Architekt/EntraOps](https://github.com/Cloud-Architekt/EntraOps) | 3 | identity, endpoint, security, automation, agent | pilot | PowerShell module that inventories and classifies privileged role assignments across Entra ID, Intune, Defender XDR, Graph app roles and Azure RBAC by EAM tier, tracks them as code and feeds Sentinel for privilege reviews. |
