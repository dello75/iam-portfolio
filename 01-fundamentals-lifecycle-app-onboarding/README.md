# Project 1: IAM Fundamentals, User Lifecycle & Application Onboarding

**Labs 1-3 | Microsoft Entra ID & Okta**

## 1. Scenario
A hands-on practice environment simulating how an organization manages digital identities, from the day someone joins to the day they leave.

## 2. Business problem
New hires need access on day one, leavers must lose it right away, and sign-in problems need to be diagnosed quickly instead of guessed at.

## 3. Access risk
- Manual account setup is slow and error-prone
- Permissions granted to individuals drift over time
- Accounts left active after offboarding become security gaps
- Slow troubleshooting leaves users locked out

## 4. What I built
- **User lifecycle and access:** created test user profiles, assigned group memberships, handled password resets, and disabled accounts for clean offboarding
- **Security log analysis:** reviewed sign-in logs to trace authentication attempts and debug error codes, including Error 50055 (a temporary password forcing a first-time reset)
- **App onboarding and SCIM provisioning:** connected enterprise apps such as Zoom with SAML single sign-on and set up automated SCIM provisioning so new hires get access on day one
- **Role-based access control (RBAC):** structured access around team groups like Engineering instead of individual permissions

## 5. Evidence

### Lab 1

![Creating the test user](./screenshots/lab%201%20%231%20%281%29.png)
*Creating the test user.*

![Lab 1 step 2](./screenshots/Lab%201-2.png)
*Resetting Temporary Passwords*

![Verifying user status and lifecycle control](./screenshots/Lab1%20%233%20%281%29.png)
*Verifying user status and lifecycle control.*

### Lab 2

![Assigning users to groups (RBAC)](<img width="1318" height="548" alt="lab2 #1" src="https://github.com/user-attachments/assets/d3ad9d39-ffdc-487c-82ad-8f2cbc7842b3" />
)
*Assigning users to groups (RBAC): the Engineering-Team group with its member.*

![Analyzing authentication and sign-in logs](./screenshots/Lab2-2.png)
*Account lifecycle.*

![Application onboarding (Zoom integration)](./screenshots/Lab%202-3.png)
*Account lifecycle.*

![Account lifecycle](./screenshots/Lab%202-4.png)
*Analyzing Authentication and Sign-in Logs*

### Lab 3

![SAML configuration](./screenshots/Lab%233.2%20%281%29.png)
*Appliation Onboarding*

## 6. Recommendation
Assign access to groups, not individuals, so permissions stay clean and manageable as the team changes. Automate provisioning with SCIM so access is ready on day one, and disable accounts promptly when people leave.

## 7. What I learned and would do differently
Group-based access saves time and stops access drift. Sign-in logs work like security cameras: they show exactly why a login failed, so you can fix it fast instead of guessing.

Next time I would map out the group structure before building and capture screenshots as I go, so the evidence is organized from the start.
