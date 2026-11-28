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

*Group rule in Okta.*

*Dynamic group in Entra ID.*

*Access package with approval and expiration settings.*

*Test user's request showing active in My Access.*

## 6. Recommendation
Let attributes handle routine access automatically. Put everything else behind a request with approval, an expiry date, and regular reviews.

## 7. What I learned and would do differently
Attributes work like a room key you get at check-in: automatic and based on who you are. Access packages work like a front desk: you ask, someone approves, and the access ends on its own.

[Add one thing you would do differently.]
