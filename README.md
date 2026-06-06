This repository contains a highly optimized and modular version of our automated data synchronization and messaging pipeline. Building upon the core logic of the previous iteration, this version introduces advanced data merging mechanics, streamlined field formatting, automated deduplication, and a dynamic multi-channel routing layout to handle complex order statuses.

## 🔄 What's New & Upgraded

Compared to the previous version, this updated workflow pivots from a single-stream notification system to a branch-based architecture using modern n8n mechanics:

*   **Two-Stream Sheet Merging:** Instead of pulling from a single source, the workflow now aggregates data across separate sources (`Get row(s) in sheet` and `Get row(s) in sheet1`) and seamlessly blends them using the **Merge Node** configured to relational parameters.
*   **Centralized Field Normalization:** Added an intermediate **Edit Fields Node** to standardize, transform, and map incoming data properties globally before any conditional logic takes place.
*   **Multi-Branch Status Routing:** Replaced linear execution with a **Switch Node** that dynamically handles 4 distinct order status conditions, ensuring items automatically route to their designated operational pipelines.
*   **Data Hygiene (Deduplication & Aggregation):** Integrated **Remove Duplicates** and **Aggregate Nodes** upstream from the messaging blocks to eliminate redundant alerts and package item payloads cleanly.

---

## 🛠️ Workflow Architecture & Node breakdown

The automated pipeline executes through the following processing sequence:

### 1. Ingestion & Merging
*   **Trigger:** Manual activation via the `When clicking 'Execute workflow'` node.
*   **Data Retrieval:** Simultaneously fetches 20 items from primary records and 24 items from relational records using native Google Sheets integration.
*   **Relational Join (`Merge`):** Merges both datasets into a comprehensive 24-item collection utilizing advanced data-matching parameters (similar to those illustrated in files like `b7f468aa-c015-4a13-8009-3740a8dac959` and `2e7a77b9-afb8-485e-a860-8aca96b06a96`).

### 2. Transformation & Conditional Routing
*   **Data Prep (`Edit Fields`):** Explicitly maps data types, handles strings, and formats parameters into clean properties.
*   **Conditional Split (`Switch`):** Evaluates the order status field and routes datasets into four distinct logical paths:
    1.  **Path 1 (Pending Status):** Deduplicates, aggregates data arrays, and dispatches a summary via **Gmail**.
    2.  **Path 2 (Processing/Alternative Status):** Deduplicates, builds a summary payload, and posts an alert to **Slack**.
    3.  **Path 3 (Cancelled Status):** Cleanses matching data streams and dispatches an urgent transactional update via **Gmail**.
    4.  **Path 4 (Shipped Status):** Routes immediate delivery details straight to a dedicated **Slack** channel.

### 3. Messaging Optimization
By putting **Remove Duplicates** and **Aggregate** nodes directly before the final communication blocks, the workflow prevents notification spam—bundling multiple item updates into singular, concise digest messages.

---

## 🚀 How to Use

1. Clone or copy the workflow JSON from this repository.
2. Import the JSON file directly into your local or cloud n8n instance.
3. Update the credentials for your **Google Sheets**, **Gmail**, and **Slack** account nodes.
4. Adjust the matching parameters within the **Merge Node** to line up with your specific spreadsheet primary keys (e.g., `order_id`).
5. Click **Execute Workflow** to run
