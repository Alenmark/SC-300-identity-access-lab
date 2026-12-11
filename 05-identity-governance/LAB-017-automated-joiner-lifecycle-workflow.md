LAB-017 — Automated Joiner Lifecycle Workflow with Microsoft Entra ID Governance

Overview
This lab demonstrates an automated employee onboarding (Joiner) process using Microsoft Entra ID Governance Lifecycle Workflows. The scenario uses the fictional organisation Alenmac Consulting and a test employee, Alex Morgan.

The objective was to configure a time-based onboarding workflow, scope it to internal employee accounts, execute account activation and a welcome email task, and verify successful delivery. This extends the manual Joiner/Mover/Leaver lifecycle exercise in LAB-005 by demonstrating workflow-based automation.
Objectives
- Create a Lifecycle Workflow from Microsoft's built-in Onboard new hire employee template.
- Configure a hire-date trigger and a rule-based user scope.
- Enable and review onboarding tasks.
- Enable the workflow schedule and inspect its execution conditions.
- Test the workflow with a fictional employee and validate the task results and welcome email.
Environment and prerequisites
- Microsoft Entra ID tenant: Alenmac Consulting (lab environment).
- Microsoft Entra ID Governance trial enabled to access Lifecycle Workflows.
- A test employee account with the required user attributes.
- A provisioned Exchange Online mailbox for the test employee to verify email delivery.
- A manager account with manager information populated for the welcome email scenario.
Licensing note: Lifecycle Workflows are an Entra ID Governance capability. This lab used a trial subscription. Check current Microsoft licensing and billing requirements before reproducing the lab in another tenant.

Workflow configuration
Setting	Configuration
Workflow name	JML-001 - New Employee Onboarding
Template	Onboard new hire employee
Trigger type	Time-based attribute
Event attribute	employeeHireDate
Operator	Equal to
Days from event	0
Event timing	On
Scope type	Rule-based
Scope rule	userType equal to Member
Schedule	Enabled after workflow creation
The scope includes internal Member accounts across departments and excludes Guest accounts. The workflow uses the hire-date attribute to identify eligible users on their hire date.
Enabled tasks
1. Enable User Account — enables the employee's Entra account.
2. Send Welcome email — sends the configured onboarding message to the employee using the mail attribute.
The template's Add user to groups task was removed because no target groups were configured for this implementation. Group assignment was therefore not part of the tested workflow.
Test scenario
A fictional employee, Alex Morgan, was created for the test with the following attributes:
- User type: Member
- Department: Operations
- Job title: Operations Coordinator
- employeeHireDate: 11 December 2026
- Initial account state: Disabled (to test the account enablement task)
- Manager: James Anderson
- mail: Alex's tenant UPN, matching the provisioned Exchange Online mailbox used for the test
The workflow was first tested using Run on demand for Alex. Microsoft Entra notes that an on-demand run executes immediately and bypasses the workflow's normal schedule and execution conditions. This was used to validate the tasks without waiting for the scheduled trigger.
Execution and results
Successful test

The final workflow history showed both tasks completed for Alex Morgan:
Task	Result	Evidence detail
Enable User Account	Completed	Processing information indicated the account was already enabled at the time of the successful reprocessing.
Send Welcome email	Completed	No task error was reported.
The welcome email was then located in Alex's Outlook mailbox. The message welcomed Alex to the team and referenced James Anderson as the manager. This provided end-to-end evidence that the configured email task completed and the message was delivered to the test mailbox.
Troubleshooting observations
The initial test executions exposed missing user attributes required by the onboarding email scenario. The workflow reported manager information errors, and the email task did not complete. The manager reference and relevant email attributes were reviewed and populated. The employee's mail attribute was then set to the address of Alex's provisioned mailbox. After correcting the attributes and reprocessing, both tasks completed and the welcome email was received.

This demonstrated the importance of maintaining accurate identity attributes before lifecycle automation runs. A task showing as completed should still be validated against the intended outcome—in this case, by checking the recipient mailbox.

Evidence
Screenshots are stored in [screenshots/LAB-017-automated-joiner-lifecycle-workflow/](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/).
1. [Built-in onboarding template](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-01-workflow-template.png)
2. [Workflow details and hire-date trigger](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-02-workflow-trigger-and-details.png)
3. [Rule-based Member scope](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-03-workflow-scope-member-users.png)
4. [Enabled onboarding tasks](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-04-enabled-onboarding-tasks.png)
5. [Trigger execution conditions](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-05-trigger-execution-conditions.png)
6. [Created workflow and schedule](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-06-workflow-created-and-scheduled.png)
7. [Test employee creation](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-07-test-user-creation.png)
8. [Employee mail attribute](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-08-employee-mail-attribute.png)
9. [Successful workflow task results](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-09-successful-workflow-task-results.png)
10. [Welcome email received in Outlook](../screenshots/LAB-017-automated-joiner-lifecycle-workflow/LAB-017-10-welcome-email-delivered.png)

Scope and limitations
- This lab demonstrates the Joiner/onboarding stage only. Automated Mover and Leaver workflows have not been configured in LAB-017.
- The on-demand execution was used to test the tasks. It bypasses the scheduled trigger and does not by itself prove that a future hire-date event will automatically start the workflow in production.
- No group assignment task was configured.
- The lab uses a test tenant, fictional identities and a trial licence; it is not a production deployment or a complete enterprise HR-driven JML integration.
- The workflow history overview included other test executions. The successful result described here is the final Alex Morgan execution, where both task statuses were Completed.
Skills demonstrated
- Microsoft Entra ID Governance and Lifecycle Workflows
- Time-based lifecycle triggers and user scope rules
- Identity attribute management (employeeHireDate, userType, mail, manager)
- Automated account enablement
- Automated onboarding email task configuration
- Workflow execution monitoring, troubleshooting and validation
Key learning
Lifecycle automation depends on reliable identity data. A correctly configured workflow can still fail when required employee or manager attributes are missing. Testing the task output and confirming the real-world outcome—in this case, receipt of the welcome email—are essential parts of validating an identity lifecycle process.
