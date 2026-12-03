
# SRE Runbook Library (Days 2–9)

## 1. Overview

This repository contains a centralized collection of SRE runbooks and operational reference documents created during Days 2–9 of the SRE Bootcamp.

The purpose of this repository is to provide a single location for troubleshooting procedures, incident investigation steps, operational commands, and recovery guidance.

This library also maintains an alert-to-runbook index to help engineers quickly identify the appropriate troubleshooting documentation.

## 2. Repository Structure

```text
Runbook-Repo/
│
├── README.md
│
├── A host that can't resolve names.pdf
├── Day 5- Alert Inventory (D1) from real data.pdf
├── Day4-Alert Quality Analysis.pdf
├── Day6-Runbook for systemd Unit Failed.pdf
├── Day9_Runbook_Jobs_Stuck_in_PEND (1).pdf
├── GitLab runner offline.pdf
├── LSF_Read_Only_Command_Cheat_Sheet (1).pdf
├── RUNBOOK.docx.pdf
├── Runbook_ LSF host unavail.pdf
├── Sunil.DAY6.pdf
└── Sunil.Day7.pdf
```

## 3. Runbook Index

The following table maps alert names from `alerts_week.csv` to their corresponding runbooks.

| Alert Name | Runbook / Document | Owner | Review Status |
|---|---|---|---|
| FilesystemFull | Pending identification | Linux/SRE Team | Pending Verification |
| LSFHostClosedFull | Pending identification | HPC Team | Pending Verification |
| GitLabRunnerOffline | GitLab runner offline.pdf | DevOps Team | Pending Review |
| JenkinsAgentOffline | Pending identification | DevOps Team | Pending Verification |
| LSFHostUnavail | Runbook_ LSF host unavail.pdf | HPC Team | Pending Review |
| LSFPendingJobsHigh | Day9_Runbook_Jobs_Stuck_in_PEND (1).pdf | HPC Team | Pending Review |
| FilesystemAlmostFull | Pending identification | Linux/SRE Team | Pending Verification |
| JenkinsDiskLow | Pending identification | DevOps Team | Pending Verification |
| NFSServerSlow | Pending identification | Linux/Storage Team | Pending Verification |
| HighLoad | Pending identification | Linux/SRE Team | Pending Verification |
| MemoryPressure | Pending identification | Linux/SRE Team | Pending Verification |
| JenkinsQueueBacklog | Pending identification | DevOps Team | Pending Verification |
| InstanceDown | Pending identification | Cloud/Infrastructure Team | Pending Verification |
| NodeClockSkew | Pending identification | Linux/SRE Team | Pending Verification |
| LicenseDenialsHigh | Pending identification | License/EDA Team | Pending Verification |
| TLSCertExpiringSoon | Pending identification | DevOps/Security Team | Pending Verification |
| SystemdUnitFailed | Day6-Runbook for systemd Unit Failed.pdf | Linux/SRE Team | Pending Review |
| LSFMbatchdRestart | Pending identification | HPC Team | Pending Verification |
| LicenseServerDown | Pending identification | License/EDA Team | Pending Verification |
| GitLabBackupFailed | Pending identification | DevOps Team | Pending Verification |

**Note:** Owner entries are proposed team responsibilities and should be confirmed. Pending Verification means the available document filenames have not yet established a matching runbook.

## 4. Existing Runbook Documents

The following runbook documents have been identified in the repository:

| Document | Description |
|---|---|
| A host that can't resolve names.pdf | Host DNS resolution troubleshooting |
| Day6-Runbook for systemd Unit Failed.pdf | Troubleshooting failed systemd services |
| Day9_Runbook_Jobs_Stuck_in_PEND (1).pdf | Troubleshooting LSF jobs stuck in PEND |
| GitLab runner offline.pdf | GitLab Runner connectivity and availability |
| Runbook_ LSF host unavail.pdf | Troubleshooting unavailable LSF hosts |

Additional documents requiring content review:

- RUNBOOK.docx.pdf
- Sunil.DAY6.pdf
- Sunil.Day7.pdf

## 5. Runbook Review Status

The following statuses are used:

- **Reviewed:** Runbook content has been checked and approved.
- **Pending Review:** A potential matching document has been identified, but its content and operational accuracy still need review.
- **Pending Verification:** No matching runbook has yet been confirmed.
- **Missing:** No corresponding runbook exists after checking all available documents.

## 6. Alerts Requiring Further Verification

The following alerts require additional document inspection before they can be classified as missing:

1. FilesystemFull
2. LSFHostClosedFull
3. JenkinsAgentOffline
4. FilesystemAlmostFull
5. JenkinsDiskLow
6. NFSServerSlow
7. HighLoad
8. MemoryPressure
9. JenkinsQueueBacklog
10. InstanceDown
11. NodeClockSkew
12. LicenseDenialsHigh
13. TLSCertExpiringSoon
14. LSFMbatchdRestart
15. LicenseServerDown
16. GitLabBackupFailed

These alerts will be marked as Missing only after all existing documents have been checked.

## 7. Coverage Summary

| Metric | Count |
|---|---:|
| Total unique alert names | 20 |
| Potential runbook mappings identified | 4 |
| Alerts requiring further verification | 16 |
| Confirmed missing runbooks | Not yet determined |

**Preliminary filename-based mapping coverage:**

4 / 20 × 100 = 20%

This is a preliminary figure, not the final verified runbook coverage.

Final coverage will be calculated after inspecting all documents and confirming the alert-to-runbook mappings.

## 8. Review and Maintenance

To maintain this repository:

1. Add new runbooks whenever a new alert troubleshooting procedure is created.
2. Update the README index whenever a runbook is added or modified.
3. Assign an owner to every runbook.
4. Review troubleshooting steps for accuracy.
5. Update the review status after validation.
6. Identify alerts without runbooks and prioritize documentation for them.

## 9. Conclusion

This repository provides a centralized location for SRE operational runbooks and reference documents.

The alert inventory contains 20 unique alert names. Four potential runbook mappings have been identified from the available filenames, while the remaining alerts require further verification.

The README serves as the central index for runbook ownership, review tracking, and alert coverage.

---

**Project:** SRE Bootcamp – D7 Runbook Library  
**Repository:** Runbook-Repo  
**Review Scope:** Days 2–9  
**Alert Inventory Source:** alerts_week.csv
