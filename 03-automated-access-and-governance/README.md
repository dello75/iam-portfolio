# Project 3: Automated Access & Governance

**Labs 6, 8 | Okta & Microsoft Entra ID**

## 1. Scenario
After securing sign-in in Project 2, I looked at the step before it: who gets access in the first place, and how people ask for more.

## 2. Business problem
Adding people to groups by hand is slow and creates tickets. Ad hoc access requests leave no approval trail.

## 3. Access risk
- Access granted by hand is inconsistent
- Access with no end date piles up
- Nobody reviews what people still have

## 4. What I built
- **Attribute-based groups:** Built a group rule in Okta and a dynamic group in Entra ID, so anyone with Engineering as their department lands in the right team automatically.
- **Access packages:** Bundled a security group and a SAML app into one Entra ID package that users can request themselves.
- **Approvals with guardrails:** Required a justification and manager approval, set access to expire after 90 days, and scheduled recurring access reviews.
- **End-to-end test:** Requested the package as a test user and confirmed it showed as active in My Access.

## 5. Evidence

<img width="1106" height="580" alt="6 1" src="https://github.com/user-attachments/assets/55c33e7a-8946-481e-a2e4-fafa3c387540" />

*Okta Group Rule.*

<img width="908" height="578" alt="6 2" src="https://github.com/user-attachments/assets/4812c9ce-014d-4830-935e-8d0982f94ceb" />

*Entra ID dynamic membership rule.*

<img width="1156" height="566" alt="6 3" src="https://github.com/user-attachments/assets/bf71be5f-29b0-4a6b-bfa8-c9b5fab6dd89" />

*The resulting dynamic security group.*

<img width="807" height="163" alt="8 1" src="https://github.com/user-attachments/assets/862c3b51-2345-4418-824f-dbf7dae5703d" />

*Creating Access Review.*

<img width="1185" height="702" alt="8 2" src="https://github.com/user-attachments/assets/5ec74d34-79fe-4213-b5d9-2b17a084ae20" />

*New Access Package.*

<img width="875" height="489" alt="8 3" src="https://github.com/user-attachments/assets/334dfcb2-6959-4962-a14d-8a8911a8e0be" />

*Resources bundled: the group plus the SAML app.*

<img width="1162" height="655" alt="8 5 2" src="https://github.com/user-attachments/assets/cac4e838-65d6-41b1-826e-aadeae67396b" />

*Who can request: scoped to Engineering-Team only.*

<img width="1025" height="703" alt="8 8" src="https://github.com/user-attachments/assets/5f183f87-e0f7-4131-8fde-cab15a126425" />

*Approval settings: Justification required, manager approves, one stage.*

<img width="1320" height="1496" alt="8 6" src="https://github.com/user-attachments/assets/d08fc456-2665-4dba-885d-0d0a32d7db73" />

*Approval process manager gets approval.*

<img width="1320" height="1909" alt="8 7" src="https://github.com/user-attachments/assets/ff5b2bb9-db5c-4ae5-8b25-9651a84f179a" />

*Test user's My Access page: Package active, with an Extend option.*

## 6. Recommendation
Let attributes handle routine access automatically. Put everything else behind a request with approval, an expiry date, and regular reviews.

## 7. What I learned and would do differently
Attributes work like a room key you get at check-in: automatic and based on who you are. Access packages work like a front desk: you ask, someone approves, and the access ends on its own.

Next time I would test the group rule with users who have a blank or misspelled department, to see what happens at the edges before relying on it.
