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

<img width="711" height="477" alt="P7_L15_01_Okta_Reports_Directory" src="https://github.com/user-attachments/assets/7b750357-0b4c-4eaa-a1af-9a6f45348a66" />

*Okta Reports Directory - Okta admin Console reports directory showing different reports .*

<img width="1376" height="776" alt="P7_L15_02_Okta_Deactivated_Users_List" src="https://github.com/user-attachments/assets/556b8958-c1ed-4790-8d58-cc91e3bbc399" />

*Deactivated Users List - Okta Admin Console Directory view showing deactivated user accounts alongside account lifecycle states after off-boarding or inactivity remediation.*

<img width="1305" height="526" alt="P7_L15_03_Access_Review_90Day_Cutoff_Sheet" src="https://github.com/user-attachments/assets/9e73617a-cfb4-46cc-a9b1-3a9dcc55f0ef" />

*Access Review 90Day Cutoff Sheet - access review tracking sheet displaying user account statuses, activation dates, last login and password change timestamps, 90-day cutoff logic, and inactive flags.*

<img width="762" height="625" alt="P7_L15_04_Okta_HighRisk_User_David_Kim" src="https://github.com/user-attachments/assets/cc00150b-cf26-4bbb-b022-5453c6190c9a" />

*High Risk User - David_Kim - Okta user profile and group assignments for a high-risk account, highlighting sensitive group membership and access controls during review.*

<img width="1042" height="631" alt="P7_L15_08_Entra_ID_Users_SignIn_Activity" src="https://github.com/user-attachments/assets/e16a99cb-19b2-4ca5-a68c-3e63bf700a6b" />

*EntraID SignIn Activity - Microsoft Entra ID users directory showing last interactive sign-in times and password change dates used to verify active versus stale accounts.*

<img width="315" height="537" alt="P7_L15_11_Conditional_Formatting_90Days" src="https://github.com/user-attachments/assets/c3a49f84-4e1b-4205-84a2-9f907c3b6456" />

*Conditional Formatting Rule - Conditional formatting rule configured to highlight values greater than or equal to 90 days so accounts exceeding the inactivity policy threshold stand out immediately.*

<img width="298" height="303" alt="P7_L15_13_Risk_Level_Classification_Formula" src="https://github.com/user-attachments/assets/911f7fcb-1749-4db6-b999-814f8cd8ef2e" />

*Risk Level Classification Formula - Risk-level formula logic evaluating 90+ day inactivity or "Never" logins, administrative roles/groups, and sensitive application access to assign HIGH, MEDIUM, or LOW risk.*

<img width="905" height="309" alt="P7_L15_14_Ex_User_Activity_Risk_Assigned" src="https://github.com/user-attachments/assets/25eade39-3a26-4600-99dc-3f157c070f79" />

*User activity Risk Assigned - Dataset view of Ex_user_activity showing departments, last login dates, assigned applications, groups, admin roles, days inactive, and calculated risk levels.*

<img width="1438" height="433" alt="P7_L15_15_Ex_User_Activity_Remediation_Plan" src="https://github.com/user-attachments/assets/bf85f784-ec02-45cf-b7b0-bd8392440723" />

*Remediation Plan - Complete 12-account review table in Ex_user_activty sheet pairing calculated Days Inactive and Risk level with specific remediation actions.*

<img width="764" height="878" alt="P7_L15_18_Inactive_User_Access_Review_Report" src="https://github.com/user-attachments/assets/884e3440-efb5-421b-b01d-3c7c828853d0" />

*Inactive User Access Review Report - Executive summary and policy recommendations for the 90-day inactivity access review (covering HIGH/MEDIUM/LOW findings, a 30-day contractor review, 30-day privileged account alerts, and a quarterly review cadence.*









## 6. Recommendation
Disable the high-risk accounts now, review the medium-risk ones with their managers, and make the 90-day check automatic with a quarterly review.

## 7. What I learned and would do differently
Unused accounts are like spare keys under the doormat. Nobody remembers they exist, which is why they're dangerous. A regular review turns forgotten keys into a clean key list.

Next time I would check each account against HR records before disabling it, so I don't lock out someone who is on leave and not actually gone.
