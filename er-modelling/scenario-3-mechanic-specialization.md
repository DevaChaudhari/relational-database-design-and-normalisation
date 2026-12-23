# Scenario 3 — Mechanic Specialization & Training

Aircraft mechanics are a specialization of employee, each mechanic has exactly
one of three specialties (engine, airframe, avionics), and mechanics take
training courses and have an employment history.

![Scenario 3 ER diagram](diagrams/scenario-3-erd.png)

## Open questions and decisions

| Unclear / missing in the brief | Decision taken |
|---|---|
| No IDs or data types given | Defined simple surrogate IDs and picked types per field |
| Whether each specialty needs extra information | Added a `qualification` field to each specialty subtype |
| Whether a mechanic can hold more than one specialty | Assumed exactly one, modeled as a disjoint subtype (`specializes in EN / AF / AV`) |
| Whether course info and each time a course is taken are the same thing | Split into a `MECHANIC_COURSE` record per attempt, separate from any reusable course catalog |
| Whether a mechanic can have multiple employment-history entries | Assumed one employment-history record per mechanic |

## Entities

**EMPLOYEE** — `employee_id` (PK), `employee_name`, `employee_type`
**MECHANIC** — `employee_id` (PK, FK) — 1:1 subtype of EMPLOYEE, `specialty_code`
**ENGINE_MECHANIC** — `employee_id` (PK, FK), `engine_qualification`
**AIRFRAME_MECHANIC** — `employee_id` (PK, FK), `airframe_qualification`
**AVIONICS_MECHANIC** — `employee_id` (PK, FK), `avionics_qualification`
**MECHANIC_EMPLOYMENT_HISTORY** — `employee_id` (PK, FK), `date_hired`, `date_promoted`, `date_terminated`
**MECHANIC_COURSE** — `course_record_id` (PK), `employee_id` (FK), `course_date`, `course_type`, `certification`, `performance`

## Relationships

- `EMPLOYEE` **is a** `MECHANIC` — 1:1 specialization
- `MECHANIC` **specializes in** exactly one of `ENGINE_MECHANIC` / `AIRFRAME_MECHANIC` / `AVIONICS_MECHANIC` — disjoint subtype
- `EMPLOYEE` **has employment history** `MECHANIC_EMPLOYMENT_HISTORY` — one record per mechanic
- `MECHANIC` **takes** `MECHANIC_COURSE` — one mechanic to many course records
