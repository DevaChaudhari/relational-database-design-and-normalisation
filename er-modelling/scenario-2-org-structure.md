# Scenario 2 — Department / Division / Employee / Project

An organizational structure: divisions contain departments, departments and
divisions each have an employee who manages/runs them, employees work on
projects, and one employee type ("rover") needs extra attributes.

![Scenario 2 ER diagram](diagrams/scenario-2-erd.png)

## Open questions and decisions

| Unclear / missing in the brief | Decision taken |
|---|---|
| No IDs given for Department, Division, Employee, or Project | Used surrogate auto-increment keys for all four |
| Employee ↔ Project relationship is many-to-many | Introduced an `EMPLOYEE_PROJECT` bridge (associative) table carrying the assignment date |
| Whether the manager/runner reference should be part of a composite key | Kept it as an ordinary foreign key, not part of any primary key |
| Whether a manager is required | Assumed yes — the brief already describes managers as assigned |
| Whether "rover" is a separate entity or a kind of employee | Modeled as a 1:1 subtype of `EMPLOYEE` (specialization) |

## Entities

**DEPARTMENT** — `department_id` (PK), `department_name`, `division_id` (FK), `manager_employee_id` (FK)
**DIVISION** — `division_id` (PK), `division_name`, `runner_employee_id` (FK)
**EMPLOYEE** — `employee_id` (PK), `employee_name`, `employee_type`, `department_id` (FK)
**ROVER** — `employee_id` (PK, FK) — 1:1 subtype of EMPLOYEE, `rover_notes`
**PROJECT** — `project_id` (PK), `project_name`
**EMPLOYEE_PROJECT** — `employee_id` (PK, FK), `project_id` (PK, FK), `assigned_on`

## Relationships

- `DIVISION` **is a** `DEPARTMENT` grouping — one division to many departments
- `DEPARTMENT` **employs** `EMPLOYEE` — one department to many employees
- `DEPARTMENT` **manages** — a department is managed by one employee
- `DIVISION` **operates/runs** — a division is run by one employee
- `EMPLOYEE` **is a** `ROVER` — optional 1:1 specialization
- `EMPLOYEE` **assigned via** `EMPLOYEE_PROJECT` **has assignments** `PROJECT` — many-to-many, resolved through the bridge table
