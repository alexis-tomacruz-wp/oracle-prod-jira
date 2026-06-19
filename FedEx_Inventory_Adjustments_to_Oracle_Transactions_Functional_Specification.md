# FedEx Inventory Adjustments -> Oracle Transactions (Migration)
## Functional Specification Design

**Document ID:** BIZ-FedEx-Oracle-Migration  
**Version:** 1.0  
**Date:** 2026-06-19

---

## Document Control

### Change Record

| Version | Date | Author | Change Reference | JIRA Link |
|---|---|---|---|---|
| 1.0 | 2026-06-19 | Cursor Cloud Agent | Initial draft migrated from Helios/Confluence technical design | TBD |

### Approvers

| Version | Date | Approver Name | Title / Role | Status |
|---|---|---|---|---|
| 1.0 | TBD | TBD | Supply Chain Systems | Pending |
| 1.0 | TBD | TBD | Inventory Control | Pending |
| 1.0 | TBD | TBD | ERP Integration | Pending |

### Contents

1. Functional Overview  
2. Business Requirements  
3. Assumptions  
4. Business Logic  
5. Mapping  
6. Test Scenarios  
7. Exception Handling  
8. Open / Closed Issues  
9. Appendices

---

## 1 Functional Overview

This document defines the functional design for migrating **FedEx Flare inventory adjustment processing** from Helios to a dedicated integration service that posts transactions into Oracle.

### Scope

The new service must:
1. Accept (or consume) FedEx inventory adjustment payloads.
2. Normalize each transaction line into origin/destination inventory buckets and Oracle org/subinventory values.
3. Classify each movement into the correct Oracle transaction pattern:
   - Account Alias Issue / Receipt
   - Subinventory Transfer
   - Intransit Shipment + Receiving Receipt (for inter-org)
4. Generate Oracle API request payloads equivalent to Helios behavior.
5. Post to Oracle APIs:
   - `inventoryStagedTransactions`
   - `receivingReceiptRequests` (inter-org receive leg only)
6. Enforce idempotency using FedEx `trxNumber`.

### Out of Scope

- Home Try-On (HTO) flows and HTO-specific alias/remapping logic
- Manual admin Inventory Adjustment UI path (`InventoryAdjustment` records)
- Helios-only persistence/events/orchestration patterns:
  - `InventoryTransfer` domain records
  - SNS/SQS inventory event queues
  - Springfield on-hand DB triggers/tables
  - Post-transfer reservation side effects and finance journalization

### Business Benefit

- Preserves Oracle inventory posting behavior while decoupling from Helios monolith internals.
- Reduces migration risk by porting only conversion/posting logic required for parity.
- Improves maintainability of FedEx->Oracle integration logic in a dedicated service boundary.

### Intended Audience

- Supply Chain Engineering
- ERP Integration Team
- Inventory Control / Operations stakeholders

---

## 2 Business Requirements

| Requirement ID | Requirement Description |
|---|---|
| BR-1 | Service must accept FedEx Flare inventory adjustment messages and parse all `transactionDetails` lines. |
| BR-2 | Service must route behavior by `messageType` (`Inv_Adjustment`, `Inv_Movement`, `INV_TYPE`). |
| BR-3 | Service must support idempotent processing using `trxNumber` as the dedupe key. |
| BR-4 | Service must map FedEx inventory statuses to Oracle subinventory buckets using configured mapping (`FLARE_INV_STATUS_MAP`). |
| BR-5 | Service must map FedEx reason codes/descriptions to Oracle `reason_name`. |
| BR-6 | Service must classify each normalized movement as Account Alias, Subinventory Transfer, or Inter-org Shipment + Receipt. |
| BR-7 | Service must generate Oracle staged transaction payloads with required defaults and references. |
| BR-8 | Service must generate Oracle receiving receipt payloads for inter-org receive leg. |
| BR-9 | Service must resolve FedEx UPC (`itemCode`) to Oracle `item_number`. |
| BR-10 | Service must skip/no-op same-bucket moves and ignored transaction categories defined as out of scope. |

---

## 3 Assumptions

1. FedEx inbound payload schema remains compatible with Helios contract (`inventory` root, `transactionDetails[]` lines).
2. `trxNumber` is globally unique enough for idempotency in the target system.
3. Product resolution for `itemCode` (UPC) to Oracle `item_number` is available via PIM or equivalent reference table.
4. Oracle REST integrations for staged transactions and receiving receipts are available and authenticated.
5. For FedEx adjustments, organization is typically `3FED`; inter-org movement remains supported for edge cases.
6. Quantity in source lines (`trxQty`) is positive; sign is applied by classification rules.
7. Target service is not required to persist Helios domain objects/events to achieve Oracle posting parity.
8. Reason code and bucket mapping tables are configuration-driven and can be updated without code changes.

---

## 4 Business Logic

### 4.1 Inbound Interface

- Helios endpoint reference: `POST /fedex/v1/inventory-adjustment`
- Required header-level fields:
  - `trans_uuid`
  - `createdDate`
  - `fcyName`
  - `messageType`
  - `inventoryType` (required for `Inv_Adjustment` and `Inv_Movement`)
- Required line-level fields (`transactionDetails[]`):
  - `trxNumber`, `itemCode`, `trxQty`
  - `invAdjustmentType` (`s` issue, `a` receipt) for single-bucket adjustment messages
  - `fromInventoryType`, `toInventoryType` for `INV_TYPE`
  - `transReasonCode`, `reasonCodeDescription` (optional descriptive override)

### 4.2 Normalize Source Line to Movement

For each line, derive origin and destination bucket:

1. `Inv_Adjustment` / `Inv_Movement`:
   - `invAdjustmentType = s`: origin = mapped `inventoryType`, destination = `shrink`
   - `invAdjustmentType = a`: origin = `shrink`, destination = mapped `inventoryType`
2. `INV_TYPE`:
   - origin = mapped `fromInventoryType`
   - destination = mapped `toInventoryType`
3. If origin bucket == destination bucket, skip/no-op.

### 4.3 Reason Name Resolution

`reason_name` resolution order:
1. If `reasonCodeDescription` contains `-`, use trimmed text after first `-`.
2. Else map by `transReasonCode`.
3. Fallback to default configured mapping/error path if code unmapped.

### 4.4 Oracle Transaction Classification

Given normalized origin/destination organization + subinventory:

1. **Same organization**
   - If one side is `shrink` (virtual side): create one **Account Alias** transaction
     - Out of real bucket -> shrink: **Account Alias Issue** with negative quantity
     - Out of shrink -> real bucket: **Account Alias Receipt** with positive quantity
   - If neither side is `shrink`: create one **Subinventory Transfer** with positive quantity
2. **Different organizations**
   - Create **Intransit Shipment** staged transaction with negative quantity at origin
   - Create **Receiving Receipt** with positive quantity at destination (same shipment reference)

### 4.5 Account Alias Combination Rules

- Default alias combination: `SHRINK`
- For `reason_name = Recycling`:
  - If origin subinventory is `obsolete` -> `OBSOLESCENCE`
  - Else -> `DAMAGES DEBRAND`

### 4.6 Oracle Payload Construction

For staged transactions, apply common defaults:
- `source_code = "Springfield"`
- `transaction_mode = "2"`
- `use_current_cost_flag = true`
- UOM = `"Each"`

For receiving receipt requests:
- Include destination `organization_code`
- Reuse shipment reference for receipt matching
- Include `sold_to_legal_entity` from destination organization mapping

---

## 5 Mapping

### 5.1 FedEx Payload -> Normalized Line Mapping

| FedEx Field | Normalized Field | Mapping Rule |
|---|---|---|
| `trxNumber` | `external_id` | Primary idempotency key |
| `itemCode` | `upc` | Lookup to Oracle `item_number` |
| `trxQty` | `quantity` | Positive source quantity; sign applied later |
| `createdDate` | `transaction_date` | Use message timestamp (UTC) |
| `transReasonCode` / `reasonCodeDescription` | `reason_name` | Resolve via description override then code map |
| `inventoryType` + `invAdjustmentType` | `origin/destination` | For `Inv_Adjustment` / `Inv_Movement` |
| `fromInventoryType` / `toInventoryType` | `origin/destination` | For `INV_TYPE` |

### 5.2 Reason Code Mapping (FedEx -> Oracle)

| FedEx Code | Oracle `reason_name` |
|---|---|
| `CC` | Cycle Count |
| `DMG` | Damaged |
| `INVADJ` | Inventory adjustment |
| `OVERSHIPADJ` | Overshipment adjustment |
| `RCYCL` | Recycling |
| `WFRWB` | Wrong frame wrong bag |

Additional known status/reason mappings used by existing logic:
- `PRSN -> replen`
- `USED -> active`
- `DMGD -> damaged`
- `RWRK -> rework`
- `RSTG`, `QA` -> inactive
- `SHRINK`, `MISS` -> shrink
- `QRTN -> quarantine`
- `RETR -> obsolete`

### 5.3 Normalized Movement -> Oracle Transaction Type

| Condition | Oracle Transaction Type(s) | Quantity Sign |
|---|---|---|
| Same org, real bucket -> shrink | Account Alias Issue | Negative |
| Same org, shrink -> real bucket | Account Alias Receipt | Positive |
| Same org, real bucket -> real bucket | Subinventory Transfer | Positive |
| Different orgs | Intransit Shipment + Receiving Receipt | Shipment negative, Receipt positive |

### 5.4 Oracle Staged Transaction Field Mapping

| Oracle Field | Source |
|---|---|
| `item_number` | Product lookup result from `itemCode` (UPC) |
| `transaction_type_name` | Classification output |
| `transaction_quantity` | Signed quantity by transaction type |
| `transaction_date` | Normalized line date |
| `organization_name` | Origin organization |
| `subinventory_code` | Origin subinventory |
| `transfer_organization_name` | Destination organization (transfer/intransit only) |
| `transfer_subinventory` | Destination subinventory (transfer/intransit only) |
| `reason_name` | Reason mapping output |
| `account_alias_combination` | Alias rule output (account alias only) |
| `shipment_number` | Shared reference for intransit flow |
| `transaction_reference` | `trxNumber` or agreed internal reference |
| `external_system_transaction_reference` | External traceable reference |
| `source_line_id` / `source_header_id` | Stable deterministic ids |

### 5.5 Receiving Receipt Field Mapping (Inter-org only)

| Oracle Receipt Field | Source |
|---|---|
| `organization_code` | Destination org |
| `shipment_number` | Same as shipment leg |
| `sold_to_legal_entity` | Destination org->party mapping |
| Line `subinventory` | Destination subinventory |
| Line `item_number` | UPC lookup result |
| Line `quantity` | Positive normalized quantity |

---

## 6 Test Scenarios

| # | Scenario | Expected Result |
|---|---|---|
| 1 | `Inv_Adjustment`, `invAdjustmentType=s`, real bucket->shrink | One Account Alias Issue with negative quantity |
| 2 | `Inv_Adjustment`, `invAdjustmentType=a`, shrink->real bucket | One Account Alias Receipt with positive quantity |
| 3 | `INV_TYPE` from active->damaged in same org | One Subinventory Transfer with positive quantity |
| 4 | Inter-org transfer line | One Intransit Shipment + one Receiving Receipt |
| 5 | `reasonCodeDescription` contains `CODE - Custom Reason` | `reason_name` uses `Custom Reason` |
| 6 | `transReasonCode` mapped, no description override | `reason_name` from mapping table |
| 7 | Recycling from obsolete | Alias combination = `OBSOLESCENCE` |
| 8 | Recycling from non-obsolete | Alias combination = `DAMAGES DEBRAND` |
| 9 | Duplicate `trxNumber` replay | Line is skipped; no duplicate Oracle post |
| 10 | Origin bucket equals destination bucket | No-op, no Oracle API call |
| 11 | UPC not found in product lookup | Error path triggered; line not posted |
| 12 | Oracle staged API failure | Retry/error handling path + operational alert |

---

## 7 Exception Handling

| Error Scenario | Likely Cause | Action |
|---|---|---|
| Oracle API unavailable | Outage/network/auth issue | Retry with backoff; alert integration operations |
| Duplicate line received | Already-processed `trxNumber` | Skip as idempotent duplicate |
| Unmapped status/reason code | Mapping configuration gap | Route to dead-letter/error queue and create operational ticket |
| UPC cannot resolve to Oracle item | Product master mismatch | Reject line and raise data-quality ticket |
| Invalid payload shape | Missing required field/schema drift | Reject payload and return/record validation error |
| Receipt leg fails after shipment leg created | Partial inter-org processing | Retry receipt leg with same shipment reference; flag for reconciliation |

---

## 8 Open / Closed Issues

| # | Issue | Owner | Status | Resolution / Notes |
|---|---|---|---|---|
| 1 | Final format for `transaction_reference` and `external_system_transaction_reference` | Integration Team | Open | Decide whether to use raw `trxNumber` or namespaced composite id |
| 2 | Source for `sold_to_legal_entity` mapping in target repo | ERP Team | Open | Confirm canonical org-party mapping source |
| 3 | Behavior for unknown `messageType` values | Engineering | Open | Recommend reject + alert, no default posting |
| 4 | Config ownership for status/reason mapping updates | Product + Ops | Closed | Maintain in centralized integration config with audit trail |

---

## 9 Appendices

### 9.1 Key Helios Parity References

- `wp/frontends/api/routes.py`
- `wp/frontends/api/handlers/fedex.py`
- `wp/logistics/fedex/inbound/repositories/inventory_adjustment_repository.py`
- `wp/logistics/fedex/inbound/schemas/inventory_adjustment.json`
- `wp/cases/inventory/onhand_transactions/event_handlers/inventory_transfer.py`
- `wp/cases/inventory/onhand_transactions/relations.py`
- `wp/cases/inventory/onhand_transactions/common.py`

### 9.2 Conceptual Example

Input:
- `messageType = Inv_Adjustment`
- `inventoryType = USED`
- `invAdjustmentType = s`
- `trxQty = 2`
- `transReasonCode = DMG`
- `itemCode = 123456789012`

Normalized:
- Move 2 units from `3FED / active` -> `shrink`

Oracle output:
- One staged **Account Alias Issue**
- `transaction_quantity = -2`
- `organization = 3FED`
- `subinventory = active`
- `account_alias_combination = SHRINK`
- `reason_name = Damaged`

### 9.3 Pseudocode Decision Tree

```text
if origin.org == destination.org:
  if origin.is_shrink or destination.is_shrink:
    emit AccountAliasIssue or AccountAliasReceipt
  else:
    emit SubinventoryTransfer
else:
  emit IntransitShipment
  emit ReceivingReceipt
```

