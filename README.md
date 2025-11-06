# entra-iam-iga-homelab
 Entra ID IAM / IGA Homelab

This project is a hands-on lab for building Identity & Access Management (IAM) and
Identity Governance & Administration (IGA) skills using Microsoft Entra ID.

## Goals
- Practice hybrid identity (On-prem AD + Entra ID)
- Automate Joiner / Mover / Leaver (JML) lifecycle
- Configure SSO, SCIM provisioning, and Identity Governance
- Use Graph API + PowerShell for automation
- Create audit and reporting dashboards

## Structure
| Folder | Description |
|---------|--------------|
| `docs/` | Architecture diagrams, flows, governance notes |
| `labs/` | Step-by-step exercises |
| `scripts/` | PowerShell + Python automation |
| `apps/` | Sample OIDC web apps |
| `config/` | JSON templates for Entra setup |
| `hr/` | Mock HR data and feed generator |

## Quick Start
1. Clone the repo  
   ```bash
   git clone https://github.com/thienrandy/entra-iam-iga-homelab.git
   cd entra-iam-iga-homelab
