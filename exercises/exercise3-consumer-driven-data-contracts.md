# Consumer-driven Data Contracts

- Copy the provider-driven data contract “orders-v1.odcs.yaml” as a starting point for the consumer-driven on to “orders-v1.consumer-controlling.odcs.yaml”
- Consumer is only interested in order_id and order_total, not in line_items. Remove unused schema and unused properties
- Consumer requires orders to have an order_total of more than 0. Add the additional quality check.
- Make sure your consumer-driven data contract works:
    ```
    datacontract test orders-v1.consumer-controlling.odcs.yaml
    ```

Bonus: define an SQL view in “consumer-view.sql” that does the projection from the provider-driven contract, so you are sure to only work on that subset using export to SQL Query. Use `datacontract export --format sql-query` as a helper.
