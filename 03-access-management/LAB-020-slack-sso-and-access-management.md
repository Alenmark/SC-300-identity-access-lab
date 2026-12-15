# LAB-020 – SaaS Application Integration: Slack SSO and Access Management

## Overview

This lab demonstrates how Microsoft Entra ID can provide single sign-on (SSO) to a third-party SaaS application and control which users are permitted to access it.

The application used was the Alenmac Consulting Slack workspace. The integration used SAML-based SSO, with Microsoft Entra ID acting as the identity provider.

**Lab status:** SSO and access assignment tested successfully. Automatic provisioning was configured and authorised, but its operation was not verified.

## Objectives

- Integrate Slack with Microsoft Entra ID as an enterprise application.
- Configure SAML-based single sign-on.
- Restrict application access through Entra ID user assignment.
- Validate successful and unsuccessful access scenarios.
- Explore automatic user provisioning and document the outcome.

## Environment

| Component | Configuration |
|---|---|
| Identity provider | Microsoft Entra ID |
| SaaS application | Slack – Alenmac Consulting workspace |
| SSO protocol | SAML 2.0 |
| Enterprise application | Slack |
| Test user | Alex Morgan |
| Application role | User |

## Implementation

### 1. Slack SSO configuration

The Slack workspace was configured to use Azure as its SSO identity provider.

The configuration included:

- SSO authentication required for regular members.
- Guest users continue to sign in using email and password.
- User profile synchronisation on login enabled.
- Email address changes not allowed.
- Display name changes not allowed.

**Evidence:** [01 – Slack SSO authentication settings](../screenshots/LAB-020-slack-sso/LAB-020-01-slack-sso-authentication-settings.png)

### 2. Entra enterprise application and SAML SSO

The Slack enterprise application was added from the Microsoft Entra application gallery. SAML-based single sign-on was configured between Entra ID and Slack.

The Slack sign-in page displayed the **Sign in with Azure** option, confirming that the workspace exposed the configured identity-provider sign-in route.

**Evidence:** [02 – Slack Azure sign-in page](../screenshots/LAB-020-slack-sso/LAB-020-02-slack-azure-sign-in-page.png)

### 3. Application assignment and access restriction

The enterprise application was configured to require assignment. Alex Morgan was assigned directly to the Slack enterprise application with the **User** role.

A negative access test demonstrated the assignment restriction. An unassigned user was blocked with **AADSTS50105** because they had not been assigned access directly or through an assigned group.

After Alex Morgan was assigned, the enterprise application Users and groups page showed Alex with the User role.

**Evidence:**

- [03 – Unassigned user blocked – AADSTS50105](../screenshots/LAB-020-slack-sso/LAB-020-03-unassigned-user-blocked-redacted.png)
- [04 – Alex Morgan enterprise application assignment](../screenshots/LAB-020-slack-sso/LAB-020-04-alex-morgan-enterprise-app-assignment.png)

### 4. SSO validation

Alex Morgan selected **Sign in with Azure** on the Alenmac Consulting Slack sign-in page and successfully accessed the workspace.

The Slack home page displayed the signed-in user as `alex.morgan`.

This validates the tested SSO sign-in path and the assigned user's ability to access Slack through the Entra identity provider.

**Evidence:** [05 – Alex Morgan successful Slack sign-in](../screenshots/LAB-020-slack-sso/LAB-020-05-alex-morgan-successful-slack-sign-in.png)

### 5. Automatic provisioning – attempted, not verified

An automatic provisioning configuration was created for the Slack enterprise application. Slack was authorised to allow Entra ID to connect to its API, and the provisioning process was started.

However, the provisioning logs showed **no results** when checked. No successful create, update, or disable provisioning action was captured. The on-demand provisioning option was also unavailable in this configuration experience.

Automatic provisioning is therefore recorded as an attempted configuration only. This lab does not claim that SCIM provisioning, automated account creation, profile updates, or deprovisioning were successfully demonstrated.

**Evidence:**

- [06 – Provisioning configuration overview](../screenshots/LAB-020-slack-sso/LAB-020-06-provisioning-configuration-overview.png)
- [07 – Provisioning logs showing no results](../screenshots/LAB-020-slack-sso/LAB-020-07-provisioning-logs-no-results.png)

## Test results

| Test | Expected result | Observed result | Status |
|---|---|---|---|
| Slack exposes Azure SSO sign-in | Azure sign-in option is available | Sign in with Azure option displayed | Passed |
| Unassigned user attempts access | Access is blocked when assignment is required | AADSTS50105 returned | Passed |
| Assigned user attempts access | Assigned user can authenticate through Entra ID | Alex Morgan signed in successfully | Passed |
| Automatic provisioning | Entra provisions the assigned user and records activity | Configuration authorised and started, but no provisioning log events were captured | Not verified |

## Security observations

- Requiring assignment provides an application-level access gate in Entra ID.
- SAML SSO centralises authentication through the organisation's identity provider.
- The negative test demonstrates that an unassigned user is blocked from the enterprise application.
- Slack's setting to require SSO for regular members was enabled; guest users were configured to continue using email and password authentication.
- Profile synchronisation on login was enabled in Slack, but this should not be confused with verified SCIM provisioning.
- Automated provisioning should be considered incomplete until provisioning logs show successful actions and a controlled lifecycle test confirms the expected changes in Slack.

## Limitations and lessons learned

- Successful SSO does not, by itself, prove that automated provisioning is working.
- The provisioning configuration was authorised and started, but no provisioning log records were captured.
- Alex's successful Slack access is evidence of authentication and application assignment, not evidence of an Entra provisioning create or update operation.
- A future extension could investigate the provisioning connector, attribute mappings, provisioning scope and provisioning logs, then test create, update and disable actions with a dedicated test account.

## Conclusion

This lab successfully demonstrated SAML-based Slack SSO using Microsoft Entra ID, direct enterprise application assignment, and access restriction for an unassigned user.

Alex Morgan was assigned the Slack User role and successfully signed in using Azure.

Automatic provisioning was explored but not verified. The distinction between authentication and user provisioning is an important outcome of this exercise and is documented explicitly rather than presenting an incomplete provisioning test as a successful implementation.

## Evidence index

All screenshots are stored in the repository's central evidence directory:

[`screenshots/LAB-020-slack-sso/`](../screenshots/LAB-020-slack-sso/)

1. [LAB-020-01 – Slack SSO authentication settings](../screenshots/LAB-020-slack-sso/LAB-020-01-slack-sso-authentication-settings.png)
2. [LAB-020-02 – Slack Azure sign-in page](../screenshots/LAB-020-slack-sso/LAB-020-02-slack-azure-sign-in-page.png)
3. [LAB-020-03 – Unassigned user blocked](../screenshots/LAB-020-slack-sso/LAB-020-03-unassigned-user-blocked-redacted.png)
4. [LAB-020-04 – Alex Morgan enterprise application assignment](../screenshots/LAB-020-slack-sso/LAB-020-04-alex-morgan-enterprise-app-assignment.png)
5. [LAB-020-05 – Alex Morgan successful Slack sign-in](../screenshots/LAB-020-slack-sso/LAB-020-05-alex-morgan-successful-slack-sign-in.png)
6. [LAB-020-06 – Provisioning configuration overview](../screenshots/LAB-020-slack-sso/LAB-020-06-provisioning-configuration-overview.png)
7. [LAB-020-07 – Provisioning logs showing no results](../screenshots/LAB-020-slack-sso/LAB-020-07-provisioning-logs-no-results.png)
