# Project 2: SSO, MFA & Conditional Access

**Labs 4, 5, 7 | Okta & Microsoft Entra ID**

## 1. Scenario
Project 1 covered how users get into the system. This project covers how they sign in once they're there.

## 2. Business problem
People with a separate password for every app get tired of them, reuse them, and end up calling the helpdesk. The company still needs sign-in to be secure.

## 3. Access risk
- A stolen or reused password is enough to get in
- A password alone treats every sign-in the same, even from an unfamiliar device or location

## 4. What I built
- **SSO:** Set up SAML single sign-on for Zoom. I mapped the metadata and endpoints between the identity provider and the app so users sign in once.
- **MFA in Okta:** Set up multi-factor rules so a stolen password isn't enough on its own.
- **Conditional Access:** Built Entra ID policies that ask for extra verification only when risk or device state calls for it.

## 5. Evidence

<img width="805" height="462" alt="Lab4#1" src="https://github.com/user-attachments/assets/53993d63-b2af-4eea-8541-535f5cd13b36" />

*Creating a custome enterprise app in Entra ID to set up single sign-on.*

<img width="712" height="561" alt="Lab4#2" src="https://github.com/user-attachments/assets/d32797d2-f105-4bb3-85d3-7245db4b9620" />

*Setting up SSO.*

<img width="594" height="475" alt="Lab4#3" src="https://github.com/user-attachments/assets/fb2ccd5c-247b-417e-ad27-85c77b8cd183" />

*Matching user profile attributes so the app knows who is signing in.*

<img width="732" height="598" alt="Lab5#1" src="https://github.com/user-attachments/assets/e309ba1c-9aa1-4f07-b7b9-d895339748b1" />

*Setting up MFA Policy*

<img width="959" height="685" alt="Lab5#2" src="https://github.com/user-attachments/assets/a2c405cf-4400-494f-ad83-44051c0f63a1" />

*Setting a rule that forces every user to complete MFA before accessing apps*

<img width="437" height="452" alt="Lab5#3" src="https://github.com/user-attachments/assets/8b27941e-ff66-472b-8b5a-e3ad5650e504" />

*Test Account to Validate MFA policy/rule*

<img width="404" height="482" alt="Lab5#4" src="https://github.com/user-attachments/assets/c008d7f1-fd1d-4f46-b247-f09bfe254291" />

*Test Account Signing in*

<img width="690" height="91" alt="Lab5#5" src="https://github.com/user-attachments/assets/f8abc877-c08a-4f88-917e-ea5da6289039" />

*Validating that the MFA Policy/Rule Works*

<img width="711" height="590" alt="Lab7#1" src="https://github.com/user-attachments/assets/ca99c64a-ca52-42c0-be6b-ad547579be1d" />

*Setting up Conditional Access*

<img width="732" height="195" alt="Lab7#2" src="https://github.com/user-attachments/assets/8c1cb603-9ee6-436f-a034-be5b7f49d391" />

*Activating policies that block old login methods and demand MFA for admins and outside logins*

<img width="451" height="447" alt="Lab7#3" src="https://github.com/user-attachments/assets/538f896a-f162-4447-8d96-136c7c4c7f68" />

*Marking our corporate office IP range as a trusted network location*

<img width="443" height="647" alt="Lab7#4" src="https://github.com/user-attachments/assets/3b132dca-c5f9-473b-af5a-2b1474a30b67" />

*Using the "What If" tool to test which security rules trigger when a user signs in from outside the office*











## 6. Recommendation
Use SSO so people sign in once, require MFA, and use Conditional Access to add extra checks only when the sign-in looks risky.

## 7. What I learned and would do differently
SSO is the fast lane, MFA is the ID check, and Conditional Access looks at the context before letting you in. Together they make sign-in secure without making it painful.

Next time I would run the Conditional Access policy in report-only mode first, so I could see who it would affect before turning it on.
