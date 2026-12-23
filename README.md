# Relational Database Design and Normalisation

Seven database design case studies in one place: turning loose business briefs into ER diagrams and relational schemas, writing a schema as working MySQL, mapping an EER model to relations, and normalising two redundant tables step by step to 3NF.

## Architecture

![Relational Database Design and Normalisation architecture](docs/architecture.png)

The work falls into two parts. Part 1 models a database from the top down: a business brief becomes a list of gaps and decisions, then an ER or EER diagram, then a relational schema, and for EliteVideo a MySQL script. Part 2 works from the bottom up: one wide table with repeated data is taken through 1NF, 2NF and 3NF until every attribute depends only on its table's key.

## What I learnt / practised

- **Resolving a vague brief before modelling**: each ER case study starts with a table of what the brief left unclear (no keys, no data types, unstated cardinality) and the decision I took for each one, 14 decisions across the three briefs
- **ER modelling patterns**: surrogate keys, a many to many relationship resolved with an `EMPLOYEE_PROJECT` bridge table, a 1:1 `ROVER` subtype, and disjoint mechanic subtypes (engine, airframe, avionics)
- **ERD to physical schema**: turning the EliteVideo ERD into `CREATE TABLE` statements with data types, primary keys, a composite key and foreign keys
- **Business rules as constraints**: `CHECK` constraints (no negative fees, no movies before 1900, a status limited to `IN` / `OUT` / `LOST`), `DEFAULT` values and `NOT NULL`
- **Changing an existing schema**: `ALTER TABLE` to add columns and constraints, and `UPDATE` with arithmetic, a condition and a subquery
- **EER mapping**: supertype and subtype tables for parking spaces, a 1:1 enforced with `UNIQUE`, and a foreign key pointed at a subtype so a booking can only reference a covered space
- **Normalisation**: choosing a primary key from sample rows, finding partial and transitive dependencies, and splitting tables through 1NF, 2NF and 3NF with a dependency diagram at each step
- **Update anomalies**: worked insertion, deletion and update anomalies from the dental appointments data, and how the 3NF design removes them

## Case studies

| # | Case study | What it covers | Result |
|---|---|---|---|
| 1 | [Product catalogue](er-modelling/scenario-1-manufacturer-brand-model.md) | Brief to ER diagram to schema | 3 tables |
| 2 | [Organisation structure](er-modelling/scenario-2-org-structure.md) | Management references, M:N bridge table, 1:1 subtype | 6 tables |
| 3 | [Mechanic specialisation](er-modelling/scenario-3-mechanic-specialization.md) | Disjoint subtypes, course records, employment history | 7 tables |
| 4 | [Parking lot](relational-mapping/parking_lot_relational_schema.md) | EER model mapped to a relational schema | 6 relations |
| 5 | [EliteVideo rentals](sql/elite_video_schema.sql) | ERD written as MySQL DDL, then altered and updated | 6 MySQL tables |
| 6 | [Staffing agency](normalisation/staffing_agency_normalisation.md) | One table normalised from 1NF to 3NF | 4 tables in 3NF |
| 7 | [Dental appointments](normalisation/dental_appointments_normalisation.md) | Update anomalies, then 1NF to 3NF | 4 tables in 3NF |

## Tools

- Visual Paradigm for the ER diagrams
- SQL in the MySQL 8 dialect
- Crow's foot ERD and EER notation
- Dependency diagrams for normalisation

## Project structure

```text
docs/
  architecture.png                        Overview diagram of the whole project
er-modelling/
  scenario-1-manufacturer-brand-model.md  Decisions, entities and relationships
  scenario-2-org-structure.md
  scenario-3-mechanic-specialization.md
  diagrams/                               ER diagram for each scenario (PNG)
  source/                                 Visual Paradigm project file for scenario 1
relational-mapping/
  parking_lot_relational_schema.md        EER model mapped to a relational schema
sql/
  elite_video_schema.sql                  DDL, updates and ALTERs for a DVD kiosk rental database
normalisation/
  staffing_agency_normalisation.md        1NF to 3NF with dependency diagrams
  dental_appointments_normalisation.md    Update anomalies, then 1NF to 3NF
  diagrams/                               Dependency diagram for each step
```

## Data

There are no external data files. The two small sample datasets used for normalisation are written into the write-ups as tables:

- [Staffing agency](normalisation/staffing_agency_normalisation.md): hours staff worked on hotel contracts (4 rows, 6 columns)
- [Dental appointments](normalisation/dental_appointments_normalisation.md): dentist and patient appointments with surgery allocations (6 rows, 7 columns)

## How to run

The SQL script is written for **MySQL 8.0.16 or later** (earlier versions parse `CHECK` constraints but do not enforce them).

```bash
# create an empty database and run the script
mysql -u root -p -e "CREATE DATABASE elitevideo;"
mysql -u root -p elitevideo < sql/elite_video_schema.sql
```

Or open `sql/elite_video_schema.sql` in MySQL Workbench, select a database and run the whole script. It drops and recreates the tables each time, so it is safe to run again.

The script creates the tables empty, so the `UPDATE` statements run without errors but change zero rows until you insert some sample movies, prices and rentals.

Everything else is Markdown and images, and renders directly on GitHub.

## Key results

- **Three ER models**: 16 tables across the product catalogue, organisation structure and mechanic specialisation designs, each with its documented decisions

  ![Organisation structure ER diagram](er-modelling/diagrams/scenario-2-erd.png)

- **EliteVideo schema**: six tables (PRICE, MOVIE, VIDEO, MEMBERSHIP, RENTAL, DETAILRENTAL) with named PK, FK and CHECK constraints, then extended with `detail_dayslate`, `vid_status` (default `IN`) and `price_rentdays` (default 3)
- **Parking lot**: six relations (STAFF, PARKINGLOT, SPACE, COVERED, UNCOVERED, BOOKING) mapped from the EER model
- **Staffing agency**: one table normalised into STAFF, WORK, CONTRACT and HOTEL
- **Dental appointments**: one table normalised into DENTIST, SURGERY_ALLOCATION, APPOINTMENT and PATIENT, with worked examples of all three anomaly types

## What I would explore next

- Add `INSERT` scripts with realistic sample data so every update can be tested end to end
- Write the three ER designs and the two 3NF designs as real DDL, and check that the anomalies can no longer happen
- Use a trigger or generated column to calculate `detail_dayslate` automatically
- Take the designs further to BCNF and see whether any of them change
- Port the schema to PostgreSQL and compare how constraints and `ALTER TABLE` behave

---

Devendra Chaudhari
