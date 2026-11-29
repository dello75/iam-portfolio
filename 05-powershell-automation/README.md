# Project 5: PowerShell Automation

**Labs 11, 16 | Microsoft Graph, Okta API & PowerShell**

## 1. Scenario
Project 3 automated access with rules. This project goes one level deeper and uses PowerShell to do routine IAM work through the Microsoft Graph and Okta APIs.

## 2. Business problem
Clicking through admin consoles for repeat tasks is slow and inconsistent, and duplicate accounts build up over time.

## 3. Access risk
- Duplicate accounts are extra identities that nobody reviews
- Automation that deletes without checking can remove the wrong accounts

## 4. What I built
- **API connections:** Created an Okta API token and connected PowerShell to Microsoft Graph and the Okta API.
- **Automated account change:** Automated a user account change and confirmed in Entra ID that the test user showed as disabled.
- **Duplicate cleanup:** Ran a duplicate-detection script in simulation mode on an 11-account export. It matched accounts by email and flagged 5 duplicates across 4 users without changing anything. Code and write-up: [iam-duplicate-lab](https://github.com/dello75/iam-duplicate-lab).

## 5. Evidence


<img width="973" height="561" alt="11 1" src="https://github.com/user-attachments/assets/daa54967-5350-4e14-99b6-78a55abecc41" />

*Registering an App.*

<img width="897" height="683" alt="11 2" src="https://github.com/user-attachments/assets/60048c77-7dbf-4857-b540-3b532d22ee0f" />


*API permissions.*

<img width="1313" height="638" alt="11 3" src="https://github.com/user-attachments/assets/43cf76fd-cc87-48fb-bb9a-bdac5693d977" />

*API permissions.*

<img width="669" height="478" alt="11 6" src="https://github.com/user-attachments/assets/bd4f0a95-d794-4403-9998-21d0307a9cf7" />

*Generating a Okta API token.*

<img width="1313" height="869" alt="11 31" src="https://github.com/user-attachments/assets/82623312-651f-421b-be00-1de39ef92d7a" />

*Automating Provisioning & Group Assignment.*

<img width="835" height="102" alt="11 32" src="https://github.com/user-attachments/assets/eb5dbb08-8a44-4ae8-91c8-251b2e2abcd1" />

*Verifying the user was created.*

<img width="2412" height="934" alt="11 34" src="https://github.com/user-attachments/assets/471c0bc4-93ce-4991-a26a-c1a652b4c203" />

*Automated Provisioning & Group Assignment [Lab 11] - Using invoke-RestMethod against Micorsoft Graph endpoints to create a new user (alex lee) and security group (Engineering Team), then assigning group membership programmatically.*

<img width="1434" height="293" alt="11 37" src="https://github.com/user-attachments/assets/ab8c3c02-a3f2-475d-971b-c7a887d47a83" />


*Deprovisioning a User.*

<img width="802" height="602" alt="11 38" src="https://github.com/user-attachments/assets/926c25eb-2274-441f-b0c1-ff33ae201132" />

*Validating user status.*


<img width="595" height="483" alt="16 1" src="https://github.com/user-attachments/assets/85b8229c-42f2-4328-9cb3-354b68ace140" />

*Input User Export & Account Dataset [Lab 16] - Inspecting the raw users.csv identity export (11 accounts across 6 unique users) containing active and disabled duplicate records sharing email addresses.*

<img width="979" height="833" alt="16 2" src="https://github.com/user-attachments/assets/39545381-1198-4424-bcf6-52cb62573b5f" />

*PowerShell Duplicate Detection Logic [Lab 16] - Inside Find-Duplicates.ps1--grouping records by email ( Group-Object) and applying primary selection priority rules (account type, active status, and oldest creation date) in simulation mode.*

<img width="1040" height="614" alt="16 3" src="https://github.com/user-attachments/assets/8816ef93-f1bc-42d1-be61-34d20bea6553" />

*PowerShell Duplicate detection logic pt 2.*

<img width="1028" height="727" alt="16 4" src="https://github.com/user-attachments/assets/8a1740d3-4c74-4867-bde1-ad826af51dbf" />

*Simulation Run & CSV Audit Output [Lab 16] - Executing Find-Duplicates.ps1 and viewing duplicate-cleanup-report.csv--keeping 6 primary accounts and flagging 5 duplicates accross 4 users without making destructive changes.*

<img width="872" height="874" alt="16 5" src="https://github.com/user-attachments/assets/82415698-7c54-4924-b2c5-7d5f120771cb" />

*Duplicate Cleanup Simulation Report - Formal summary report documenting the 5 flagged accounts, root-cause hypothesis (HRIS/identity sync mismatch), and nect steps pending IAM Lead approval before disabling/removing accounts.*




## 6. Recommendation
Report first, delete second. Run the script in simulation mode, review the results, get approval, then make changes.

## 7. What I learned and would do differently
Automation is great at routine work, but you map the room first and check what it picked up before you empty the bin.

Next time I would match on employee ID as well as email, so two different people who share an email wouldn't get flagged as the same person.
