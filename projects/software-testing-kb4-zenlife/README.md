# Software Testing Group Project: Kb4 and ZenLife

**Team:** DevSphere Inc.  
**Module:** Software Testing (SWT21B1)  
**Institution:** University of Johannesburg  
**Reporting period:** October–November 2026

## Project overview

This collaborative academic project documents the planning, design, execution and closure of software testing activities for two Android applications:

- **Kb4 – Security Detonation Chamber:** shared-content scanning, URL handling, Safe Browsing verdicts, scan history and row interactions.
- **ZenLife – Wellbeing and Digital-Boundaries Tracker:** wellbeing/activity tracking, hydration, progress calculations, cooldown behaviour, alarms, dialogs and Android application behaviour.

The work covers test planning, requirements traceability, black-box test design, end-to-end and integration testing, execution evidence, defect reporting, regression status and test closure.

## Selected results from the Test Closure Report

### Kb4
- 20 test cases designed: 14 executed, 11 passed, 3 failed and 6 blocked.
- The three failed cases concerned HTTP-to-HTTPS upgrading and source attribution for X (Twitter) and Reddit.
- Six integration cases were blocked because the secondary emulator lacked the native SMS and third-party applications needed to initiate the Android Share Sheet.
- 19 of 23 requirements were recorded as verified passed (82.6% requirement-level pass coverage).
- Three Major / High-priority defects remained open because no corrected APK was supplied.

### ZenLife
- 120 test cases across end-to-end, black-box and integration categories.
- 24 executions were recorded with evidence: 21 passed and 3 failed; 96 were blocked or not run.
- 14 of 32 black-box-verifiable requirements were recorded as verified with evidence.
- Two Minor defects remained open, relating to activity-card title formatting and cooldown Toast wording.

The report distinguishes passed, failed, partially completed, blocked and not-run tests. A test is not treated as passed solely because the application did not crash; observed behaviour must meet the expected result and be supported by evidence.

## Deliverables

The source package contains:
- Milestone 1 – Kb4 testing report
- Milestone 2 – ZenLife testing report
- Test Closure Report
- Group Contribution record
- Group demonstration video

**Privacy:** Public copies of the milestone reports and group contribution record must have all six group members' student numbers redacted. The redacted group-contribution PDF is identified as such.

## My contribution

According to the group contribution record, Safiyya Mdala contributed to Kb4 Tasks A–D and F, including requirements review, test scenarios, black-box test cases and the Requirements Traceability Matrix. She also participated in functional test execution and defect identification, and finalised Task S, the Test Closure Report.

This was a collaborative academic group project. The project description reflects the team's work and the individual responsibilities documented in the contribution record; it does not claim sole authorship of the complete team deliverables.
