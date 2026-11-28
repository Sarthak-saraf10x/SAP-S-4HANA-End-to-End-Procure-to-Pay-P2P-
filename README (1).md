# SAP S/4HANA End-to-End Procure-to-Pay (P2P): Arvind Motors Ltd., Mumbai

> Hands-on SAP S/4HANA Sourcing & Procurement (MM) project covering the complete P2P cycle, from master data to invoice verification, with MM–FI integration analysis. Executed in SAP S/4HANA on **27–28 November 2026**.

![SAP S/4HANA](https://img.shields.io/badge/SAP-S%2F4HANA-0FAAFF?logo=sap&logoColor=white)
![Module](https://img.shields.io/badge/Module-MM%20%7C%20FI%20Integration-blue)
![Process](https://img.shields.io/badge/Process-Procure--to--Pay-green)

---

## Table of Contents
1. [Project Overview & Objective](#1-project-overview--objective)
2. [Enterprise Structure & Master Data Setup](#2-enterprise-structure--master-data-setup)
3. [End-to-End P2P Process Architecture](#3-end-to-end-p2p-process-architecture)
4. [Step-by-Step Execution Walkthrough](#4-step-by-step-execution-walkthrough)
5. [MM–FI Integration & Accounting Impact](#5-mmfi-integration--accounting-impact)
6. [Key Learnings & Resume Bullet Points](#6-key-learnings--resume-bullet-points)
7. [Repository Structure](#7-repository-structure)

---

## 1. Project Overview & Objective

### Business Scenario
**Arvind Motors Ltd., Mumbai** (Company Code `SH89`) is an automotive manufacturer. **Plant `2401`** requires a raw-material component, **Material `500707`** (material type `SAJ2`, Raw Material), for production. The material is bought from an external vendor, **Precision Metalworks Ltd., Pune** (Business Partner `7220003481`).

### Objective
Execute the full **Procure-to-Pay** cycle in SAP S/4HANA. The project shows how a production need becomes a purchase requisition, a purchase order, a physical goods receipt, a verified vendor invoice, and finally a payable in the books, with every step integrated into Finance in real time.

### Skills Demonstrated

| Area | Capability |
|---|---|
| **Master Data** | Raw material master (`SAJ2`) across Basic, Purchasing, Plant/Storage and Accounting views; Business Partner vendor with FI and Purchasing roles (`FLVN00`, `FLVN01`) |
| **Procurement** | Purchase Requisition → Standard Purchase Order (`NB`), with price and delivery terms and document referencing |
| **Inventory Management** | Goods Receipt against PO (movement type `101`), unrestricted-use stock, material and accounting document generation |
| **Invoice Verification** | Logistics Invoice Verification with 3-way match (PO ↔ GR ↔ IR), tax code `I1` |
| **MM–FI Integration** | Automatic account determination (`OBYC`), GR/IR clearing, vendor sub-ledger and G/L postings |
| **Analysis** | PO history, stock overview, document flow and financial document review |

### Scenario at a Glance

| Item | Value |
|---|---|
| Company | Arvind Motors Ltd., Mumbai (`SH89`) |
| Material | `500707` (Raw Material, `SAJ2`) |
| Vendor | Precision Metalworks Ltd / Pune (`7220003481`) |
| Plant / Storage Location | `2401` / `RM01` |
| Quantity | 100 units |
| Net price | ₹2,500 per unit |
| Order value | **₹2,50,000** (excl. tax) |
| Currency | INR |
| Execution window | 27–28 November 2026 |

### Execution Timeline

| Date / Time (system clock) | Activity | Result |
|---|---|---|
| 27-11-2026, ~17:20 | Vendor maintained in `BP`, role `FLVN01` (Purchasing) | BP `7220003481`, changes saved |
| 27-11-2026, ~23:25 | Material created in `MM01` | Material `500707` created |
| 27-11-2026, ~23:39 | Purchase Requisition created in `ME51N` | PR `0010002502` |
| 27-11-2026, ~23:47 | Purchase Order created in `ME21N` | Standard PO - NB `4600002091` |
| 28-11-2026, ~00:06 | Goods Receipt posted in `MIGO` | Material document `6000000490` |
| 28-11-2026, ~16:44 | Invoice posted in `MIRO` | Invoice document `5220260158` |

---

## 2. Enterprise Structure & Master Data Setup

### 2.1 Organizational Units

| Organizational Unit | Technical Field | Value Used | Description / Role in the Scenario |
|---|---|---|---|
| Company Code | `BUKRS` | `SH89` | Arvind Motors Ltd., Mumbai; legal entity for balance sheet and P&L |
| Plant | `WERKS` | `2401` | Manufacturing plant receiving the material; also the valuation area in S/4HANA |
| Storage Location | `LGORT` | `RM01` | Raw material store within Plant `2401` |
| Purchasing Organization | `EKORG` | `261` | Owns purchasing conditions and negotiates with vendors |
| Purchasing Group | `EKGRP` | `001` | Buyer group responsible for the procurement |
| Currency | `WAERS` | `INR` | Transaction and company code currency |

### 2.2 Master Data Parameters

| Master Data | Parameter | Value |
|---|---|---|
| **Material Master** | Material Number | `500707` |
| | Material Type | `SAJ2` (Raw Material) |
| | Industry Sector | `M` (Mechanical Engineering) |
| | Valuation Class | `3000` (Raw Materials) |
| | Price Control | `V` (Moving Average Price) |
| | Views Maintained | Basic Data, Purchasing, General Plant Data / Storage, Accounting |
| | Org Levels | Plant `2401`, Storage Location `RM01` |
| **Vendor (Business Partner)** | BP Number | `7220003481` |
| | BP Name | Precision Metalworks Ltd / Pune |
| | BP Roles | `FLVN00` (Supplier, FI) and `FLVN01` (Supplier, Purchasing) |
| | Company Code Data | `SH89` (FI role) |
| | Purchasing Org Data | `261` (Purchasing role) |
| | Order Currency | `INR` |
| | Payment Terms | `0001` (With Instalment, as displayed in the system) |

---

## 3. End-to-End P2P Process Architecture

```mermaid
flowchart TD
    subgraph MD["📁 Master Data"]
        A["MM01<br/>Material 500707<br/>Type SAJ2"]
        B["BP<br/>Vendor 7220003481<br/>FLVN00 + FLVN01"]
    end

    subgraph PROC["🛒 Procurement - Plant 2401 / Purch Org 261"]
        C["ME51N<br/>Purchase Requisition<br/>0010002502"]
        D["ME21N<br/>Standard PO - NB<br/>4600002091"]
    end

    subgraph INV["📦 Inventory Management"]
        E["MIGO<br/>Goods Receipt<br/>Mvmt Type 101<br/>Mat Doc 6000000490"]
    end

    subgraph IV["🧾 Invoice Verification - SH89"]
        F["MIRO<br/>Invoice Doc 5220260158<br/>Tax Code I1<br/>3-Way Match"]
    end

    subgraph FI["💰 Finance Integration"]
        G[("Accounting Doc at GR<br/>Dr 12610000 / Cr GR-IR")]
        H[("Accounting Doc at IR<br/>Dr GR-IR / Cr Vendor")]
    end

    I["ME23N / MMBE / FB03<br/>Document Flow & Review"]

    A --> C
    B --> D
    C -->|"PR converted to PO"| D
    D -->|"PO reference"| E
    E -->|"BSX / WRX"| G
    E -->|"GR reference"| F
    D -->|"PO reference"| F
    F -->|"WRX / Vendor"| H
    G --> I
    H --> I
```

### Three-Way Match Logic

```
   ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
   │ Purchase     │     │ Goods        │     │ Vendor       │
   │ Order (PO)   │     │ Receipt (GR) │     │ Invoice (IR) │
   │ 4600002091   │     │ 6000000490   │     │ 5220260158   │
   └──────┬───────┘     └──────┬───────┘     └──────┬───────┘
          └────────────────────┼────────────────────┘
                               ▼
                 Match within tolerances? ──► Yes: post invoice
                                          └─► No: block for payment
```

---

## 4. Step-by-Step Execution Walkthrough

### 4.1 Material Master Creation (`MM01`)

**Business purpose:** Define the item to be procured and control how it is purchased, stored and valued.

**Navigation:** `Logistics → Materials Management → Material Master → Material → Create (General) → Immediately` (T-Code `MM01`)

| Initial Screen / View | Key Fields Maintained |
|---|---|
| **Initial Screen** | Industry Sector `M` (Mechanical Engineering), Material Type `SAJ2` (Raw Material) |
| **Org Levels** | Plant `2401`, Storage Location `RM01` |
| **Basic Data** | Material description, base unit of measure, material group |
| **Purchasing** | Purchasing Group `001`, order unit, GR processing time |
| **General Plant Data / Storage** | Storage Location `RM01`, storage-related data |
| **Accounting** | Valuation Class `3000`, Price Control `V` (Moving Average Price) |

**Result:** System message **"Material 500707 created"**.

**Validation checks performed:**
- The Valuation Class `3000` determines which G/L account the inventory posts to through automatic account determination (see Section 5).
- Price control `V` means every GR or IR at a different price revalues the stock automatically.
- The material must exist at plant `2401` and storage location `RM01`, otherwise it cannot be used in a PR or PO.

![Screenshot - MM01 Material Master](./images/mm01.png)

---

### 4.2 Vendor Creation via Business Partner (`BP`)

**Business purpose:** Create the supplier as a Business Partner. In S/4HANA the Business Partner is the single entry point for vendor master data, synchronised to the classic vendor tables (`LFA1`, `LFB1`, `LFM1`) through Customer/Vendor Integration (CVI).

**Navigation:** T-Code `BP` → Create Organization → maintain roles

| Role | Data Maintained | Key Fields |
|---|---|---|
| **General Data (BP level)** | Name, address, communication | Precision Metalworks Ltd / Pune; BP number `7220003481` |
| **`FLVN00` Supplier (FI)** | Company Code Data (`SH89`) | Reconciliation account, payment terms, payment methods |
| **`FLVN01` Supplier (Purchasing)** | Purchasing Org Data (`261`) | Order currency `INR`, payment terms `0001` |

**Result:** System message **"Changes have been saved"** for BP `7220003481`, role `FLVN01 - PURCHASING`.

**Validation checks performed:**
- The FI role is required to post invoices, and the Purchasing role is required to create POs.
- The reconciliation account in the FI role ties the vendor sub-ledger to the G/L control account.

![Screenshot - BP Business Partner](./images/bp.png)

---

### 4.3 Purchase Requisition (`ME51N`)

**Business purpose:** Capture the internal demand for the raw material.

**Navigation:** `Logistics → Materials Management → Purchasing → Purchase Requisition → Create` (T-Code `ME51N`)

| Field | Value |
|---|---|
| Document Type | Pur. Requisition std |
| Material | `500707` |
| Quantity | 100 units |
| Plant / Storage Location | `2401` / `RM01` |
| Purchasing Group | `001` |
| Delivery Date | Requirement date entered at creation |

**Result:** System message **"Purchase requisition number 0010002502 created"**.

![Screenshot - ME51N Purchase Requisition](./images/me51n.png)

---

### 4.4 Purchase Order (`ME21N`)

**Business purpose:** Create the binding order to the vendor with the agreed price and delivery terms.

**Navigation:** `Logistics → Materials Management → Purchasing → Purchase Order → Create → Vendor/Supplying Plant Known` (T-Code `ME21N`). The PR was adopted from the Document Overview (PR `10002502`, item `10`), which copies material, quantity and plant into the PO.

| Section | Key Fields |
|---|---|
| **Document Type** | `NB` Standard PO |
| **Header** | Supplier `7220003481`, Company Code `SH89`, Purchasing Org `261`, Purchasing Group `001`, Document Date 27.11.2026 |
| **Item Overview** | Material `500707`, PO Quantity 100, Net Price ₹2,500 per unit, Delivery Date, Plant `2401`, Storage Location `RM01` |
| **Payment Terms** | `0001` (defaulted from the vendor master) |
| **Item Conditions** | `PBXX` gross price |

**Result:** System message **"Standard PO - NB created under the number 4600002091"**. PO value: **100 × ₹2,500 = ₹2,50,000**.

**Validation checks performed:**
- Item is stock-relevant (no account assignment), so the GR posts to inventory.
- The PR status updates to "PO created" and the PO is linked back to the PR.

![Screenshot - ME21N Purchase Order](./images/me21n.png)

---

### 4.5 Goods Receipt (`MIGO`)

**Business purpose:** Record the physical receipt of the material, update stock and create the financial entry.

**Navigation:** `Logistics → Materials Management → Inventory Management → Goods Movement → Goods Movement (MIGO)`

| Field | Value |
|---|---|
| Transaction | A01 Goods Receipt |
| Reference Document | R01 Purchase Order `4600002091` |
| Movement Type | **`101`** (GR for Purchase Order) |
| Quantity | 100 units |
| Plant / Storage Location | `2401` / `RM01` |
| Stock Type | Unrestricted-Use |
| Document / Posting Date | 28.11.2026 |
| Item OK | ✔ checked |

**Result:** System message **"Material document 6000000490 posted"**. The posted document also appears under *My Documents → Material Documents* in the MIGO side panel.

**System output:**
- **Material Document `6000000490`** records the stock movement.
- An **Accounting Document** is generated automatically (see Section 5), visible via *View details* / `FB03`.
- PO history of `4600002091` now shows the GR.

![Screenshot - MIGO Goods Receipt](./images/migo.png)

---

### 4.6 Logistics Invoice Verification (`MIRO`)

**Business purpose:** Verify the vendor invoice against the PO and the GR, then post the liability to the vendor account.

**Navigation:** `Logistics → Materials Management → Logistics Invoice Verification → Document Entry → Enter Invoice` (T-Code `MIRO`)

| Field | Value |
|---|---|
| Company Code | `SH89` (Arvind Motors Ltd Mumbai) |
| Transaction | Invoice |
| Posting Date | 28.11.2026 |
| Reference | Vendor invoice number |
| Amount | Invoice amount per vendor invoice |
| PO Reference | Purchase Order `4600002091` |
| **Tax Code** | **`I1`** |
| Balance | **0,00** (required before posting) |

**3-Way Match checks performed by the system:**

| Check | Compared Against | Outcome |
|---|---|---|
| **Quantity** | Invoice qty vs. GR qty vs. PO qty | Matched |
| **Price** | Invoice price vs. PO price | Matched |
| **Value** | Invoice amount vs. GR value | Matched |
| **Balance** | Debits minus credits on the MIRO screen | **0.00** |

If a variance exceeds the tolerance limits configured in `OMR6`, the system blocks the invoice for payment.

**Result:** System message **"Document no. 5220260158 created"**.

**System output:**
- **Invoice Document `5220260158`** with its linked accounting document.
- The vendor line item for `7220003481` is visible in `FBL1N`.
- The PO history shows the invoice receipt next to the GR.

![Screenshot - MIRO Invoice Verification](./images/miro.png)

---

### 4.7 Document Flow & Integration Review (`ME23N`, `MMBE`, `FB03`)

| T-Code | What Was Reviewed |
|---|---|
| `ME23N` | **Purchase Order History** tab of PO `4600002091`: GR (`101`) and invoice receipt |
| `MMBE` | **Stock Overview**: 100 units in unrestricted-use stock at `2401 / RM01` |
| `MB51` | Material document list showing movement `101` |
| `FB03` | Accounting documents for both MIGO and MIRO (line items, G/L accounts, amounts) |
| `FBL1N` | Vendor line item for `7220003481` |
| `MIR4` | Display of invoice document `5220260158` and its accounting document |

### Document Number Log

| Step | T-Code | Document Type | Document Number |
|---|---|---|---|
| Material Master | `MM01` | Material Number | `500707` |
| Vendor | `BP` | Business Partner | `7220003481` |
| Requisition | `ME51N` | Purchase Requisition | `0010002502` |
| Order | `ME21N` | Standard PO (`NB`) | `4600002091` |
| Goods Receipt | `MIGO` | Material Document (Mvmt Type `101`) | `6000000490` |
| Invoice | `MIRO` | Invoice Document (Tax Code `I1`) | `5220260158` |

---

## 5. MM–FI Integration & Accounting Impact

### 5.1 How Account Determination Works

MM–FI integration is automatic. The system derives G/L accounts at posting time (configured in `OBYC`) from three keys:

```
 Transaction/Event Key  +  Valuation Modifier  +  Valuation Class  ──►  G/L Account
      (BSX, WRX…)         (from plant 2401          (3000, from the
                           valuation grouping)       Material Master)
```

Because **Valuation Class `3000`** sits on Material `500707` (Accounting view), the inventory posting resolves to G/L account **`12610000`** for company code `SH89`. Changing the valuation class would redirect the posting without changing any process step.

### 5.2 Posting at Goods Receipt (`MIGO`, Movement Type `101`)

Posting value: 100 units × ₹2,500 = ₹2,50,000.

| Line | G/L Account | Description | Transaction Key | Debit (₹) | Credit (₹) |
|---|---|---|---|---|---|
| 1 | **`12610000`** | Inventory (Raw Materials) | **`BSX`** (inventory posting) | 2,50,000 | |
| 2 | GR/IR clearing account (per `OBYC`) | Goods Receipt / Invoice Receipt clearing | **`WRX`** (GR/IR clearing) | | 2,50,000 |
| | | **Total** | | **2,50,000** | **2,50,000** |

> Stock increases and a liability is provisionally recognised in GR/IR, because the invoice has not yet been verified.

### 5.3 Posting at Invoice Verification (`MIRO`, Tax Code `I1`)

| Line | Account | Description | Transaction Key | Debit (₹) | Credit (₹) |
|---|---|---|---|---|---|
| 1 | GR/IR clearing account (per `OBYC`) | Clears the GR/IR posted at goods receipt | **`WRX`** | 2,50,000 | |
| 2 | Input tax account (per tax code **`I1`**) | Input tax on the invoice | Tax key per tax procedure | Tax amount = base × rate configured for `I1` | |
| 3 | Vendor reconciliation account (from BP `7220003481`, role `FLVN00`) | Vendor: Precision Metalworks Ltd / Pune | Vendor sub-ledger | | Base + tax |

> The vendor is credited with the gross invoice value (base plus tax). Input tax is posted to the tax account and is **not** capitalised into inventory.

### 5.4 Net Financial Effect of the Complete Cycle

| Account | Effect |
|---|---|
| Inventory `12610000` (`BSX`) | **Dr ₹2,50,000** (asset increases) |
| GR/IR clearing (`WRX`) | Dr ₹2,50,000 at MIRO, Cr ₹2,50,000 at MIGO, **net zero** (cleared) |
| Input tax (tax code `I1`) | Dr tax amount (receivable from tax authority) |
| Vendor payable, `7220003481` | **Cr base + tax** (liability increases) |

### 5.4a Transaction Event Keys Reference

| Key | Name | Used in This Scenario? | Role |
|---|---|---|---|
| **`BSX`** | Inventory Posting | ✔ Yes (GR) | Debits the stock account (`12610000`) for stock materials |
| **`WRX`** | GR/IR Clearing | ✔ Yes (GR and IR) | Credit at GR, debit at IR |
| **`PRD`** | Price Differences | Only if a variance arises | Price differences for standard-price materials, or moving-average when stock is insufficient |
| **`KDM` / `KDR`** | Exchange Rate Differences | Only for foreign currency | Gains/losses between GR and IR rates |
| **`KBS`** | Account Assignment (offsetting entry) | ✘ **No** | Used for account-assigned POs (cost centre, asset), where the GR posts to a consumption account rather than stock. Not triggered for a stock raw-material item. |

### 5.5 Inventory Stock Movement Effect (`MMBE`)

| Stage | Unrestricted-Use Stock | Stock Value | Moving Avg Price |
|---|---|---|---|
| Before GR | 0 | ₹0 | Initial price |
| After PO (before GR) | 0 (shown as *Ordered*: 100) | ₹0 | Unchanged |
| **After GR (`101`)** | **100 units** at `2401 / RM01` | **₹2,50,000** | ₹2,500 |
| After MIRO | 100 units (no change) | ₹2,50,000 | ₹2,500 |

> The invoice does not change quantity. It only settles the financial side (GR/IR → vendor).

### 5.6 Price Variance Behaviour (Concept)

If the vendor invoices at a price different from the PO price (for example ₹2,600 instead of ₹2,500):
- Within tolerance, the variance posts automatically. With **moving average price** and sufficient stock, the difference is capitalised into stock value and the MAP changes. With standard price, or when stock has already been consumed, it goes to the price-difference account via **`PRD`**.
- Beyond tolerance, the invoice is blocked for payment until released (`MRBR`).

### 5.7 Universal Journal Note (S/4HANA)

In S/4HANA, financial postings from MM land in the **Universal Journal (`ACDOCA`)** and material documents are stored in `MATDOC`. This removes the aggregates and redundancy of ECC, so MM and FI reconcile at line-item level.

---

## 6. Key Learnings & Resume Bullet Points

### Key Learnings
- **Master data quality drives everything.** Valuation class, price control and the vendor reconciliation account determine every later posting.
- **GR/IR clearing is the health indicator of P2P.** A zero balance for matched documents confirms a clean 3-way match.
- **Automatic account determination removes manual accounting.** Valuation class, valuation modifier and transaction key decide the G/L account (here `12610000` for inventory).
- **Business Partner is the single master data entry in S/4HANA** for vendors, synchronised to classic vendor tables through CVI.
- **Tax code on the invoice affects the vendor payable but not the inventory value.**
- **Every step is traceable** through PO history, document flow and the Universal Journal.

### Resume Bullet Points (ATS-Friendly)

- Executed an end-to-end **Procure-to-Pay (P2P)** cycle in **SAP S/4HANA MM** for **Arvind Motors Ltd. (Company Code `SH89`, Plant `2401`)**, covering Material Master (`MM01`), Business Partner (`BP`), Purchase Requisition (`ME51N`), Purchase Order (`ME21N`), Goods Receipt (`MIGO`) and Invoice Verification (`MIRO`).
- Created **`SAJ2` raw material master (500707)** with Valuation Class `3000` and Moving Average Price control, and configured vendor **Business Partner 7220003481** with `FLVN00` (FI) and `FLVN01` (Purchasing) roles for Purchasing Org `261`.
- Processed PR `0010002502` into Standard PO `4600002091`, posted Goods Receipt (movement type `101`, material document `6000000490`) and verified invoice `5220260158` with tax code `I1` using **3-way match (PO–GR–IR)**.
- Analysed **MM–FI integration** by tracing automatic postings (`BSX` to inventory G/L `12610000`, `WRX` GR/IR clearing, vendor sub-ledger) through `ME23N`, `MMBE` and `FB03`, validating real-time inventory valuation and payable creation.

---

## 7. Repository Structure

```
sap-s4hana-p2p-arvind-motors/
├── README.md
└── images/
    ├── bp.png      # BP 7220003481, role FLVN01
    ├── mm01.png    # Material 500707 created
    ├── me51n.png   # PR 0010002502 created
    ├── me21n.png   # Standard PO 4600002091 created
    ├── migo.png    # Material document 6000000490 posted
    └── miro.png    # Invoice document 5220260158 created
```

### Possible Extensions
- Release strategy for PR/PO (`ME54N` / `ME29N`)
- Source list, info record and quota arrangement
- GR reversal (`102`) and return to vendor (`122`)
- Automatic payment run (`F110`) to complete the cycle to Pay
- Fiori apps: *Manage Purchase Requisitions*, *Manage Purchase Orders*, *Monitor Purchasing Document Items*

---

## Author

**Sarthak Saraf**  
SAP S/4HANA Sourcing & Procurement (MM)  
Pune, Maharashtra, India | +91-9373287180  
Email: [sarthaksaraf.10x@gmail.com](mailto:sarthaksaraf.10x@gmail.com) | LinkedIn: [linkedin.com/in/sarthak-saraf-035818249](https://linkedin.com/in/sarthak-saraf-035818249)
