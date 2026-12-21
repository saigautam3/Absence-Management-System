# Absence Management System — KPMG HackNow 2026

> **Interactive project website:** [Open the Absence Management System showcase](https://github.com/saigautam3/Absence-Management-System/blob/main/index.html)

A ServiceNow-based Absence Management System developed for **KPMG HackNow 2026** by **Team NowHackers**. It organizes employee absence requests, leave-balance validation, manager approvals and role-specific access in one workflow-driven application.

![ServiceNow](https://img.shields.io/badge/Platform-ServiceNow-1B8ACB?style=for-the-badge&logo=servicenow&logoColor=white)
![KPMG HackNow](https://img.shields.io/badge/Event-KPMG%20HackNow%202026-003B5C?style=for-the-badge)
![Service Portal](https://img.shields.io/badge/UI-Service%20Portal-00A5A8?style=for-the-badge)

---

## 1. Project overview

Manual or disconnected absence processes can make it difficult to track requests, confirm leave availability, identify approvers and maintain consistent records. This project brings those activities into a structured ServiceNow application.

### What it addresses

- Unclear request status and approval ownership.
- Manual effort in checking available leave.
- Delayed or inconsistent approval handling.
- Limited visibility for employees, managers and HR.
- Disconnected leave-category, balance and request records.

### Main capabilities

| Capability | Purpose |
|---|---|
| Leave type management | Defines available leave categories, descriptions and annual allocations. |
| Leave balance tracking | Stores allocated, used and remaining days by employee, leave type and year. |
| Absence request submission | Captures leave type, dates, reason and employee information. |
| Requested-day calculation | Calculates the requested duration and stores it on the request. |
| Balance validation | Checks the request against available leave balance. |
| Manager approval | Routes submitted requests through an approval workflow. |
| Approval-based balance update | Updates leave usage when a request is approved. |
| Holiday calendar | Stores holiday dates, types, regions and applicable years. |
| Role-specific dashboards | Separates employee, manager and HR entry points. |

## 2. Technology and platform

### ServiceNow implementation

- ServiceNow dedicated Personal Developer Instance (PDI).
- Application: `Absence Management System`.
- Application scope: `x_snc_absence_ma_0`.
- Service Portal for the user interface.
- Flow Designer for approval automation.
- Business Rules for server-side validation and balance updates.
- Service Portal widget Server Scripts and Client Controllers.
- Custom tables, reference fields, roles and Access Control Lists (ACLs).

### Repository showcase

`index.html` is a standalone portfolio website built using **HTML5, CSS3 and vanilla JavaScript**. It includes responsive layouts, animated visual elements, hover states, navigation and interactive detail panels.

**Architecture distinction:** this repository website presents the project. It is not a replacement for the ServiceNow application, its database, its Flow Designer workflow or its security configuration.

## 3. Application architecture

```text
Employee / Manager / HR Administrator
                 |
                 v
             Service Portal
                 |
       Router / Employee / Manager / HR
                 |
          Service Portal Widgets
                 |
    HTML + CSS + Client Controllers
          + Server Scripts
                 |
       ServiceNow Application Scope
                 |
   +-------------+----------------+
   |             |                |
Custom Tables  Business Rules  Flow Designer
   |             |                |
   +-------------+----------------+
                 |
          ServiceNow Records
```

The portal is named **Absence Management**, uses suffix `absence`, and has homepage ID `abs_router`.

### Portal routing

The `Router Widget` (`router-widget`) selects a destination page based on the current user's role. The recorded priority is:

1. HR administrator → `abs_hr`
2. Manager → `abs_manager`
3. Employee → `abs_employee`

Its client controller uses `$location.search('id', ...)` to navigate to the page returned by the server. The router initially appeared blank because its page did not contain the required Container → Row → Column layout and widget instance. Adding those elements resolved the issue.

## 4. Roles and access model

Three application roles were created:

| Role | Intended user | Purpose |
|---|---|---|
| `absence_employee` | Employee | Employee absence features and own leave information. |
| `absence_manager` | Manager | Manager approval features. |
| `absence_hr_admin` | HR administrator | HR administration entry point. |

| Page ID | Page | Role restriction |
|---|---|---|
| `abs_router` | Router | Unrestricted entry; routes by role. |
| `abs_employee` | Employee Dashboard | `absence_employee` |
| `abs_manager` | Manager Dashboard | `absence_manager` |
| `abs_hr` | HR Dashboard | `absence_hr_admin` |

Three table-level role names were recorded:

- `x_snc_absence_ma_0_holiday_calendar.x_snc_absence_ma_0.holiday_calendar_user`
- `x_snc_absence_ma_0_leave_balance.x_snc_absence_ma_0.leave_balance_user`
- `x_snc_absence_ma_0_absence_request.x_snc_absence_ma_0.absence_request_user`

The instance inventory showed 16 Access Control records and seven Role records at the time of capture. The complete ACL definitions and all seven role names were not preserved in the available notes. A portal page restriction alone should not be treated as a substitute for table- and field-level ACL enforcement.

## 5. Data model — four custom tables

### 5.1 Leave Type

Defines the leave categories available in the application.

| Field | Configuration | Explanation |
|---|---|---|
| `name` | String, 80 | Leave category name. |
| `description` | String, 255 | Description of the leave category. |
| `annual_allocation` | Numeric | Annual allocation associated with the type. |
| `active` | Boolean, default true | Controls availability for selection. |
| System fields | Standard | ServiceNow record metadata. |

### 5.2 Leave Balance

Stores an employee's balance for a leave type and leave year.

| Field | Configuration | Explanation |
|---|---|---|
| `employee` | Reference → `sys_user` | Employee who owns the balance. |
| `leave_type` | Reference → Leave Type | Leave category for the balance. |
| `leave_year` | Year / numeric | Year to which the balance applies. |
| `allocated_days` | Numeric | Total days allocated. |
| `used_days` | Numeric | Days consumed through approved absence. |
| `remaining_days` | Numeric | Available days remaining. |
| System fields | Standard | ServiceNow record metadata. |

### 5.3 Absence Request

The central transaction table. Each record represents one employee absence request.

| Field | Configuration | Explanation |
|---|---|---|
| `employee` | Reference → `sys_user` | Employee submitting the request. |
| `manager` | Reference → `sys_user` | Manager associated with the request. |
| `absence_type` | Reference → Leave Type | Requested leave category. |
| `start_date` | Date | First day of absence. |
| `end_date` | Date | Last day of absence. |
| `requested_days` | Numeric | Calculated request duration. |
| `reason` | String / text | Employee's reason. |
| `status` | Choice | Current request lifecycle state. |
| `manager_comments` | String / text | Retained manager comment field. |
| System fields | Standard | ServiceNow record metadata. |

Recorded status choices: `draft`, `submitted`, `pending_approval`, `approved`, `rejected`, `cancelled`.

The `Submitted On` and `Approved On` fields were removed during implementation. `Manager Comments` was retained; synchronization of approval comments into it was not confirmed.

### 5.4 Holiday Calendar

Stores holiday information for the application.

| Field | Configuration | Explanation |
|---|---|---|
| `holiday_name` | String | Holiday name. |
| `holiday_date` | Date | Holiday date. |
| `holiday_type` | Choice / text | Holiday classification. |
| `region` | String / choice | Region where it applies. |
| `applicable_year` | Year / numeric | Applicable year. |
| `description` | String / text | Additional details. |
| `active` | Boolean, default true | Indicates whether the record is active. |
| System fields | Standard | ServiceNow record metadata. |

### Relationships

- One Leave Type can be referenced by multiple Leave Balance records.
- One Leave Type can be referenced by multiple Absence Request records.
- One `sys_user` employee can have multiple balances and requests.
- One manager can be referenced by multiple requests.
- Absence Request is the central business transaction.
- Approval records are handled through `sysapproval_approver`.
- Holiday Calendar records are organized by date, year and region.

## 6. Business Rules

Three Business Rules were recorded.

| Business Rule | Timing | Order | Operations | Responsibility |
|---|---|---:|---|---|
| Calculate Requested Days | Before | 100 | Insert / Update | Calculates the requested duration and sets `requested_days`. |
| Validate Leave Balance | Before | 200 | Insert / Update | Validates the request against available employee balance. |
| Update Leave Balance on Approval | After | 300 | Update | Updates leave usage/balance when status changes to Approved. |

### Calculate Requested Days

Runs before the Absence Request is saved. It calculates the requested duration from the start and end dates and stores the result in `requested_days`.

### Validate Leave Balance

Runs before the record is saved. It checks the request against the employee's available balance for the selected leave type and relevant leave year.

### Update Leave Balance on Approval

Runs after an Absence Request update. It is intended to apply the balance change when the request status changes to Approved.

The exact scripts and edge-case behavior should be checked in the live PDI before claiming holiday/weekend exclusion, cancellation reversal or duplicate-update protection.

## 7. Flow Designer — Absence Request Approval

**Flow name:** `Absence Request Approval`

| Configuration | Recorded value |
|---|---|
| Trigger | Record Created |
| Table | Absence Request |
| Condition | Status is Submitted |

### Recorded sequence

1. Update Record.
2. Ask For Approval.
3. If — evaluate approval outcome.
4. Approved branch — Update Record.
5. Else/rejected branch — Update Record.

```text
Employee submits request
          |
          v
     Status: Submitted
          |
          v
   Flow is triggered
          |
          v
   Ask For Approval
          |
      +---+---+
      |       |
   Approved  Rejected
      |       |
      v       v
  Update     Update
  request    request
      |
      v
  Balance update by
  approval Business Rule
```

The revised request-submission server logic attempts to populate the manager from the current user's `sys_user.manager` field. A valid manager/approver relationship is important for successful approval routing.

## 8. Service Portal pages and widgets

### Pages

| Page ID | Page name | Purpose |
|---|---|---|
| `abs_router` | Router | Routes the signed-in user to a dashboard. |
| `abs_employee` | Employee Dashboard | Employee balances and leave request form. |
| `abs_manager` | Manager Dashboard | Pending approval work. |
| `abs_hr` | HR Dashboard | HR administrator entry point. |

### Widgets

#### Router Widget — `router-widget`

- Reads the current user's role context on the server.
- Selects the appropriate dashboard page ID.
- Client controller navigates using `$location.search('id', ...)`.
- Displays a loading message while routing.

#### Balance Cards — `balance-cards`

- Queries Leave Balance records for the current user and current year.
- Returns leave type, allocated, used and remaining values.
- Displays balance cards.
- Shows a no-balance state when no matching record exists.
- The documented client controller is a no-op; data retrieval is handled by the server script.

#### Request Leave Form — `request-leave-form`

- Loads active Leave Type choices.
- Captures leave type, start date, end date and optional reason.
- Inserts an Absence Request for the signed-in user.
- Sets initial status to `submitted`.
- Attempts to populate the manager from `sys_user.manager`.
- Client controller validates required inputs, calls `c.server.update()` and clears fields after success.
- Displays success or error feedback.

The first submission attempt failed. After revising the server script, the form displayed **“Leave request submitted successfully!”** and a record was inserted. The resulting Flow ended in Rejected during testing; manager/approver assignment was identified as a likely area to investigate.

#### Pending Approvals — `pending-approvals`

- Queries `sysapproval_approver` for approval records assigned to the current approver and in the requested state.
- Retrieves related Absence Request information.
- Supports an approval action that passes the approval record ID and decision to the server.
- Client controller calls `c.server.update()` to process the action.

The saved implementation notes contain only a partial copy of this widget's HTML. Refer to the live widget record for the complete final HTML, CSS and scripts.

## 9. Client Scripts

The instance inventory showed **three Client Script records** associated with the Absence Request table.

Client Scripts execute in the user's browser and are different from Service Portal widget Client Controllers. Common types include:

- `onLoad` — behavior when a form opens.
- `onChange` — behavior when a field changes.
- `onSubmit` — validation before form submission.

The exact names, types, field bindings, conditions and script bodies of the three records were not preserved in the available implementation notes. They are intentionally not guessed here. Open the three Client Script records in the dedicated PDI to add their exact configuration and scripts.

## 10. Update Set and instance inventory

| Item | Recorded information |
|---|---|
| Update Set | `KPMG Absence Management - HackNow 2026` |
| Scope at creation | Global |
| State | In Progress / current at recorded point |
| Application scope | `x_snc_absence_ma_0` |
| Application | Absence Management System |

Point-in-time artifact inventory:

| Artifact | Count |
|---|---:|
| Application Menu | 1 |
| Client Scripts | 3 |
| Form Sections | 6 |
| Lists | 7 |
| Modules | 4 |
| Service Portal | 1 |
| Access Controls | 16 |
| Roles | 7 |
| Business Rules | 3 |
| Flow | 1 |

These are inventory counts from the recorded point in development, not a guarantee of the current live instance state.

## 11. Testing observations

- Router page initially appeared blank because its page layout lacked the required Container → Row → Column structure. Adding the structure and Router Widget instance resolved it.
- Admin routing reached the HR dashboard.
- Balance Cards displayed its no-balance state when no matching Leave Balance record existed.
- The first Request Leave submission failed. After the server script was revised, submission succeeded and a record was inserted.
- A test Flow ended in Rejected while manager/approver assignment was being investigated.
- A test user and manager relationship were discussed to test the approval path; completion of that end-to-end test was not confirmed in the saved notes.

## 12. Items to verify in the live PDI

These are verification areas, not claims that each behavior is already implemented:

- Whether requested-day calculation excludes weekends and configured holidays.
- Whether balance validation runs at the intended request lifecycle stage.
- Whether approval updates a balance exactly once.
- Whether cancellation/reversal restores used and remaining balance.
- Behavior when an employee has no manager.
- Manager approval authorization and protection against unauthorized decisions.
- Whether manager comments are copied to `manager_comments`.
- Employee ownership and field-level restrictions through ACL tests.
- Final HR dashboard widgets, reports and data sources.
- Exact source and configuration of the three Client Scripts and full Pending Approvals widget markup.

## 13. Repository structure

```text
Absence-Management-System/
├── README.md     # Project overview and implementation documentation
└── index.html    # Interactive responsive project showcase
```

## 14. Run locally

No build system or package installation is required.

```bash
git clone https://github.com/saigautam3/Absence-Management-System.git
cd Absence-Management-System
```

Open `index.html` in a modern browser.

## 15. Project context

- **Event:** KPMG HackNow 2026
- **Team:** NowHackers
- **Platform:** ServiceNow
- **Application:** Absence Management System
- **Application scope:** `x_snc_absence_ma_0`

---

### Documentation accuracy

This README separates recorded implementation details from recommended checks. Where exact code or configuration was not preserved—especially the three Client Scripts, full ACL definitions and complete Pending Approvals widget markup—it explicitly identifies the gap rather than inventing details.
