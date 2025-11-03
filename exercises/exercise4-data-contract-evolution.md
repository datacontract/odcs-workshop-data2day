# Data Contract Evolution

- Introduce a new major version where the column “quantity” is introduced in the “line_items” table. It defaults to 1, but is still a breaking change for the data consumers.
  - New file `...-v2`
  - New ID `...-v2`
  - New db-schema `...-v2`
  - Set status to `draft`
  - Add property `quantity`
- Play the migration path manually.
  - deprecate v1
  - phase in v2
  - retire v1

Bonus: specify a lifecycle-policy.md in natural language with constraints and rules when one is allowed to switch to “active”
