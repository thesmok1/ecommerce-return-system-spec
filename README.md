# Automated E-Commerce Return & Refund System — Functional & System Specification

A complete Business & System Analysis case study detailing the automation of product returns and payment refunds for a mid-sized e-commerce platform. This specification covers business impact modeling, As-Is / To-Be process flows (BPMN 2.0), Agile requirements (User Stories & Acceptance Criteria), REST API integration contracts, and edge-case mitigation.

---

## 1. Business Context, Problem Statement & Estimated Impact

*(Note: Operational metrics below represent modeled baseline assumptions for a mid-sized Baltic e-commerce retailer to demonstrate ROI and capacity planning.)*

* **Current State (As-Is):** The store processes approximately **1,200 return requests per month**. Customers submit requests via email or a generic support form. A support agent manually checks the order status in the CRM, verifies the 14-day return window, checks product category eligibility, generates a courier return label manually, and triggers a refund in the payment gateway once the warehouse confirms receipt.
* **Core Bottleneck:** Each request requires an average of **12 minutes** of manual handling (~**240 agent hours/month**). During peak periods, customer response times stretch to **24–48 hours**, increasing support backlog and negatively impacting repeat purchases.
* **Project Objective:** Automate eligibility validation, return label generation, and post-inspection refund execution for standard orders, eliminating manual intervention for routine cases.
* **Target Operational Impact:**
  * Automate roughly **75% of incoming requests** (~900 returns/month), saving an estimated **180 agent hours/month** (~1.1 FTE).
  * Reduce customer resolution time (receiving a return shipping label) from **24–48 hours to under 30 seconds**.

---

## 2. Process Modeling: As-Is vs. To-Be (BPMN 2.0)

### As-Is Process (Manual)
![As-Is Return Process BPMN](./bpmn-as-is.png)

### To-Be Process (Automated)
![To-Be Return Process BPMN](./bpmn-to-be.png)

### Swimlanes Architecture
The process is divided into three swimlanes: **Customer**, **Return Service (Backend)**, and **Support Agent**.

1. **As-Is Workflow (Manual):**
   * Customer sends a return inquiry -> Support Agent opens a ticket.
   * Agent manually verifies delivery date (≤ 14 days) and item condition rules.
   * If ineligible -> Agent sends a manual rejection email.
   * If eligible -> Agent generates a shipping label in the carrier portal, emails it to the customer, and manually initiates a refund after warehouse confirmation.

2. **To-Be Workflow (Automated):**
   * Customer submits `Order ID` and `Email` via a self-service return portal.
   * **Validation Gateway (Backend):** The system fetches order details via `GET /orders/{id}` and evaluates business rules:
     * *Order not found or > 14 days since delivery:* Immediate automated rejection with a clear reason code.
     * *Restricted item category (e.g., opened hygiene goods) or order value > 500 EUR:* Routed to the **Support Agent** lane with status `MANUAL_REVIEW`.
     * *All conditions met:* System automatically requests a return label from the logistics API, saves the request as `APPROVED`, and emails the PDF label and tracking number to the customer.
   * **Automated Payout:** Upon warehouse barcode scan (`Webhook: WAREHOUSE_RECEIVED`), the backend automatically triggers `POST /refunds` in the Payment Service Provider (PSP).

---

## 3. User Stories & Acceptance Criteria

### US-01: Self-Service Return Initiation (Standard Orders)
> **As a** registered or guest customer,  
> **I want to** submit a return request using my order number and email address without contacting support,  
> **so that** I can immediately receive a return shipping label and get my refund processed.

**Acceptance Criteria (`Given / When / Then`):**
* **Scenario 1: Successful Auto-Approval**
  * **Given** the order status is `DELIVERED`, the delivery date is within 14 calendar days, and the total return amount does not exceed 500 EUR.
  * **When** the customer selects the eligible item(s), chooses a return reason, and submits the form.
  * **Then** the system creates a return record with status `APPROVED`, generates a carrier PDF label, and sends it to the customer's email within 30 seconds.
* **Scenario 2: Expired Return Window**
  * **Given** 15 or more calendar days have passed since the order was marked `DELIVERED`.
  * **When** the customer attempts to initiate a return for that order.
  * **Then** the system blocks the submission and displays: *"The 14-day standard return window has expired. Please contact support for special assistance."*
* **Scenario 3: Duplicate Return Prevention**
  * **Given** an active or completed return request (`APPROVED` or `REFUNDED`) already exists for the selected item (`sku`).
  * **When** the customer submits a second return request for the same item.
  * **Then** the API rejects the request with HTTP `422` and displays: *"A return request for this item has already been submitted."*

---

### US-02: Escalation of High-Value or Restricted Returns
> **As a** customer support agent,  
> **I want** high-value or restricted return requests to be automatically routed to my CRM queue with pre-fetched order data,  
> **so that** I only spend time reviewing edge cases rather than standard returns.

**Acceptance Criteria (`Given / When / Then`):**
* **Scenario 1: Routing to Manual Review**
  * **Given** a return request exceeds 500 EUR in value or contains an item flagged under `restricted_categories`.
  * **When** the customer submits the return form.
  * **Then** the system sets the request status to `MANUAL_REVIEW`, creates a high-priority ticket in the CRM containing order metadata, and notifies the customer that their request will be reviewed within 4 business hours.

---

## 4. System Analysis & REST API Contract

### Sequence Diagram (Service Interaction)

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant UI as Return Portal (Frontend)
    participant API as Return Service (Backend)
    participant OMS as Order & Warehouse API
    participant CRM as Support CRM
    participant PSP as Payment Gateway

    Customer->>UI: Enters Order ID + Email
    UI->>API: POST /api/v1/returns (JSON)
    API->>OMS: GET /orders/{order_id}
    OMS-->>API: 200 OK (delivery_date, items, amount)

    alt Window expired (> 14 days) or duplicate request
        API-->>UI: 422 Unprocessable Entity (error_code)
        UI-->>Customer: Displays specific rejection message
    else High-value (> 500 EUR) or restricted category
        API->>CRM: POST /tickets (order_metadata, priority: HIGH)
        CRM-->>API: 201 Created (ticket_id)
        API-->>UI: 201 Created (status: MANUAL_REVIEW)
        UI-->>Customer: Displays "Review within 4 business hours"
    else Eligible (<= 14 days, <= 500 EUR, standard category)
        API->>OMS: POST /shipments/return-label
        OMS-->>API: 201 Created (tracking_number, label_url)
        API-->>UI: 201 Created (status: APPROVED, label_url)
        UI-->>Customer: Displays downloadable return label
    end

    Note over OMS,PSP: Triggered asynchronously upon warehouse scan (after return approval)
    OMS->>API: Webhook: WAREHOUSE_RECEIVED (inspection_status)
    alt inspection_status == GOOD
        API->>PSP: POST /refunds (payment_id, amount, idempotency_key)
        PSP-->>API: 200 OK (refund_id)
    else inspection_status == DAMAGED
        API->>CRM: POST /tickets (return_id, warehouse_photos)
        CRM-->>API: 201 Created (ticket_id)
    end
```

### Endpoint Specification: Create Return Request
* **Method & Path:** `POST /api/v1/returns`
* **Description:** Validates order eligibility, creates a return record, and triggers either label generation (`APPROVED`) or support escalation (`MANUAL_REVIEW`).

**Request Payload (`application/json`):**
```json
{
  "order_id": "ORD-2026-88412",
  "customer_email": "janis.berzins@example.lv",
  "items": [
    {
      "sku": "SHOE-RED-42",
      "quantity": 1,
      "reason_code": "WRONG_SIZE"
    }
  ]
}
```

**Success Response — Auto-Approved (`201 Created`):**
```json
{
  "return_id": "RET-99401",
  "status": "APPROVED",
  "refund_amount": 89.90,
  "currency": "EUR",
  "shipping_label_url": "https://cdn.store.lv/labels/RET-99401.pdf",
  "tracking_number": "LV123456789DPD"
}
```

**Success Response — Escalated to Support (`201 Created`):**
```json
{
  "return_id": "RET-99402",
  "status": "MANUAL_REVIEW",
  "review_sla_hours": 4,
  "ticket_id": "CRM-4510"
}
```



### Endpoint Specification: Create Return Request
* **Method & Path:** `POST /api/v1/returns`
* **Description:** Validates order eligibility, creates a return record, and triggers either label generation (`APPROVED`) or support escalation (`MANUAL_REVIEW`).

**Request Payload (`application/json`):**
```json
{
  "order_id": "ORD-2026-88412",
  "customer_email": "janis.berzins@example.lv",
  "items": [
    {
      "sku": "SHOE-RED-42",
      "quantity": 1,
      "reason_code": "WRONG_SIZE"
    }
  ]
}
```

**Success Response — Auto-Approved (`201 Created`):**
```json
{
  "return_id": "RET-99401",
  "status": "APPROVED",
  "refund_amount": 89.90,
  "currency": "EUR",
  "shipping_label_url": "https://cdn.store.lv/labels/RET-99401.pdf",
  "tracking_number": "LV123456789DPD"
}
```

**Success Response — Escalated to Support (`201 Created`):**
```json
{
  "return_id": "RET-99402",
  "status": "MANUAL_REVIEW",
  "review_sla_hours": 4,
  "ticket_id": "CRM-4510"
}
```

### Endpoint Specification: Create Return Request
* **Method & Path:** `POST /api/v1/returns`
* **Description:** Validates order eligibility, creates a return record, and triggers label generation.

**Request Payload (`application/json`):**
```json
{
  "order_id": "ORD-2026-88412",
  "customer_email": "janis.berzins@example.lv",
  "items": [
    {
      "sku": "SHOE-RED-42",
      "quantity": 1,
      "reason_code": "WRONG_SIZE"
    }
  ]
}
```

**Success Response (`201 Created`):**
```json
{
  "return_id": "RET-99401",
  "status": "APPROVED",
  "refund_amount": 89.90,
  "currency": "EUR",
  "shipping_label_url": "https://cdn.store.lv/labels/RET-99401.pdf",
  "tracking_number": "LV123456789DPD"
}
```

### Error Handling Matrix

| HTTP Status | Error Type | Trigger Condition | System Behavior & User Message |
| :--- | :--- | :--- | :--- |
| **400** | `Bad Request` | Invalid email syntax or empty `items` array. | Frontend highlights invalid fields before calling external services. |
| **404** | `Not Found` | `order_id` does not exist or `customer_email` does not match the order record. | Displays: *"Order not found. Please verify your order number and email address."* |
| **422** | `Unprocessable Entity` | Delivery date > 14 days ago or item already returned. | Displays localized message mapped to `error_code` (`RETURN_WINDOW_EXPIRED` / `ALREADY_RETURNED`). |
| **503** | `Service Unavailable` | Carrier API timeout (> 5s) during label generation. | Saves return as `PENDING_LABEL`, queues a background retry job, and informs the user that the label will arrive via email within 15 minutes. |

---

## 5. Edge Cases & Risk Mitigation

1. **Partial Returns on Discounted Orders (Pro-Rata Calculation):**
   * *Risk:* A customer buys two 50 EUR items with a 20 EUR cart-level promo code (paying 80 EUR total) and returns one item. Refunding the catalog price (50 EUR) causes financial loss.
   * *Mitigation:* The refund calculation engine must pull `net_paid_amount` per line item from the Order Management System (40 EUR) rather than catalog list price.
2. **Idempotency & Duplicate Refund Protection:**
   * *Risk:* Network retries or duplicate warehouse webhooks (`WAREHOUSE_RECEIVED`) could trigger double refunds in the payment gateway.
   * *Mitigation:* Enforce an idempotency key (`order_id` + `sku`) on both return creation and the `POST /refunds` payment request.
3. **Damaged Goods / Anti-Fraud Verification:**
   * *Risk:* Blindly issuing refunds upon parcel scan allows empty-box or damaged-item fraud.
   * *Mitigation:* The warehouse webhook payload must include an `inspection_status` flag (`GOOD` vs. `DAMAGED`). Automated refunds execute only when `inspection_status == GOOD`; `DAMAGED` items automatically route to a Support Agent ticket with attached warehouse photos.
