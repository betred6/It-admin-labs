# IT Admin Labs — Betredawit Arega

Hands-on cloud and system administration labs, built step by step. Each lab now lives in its own repository — start anywhere, or follow them in order.

## The labs

| # | Lab | What it covers | Repo |
|---|-----|----------------|------|
| 1 | Active Directory | Windows Server 2025 domain controller on Azure: OUs, security groups, users, Group Policy | [lab1-active-directory](https://github.com/betred6/lab1-active-directory) |
| 2 | Wireshark & Network Analysis | Packet capture, TCP handshakes, DNS, display filters, cleartext HTTP | [lab2-wireshark](https://github.com/betred6/lab2-wireshark) |
| 3 | Splunk SIEM | Windows event log ingestion (1,990,392 events), dashboards, alerting | [lab3-splunk](https://github.com/betred6/lab3-splunk) |
| 4 | ServiceNow ITSM | Incidents, service catalogue, change approvals, reporting | [lab4-servicenow](https://github.com/betred6/lab4-servicenow) |
| 5 | Nessus Vulnerability Scanning | Credentialed scan, remediation, verification re-scan (22 → 5 findings) | [lab5-nessus](https://github.com/betred6/lab5-nessus) |
| 6 | NTFS File Server | Terraform-deployed DC + file server + client, NTFS permissions per security group | [ntfs-file-server](https://github.com/betred6/ntfs-file-server) |
| 7 | Azure RBAC | Role assignments at every scope, least-privilege design | [rbac-access-control](https://github.com/betred6/rbac-access-control) |
| 8 | Azure Update Manager | Automated weekly patching with maintenance windows | [azure-update-manager](https://github.com/betred6/azure-update-manager) |
| 9 | Terraform AD Domain Controller | Windows Server 2022 DC on Azure, auto-promoted via Custom Script Extension | [terraform-ad-dc](https://github.com/betred6/terraform-ad-dc) |

## How to use these

Every repo is self-contained: a step-by-step README, the code or configuration used, and screenshots or diagrams of the real results. Clone one, follow the README top to bottom, and you'll rebuild the same lab.

> This repository is the index. The lab folders here are the original copies; the per-lab repos above are the maintained versions.
