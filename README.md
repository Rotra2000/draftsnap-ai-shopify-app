# DraftSnap — AI Purchase Order to Shopify Draft Order App

> **Repository Type:** Architecture & Product Showcase *(Commercial source code is kept in a private repository).*

**DraftSnap** is an embedded Shopify application that eliminates manual B2B/wholesale order entry. Merchants upload PDF, Excel (`.xlsx`), CSV, or forwarded email Purchase Orders and convert them into validated Shopify Draft Orders in seconds — backed by structured AI extraction, SKU alias memory, and real-time inventory/pricing guardrails.

![PO Upload to Draft Order](assets/slide-1-upload.png)

---

## Key Capabilities

- **Multi-Format AI Purchase Order Extraction:** Parses PDF, XLSX, CSV, and email POs using the **Google Gemini API (`@google/genai`)** with strict structured output schemas for line items, SKUs, quantities, unit prices, and shipping addresses.
- **Automated Safety Guardrails:** Validates extracted line items against live Shopify inventory levels, variant availability, and price discrepancies before creating a Draft Order.
- **Smart SKU Alias Learning:** Maps supplier/buyer internal part numbers to canonical Shopify SKUs so repeat wholesale customers import cleanly without manual edits.
- **Inbound Email PO Inbox:** Dedicated merchant intake workflow capturing emailed wholesale POs directly into the review queue.
- **Production Shopify Integration:** Built with React Router v7, Shopify App Bridge, Prisma, Shopify Billing API (plan quota enforcement), and mandatory GDPR compliance webhooks.

---

## Processing Pipeline

```mermaid
flowchart LR
    A["PDF / XLSX / CSV / Email PO"] --> B["AI Extraction Engine (Gemini Structured Output)"]
    B --> C["SKU Alias Resolver (Prisma DB)"]
    C --> D["Inventory & Price Guardrails (Shopify GraphQL)"]
    D --> E["Merchant Review UI (Polaris)"]
    E --> F["Shopify Draft Order Created"]
```

---

## Visual Walkthrough

### Inventory & Price Guardrails
![Guardrails](assets/slide-2-guards.png)

### One-Click Shopify Draft Order Generation
![Draft Order Creation](assets/slide-3-draft.png)

### Smart SKU Alias Memory
![SKU Aliases](assets/slide-4-aliases.png)

### Automated Wholesale Email Inbox
![Email PO Inbox](assets/slide-5-inbox.png)

---

## Tech Stack

- **Framework:** React Router v7, TypeScript, Shopify App Bridge, Shopify Polaris
- **AI & Parsing:** Google Gemini API (`@google/genai`), structured JSON validation
- **Database & Billing:** Prisma ORM, PostgreSQL / SQLite session storage, Shopify Billing API
- **Testing & Deployment:** Vitest, Docker, Shopify Admin GraphQL (`2026-10`)
