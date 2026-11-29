# Project 6: Break & Fix Troubleshooting

**Labs 12-14 | Okta & Microsoft Entra ID**

## 1. Scenario
Building IAM is half the job. The other half is fixing it when users say it doesn't work. I worked through three failures and investigated each one.

## 2. Business problem
When sign-in or provisioning breaks, people are blocked from working, and the cause needs to be found quickly.

## 3. Access risk
- Guessing at fixes can waste time or make things worse
- Loosening access just to make an error go away creates a bigger gap

## 4. What I built (and fixed)

**SSO federation failure**
- Symptom: users couldn't sign in and got a "User not found" or invalid NameID error.
- Cause: the NameID source attribute in Entra ID had been switched to the object ID, an immutable GUID, instead of the user principal name.
- Fix: set it back to user.userprincipalname in Attributes & Claims, then verified the sign-in with SAML-tracer.

**User cannot sign in**
- Symptom: Access Denied when launching the app.
- Cause: the user wasn't in the group assigned to the app.
- Fix: checked the group assignment and sign-in logs, moved the user into the correct group, and confirmed the app showed up in their app launcher.

**Account not created in the app**
- Symptom: the user's account was never created in the app.
- Fix: worked through the provisioning checklist (user assigned, provisioning enabled, attribute mappings, required fields, logs), restarted provisioning, and confirmed it with Provision on demand and a successful Create entry in the provisioning logs.

## 5. Evidence

<img width="788" height="448" alt="P6_L12_01_Incident_Ticket_Salesforce_SSO" src="https://github.com/user-attachments/assets/c185dc23-ed01-4ae1-b47a-fd2da0855472" />

*Incident Ticket.*

<img width="855" height="251" alt="P6_L12_02_NameID_Claim_Broken_ObjectID" src="https://github.com/user-attachments/assets/832ad2d3-1803-474f-b704-e1fd448c6c4f" />


*Broken ObjectID (Lab 12) - Shows the misconfigured user.objectid NameID claim in Entra ID Attributes & Claims.*

<img width="872" height="269" alt="P6_L12_03_NameID_Claim_Fixed_UPN" src="https://github.com/user-attachments/assets/c3cb3291-2e14-4386-94fe-2b1e7b2e6ba4" />


*NameID Claim Fixed UPN (Lab 12) - Shows the NameID claim corrected to userprincipalname.*

<img width="907" height="828" alt="P6_L12_04_SAML_Tracer_EmailAddress_Assertion" src="https://github.com/user-attachments/assets/49d8f33b-090c-4922-9fcf-3fd1b825debd" />

*SAML Tracer EmailAddress Assertion (Lab 12) - Captures SAML-tracer verifying the email/UPN assertion.*

<img width="869" height="533" alt="P6_L12_05_SSO_Verified_App_Launcher" src="https://github.com/user-attachments/assets/3fe2f943-1c08-4ee3-b73a-437264925f7b" />

*Verified APP.*

<img width="761" height="523" alt="P6_L12_06_Incident_Resolution_Summary" src="https://github.com/user-attachments/assets/97132064-622e-4814-94bb-04128e65313d" />

*Incident Resolution Summary.*

<img width="766" height="379" alt="P6_L12_08_Incident_Writeup_RootCause_Fix" src="https://github.com/user-attachments/assets/c8593d18-2239-411a-9993-27f271027ec1" />

*RootCause Fix.*

<img width="780" height="666" alt="P6_L13_01_App_Assigned_To_Sales_Team_Only" src="https://github.com/user-attachments/assets/cc8893b4-1865-46f4-9ea6-b4caf69bc6cf" />

*App Assigned to Sales Team Only (Lab 13).*

<img width="1309" height="488" alt="P6_L13_02_User_Groups_Missing_Sales_Team" src="https://github.com/user-attachments/assets/2f89c742-3d11-40fe-a05b-c55489afd031" />

*Test User in not on Sales-Team causing them to not have access to APP.*

<img width="881" height="489" alt="P6_L13_03_Blocked_App_Missing_From_Launcher" src="https://github.com/user-attachments/assets/227bd6f6-e814-46be-a75d-4d8074a4d8de" />

*Blocked App Missing From Launcher (Lab 13) - shows the blocked app missing from the user's app launcher due to group mismatch.*

<img width="877" height="709" alt="P6_L13_04_Blocked_SignIn_Error_Screen" src="https://github.com/user-attachments/assets/fad95138-a9ca-4bd5-8165-d8fc50825977" />

*Tried to get into the App but its blocked.*

<img width="1364" height="473" alt="P6_L13_06_User_Groups_Updated_Sales_Team" src="https://github.com/user-attachments/assets/6f0c6c86-08e9-4462-b260-5fbde6bacd0d" />

*User Groups Updated with Sales Team (Lab 13) - shows the test user updated with the Sales-Team membership.*

<img width="889" height="617" alt="P6_L13_08_App_Restored_In_Launcher" src="https://github.com/user-attachments/assets/238ac6f9-a92d-4eb1-b084-860c84bed7bd" />

*App Restored in Launcher (Lab 13) - confirms Test App restored in the launcher after remediation.*

<img width="1427" height="384" alt="P6_L14_03_Provisioning_Logs_Skipped_Before_Fix" src="https://github.com/user-attachments/assets/87af73de-8254-46cf-a04e-26a955ef4643" />

*Provisioning logs Skipped Before Fix (Lab 14) - Shows skipped provisioning events in Entra ID provisioning logs prior to resolution.*

<img width="841" height="577" alt="P6_L14_05" src="https://github.com/user-attachments/assets/19f686c6-06ca-4dbf-87f4-abe994e48ad1" />

*Details on why it was skipped.*

<img width="970" height="371" alt="P6_L14_06" src="https://github.com/user-attachments/assets/e33c868f-a500-460c-9f8a-1a7c4a0e0b8a" />

*Fixed Mapping attributes.*

<img width="1246" height="324" alt="P6_L14_07" src="https://github.com/user-attachments/assets/ef39ddc5-5f15-4d4a-9e4a-72b84ed07e74" />

*Successful User Creation (Lab 14) - captures successful user creation (testuser) in customappsso with attribute mappings.*




















## 6. Recommendation
Start with the logs, not with guesses. Confirm the fix in the same logs.

## 7. What I learned and would do differently
Every failure leaves a trail. Symptom, cause, fix, verify.

Next time I would keep a short runbook of symptom, cause, and fix for each failure, so the next person to hit the same problem can solve it faster.
