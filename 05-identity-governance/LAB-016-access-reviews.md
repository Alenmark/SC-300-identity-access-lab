# LAB-016 — Access Reviews in Microsoft Entra

## 1. Overview

This lab demonstrates how Microsoft Entra ID Access Reviews can be used to periodically review user access to applications and help ensure that access remains appropriate.

Access reviews support identity governance by allowing designated reviewers to confirm whether users should retain access to organisational resources.

The scenario uses the fictional organisation **Alenmac Consulting** and its Expense Management application.

## 2. Objectives

The objectives of this lab are to:

- Understand the purpose of Microsoft Entra Access Reviews.
- Create and configure an access review for an application.
- Configure reviewers, review frequency and duration.
- Understand review settings, including fallback reviewers and decision recommendations.
- Understand how access review activity can be monitored.
- Understand how reviewers can approve or deny continued access.

## 3. Scenario

Alenmac Consulting wants to ensure that users who have access to its Expense Management application continue to require that access.

The organisation introduces a recurring access review so that managers can periodically assess whether users should retain access.

The review is configured to run monthly, with managers responsible for reviewing access decisions.

## 4. Access Review Configuration

An access review was created in the Microsoft Entra admin centre under:

**Identity Governance → Access reviews → New access review**

### Review configuration

| Setting | Configuration |
|---|---|
| Review name | AR-LAB-015-Expense-Management-Review |
| Resource type | Applications |
| Application | APP-LAB-015-Alenmac-Expense-Management |
| Review scope | Everyone |
| Reviewer type | Managers of users |
| Fallback reviewer | Configured |
| Review duration | 6 days |
| Review frequency | Monthly |
| Start date | 28 November 2026 |
| End date | No end date |
| Multi-stage review | Disabled |

### Review settings

| Setting | Configuration |
|---|---|
| Automatically apply results | Disabled |
| If reviewers don't respond | Take recommendations |
| Notify at end of review | SG-DEPT-IT and one other recipient |
| No sign-in within 30 days | Enabled |
| Reviewer justification required | Enabled |
| Email notifications | Enabled |
| Reminders | Enabled |

## 5. Implementation

The access review was successfully created and appeared in the Microsoft Entra Access Reviews list.

The review overview confirmed:

- The review was created successfully.
- The selected resource was an application.
- The review scope was Everyone.
- Managers were configured as reviewers.
- The review was configured to recur monthly.
- The review had no scheduled end date.

At the time of testing, the review status was **Not started**.

This means the review configuration had been created, but the review cycle had not yet started. No reviewer decisions or access-removal actions were performed as part of this exercise.

## 6. Understanding the Access Review Process

An access review follows a general lifecycle:

1. **Create the review:** An administrator selects the resource and defines the review scope.
2. **Assign reviewers:** Reviewers are selected to assess whether access is still required.
3. **Start the review:** Reviewers receive notifications and can access their assigned reviews.
4. **Make decisions:** Reviewers approve or deny continued access, providing justification where required.
5. **Monitor progress:** Administrators monitor review status, reviewer responses and outstanding decisions.
6. **Apply results:** Depending on the configuration, results can be applied automatically or manually.

### Important configuration concepts

- **Managers of users:** Allows managers to assess whether their direct reports still need access.
- **Fallback reviewers:** Provides an alternative reviewer where the expected reviewer cannot be identified.
- **Take recommendations:** Uses system recommendations when reviewers do not respond.
- **No sign-in within 30 days:** Provides a decision aid to identify users who have not recently signed in.
- **Auto-apply results:** Determines whether completed review decisions are automatically applied to the resource.

## 7. Outcome

The access review was successfully created and configured for the Alenmac Consulting Expense Management application.

The exercise demonstrated how administrators can configure recurring access reviews, select reviewers, define review schedules and configure decision-handling settings.

The review remained in the **Not started** state during this lab. Consequently, the actual reviewer decision process, monitoring of completed decisions and application of review results were not tested.

## 8. Evidence

### Access review configuration

- [Review type and application selection](../screenshots/LAB-016-access-reviews/LAB-016-01-review-type-and-application.png)
- [Reviewer selection and schedule](../screenshots/LAB-016-access-reviews/LAB-016-02-reviewers-and-schedule.png)
- [Review settings](../screenshots/LAB-016-access-reviews/LAB-016-03-review-settings.png)
- [Review configuration summary](../screenshots/LAB-016-access-reviews/LAB-016-04-review-configuration-summary.png)
- [Review name and description](../screenshots/LAB-016-access-reviews/LAB-016-05-review-name-and-description.png)

### Access review creation

- [Created review in Access Reviews list](../screenshots/LAB-016-access-reviews/LAB-016-06-created-review-list.png)
- [Access review overview](../screenshots/LAB-016-access-reviews/LAB-016-07-access-review-overview.png)

## 9. Key Learning Points

- Access reviews help organisations periodically validate whether users still require access to applications, groups and other resources.
- Reviewers can be selected based on the user's manager or other configured reviewer arrangements.
- Reviews can be configured to run once or recur on a defined schedule.
- Fallback reviewers help prevent reviews from becoming stuck when the expected reviewer is unavailable.
- Decision recommendations can help reviewers assess access, but they should not be confused with an actual reviewer decision.
- Automatically applying results can help enforce review decisions, but administrators should understand the impact before enabling it.
- Creating an access review does not itself remove access. The review must run, decisions must be made or handled according to the configured settings, and results must be applied.

## 10. Conclusion

This lab demonstrated the creation and configuration of a recurring Microsoft Entra access review for an application.

It provided practical experience with the key configuration options used to govern application access and reinforced the importance of periodically reviewing user permissions.

The review decision and remediation stages remain outside the scope of the completed practical test.
