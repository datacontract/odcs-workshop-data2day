# Iterate your data contract

- set version to "1.0.0"
- set status to "active"
- Add examples for customer email address based on `data/*.json` via `examples: [...]`
- Make customer email address a required field `required: true` and test again
- Add a SQL quality check to ensure that the customer email address is valid (`NOT LIKE '%@%'`) and test again
- BONUS: add more constraints
  - for every order_id in line item, there must exist an order_id in the orders table
  - order_total must be greater than or equal to 0
  - think of additional own constraints or things you want to add

Documentation: https://bitol-io.github.io/open-data-contract-standard/latest/#sql

Reference for quality checks:

```
  properties:
  - name: field
    quality:
      - type: text
        description: Ensure that ...
      - type: sql
        description: Ensure that ...
        query: SELECT COUNT(*) FROM ... WHERE ...; 
        mustBe: 0
        # mustBeGreaterThan: 0
```
