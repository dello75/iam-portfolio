# Project 4: Joiner, Mover, Leaver & Privileged Access

**Labs 9, 10 | Okta & Microsoft Entra ID**

## 1. Scenario
Projects 1 to 3 covered the pieces. This project follows one employee from their first day to their last with the controls in place, then looks at who holds the admin keys.

## 2. Business problem
Access has to change when a person's job changes, and disappear when they leave. Admin access has to stay small and accountable.

## 3. Access risk
- Movers keep access from their old role
- Leavers keep working accounts
- Too many admin roles make one compromised account very costly

## 4. What I built
- **Joiner:** Created the new hire, placed them in the right groups, and gave them app access through SSO.
- **Protected sign-in:** Layered MFA and Conditional Access on top, so access depends on context and not just a password.
- **Mover:** Moved the user to different groups and permissions to simulate a department change.
- **Leaver:** Disabled the account to simulate the user leaving.
- **Privileged access:** Reviewed admin roles and applied least privilege (helpdesk admin, app admin), plus an emergency account kept for break-glass use only.

## 5. Evidence

*New hire created and placed in groups.*

*MFA and Conditional Access applied.*

*User moved to different groups.*

*Account disabled for offboarding.*

*Admin role review.*

## 6. Recommendation
Remove old access when someone moves, disable accounts when they leave, keep admin roles narrow, and keep the break-glass account rare, logged, and reviewed.

## 7. What I learned and would do differently
Standard users get a keycard for their floor. Admins get the master key, so that key should be rare, logged, and reviewed. The fewer master keys in circulation, the smaller the blast radius.

[Add one thing you would do differently.]
