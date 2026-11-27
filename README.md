# Allo Innaware – Recurring Task Tracker (Google Sheets + Apps Script)

Recurring task tracking, pending reports and manager escalation, built on Google Sheets and Apps Script. Files: `Code.gs`, `Sidebar.html`, `README.md`.

## Setup

1. Create a Google Sheet. Extensions → Apps Script. Paste `Code.gs`; add an HTML file named `Sidebar` and paste `Sidebar.html`.
2. Run `setupAll()` once and authorise (Spreadsheet, Mail, Triggers, Lock scopes). It builds all tabs and validations, seeds 4 demo tasks, and installs triggers (safe to re-run; no duplicate triggers).
3. **Run the tests first, while the placeholder data is still in place.** Run **Ops Tracker → Run all tests**. The tests depend on the seeded employees (`Employee A–D`, `employee.a@example.com` … `employee.d@example.com`) and on the `Manager Email` setting.
   - `runAllTests` is **destructive**: it clears Task Master, Completion Log and Escalation Log, reseeds the demo tasks, and overwrites the Manager row in Employees with the current `Manager Email`.
   - Email Mode defaults to `Dry Run`. Set it to `Live` first if you want Test 4 to send real emails (see "Email behaviour").
   - Results appear in the **Test Results** sheet. The original Email Mode is restored afterwards.
4. **Clear test data before going live.** Delete Task Master rows from row 2 down, and clear the Completion Log and Escalation Log. `setupAll` only reseeds demo tasks when Task Master is empty, so leftover test rows will stay.
5. **Enter real data.** In **Settings** set a real `Manager Email`. In **Employees** replace the placeholders with real names and emails (the identity check compares the signed-in Google account to the task's Employee Email). Add real tasks to Task Master.
6. Set `Email Mode = Live` when ready, and check the manager inbox yourself.
7. Set the **Apps Script project timezone** (see "Timezone") to match the `Timezone` setting.

## Sheets

| Sheet | Role |
|---|---|
| Task Master | Source of truth: task config + current cycle (cycle no., due date, status, escalation status). Add a row to add a task; no code change. |
| Employee Dashboard | Read-only view (A–I, M–O) + input cells (Ticket ID, Notes, Action = Submit). Submit via the sheet or the **My tasks** sidebar. |
| Completion Log | Append-only, one row per task cycle (ID `CMP-<task>-C<n>`). Warning-protected, not locked: users with edit access can still change it after a warning. |
| Escalation Log | One row per task cycle (`ESC-<task>-C<n>`): notification status, acknowledgement, remarks, completion status, resolution. |
| Manager Dashboard | KPIs, employee-wise, task-wise (filterable), colour-coded. Computed from the logs and Task Master on every refresh. |
| Settings / Employees / Execution Log / Test Results | Config, directory, run log, test output. |

## Menu (Ops Tracker)

| Item | What it does |
|---|---|
| My tasks (update here) | Opens the sidebar for the signed-in employee. |
| Refresh dashboards | Rebuilds the Employee and Manager dashboards. |
| Acknowledge escalation (manager) | Acknowledges the selected Escalation Log row. |
| Run setup | Runs `setupAll`. |
| Install triggers | Runs `setupTriggers` (removes and recreates this project's triggers). |
| Run all tests (resets data!) | Runs `runAllTests`. Destructive; see Setup step 3. |

## Settings

| Setting | Default | Notes |
|---|---|---|
| Manager Email | `manager@example.com` | Replace with a real mailbox. Escalation emails go only here. |
| Timezone | `Asia/Kolkata` | IANA timezone. |
| Working Days | `Mon,Tue,Wed,Thu,Fri` | Used only to skip non-working days for Daily tasks. |
| Daily Automation Hour | 6 | Hour (0–23) for the daily housekeeping trigger. |
| Escalation Check Minutes | 10 | Allowed: 1, 5, 10, 15, 30. |
| Escalation Grace Minutes | 0 | Minutes after the due time before escalating. |
| Email Mode | `Dry Run` | `Live` sends real email. `Dry Run` only logs, with status `Simulated (Dry Run)`. |
| Automations Enabled | `TRUE` | `FALSE` pauses the timed triggers only (see Known limitations). |
| Min Notes Length | 0 | Minimum characters of completion notes (0 = optional). |
| Test Now Override | blank | Blank = real clock. Format `yyyy-MM-dd HH:mm` to simulate time. |

After changing `Daily Automation Hour` or `Escalation Check Minutes`, run **Install triggers**.

## Adding a task

Add a row to Task Master (or use `createTask`). Required: Task ID (unique), Task Name, Assigned Employee (must exist in Employees), Task Frequency, Task Type, Expected Completion Time (`HH:mm`).

- **Frequency** is limited to the four dropdown values: `Daily`, `Every 7 days`, `Every 15 days`, `Every 30 days`. Any other cadence needs a code change.
- **Task Type** is `Ticket` or `Daily Status`. A Ticket task requires a Ticket ID at completion.
- **First cycle:** due today, or the next working day for Daily tasks, unless `Current Cycle Due Date` is filled in.
- Empty fields (employee email, frequency in days, cycle number, active, escalation status) are filled in by `processRecurringTasks`.

## Employee workflow

- Employees submit from the **My tasks** sidebar or by choosing `Submit` in the Action column of the Employee Dashboard.
- **Early submission is blocked.** A task in the `Upcoming` state (due date not reached) cannot be submitted. The sidebar shows "Not due yet."
- Ticket ID is mandatory when `Requires Ticket ID = Yes` (3–40 characters: letters, digits, `- _ . / #`). Completion notes are validated against `Min Notes Length`.
- A cycle accepts one completion only. A second submit for the same cycle is rejected.
- Late completions are accepted and logged with status `Late`.

## Manager workflow

To acknowledge an escalation: open the **Escalation Log**, select the row, then use **Ops Tracker → Acknowledge escalation (manager)** and enter remarks. The signed-in Google account must match `Manager Email`, otherwise the action is rejected.

## Recurrence policy

Cadence is anchored to the due date. After completion, next due = the first `due + k × frequency` that is strictly after both the current due date and the completion date. Late completion never shifts the cadence; skipped slots are not back-filled (the late completion is logged as `Late`). Daily tasks skip non-working days. A cycle only advances when a completion exists, so `processRecurringTasks` is idempotent. If a log row exists but the task row did not advance (crash mid-write), it self-heals on the next run.

## Status model (kept separate)

| Dimension | Values |
|---|---|
| Task status (Task Master) | Upcoming · Pending · Overdue · Inactive |
| Dashboard display status | Upcoming · Pending · Due Today · Overdue · Escalated - Awaiting Ack · Escalated - Acknowledged · Completed · Inactive |
| Escalation Status (Task Master) | None · Escalated · Acknowledged |
| Notification Status (Escalation Log) | Pending Send · Sent · Simulated (Dry Run) · Failed |
| Manager Acknowledgement | Pending · Acknowledged |
| Resolution Status | Open - Awaiting Acknowledgement · Open - Acknowledged, task still pending · Resolved (Acknowledged) · Resolved (Not Acknowledged) |

`Completed` (display only) means the task has a last-completed date and the next cycle is still upcoming.

## Email behaviour

- Escalation emails go **only to the manager**, never to employees.
- `Email Mode = Dry Run` (the default) sends nothing; the escalation is logged as `Simulated (Dry Run)`.
- `Sent` means Gmail (MailApp) accepted the message, not that it reached an inbox.
- Failed sends are retried on later escalation runs (every `Escalation Check Minutes`, 10 by default). After 3 attempts in total (`Retry Count` reaches 3) the system stops retrying; the error is kept in the Escalation Log.
- Standard MailApp daily quotas apply.
- In Live mode, **Test 4 sends two emails**: one for the same-day alert and one in the final "next cycle can escalate separately" step (PORTAL-C, cycle 2).

## Timezone

`setupAll` sets the **spreadsheet** timezone to the `Timezone` setting. Apps Script time-based triggers use the **project** timezone (`appsscript.json`, or Project Settings), which is separate. Set both to the same value. If you change `Timezone` later, update both and re-run **Install triggers**.

## Reliability

- A ScriptLock wraps all data-mutating paths: `processRecurringTasks`, `createTask`, `submitCompletion`, escalation sending and `acknowledgeEscalation`. Dashboard refresh, the `onEditSubmit` clear-cells step and `setupAll` are **not** locked.
- Deterministic IDs per task + cycle. The escalation row is created before sending, so reruns find it and never duplicate it.
- Failed sends retry as described under "Email behaviour".
- Header-based column mapping.
- Malformed rows: a row with a blank Task ID is skipped silently. Rows that fail validation (duplicate Task ID, unknown employee, invalid frequency, unsupported type, bad time) are skipped and logged as `WARN` in the Execution Log.

## Verification status (be honest in the demo)

| Item | Status |
|---|---|
| All modules, 4 tasks, 5 test scenarios | **Implemented** |
| Test suite (`runAllTests`, 27 checks incl. all 5 official tests, late completion, duplicate/auth/missing-ticket rejection, duplicate-escalation prevention, new-cycle escalation) | **Written, not yet executed**: run it in your sheet |
| Real email delivery | **Not verified**: run Test 4 in Live mode and confirm in the inbox |
| Concurrent trigger execution, DST/timezone edges | **Not verified** (locks and noon-anchored date math are in place) |
| Sidebar identity check, dashboard `Submit` via onEdit | **Not verified**: needs Workspace/Google accounts matching Employee Email |

## Known limitations

- **Sheet-level privacy:** the Employee Dashboard sheet shows all tasks to anyone with edit access. Per-employee isolation is enforced only for the sidebar and the onEdit submit (server-side email check). For true privacy, share per-employee copies or deploy the sidebar logic as a web app.
- **onEdit identity:** `Session.getActiveUser()` inside the installable `onEdit` trigger can return an empty value (or the owner's email) outside a single Workspace domain. The code then rejects the submission, so the sidebar is the reliable path for non-Workspace users.
- **Manager Dashboard is rebuilt on every refresh.** Manual edits and filter state are lost.
- **Employee Dashboard inputs (columns J–L) are tied to row position.** Reordering or deleting Task Master rows can misalign pending inputs. The Submit dropdown exists for 50 dashboard rows only, and Task Master validations cover 200 rows.
- **`Automations Enabled = FALSE` pauses only the timed triggers** (daily and escalation checks). Submissions and acknowledgements still work.
- **Expected completion time** is per task (`HH:mm`, company timezone).
- **Fixed frequencies:** only Daily, 7, 15 and 30 days are supported without code changes.