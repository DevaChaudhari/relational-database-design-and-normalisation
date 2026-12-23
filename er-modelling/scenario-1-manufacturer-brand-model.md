# Scenario 1 — Manufacturer / Brand / Model

A manufacturer produces one or more brands, and each brand offers one or more
product models. The brief gave no keys or data types, so those were designed
from scratch.

![Scenario 1 ER diagram](diagrams/scenario-1-erd.png)

## Open questions and decisions

| Unclear / missing in the brief | Decision taken |
|---|---|
| Brand has no ID of its own | Added a surrogate `brand_id`, plus a `brand_code` so every brand is also uniquely identifiable by a business-facing code |
| No data types given for any field | Chose types by what each field represents: text for names/codes, `DECIMAL` for prices/measurements, `INT` for counts |
| Not clear whether foreign keys should be part of the primary key | Kept FKs separate from the PK — these are weak (non-identifying) relationships |
| Not stated whether a manufacturer or brand can exist with no products | Assumed no, to match the "one or more" wording in the scenario (mandatory participation on the "many" side) |

## Entities

**MANUFACTURER**
`manufacturer_code` (PK), `company_name`, `address`, `area_code`, `phone_number`, `account_number`

**BRAND**
`brand_id` (PK), `manufacturer_code` (FK), `brand_name`, `brand_level` — constrained to `'premium'`, `'mid-level'`, `'entry-level'`

**MODEL**
`model_id` (PK), `brand_id` (FK), `model_number`, `number_of_jets`, `number_of_motors`, `horsepower_per_motor`, `suggested_retail_price`, `hw_retail_price`, `dry_weight`, `water_capacity`, `seating_capacity`

## Relationships

- `MANUFACTURER` **produces** `BRAND` — one manufacturer to many brands, each brand belonging to exactly one manufacturer
- `BRAND` **offers** `MODEL` — one brand to many models, each model belonging to exactly one brand
