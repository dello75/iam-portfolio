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

*Connecting PowerShell to Microsoft Graph and the Okta API.*

*Test user showing as disabled in Entra ID.*

*Simulation output flagging the duplicate accounts.*

## 6. Recommendation
Report first, delete second. Run the script in simulation mode, review the results, get approval, then make changes.

## 7. What I learned and would do differently
Automation is great at routine work, but you map the room first and check what it picked up before you empty the bin.

[Add one thing you would do differently.]
