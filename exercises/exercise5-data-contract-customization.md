# Data Contract Customization

- Create your custom JSON schema from `odcs/jsonschema/odcs-json-schema-v3.0.2.json` and name it `odcs-json-schema-v3.0.2.data2day.json`
- Add a regex pattern for the ID field so it always ends with “-v” followed by a number (use pattern with “.*-v\d+”)
- Allow only “draft”, “active”, “deprecated”, “retired” as status (use enum)
- Validate your data contracts with the new schema
    ```
    datacontract lint --schema odcs-json-schema-v3.0.2.data2day.json
    ```
- Fix the data contracts
