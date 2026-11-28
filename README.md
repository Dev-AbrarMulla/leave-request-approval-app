# Leave Request & Approval App

A small low-code business app built on the Microsoft Power Platform: employees submit leave requests through a form, the manager approves or rejects by email, the request status updates automatically, and a dashboard shows leave by status, team and month.

Built in about a day as a portfolio project (Power Apps, Power Automate, Dataverse).

## The business problem

In many teams, leave requests still travel by email or paper. Requests get lost, managers have no single place to see what is pending, and HR has to retype everything into a spreadsheet to see who is off and when.

This app replaces that with one form, one approval step and one live view of leave.

## Who uses it

| Role | What they do |
|---|---|
| **Employee** | Fills in the leave request form and gets an email with the decision |
| **Manager** | Receives an approval request and approves or rejects it from email or the Approvals app |
| **HR** | Uses the dashboard to see pending, approved and rejected requests by team and month |

## The workflow

```
Employee submits form (Power Apps)
        |
        v
Request saved in Dataverse (Status = Pending, Days calculated)
        |
        v
Power Automate flow starts  -->  Approval sent to the manager
        |
        v
Manager approves / rejects
        |
        v
Flow updates Status to Approved / Rejected in Dataverse
        |
        v
Employee is notified by email
        |
        v
Dashboard shows the new counts (by status, team, month)
```

## What it automates

- Request capture: required fields enforced in the form (name, emails, team, leave type, dates).
- Number of leave days calculated automatically from the start and end dates.
- Status defaults to Pending when a request is created.
- Approval request sent to the manager with the request details.
- Status updated to Approved or Rejected based on the manager's decision.
- Email notification to the employee with the decision.
- Dashboard counts and charts refresh each time the screen opens.

## Tech used

- **Power Apps** (canvas app): submit form and dashboard screens, Power Fx formulas
- **Microsoft Dataverse**: `Leave Request` table (employee, manager, team, leave type, dates, days, reason, status, manager comments)
- **Power Automate**: cloud flow with Dataverse trigger, Approvals, condition, Update a row and Office 365 Outlook email
- **Power Platform solution**: exported as an unmanaged solution for import into another environment

## Screenshots

| | |
|---|---|
| **Submit form** | ![Submit form](screenshots/01-submit-form.png) |
| **Approval email** | ![Approval email](screenshots/02-approval-email.png) |
| **Flow run** | ![Flow run](screenshots/03-flow-run.png) |
| **Employee notification** | ![Employee notification](screenshots/04-employee-notification.png) |
| **Dashboard** | ![Dashboard](screenshots/05-dashboard.png) |

## How I used AI

I used an AI assistant (Claude) throughout the build:

- To turn the requirements into the Dataverse table design (columns, data types, required fields, choice values) and into the approval rules (who approves, what the outcomes are, what happens on each outcome).
- To suggest Power Fx formulas for the form, the days calculation and the dashboard counts, and the flow expressions for the approval email.
- To debug problems as I went. For example, the approval condition always rejecting requests because the outcome value was compared against the wrong text, and a dashboard formula failing because of a column name clash.

I built and tested each step myself in Power Apps and Power Automate, and I checked the results against test requests.

## How to import

1. In Power Apps, select an environment with Dataverse (a free Developer Plan environment works).
2. Go to **Solutions** > **Import solution** and choose `solution/LeaveRequestApp_1_0_0_1.zip`.
3. Set up the connections it asks for (Dataverse, Office 365 Outlook, Approvals).
4. Turn on the **Leave Request Approval** flow and open the app.

## Limitations and next steps

This is a demo, not a production system.

- The approver must be a user in the same Microsoft 365 tenant.
- The dashboard counts use fixed team and month lists, so new teams or months need a formula update.
- The dashboard uses non-delegable filters, which is fine for a small data set but not for large volumes.
- There is no manager comments capture or reminder for overdue approvals yet.
- Possible additions: look up the manager automatically from the employee's profile, add a balance check against leave entitlement, and add a Power BI report.
