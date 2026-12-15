# LAB-019 — Automated Employee Offboarding with Microsoft Entra Lifecycle Workflows

## Overview

This lab demonstrates automated employee offboarding using Microsoft Entra ID Governance Lifecycle Workflows.

The workflow uses the employee leave-date attribute, `employeeLeaveDateTime`, to identify employees due for offboarding. It automates account disablement and removal from groups and Microsoft Teams.

**Organisation:** Alenmac Consulting (fictional lab tenant)  
**Workflow:** `JML-003 - Employee Offboarding - Alex Morgan`  
**Category:** Leaver  
**Test user:** Alex Morgan  
**Execution method tested:** Run on demand  
**Result:** Successful — 1 user processed, 3 tasks completed, 0 failures.

## Objectives

- Configure a Lifecycle Workflow using the built-in **Offboard an employee** template.
- Configure a time-based trigger using `employeeLeaveDateTime`.
- Define a rule-based scope for internal users.
- Configure automated account disablement.
- Configure removal from all group memberships and Microsoft Teams.
- Set and verify the employee leave-date attribute using Microsoft Graph PowerShell.
- Execute the workflow against a selected test user.
- Verify the offboarding results through workflow history and the Entra admin centre.

## 1. Workflow configuration

The built-in **Offboard an employee** template was used to create the workflow.

| Setting | Configuration |
|---|---|
| Workflow name | `JML-003 - Employee Offboarding - Alex Morgan` |
| Template | Offboard an employee |
| Category | Leaver |
| Trigger type | Time-based attribute |
| Trigger attribute | `employeeLeaveDateTime` |
| Trigger condition | Equal to `system.now` |
| Scope type | Rule based |
| Scope rule | `userType eq 'Member'` |
| Schedule | Enabled |

The workflow was configured to identify internal Member accounts using the `userType` attribute.

The execution condition uses the employee leave date to determine when an in-scope user is due for offboarding.

### Workflow replacement

The previous offboarding workflow was deleted and replaced with the new Alex Morgan-specific workflow. The replacement workflow was enabled and its schedule was enabled.

This provided a clean workflow configuration for the repeated test.

## 2. Setting the employee leave date with Microsoft Graph PowerShell

The `employeeLeaveDateTime` property was not available as a standard editable field in the Entra user-profile interface used during this lab.

Microsoft Graph PowerShell was therefore used to update and verify the attribute.

### Connect to Microsoft Graph

The Graph session was established using delegated permissions:

```powershell
Connect-MgGraph -Scopes "User.Read.All", "User-LifeCycleInfo.Read.All", "User-LifeCycleInfo.ReadWrite.All"
```

### Set Alex Morgan's leave date

The following command was used to set Alex's employee leave date to 18 December 2026:

```powershell
Update-MgUser -UserId $User.Id -EmployeeLeaveDateTime ([DateTime]::Parse("2026-12-18T00:00:00"))
```

### Verify the attribute

The following commands retrieved Alex's profile and displayed the leave-date value:

```powershell
Get-MgUser -UserId $User.Id -Property "displayName,employeeLeaveDateTime" |
Select-Object DisplayName, EmployeeLeaveDateTime |
Format-List
```

The verified output was:

```text
DisplayName          : Alex Morgan
EmployeeLeaveDateTime: 18/12/2026 00:00:00
```

This confirms that the employee leave-date attribute was successfully populated and returned by Microsoft Graph.

## 3. Configured offboarding tasks

Three workflow tasks were enabled:

| Order | Task | Purpose |
|---|---|---|
| 1 | Disable User Account | Disables the employee's Entra account. |
| 2 | Remove user from all groups | Removes the employee from group memberships. |
| 3 | Remove user from all Teams | Removes the employee from Microsoft Teams. |

All three tasks were enabled in the workflow configuration.

## 4. Pre-offboarding validation

Before running the workflow, Alex Morgan was confirmed as a member of the following group:

`SG-DEPT-Finance`

The group membership was checked in the Entra admin centre.

Alex had been dynamically added to the Finance group through the department-based group membership configuration.

This provided an opportunity to verify whether the offboarding workflow successfully removed the user from an existing group membership.

## 5. On-demand workflow execution

The workflow was executed using the **Run on demand** option.

Alex Morgan was explicitly selected as the target user.

The on-demand execution interface confirmed Alex as the selected user and displayed the three configured workflow tasks.

**Important:** Microsoft Entra's on-demand execution bypasses the workflow's current schedule and execution conditions. This test validates the configured offboarding tasks, but does not independently prove that the scheduled leave-date trigger automatically initiates the workflow.

## 6. Execution results

The workflow history showed the following results:

| Metric | Result |
|---|---:|
| Total users processed | 1 |
| Successful users | 1 |
| Failed users | 0 |
| Total tasks | 3 |
| Failed tasks | 0 |

### Individual task results

| Task | Result |
|---|---|
| Disable User Account | Completed |
| Remove user from all groups | Completed |
| Remove user from all Teams | Completed |

All three tasks were reported as completed, with no errors.

## 7. Post-offboarding validation

The results were independently checked in the Microsoft Entra admin centre.

### Account status

Alex Morgan's user profile showed:

**Account status: Disabled**

This confirmed that the account-disablement task had completed successfully.

### Group membership

The `SG-DEPT-Finance` group Members view was checked again after the workflow execution.

Alex Morgan was no longer listed as a member.

The group showed the remaining members, Charlotte Lewis and David Morgan.

This confirmed that the workflow successfully removed Alex from the Finance group.

The workflow history also reported successful completion of the task to remove the user from all Teams.

## 8. Technical observations and lessons learned

### Employee leave-date attribute

The `employeeLeaveDateTime` property was not exposed as a standard editable field in the Entra user-profile interface used during the lab.

Microsoft Graph PowerShell provided a way to update and retrieve the attribute.

This demonstrates the value of Microsoft Graph when working with identity properties that are not readily accessible through the portal.

### Scheduled execution versus on-demand execution

The workflow schedule was enabled, but the successful test was performed using the on-demand execution feature.

On-demand execution bypasses the configured schedule and execution conditions.

Therefore, automatic execution at the employee leave-date boundary was not independently demonstrated in this lab.

### Scope considerations

The workflow scope rule was:

```text
userType eq 'Member'
```

This is a broad scope and is not restricted to Alex Morgan.

In a production environment, the scope should be carefully designed to prevent unintended offboarding of other internal users.

### Third-party application access

Disabling an Entra account and removing group memberships does not, by itself, prove that existing third-party application sessions have been terminated.

Application-specific deprovisioning and session revocation should be separately configured and tested where required.

## 9. Security and production considerations

Before deploying a similar workflow in a production environment, the following controls should be considered:

- Integrate the workflow with a trusted HR source for accurate employee leave dates.
- Validate the `employeeLeaveDateTime` attribute before workflow execution.
- Use a carefully controlled workflow scope.
- Exclude emergency access accounts and other protected identities where appropriate.
- Introduce approval and exception-handling processes.
- Monitor workflow execution history and audit logs.
- Confirm that downstream SaaS applications have appropriate deprovisioning and session-revocation controls.
- Test the scheduled trigger and execution conditions separately from on-demand execution.

## 10. Evidence

The screenshots for this lab are stored in:

`screenshots/LAB-019-automated-employee-offboarding/`

Each screenshot is linked below using a relative path.

## 14. Evidence

The following screenshots document the complete configuration, execution and validation of the employee offboarding workflow.

### Workflow creation and configuration

1. **Offboarding template gallery**

   [View Screenshot 01 – Offboarding template gallery](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-01-offboarding-template-gallery.png)

2. **Workflow basics**

   [View Screenshot 02 – Workflow basics](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-02-workflow-basics.png)

3. **Time-based trigger configuration**

   [View Screenshot 03 – Time-based trigger configuration](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-03-time-based-trigger-configuration.png)

4. **Member scope rule**

   [View Screenshot 04 – Member scope rule](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-04-member-scope-rule.png)

5. **Review offboarding tasks**

   [View Screenshot 05 – Review offboarding tasks](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-05-review-offboarding-tasks.png)

6. **Task list review**

   [View Screenshot 06 – Task list review](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-06-task-list-review.png)

7. **Review and create workflow**

   [View Screenshot 07 – Review and create workflow](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-07-review-and-create.png)

### Workflow management

8. **Previous and replacement workflows**

   [View Screenshot 08 – Previous and replacement workflows](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-08-old-and-replacement-workflows-listed.png)

9. **Replacement workflow enabled**

   [View Screenshot 09 – Replacement workflow enabled](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-09-old-workflow-deleted-new-workflow-enabled.png)

### Test preparation and execution

10. **Finance group membership before offboarding**

    [View Screenshot 10 – Finance group before offboarding](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-10-finance-group-before-offboarding.png)

11. **Select Alex Morgan for on-demand execution**

    [View Screenshot 11 – Select Alex Morgan](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-11-select-alex-for-on-demand-run.png)

12. **On-demand user selection**

    [View Screenshot 12 – On-demand user selection](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-12-on-demand-run-user-selection.png)

13. **On-demand workflow tasks**

    [View Screenshot 13 – On-demand workflow tasks](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-13-on-demand-workflow-tasks.png)

### Execution results and validation

14. **Workflow history – successful execution**

    [View Screenshot 14 – Workflow history success summary](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-14-workflow-history-success-summary.png)

15. **Individual task completion results**

    [View Screenshot 15 – Task-level completion results](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-15-task-level-completion-results.png)

16. **Microsoft Graph PowerShell – employee leave date verification**

    [View Screenshot 16 – Graph PowerShell leave date verification](../screenshots/LAB-019--automated-leaver-lifecycle-workflow/LAB-019-16-graph-powershell-leave-date-verification.png)
## Conclusion

This lab successfully demonstrated an employee offboarding process using Microsoft Entra ID Governance Lifecycle Workflows.

The workflow was configured with a time-based employee leave-date trigger and three enabled offboarding tasks.

Alex Morgan was selected for an on-demand execution. Microsoft Entra reported successful completion of all three tasks, with no failures.

The account was independently verified as disabled, and Alex was confirmed to have been removed from the `SG-DEPT-Finance` group.

Microsoft Graph PowerShell was also used to set and verify the employee leave-date attribute.

The lab demonstrates practical experience with identity lifecycle management, Microsoft Entra Governance, Microsoft Graph PowerShell and access removal during employee offboarding.

**Validation status:** On-demand offboarding successful. Scheduled leave-date execution not independently tested.

## Related labs

- [LAB-017 — Automated Joiner Lifecycle Workflow](./LAB-017-automated-joiner-lifecycle-workflow.md)
- [LAB-018 — Automated Mover Lifecycle Workflow](./LAB-018-automated-mover-lifecycle-workflow.md)
- [LAB-020 — Slack SSO and Access Management](../03-access-management/LAB-020-slack-sso-and-access-management.md)
