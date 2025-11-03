# Task 2: Data Provider - Instructions

You are the product owner of the team shipment (SHIP). Your team owns the shipments bounded context and the operational shipment system.

## Shipment Data Model

This data model describes the structure of shipment data available in the operational shipment system.

| Field Name           | Type           | Description                                                   |
|---------------------|----------------|---------------------------------------------------------------|
| shipment_id          | string         | Unique identifier for the shipment                            |
| tracking_number      | string         | Carrier-provided tracking number                              |
| status               | string         | Current status (e.g., 'in_transit', 'delivered', 'exception') |
| origin               | string         | Origin location                                               |
| destination          | string         | Destination location                                          |
| carrier              | string         | Name of the carrier handling the shipment (e.g., DHL, Hermes) |
| carrier_service      | string         | Service level (e.g., 'express', 'standard')                   |
| created_at           | datetime       | Timestamp when the shipment was created                       |
| shipped_at           | datetime       | Timestamp when the shipment was shipped                       |
| expected_delivery_at | datetime       | Expected delivery timestamp                                   |
| delivered_at         | datetime/null  | Actual delivery timestamp (null if not delivered)             |
| last_update_at       | datetime       | Timestamp of the last status/location update                  |
| current_location     | string         | Most recent known location                                    |
| location_history     | array<object>  | List of past locations and timestamps                         |

## Example Shipments (JSON)

```json
{
  "shipment_id": "SHIP654321",
  "tracking_number": "1Z999BB20234567890",
  "status": "delivered",
  "origin": "Hamburg Port",
  "destination": "Frankfurt Office",
  "carrier": "FedEx",
  "carrier_service": "standard",
  "created_at": "2025-05-28T09:00:00Z",
  "shipped_at": "2025-05-28T12:00:00Z",
  "expected_delivery_at": "2025-05-30T17:00:00Z",
  "delivered_at": "2025-05-30T16:45:00Z",
  "last_update_at": "2025-05-30T16:45:00Z",
  "current_location": "Frankfurt Office",
  "location_history": [
    { "location": "Hamburg Port", "timestamp": "2025-05-28T12:00:00Z" },
    { "location": "Kassel Facility", "timestamp": "2025-05-29T08:30:00Z" },
    { "location": "Frankfurt Office", "timestamp": "2025-05-30T16:45:00Z" }
  ]
}
```

---

## Service Level Agreements (SLAs)

The operational shipment system has the following behaviour:

- **Data Retention:** 180 days for delivered shipments; deleted afterwards
- **Data Freshness:** Status updates every 5 minutes, location updates every 15 minutes
- **Business Hours & Support:** 24/7 data access, support available Mon-Fri 9-5 CEST
