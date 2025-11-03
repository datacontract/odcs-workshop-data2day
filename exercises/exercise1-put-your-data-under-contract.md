# Put your data under contract

1. Set up environment variables for a connection to Databricks using the environment variables provided by the trainers via https://yopad.eu/p/sas-2025-10-15-1day.
```
export DATACONTRACT_DATABRICKS_TOKEN=dapi...
export DATACONTRACT_DATABRICKS_SERVER_HOSTNAME=adb-...x.azuredatabricks.net
export DATACONTRACT_DATABRICKS_HTTP_PATH=/sql/1.0/warehouses/xxx
```

2. Use the **import** command to put the data available on Databricks under contract.
   - Tables in the format catalog.schema.table: 
       - data2day.orders-v1.orders
       - data2day.orders-v1.line_items
   - Command:
```
datacontract import \
  --format unity \
  --unity-table-full-name data2day.orders-v1.orders \
  --unity-table-full-name data2day.orders-v1.line_items \
  --spec odcs \
  --output orders-v1.odcs.yaml
```

3. Use the **test** command to check whether the data on Databricks confirm to the Data Contract

```
datacontract test orders-v1.odcs.yaml
```

4. Change physicalType in customerEmailAddress to integer, or remove a column, and run the tests again to see that they can fail as well

```
datacontract test orders-v1.odcs.yaml
```
     
5. Use the **export** command to create an HTML documentation of the data contract. 

```
datacontract export --format html orders-v1.odcs.yaml > orders-v1.odcs.html
```

6. Export to SQL DDL [exports](https://cli.datacontract.com/#export)

```
datacontract export --format sql orders-v1.odcs.yaml
```

7. Use the **catalog** command to create a data contract catalog.
   - Command: `datacontract catalog`
