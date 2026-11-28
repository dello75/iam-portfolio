# Project 7: Inactive Account Review

**Lab 15 | Okta & Microsoft Entra ID**

## 1. Scenario
I ran a 90-day inactivity review for a SOC 2 audit scenario.

## 2. Business problem
Auditors expect a company to find inactive accounts and deal with them on a schedule.

## 3. Access risk
Inactive accounts are still active and still hold access, and nobody notices if someone else starts using them.

## 4. What I built
- **Found the inactive accounts:** Reviewed 12 accounts against the 90-day policy. All 12 were inactive: 4 high risk, 6 medium, and 2 low.
- **Ranked the risk:** Checked the groups and apps each account still held, from admin roles to HR and finance data, and sorted them by risk.
- **Recommended the fix:** Disable the 4 high-risk accounts immediately, remove sensitive access from the medium-risk ones after manager review, and automate a 90-day disable policy with quarterly reviews.

## 5. Evidence

*Inactive account report.*

*Risk ranking by group and app access.*

## 6. Recommendation
Disable the high-risk accounts now, review the medium-risk ones with their managers, and make the 90-day check automatic with a quarterly review.

## 7. What I learned and would do differently
Unused accounts are like spare keys under the doormat. Nobody remembers they exist, which is why they're dangerous. A regular review turns forgotten keys into a clean key list.

[Add one thing you would do differently.]
