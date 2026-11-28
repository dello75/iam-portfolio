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

*SAML-tracer showing the NameID problem and the fix.*

*Group assignment and sign-in log for the Access Denied error.*

*Provisioning log showing a successful Create entry.*

## 6. Recommendation
Start with the logs, not with guesses. Confirm the fix in the same logs.

## 7. What I learned and would do differently
Every failure leaves a trail. Symptom, cause, fix, verify.

[Add one thing you would do differently.]
