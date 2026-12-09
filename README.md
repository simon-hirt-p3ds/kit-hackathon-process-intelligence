# Hack the Automotive Supply Chain

Data package and starter notebook for the hackathon *No AI without Process Intelligence* (KIT Kaminabend, 10 Dec 2026, hosted by P3 group).

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/simon-hirt-p3ds/kit-hackathon-process-intelligence/blob/main/starter_notebook.ipynb)

> **Note:** All data is synthetic. Companies, suppliers, plants, materials and users are fictional. Any resemblance to real companies is unintended.

## Quick start (Google Colab)

1. Click **Open in Colab** above. You need a Google account.
2. *File → Save a copy in Drive*, so that you can save your changes.
3. Run the cells one by one with **Shift+Enter**. The first cell installs the libraries and downloads the data automatically.
4. For the AI agent (Part 2), run cell 2.1 and type the **event code** from the kick-off slide into the field that appears. Fallback: paste the API key there, or store it as a **Colab secret** named `AZURE_OPENAI_API_KEY` (key icon in the left sidebar). The notebook explains how.

## The story

The fictional **Volta Automotive AG** builds electric vehicles in four plants: Karlsruhe, Heilbronn, Leipzig and Győr. Since the start of the year, supplier parts have been arriving late more and more often, and several times a production line has come to a standstill. The purchasing board wants to know where the purchase-to-pay process really gets stuck, and where an AI agent would have the biggest leverage.

## Your task

1. **Mine it:** Analyse the process. Where are the two or three biggest bottlenecks? Back them up with data.
2. **Agentize it:** Pick one bottleneck and build an AI agent (prototype) that defuses it. Then let the agent read the documents (RAG).
3. **Demo:** Present your finding, your agent and the expected benefit in three minutes.

### 🏁 Stop the Line challenge

It is 10 December 2026 – today. In the coming weeks, production lines at Volta will stop **30 times** because supplier parts arrive late. Your agent may escalate **20 open order lines**. How many line-stop hours can it prevent?

- **Round 1:** without documents, based on the event log only.
- **Round 2:** with RAG, i.e. the agent also reads the purchasing inbox, the MRP minutes and the carrier notices.
- **Submission form:** https://docs.google.com/forms/d/e/1FAIpQLSemn1BBBQv1pOWXlKsAfzXpKvwcnRv40AKgETlyHONoQGUs_Q/viewform
  Easiest way: set your team name once in the notebook (`TEAM`). `submission(...)` then prints a link that opens the form with team, round and your 20 order lines already filled in. Just click **Submit**.
- Per team and round, your last submission counts, and the better of your two rounds goes into the ranking.
- **Live leaderboard:** it counts only 10 of the 30 future line stops (at most 153 hours). The **final ranking** uses the other 20 (at most 309 hours) and is revealed at the end, like a Kaggle public/private leaderboard. Trying out IDs one by one on the live leaderboard does not help you.
- The row **Example watchdog (baseline)** shows what the example agent in the notebook reaches without any changes. Beat it!

## Scope

| Metric | Value |
|---|---|
| Period | 14 Jan 2026 to 9 Dec 2026 (extracted on 10 Dec 2026, the scenario's "today") |
| Cases (PO items) | 14,000 |
| Events | 159,112 |
| Activities | 36 |
| Process variants | 3,676 |
| Suppliers / materials / plants | 18 / 151 / 4 |
| Status | 11,383 closed, 2,132 open, 485 cancelled |

A **case** is a purchase order item (`case_id` = PO number–item, e.g. `4500010001-00010`). Open cases were cut off at the extraction date. This is intentional, just like in a real system extract.

## Files

| File | Content | Key |
|---|---|---|
| `data/p2p_events.csv` | Event log (activity table), one event per row | `case_id`, `event_id` |
| `data/p2p_cases.csv` | Case table, one row per PO item | `case_id` |
| `data/master_suppliers.csv` | Suppliers | `supplier_id` |
| `data/master_materials.csv` | Materials per plant | `material_id` + `plant_id` |
| `data/master_plants.csv` | Plants | `plant_id` |
| `data/master_users.csv` | Users, roles and system jobs | `user_id` |
| `data/docs/purchasing_inbox.pdf` | About 290 supplier emails (11 Nov to 9 Dec 2026) | |
| `data/docs/mrp_minutes.pdf` | Weekly MRP meeting minutes per plant (weeks 46 to 49) | |
| `data/docs/logistics_notices.pdf` | Notices from carriers and forwarders | |
| `starter_notebook.ipynb` | Starter notebook: process mining with PM4Py, agents with LangGraph, RAG | |

All files are UTF-8 encoded and comma-separated. Timestamps use the format `YYYY-MM-DD HH:MM:SS`.

### Event table (`p2p_events.csv`)

| Column | Description |
|---|---|
| `event_id` | Unique event ID |
| `case_id` | Case ID (PO item) |
| `activity` | Name of the activity (SAP-like) |
| `timestamp` | Time of the event |
| `sorting` | Order within the case (1, 2, 3 …) |
| `user_id` / `user_role` / `user_type` / `department` | Who triggered the event (`user_type`: Human, System, External) |
| `channel` | Channel, e.g. EDI, Email/PDF, Workflow, Scanner, MES |
| `changed_field`, `old_value`, `new_value` | For changes: which field, old and new value |
| `reason_code` | Reason for rejections, cancellations and quality defects |
| `confirmed_delivery_date` | Delivery date confirmed by the supplier (on order confirmation) |
| `quantity` | Delivered quantity (on goods receipt) |
| `note` | Free-text note |

### Case table (`p2p_cases.csv`)

The table contains the PO number, item, material, material group and criticality (A/B/C). It also has a JIT/JIS flag, plant, supplier with country, purchasing group and buyer, plus quantity, unit, price, order value in EUR and the requested delivery date. Derived fields are the first goods receipt, delivery delay in days, on-time delivery (`on_time_delivery`), maverick buying flag, payment terms, line-stop hours (`line_stop_hours`) and case status.

`net_price_eur` is rounded to whole cents. For cheap parts bought in large quantities, `quantity × net_price_eur` can therefore differ slightly from `order_value_eur`. Use `order_value_eur` for anything value-related, e.g. the approval thresholds. Delivery delay and on-time delivery are empty for cases without goods receipt.

## Activities

| Phase | Activities |
|---|---|
| Requisition | Create Purchase Requisition Item, Approve / Reject Purchase Requisition, Change Purchase Requisition Item |
| Purchase order | Create Purchase Order Item, Approve Purchase Order (auto / Level 1 / Level 2), Reject Purchase Order Level 2, Change Price, Change Quantity, Delete Purchase Order Item, Send Purchase Order |
| Supplier | Receive Order Confirmation, Send Reminder for Order Confirmation, Change Delivery Date |
| Delivery control | Send Delivery Reminder, Production Line Stop Risk Detected, Escalate to Supply Chain Management, Expedite Shipment (Express Freight), Request Quote from Alternative Supplier |
| Production | Production Line Stopped, Production Line Restarted |
| Goods receipt | Record Partial Goods Receipt, Record Goods Receipt, Quality Inspection Passed / Failed, Return Goods to Supplier |
| Invoice | Receive Invoice, Block Invoice (Price / Quantity Variance), Clarify Invoice with Supplier, Receive Credit Memo, Remove Payment Block, Pay Invoice, Pay Invoice (Cash Discount) |

## Approval rules (business context)

- Order value below EUR 10,000: automatic approval
- EUR 10,000 to 50,000: approval by a purchasing team lead (level 1)
- From EUR 50,000: additional approval by the head of purchasing (level 2)
- MRP raises a line-stop risk when a delivery delay pushes the stock coverage (safety stock in days) of an A-part below its limit.

## Running locally instead of Colab

```bash
pip install pm4py langgraph langchain langchain-openai langchain-text-splitters pypdf scikit-learn pandas matplotlib jupyter
jupyter notebook starter_notebook.ipynb
```

The graphical process maps also need the [Graphviz](https://graphviz.org/download/) binaries. Without them, the notebook shows the same information as tables.

To use the AI agent locally, set the API key as the environment variable `AZURE_OPENAI_API_KEY` instead of a Colab secret.
