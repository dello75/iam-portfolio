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
![[Creating the Test User]](./screenshots/lab%201%20%231%20%281%29.png)
*[Caption]*

![Lab1 #2](https://github.com/user-attachments/assets/c9969604-f866-44f2-b7c6-9db33d8014f3)


![[Verifying User Status & Lifecycle Control]](./screenshots/Lab1%20%233%20%281%29.png)
*[Caption]*

### Lab 2
<img width="1318" height="548" alt="lab2 #1" src="https://github.com/user-attachments/assets/bc4c2522-90c2-4044-b64e-dccdd807fbb0" />


![Lab22](https://github.com/user-attachments/assets/c30058e4-9930-44bf-ab4a-99211354a78a)
*[Caption]*

![Lab2 3](https://github.com/user-attachments/assets/2187417c-0f3f-4bf9-ad86-6b1d9ee2cedd)
*[Application Onboarding (Zoom Intergration]*

![Lab2 4](https://github.com/user-attachments/assets/95561e49-66a5-4ed6-ac97-980406e0531c)
*[Account Lifecycle]*

### Lab 3
![[SAML Configuration]](./screenshots/Lab%233.2%20%281%29.png)
*[Caption]*

## 6. Recommendation
Assign access to groups, not individuals, so permissions stay clean and manageable as the team changes. Automate provisioning with SCIM so access is ready on day one, and disable accounts promptly when people leave.

## 7. What I learned and would do differently
Group-based access saves time and stops access drift. Sign-in logs work like security cameras: they show exactly why a login failed, so you can fix it fast instead of guessing.

*[Add one thing you would do differently next time.]*
