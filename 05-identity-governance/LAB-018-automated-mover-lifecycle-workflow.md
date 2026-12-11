# LAB-018 — Microsoft Entra ID Governance: Automated Mover Lifecycle Workflow

## Overview

This lab demonstrates a department-transfer (Mover) scenario using Microsoft Entra ID Governance Lifecycle Workflows in the fictional **Alenmac Consulting** tenant. It is a standalone continuation of the identity lifecycle work: LAB-017 covers automated Joiner onboarding, while this lab focuses exclusively on Mover processing.

The scenario uses **Alex Morgan**, who moves from Operations to Finance. The Lifecycle Workflow notifies the manager and removes the employee from a selected previous-department group. Entra dynamic group processing independently evaluates the updated department attribute.

## Objectives

- Configure a Mover Lifecycle Workflow triggered by a change to the `department` attribute.
- Apply a rule-based scope for internal Member accounts.
- Configure manager notification and removal from a selected group.
- Test the workflow actions and inspect task-level execution history.
- Verify the resulting assigned-group removal and independent dynamic-group membership update.
- Distinguish assigned group management from dynamic membership evaluation.

## Environment and prerequisites

- Microsoft Entra tenant: Alenmac Consulting (lab environment).
- Microsoft Entra ID Governance trial enabled to access Lifecycle Workflows.
- Test employee: Alex Morgan.
- Existing department groups: `SG-DEPT-Operations`, `SG-DEPT-Finance`, and `SG-DEPT-Dynamic-Finance`.

> **Licensing note:** Lifecycle Workflows require Microsoft Entra ID Governance licensing. This lab used a trial subscription. Confirm current licensing, trial expiry and billing before reproducing it in another tenant.

## Scenario

Alex Morgan changes department from **Operations** to **Finance**. The expected outcomes are:

1. The Mover workflow sends a manager notification.
2. The workflow removes Alex from the selected Operations group.
3. Entra dynamic membership independently adds Alex to the Finance dynamic group because his Department attribute now matches its membership rule.
4. The assigned Finance group remains manually managed; the workflow does not add Alex to it.

## Workflow configuration

| Setting | Configuration |
|---|---|
| Workflow name | `JML-002 - Employee Department Transfer` |
| Category | Mover |
| Trigger type | Attribute changes |
| Trigger attribute | `department` |
| Scope type | Rule-based |
| Scope rule | `userType` equal to `Member` |
| Schedule | Enabled |

### Enabled tasks

1. **Send email to notify manager of user move** — enabled.
2. **Remove user from selected groups** — enabled and configured with `SG-DEPT-Operations` as the selected group.

The removal task targets the previous department's assigned group. It does not add the employee to `SG-DEPT-Finance`; that group uses assigned membership and requires an administrator to add members manually.

## Test procedure

1. Confirm Alex Morgan is a direct member of `SG-DEPT-Operations` before the transfer.
2. Change Alex's Department attribute from **Operations** to **Finance**.
3. Run `JML-002 - Employee Department Transfer` on demand for Alex to validate the configured tasks.
4. Review Workflow history and the task-level results.
5. Check `SG-DEPT-Operations` to confirm Alex has been removed.
6. Check `SG-DEPT-Dynamic-Finance` to confirm the dynamic membership rule has evaluated the updated Department attribute and added Alex.

## Results

| Validation | Observed result |
|---|---|
| Alex's Department attribute | Updated from Operations to Finance |
| Mover workflow execution | Completed |
| Manager notification task | Completed in workflow history |
| Remove user from selected groups task | Completed in workflow history |
| Membership in `SG-DEPT-Operations` | Alex no longer appeared in the group's direct members |
| Membership in `SG-DEPT-Dynamic-Finance` | Alex appeared as a member after the department change |
| Membership in `SG-DEPT-Finance` | Not automatically assigned; this is an assigned-membership group |

The test confirms that the configured workflow actions completed and that Entra dynamic group processing independently added Alex to the Finance dynamic group.

## Assigned versus dynamic group membership

- **`SG-DEPT-Operations` — Assigned:** Membership is explicitly managed. The Mover Lifecycle Workflow removed Alex from this group.
- **`SG-DEPT-Finance` — Assigned:** Membership is not calculated from user attributes. An administrator must add Alex if access through this group is required.
- **`SG-DEPT-Dynamic-Finance` — Dynamic user:** Entra evaluates the membership rule against user attributes. Alex was added automatically after his Department changed to Finance.

The Lifecycle Workflow did **not** add Alex to the dynamic group. Dynamic membership evaluation is a separate Entra ID capability.

## Test limitation

The Mover workflow was validated using **Run on demand**. The portal states that an on-demand run executes immediately and bypasses the workflow's normal schedule and execution conditions. Therefore, the test validates the configured task actions and resulting group changes, but does not independently prove that the department attribute-change trigger automatically initiated the workflow. The workflow is configured with the `department` attribute-change trigger and its schedule is enabled.

The manager notification task was recorded as **Completed** in workflow history. The manager's receipt of the notification email was not independently verified.

## Evidence

Screenshots are stored in `screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/`.

The following screenshots document the configuration, execution and validation of the automated employee department transfer workflow.

### 1. Workflow configuration

1. [Template gallery](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-01-Template-gallery.png)
2. [Template summary](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-02-Template-summary.png)
3. [Workflow basics](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-03-Workflow-basics.png)
4. [Workflow trigger settings](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-04-Workflow-trigger-settings.png)
5. [Workflow scope settings](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-05-Workflow-scope-settings.png)
6. [Workflow task list](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-06-Workflow-task-list.png)
7. [Remove from groups task configuration](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-07-Remove-from-groups-task-config.png)
8. [Workflow task review](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-08-Workflow-task-review.png)
9. [Workflow task configuration review](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-09-Workflow-task-config-review.png)
10. [Workflow created details](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-10-Workflow-created-details.png)
11. [Workflow overview](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-11-Workflow-overview.png)
12. [Workflow schedule enabled](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-12-Workflow-overview-enabled.png)

### 2. Pre-transfer state and test execution

13. [Operations group before transfer](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-13-Operations-group-before-test.png)
14. [Final workflow task list](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-14-Workflow-task-list-final.png)
15. [Alex Morgan user properties before transfer](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-15-Alex-user-before-transfer.png)
16. [Alex Morgan user properties after department update](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-16-Alex-user-after-transfer.png)
17. [Run workflow on demand – user selection](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-17-Run-on-demand-selection.png)

### 3. Execution results and validation

18. [Successful workflow execution history](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-18-Workflow-history-success.png)
19. [Successful workflow task results](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-19-Workflow-task-results.png)
20. [Operations group after transfer](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-20-Operations-group-after-transfer.png)
21. [Finance dynamic group membership](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-21-Finance-dynamic-group-membership.png)
22. [Finance dynamic group membership confirmation](../screenshots/LAB-018-automated-mover-lifecycle-workflow/evidence/LAB-018-22-Finance-dynamic-group-membership-confirmation.png)

**Evidence outcome:** The workflow successfully removed Alex Morgan from the selected Operations group. The employee's department was updated to Finance, and the existing dynamic Finance group rule automatically added Alex to `SG-DEPT-Dynamic-Finance`. Both configured workflow tasks completed successfully.

## Scope and limitations

- This lab covers the Mover scenario only. Automated Joiner onboarding is documented separately in LAB-017.
- The workflow's task outcomes were validated using on-demand execution. Automatic initiation by the department-change trigger was not independently demonstrated.
- The workflow removes Alex from the selected Operations group; it does not add him to the assigned Finance group.
- Dynamic Finance membership was evaluated separately by Entra ID based on the updated Department attribute.
- Manager notification task completion was recorded, but email receipt was not independently verified.
- This is a controlled test-tenant implementation using fictional identities and a trial subscription, not a production HR integration.

## Skills demonstrated

- Microsoft Entra ID Governance and Lifecycle Workflows
- Mover lifecycle workflow configuration
- Attribute-change triggers and rule-based scope
- Manager notification and selected-group removal tasks
- Workflow history review and task-level validation
- Assigned versus dynamic group membership
- Department attribute management
- Identity lifecycle troubleshooting
