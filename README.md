# SRE Runbook Library

## 1. Overview

This repository consolidates SRE runbooks and supporting documents from Bootcamp Days 2–9.

The purpose of this repository is to:

- Maintain a central collection of operational runbooks.
- Map alertnames to their corresponding runbooks.
- Identify alerts that do not have completed runbooks.
- Record the responsible owner for each alert.
- Track author, source day, and review status.
- Calculate runbook coverage by alertname and alert volume.

**Important:** Files in `missing-runbooks/` are empty Markdown placeholders. They are not completed operational runbooks and are not counted as covered alerts.

---

## 2. Repository Structure

```text
Runbook Collection/
│
├── README.md
│
├── runbooks/
│   ├── FilesystemFull.pdf
│   ├── GitLabRunnerOffline.pdf
│   ├── InstanceDown.pdf
│   ├── JenkinsAgentOffline.pdf
│   ├── LSFHostUnavail.pdf
│   ├── LSFPendingJobsHigh.pdf
│   └── SystemdUnitFailed.pdf
│
├── missing-runbooks/
│   ├── HighLoad.md
│   ├── LSFHostClosedFull.md
│   ├── MemoryPressure.md
│   ├── LicenseDenialsHigh.md
│   ├── JenkinsDiskLow.md
│   ├── NFSServerSlow.md
│   ├── JenkinsQueueBacklog.md
│   ├── NodeClockSkew.md
│   ├── TLSCertExpiringSoon.md
│   ├── LSFMbatchdRestart.md
│   ├── LicenseServerDown.md
│   └── GitLabBackupFailed.md
│
└── reference/
    ├── Day 5- Alert Inventory (D1) from real data.pdf
    ├── Day4-Alert Quality Analysis.pdf
    ├── LSF_Read_Only_Command_Cheat_Sheet (1).pdf
    └── Git Error Catalog
```

---

## 3. Alertname-to-Runbook Index

The following index maps all 20 alertnames from `alerts_week.csv` to their corresponding runbooks or missing-runbook placeholders.

| Alertname | Runbook | Owner | Author | Source Day | Review Status |
|---|---|---|---|---|---|
| FilesystemFull | [FilesystemFull.pdf](runbooks/FilesystemFull.pdf) | IT ops | Atharv | Day 6 | Approved |
| FilesystemAlmostFull | [FilesystemFull.pdf](runbooks/FilesystemFull.pdf) | IT ops | Atharv | Day 6 | Approved |
| GitLabRunnerOffline | [GitLabRunnerOffline.pdf](runbooks/GitLabRunnerOffline.pdf) | DevInfra | Raviraj | Day & | Approved |
| JenkinsAgentOffline | [JenkinsAgentOffline.pdf](runbooks/JenkinsAgentOffline.pdf) | DevInfra | Tushar | day 7 | Approved |
| LSFHostUnavail | [LSFHostUnavail.pdf](runbooks/LSFHostUnavail.pdf) | HPC on-call | Raviraj | Day 9 | Approved |
| LSFPendingJobsHigh | [LSFPendingJobsHigh.pdf](runbooks/LSFPendingJobsHigh.pdf) | HPC on-call | Tushar | Day 9 | Approved |
| InstanceDown | [InstanceDown.pdf](runbooks/InstanceDown.pdf) | IT ops | Sunil | Day 6 | Approved |
| SystemdUnitFailed | [SystemdUnitFailed.pdf](runbooks/SystemdUnitFailed.pdf) | IT ops | Disha | Day 6 | Approved |
| HighLoad | [HighLoad.md](missing-runbooks/HighLoad.md) | IT ops | X | NA | Missing |
| LSFHostClosedFull | [LSFHostClosedFull.md](missing-runbooks/LSFHostClosedFull.md) | HPC on-call | X | NA | Missing |
| MemoryPressure | [MemoryPressure.md](missing-runbooks/MemoryPressure.md) | IT ops | X | NA | Missing |
| LicenseDenialsHigh | [LicenseDenialsHigh.md](missing-runbooks/LicenseDenialsHigh.md) | EDA tools owner | X | To NA | Missing |
| JenkinsDiskLow | [JenkinsDiskLow.md](missing-runbooks/JenkinsDiskLow.md) | DevInfra | X | NA | Missing |
| NFSServerSlow | [NFSServerSlow.md](missing-runbooks/NFSServerSlow.md) | Storage owner | X | NA | Missing |
| JenkinsQueueBacklog | [JenkinsQueueBacklog.md](missing-runbooks/JenkinsQueueBacklog.md) | DevInfra | X | NA | Missing |
| NodeClockSkew | [NodeClockSkew.md](missing-runbooks/NodeClockSkew.md) | IT ops | X | NA | Missing |
| TLSCertExpiringSoon | [TLSCertExpiringSoon.md](missing-runbooks/TLSCertExpiringSoon.md) | Certificate owner  | X | NA | Missing |
| LSFMbatchdRestart | [LSFMbatchdRestart.md](missing-runbooks/LSFMbatchdRestart.md) | HPC on-call | X | NA | Missing |
| LicenseServerDown | [LicenseServerDown.md](missing-runbooks/LicenseServerDown.md) | EDA tools owner | X | NA | Missing |
| GitLabBackupFailed | [GitLabBackupFailed.md](missing-runbooks/GitLabBackupFailed.md) | DevInfra | X | NA | Missing |

**Notes:**

- `FilesystemFull.pdf` is mapped to both `FilesystemFull` and `FilesystemAlmostFull`.
- The author field is currently set to `X` and will be updated with the actual author.
- Source days marked `To confirm` must be checked against the original documents.
- Review status refers to individual runbook review, not just bootcamp assignment approval.
- Owner assignments are based on the system ownership information in `escalation_contacts.csv`. Filesystem and certificate ownership should be confirmed against the affected system.

---

## 4. Runbook Coverage Summary

Based on the reviewer-provided alert inventory and coverage figures:

| Metric | Result |
|---|---:|
| Total unique alertnames | 20 |
| Alertnames with existing runbooks | 8 |
| Alertnames without completed runbooks | 12 |
| Alertname coverage | 40% |
| Total alert events | 358 |
| Alert events covered by existing runbooks | 157 |
| Alert events without runbook coverage | 201 |
| Alert-volume coverage | 44% |

### Coverage Calculations

**Alertname Coverage**

8 / 20 × 100 = 40%

**Alert-Volume Coverage**

157 / 358 × 100 = 43.85%

Rounded coverage = 44%

### Coverage Status

- Existing runbook coverage: 8 of 20 alertnames.
- Missing runbook coverage: 12 of 20 alertnames.
- Current alertname coverage: 40%.
- Current alert-volume coverage: 44%.

---

## 5. Alertnames Without Completed Runbooks

The following 12 alertnames do not currently have completed operational runbooks.

Empty Markdown placeholder files have been created under `missing-runbooks/` to track these gaps.

| Alertname | Alert Count | File | Status |
|---|---:|---|---|
| HighLoad | 71 | [HighLoad.md](missing-runbooks/HighLoad.md) | Likely Operation |
| LSFHostClosedFull | 36 | [LSFHostClosedFull.md](missing-runbooks/LSFHostClosedFull.md) | Likely Operation |
| MemoryPressure | 25 | [MemoryPressure.md](missing-runbooks/MemoryPressure.md) | Likely Operation |
| LicenseDenialsHigh | 17 | [LicenseDenialsHigh.md](missing-runbooks/LicenseDenialsHigh.md) | Likely Operation |
| JenkinsDiskLow | Not individually extracted | [JenkinsDiskLow.md](missing-runbooks/JenkinsDiskLow.md) | Missing |
| NFSServerSlow | Not individually extracted | [NFSServerSlow.md](missing-runbooks/NFSServerSlow.md) | Missing |
| JenkinsQueueBacklog | Not individually extracted | [JenkinsQueueBacklog.md](missing-runbooks/JenkinsQueueBacklog.md) | Missing |
| NodeClockSkew | Not individually extracted | [NodeClockSkew.md](missing-runbooks/NodeClockSkew.md) | Missing |
| TLSCertExpiringSoon | Not individually extracted | [TLSCertExpiringSoon.md](missing-runbooks/TLSCertExpiringSoon.md) | Missing |
| LSFMbatchdRestart | Not individually extracted | [LSFMbatchdRestart.md](missing-runbooks/LSFMbatchdRestart.md) | Missing |
| LicenseServerDown | Not individually extracted | [LicenseServerDown.md](missing-runbooks/LicenseServerDown.md) | Missing |
| GitLabBackupFailed | Not individually extracted | [GitLabBackupFailed.md](missing-runbooks/GitLabBackupFailed.md) | Missing |

The first four missing alertnames account for 149 events.

The remaining eight missing alertnames account for 52 events combined.

Individual counts for those eight alerts must be verified against `alerts_week.csv`.

**Important:** Placeholder files do not count as completed runbooks. Coverage will increase only after operational instructions are added and reviewed.

---

## 6. Escalation Ownership and Contact Information

Ownership information is based on `escalation_contacts.csv`.

| System | Owner Role | Contact Route | Support Hours |
|---|---|---|---|
| LSF cluster | HPC on-call | @hpc-oncall in Slack, then phone bridge | 24x7 |
| NFS file servers | Storage owner | @storage-oncall, ticket queue STOR | 24x7 for SEV1/2 |
| Licence servers | EDA tools owner | @eda-tools, ticket queue EDA | US business hours; SEV1 phone |
| GitLab | DevInfra | @devinfra, ticket queue DEVINF | US business hours |
| Jenkins | DevInfra | @devinfra | US business hours |
| Monitoring stack | IT ops | @it-ops | 24x7 |
| Build hosts (OS) | IT ops | @it-ops | 24x7 |

---

## 7. Bootcamp Assignment Sign-off Summary

Based on the bootcamp sign-off screenshot dated 4 December 2026:

| Bootcamp Day | Assignment Status |
|---|---|
| Day 1 | Approved |
| Day 2 | Approved |
| Day 3 | Approved |
| Day 4 | Approved |
| Day 5 | Approved |
| Day 6 | Approved |
| Day 7 | Approved |
| Day 8 | Approved |
| Day 9 | Approved |
| Day 10 | pending |

**Summary:**

- Days 1–9 are approved at assignment level.
- Day 10 is marked for Pending.

---

## 8. Review Status Definitions

| Status | Meaning |
|---|---|
| Approved | Individual runbook explicitly approved by the reviewer |
| Sent back | Individual runbook returned for correction |
| Missing | No completed runbook is currently available |
| Placeholder | Empty Markdown file created to track a missing runbook |

---

## 9. Supporting Reference Documents

The following supporting documents are maintained separately from operational runbooks.

| Document | Purpose |
|---|---|
| Day 5 - Alert Inventory | Alert inventory reference |
| Day 4 - Alert Quality Analysis | Alert quality analysis reference |
| LSF Read-Only Command Cheat Sheet | LSF command reference |
| Git Error Catalog | Git troubleshooting reference |

---

## 10. Repository Maintenance

The following maintenance activities should be followed:

1. Add a new runbook when an alert requires operational instructions.
2. Use the alertname as the runbook filename.
3. Update the alertname-to-runbook index whenever a runbook is added or renamed.
4. Record the actual author and source bootcamp day.
5. Update individual review status after reviewer feedback.
6. Replace missing-runbook placeholders with completed operational runbooks.
7. Verify escalation ownership and contact information periodically.
8. Recalculate alertname and alert-volume coverage whenever runbook coverage changes.
9. Keep supporting documents separate from operational runbooks.

---


**End of README**
