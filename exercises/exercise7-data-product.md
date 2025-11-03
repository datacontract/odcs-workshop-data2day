# Define The Data Product

- Copy “odps/template.odps.yaml” to “orders.odps.yaml”
- Open “orders.odps.yaml” and fill in the following details
  - Define id, name, and status
  - Add an input port, linking to the data contract “odcs/order-created-events-v1.odcs.yaml” from the order application
  - Add two output ports, linking to the existing data contracts in v1 and v2: "orders-v1.odcs.yaml" and "orders-v2.odcs.yaml". As the version use only the major version. 
