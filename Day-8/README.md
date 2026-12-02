# FoodBiz AI
### Agentic AI Workforce for Traditional Food & Pickle Manufacturers

FoodBiz AI is an AI-powered business management assistant designed specifically for **traditional food and pickle manufacturing businesses**. It helps manufacturers manage customer enquiries, bulk orders, raw-material inventory, finished-product stock, and production planning through a coordinated team of AI agents.

The project uses **Godavari Ruchulu**, a fictional Andhra traditional food brand, as its demonstration business. The system is designed to be configurable for other traditional food and pickle manufacturers using their own product catalogues, prices, stock records, and business policies.

---

## 1. Problem Statement

Many small and medium-sized traditional food manufacturers manage customer enquiries, orders, stock, and production planning manually. As order volumes grow, this can lead to:

- Delayed responses to customer and distributor enquiries.
- Errors in order quantities and price calculations.
- Difficulty tracking raw materials and finished products.
- Poor coordination between incoming orders and production.
- Difficulty monitoring manufacturing batches and expiry dates.

FoodBiz AI aims to reduce this manual workload using AI agents connected to structured business data and operational tools.

## 2. Project Objectives

- Automate responses to product and price enquiries using verified business information.
- Assist with customer, retailer, and distributor orders.
- Track raw materials and finished-product inventory.
- Help plan production based on orders and available stock.
- Maintain batch and expiry information.
- Provide a single interface for coordinating these operations.

## 3. Target Businesses

FoodBiz AI is designed exclusively for manufacturers of traditional packaged food products, such as:

- Mango, gongura, tomato, lemon, and other traditional pickles.
- Prawn and other specialty pickles, where manufactured.
- Idli karam, kandi podi, and other traditional podis.
- Traditional chutneys and spice powders.
- Similar regional packaged traditional food products.

**Scope:** This project is not intended as a general platform for restaurants, hotels, bakeries, or catering businesses.

## 4. AI Agents

| Agent | Responsibility |
|---|---|
| **Supervisor Agent** | Understands requests, selects the appropriate agent, and coordinates workflows. |
| **Customer & Sales Agent** | Answers product, pricing, availability, and bulk-order enquiries using business records. |
| **Order Management Agent** | Collects order details, calculates totals, prepares orders, and tracks order status. |
| **Inventory Agent** | Tracks raw materials, packaging materials, and finished-product stock. |
| **Production Planning Agent** | Estimates production requirements using pending orders and available inventory. |
| **Batch & Expiry Agent** | Maintains manufacturing batch details and expiry information. |

The agents use tools to retrieve and update business records. They must not invent product prices, stock quantities, ingredients, or expiry details.

## 5. Example Workflow

A retailer sends the following request:

> I need 50 kg of mango pickle and 25 kg of gongura pickle.

The system coordinates the following steps:

1. **Customer & Sales Agent:** Checks the product catalogue and applicable prices.
2. **Inventory Agent:** Checks available finished-product stock.
3. **Production Planning Agent:** Estimates any additional quantity that needs to be manufactured.
4. **Order Management Agent:** Prepares the order and quotation.
5. **Owner Approval:** The business owner reviews and approves the quotation and production plan before confirmation.

This workflow helps the manufacturer respond to bulk orders while keeping inventory and production information connected.

## 6. Proposed Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| LLM | Groq API |
| Agent Orchestration | LangGraph |
| Structured Data Validation | Pydantic |
| Backend API | FastAPI |
| Initial Business Data | CSV / Google Sheets |
| Database (Future) | PostgreSQL |
| Owner Dashboard | Streamlit |
| Customer Interface | Telegram or Web Interface |
| Knowledge Retrieval (Future) | ChromaDB / RAG |

## 7. System Architecture

```text
                 Customer / Retailer
                         |
                         v
              Customer Interface
                         |
                         v
                  Supervisor Agent
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
   Sales Agent      Order Agent     Inventory Agent
        |                |                |
        +----------------+----------------+
                         |
                         v
               Production Planning Agent
                         |
                         v
                Batch & Expiry Agent
                         |
                         v
               Business Data / Database
                         |
                         v
                  Owner Dashboard
```

## 8. Key Data Managed

- **Products:** Product name, product ID, pack size, price, and verified product information.
- **Customers:** Customer details and contact information.
- **Orders:** Order ID, customer, items, quantities, total, and status.
- **Inventory:** Raw materials, packaging materials, and finished-product quantities.
- **Production:** Product, planned quantity, manufactured quantity, and production date.
- **Batches:** Batch number, manufacturing date, and expiry date.

Actual ingredients, allergens, storage instructions, and shelf-life information must come from verified manufacturer records.

## 9. Planned Development

### Minimum Viable Product (MVP)

The initial version will focus on:

- Supervisor Agent.
- Customer & Sales Agent.
- Order Management Agent.
- Inventory Agent.
- Basic production requirement calculation.
- Simple owner dashboard.
- Demonstration using sample business data.

### Future Enhancements

- Advanced production planning.
- Batch-wise traceability and expiry alerts.
- Marketing content generation for traditional food products.
- Sales and business performance reports.
- Supplier and raw-material purchase assistance.
- WhatsApp or other messaging integrations.
- Multi-business configuration.

## 10. Project Structure

```text
FoodBiz_AI/
│
├── backend/
│   ├── agents/
│   │   ├── supervisor.py
│   │   ├── sales_agent.py
│   │   ├── order_agent.py
│   │   ├── inventory_agent.py
│   │   ├── production_agent.py
│   │   └── batch_expiry_agent.py
│   │
│   ├── tools/
│   │   ├── product_tools.py
│   │   ├── order_tools.py
│   │   ├── inventory_tools.py
│   │   └── production_tools.py
│   │
│   ├── database/
│   ├── config/
│   └── main.py
│
├── frontend/
│   └── dashboard/
│
├── data/
│   ├── products.csv
│   ├── inventory.csv
│   └── sample_orders.csv
│
├── tests/
├── README.md
└── requirements.txt
```

This is a proposed starting structure and can be adjusted during implementation.

## 11. Getting Started

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd FoodBiz_AI
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep API keys private. Do not commit the `.env` file to GitHub.

### Step 5: Run the Application

The exact run command will be added when the backend and dashboard entry points are implemented.

## 12. Responsible Operation

- Use verified business records for prices, stock, ingredients, and product information.
- Require owner approval before confirming important orders or production decisions.
- Do not mark payments as completed without verified payment information.
- Restrict access to customer and business records.
- Track batch and expiry information accurately.
- Report tool or database failures honestly instead of pretending an operation succeeded.

## 13. Expected Outcome

FoodBiz AI aims to provide traditional food and pickle manufacturers with a practical AI-assisted workforce that connects customer enquiries, orders, inventory, and production planning in one focused system.

---

**Project Name:** FoodBiz AI  
**Project Domain:** Agentic AI  
**Target Industry:** Traditional Food & Pickle Manufacturing  
**Demonstration Business:** Godavari Ruchulu (Fictional Sample Brand)
