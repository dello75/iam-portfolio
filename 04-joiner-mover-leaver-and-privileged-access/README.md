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

<img width="748" height="620" alt="9 1" src="https://github.com/user-attachments/assets/c825aeb9-aa26-46e2-bdfc-0596a870d6bf" />

*Joiner: new user created and added to groups [lab 9].*

<img width="1330" height="436" alt="9 2" src="https://github.com/user-attachments/assets/6aaffbfe-0b66-476f-b837-14c0e2336a7e" />

*Added to Groups.*

<img width="753" height="274" alt="9 3 1" src="https://github.com/user-attachments/assets/b34d2fa7-59d6-4c4e-8b60-6b648bc95625" />

*Conditional Access policy applied to the user [Lab 9].*

<img width="707" height="315" alt="9 4" src="https://github.com/user-attachments/assets/64b0570a-4ab4-444f-aa92-d5c942de8a84" />

*Resetting Password for user.*

<img width="402" height="387" alt="9 5" src="https://github.com/user-attachments/assets/6ad3183b-424e-4eb6-bdcf-80401be1f33a" />

*Leaver: account disabled and access removed [Lab 9].*

<img width="424" height="203" alt="9 6" src="https://github.com/user-attachments/assets/7938d0ba-756e-4555-b6bb-e9ed4dc148d5" />

*Leaver: Account disabled.*

<img width="575" height="411" alt="9 7" src="https://github.com/user-attachments/assets/6835bbc8-0da5-4abc-87cc-47c89464e411" />

*Leaver.*

<img width="695" height="316" alt="10 1" src="https://github.com/user-attachments/assets/531851fc-c467-44e0-bfc4-8513bd2b5636" />

*Admin role assignments with least privilege [Lab 10].*


<img width="1140" height="433" alt="10 2" src="https://github.com/user-attachments/assets/4a1f345e-f182-427c-ab4d-0aea21b0b267" />

*Admin role.*

<img width="1119" height="707" alt="10 3" src="https://github.com/user-attachments/assets/39981e57-d1e0-47b6-921a-dc6a4d7a78ff" />

*Emergency (break-glass) admin account.*

<img width="1362" height="352" alt="10 4" src="https://github.com/user-attachments/assets/0e361b27-6d45-4e7f-8325-d4031f11ebda" />

*Audit Logs for Break-glass account.*


## 6. Recommendation
Remove old access when someone moves, disable accounts when they leave, keep admin roles narrow, and keep the break-glass account rare, logged, and reviewed.

## 7. What I learned and would do differently
Standard users get a keycard for their floor. Admins get the master key, so that key should be rare, logged, and reviewed. The fewer master keys in circulation, the smaller the blast radius.

Next time I would set up an alert for any sign-in by the break-glass account, so its use gets noticed right away and not just reviewed later.
