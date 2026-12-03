# FoodBiz AI – Multi-Agent AI System for Traditional Food Manufacturers

**An Agentic AI Business Management System for Traditional Pickle, Podi, Chutney, and Spice Powder Manufacturers**

## 1. Overview

FoodBiz AI is a multi-agent AI-powered business management system designed specifically for traditional food manufacturers.

Small and medium-sized traditional food manufacturers often manage their daily operations using spreadsheets, notebooks, phone calls, and manual calculations. Managing customer orders, product inventory, raw materials, production requirements, batch expiry, and sales performance separately can lead to operational difficulties and delayed business decisions.

FoodBiz AI addresses these challenges through a team of specialized AI agents. Each agent handles a particular business responsibility, while a central Supervisor Agent understands user requests and coordinates the appropriate agents.

The system allows business owners to interact with their business data using natural language instead of manually checking multiple records.

## 2. Real-World Problem Statement

Traditional food manufacturers produce and sell products such as:

- Mango Pickle
- Gongura Pickle
- Tomato Pickle
- Lemon Pickle
- Idli Karam Podi
- Kandi Podi
- Traditional Chutneys
- Spice Powders

These businesses face several challenges:

1. **Manual Order Management:** Recording customer orders and calculating order totals manually takes time.
2. **Inventory Management:** Business owners may not know which products are running low.
3. **Raw Material Shortages:** Insufficient raw materials can affect production planning.
4. **Production Planning:** Deciding which products need to be produced first can be difficult.
5. **Batch and Expiry Tracking:** Monitoring manufacturing batches and expiry dates manually can result in missed warnings.
6. **Customer Management:** Identifying repeat customers and understanding their purchase history requires manual analysis.
7. **Sales Analysis:** Understanding revenue, best-selling products, and sales trends requires calculations and reports.
8. **Business Decision-Making:** Business owners need to examine information from multiple areas before deciding what action to take.

Traditional software often requires users to navigate multiple screens and generate reports manually.

**FoodBiz AI brings these business operations together through an intelligent multi-agent system.**

## 3. Proposed Solution

FoodBiz AI uses Agentic AI to divide business responsibilities among specialized agents.

Instead of depending on one general-purpose chatbot, the system has nine specialized agents, each responsible for a specific business function.

A central Supervisor Agent receives the user's request, identifies the relevant task, and delegates it to the appropriate agent.

For example, a business owner can ask:

- "What is the price of Mango Pickle?"
- "Show me the current inventory."
- "Place an order for 10 packs of Gongura Pickle."
- "Which products need production?"
- "Show me the purchase history of Ravi."
- "What is my total revenue this month?"
- "Check all business alerts."
- "What should I prioritize today?"

The system retrieves relevant business information, performs the required operations, and presents the results in a simple conversational format.

## 4. Nine Specialized AI Agents

### 1. Sales Agent
Handles product-related customer enquiries.

Responsibilities:
- Search the product catalogue.
- Retrieve product prices.
- Check product availability.
- Calculate order totals.
- Answer product-related questions.

Example: "What is the price of Mango Pickle?"

### 2. Order Management Agent
Handles customer order processing.

Responsibilities:
- Collect customer order details.
- Generate order previews.
- Calculate total order amounts.
- Request confirmation before saving an order.
- Save confirmed orders.
- Update finished product inventory after order confirmation.

Example: "Place an order for 5 packs of Mango Pickle."

### 3. Inventory Agent
Monitors finished product inventory.

Responsibilities:
- Check available stock.
- Identify low-stock products.
- Compare available quantities with reorder levels.
- Provide inventory information.

Example: "Which products are running low on stock?"

### 4. Production Planning Agent
Helps business owners identify production requirements.

Responsibilities:
- Analyze current finished product inventory.
- Compare stock with reorder levels.
- Recommend products that need production.
- Provide production priorities.
- Summarize confirmed order information.

Example: "Which products should I prioritize for production?"

### 5. Batch & Expiry Agent
Monitors product batches and their expiry information.

Responsibilities:
- Retrieve batch information.
- Track manufacturing and expiry dates when recorded.
- Identify expired batches.
- Identify batches approaching their recorded expiry dates.
- Provide batch-related warnings.

Example: "Are any batches expiring within the next 30 days?"

### 6. Customer Intelligence Agent
Analyzes customer purchase history.

Responsibilities:
- Retrieve customer purchase history.
- Identify repeat customers.
- Find customers who may be suitable for follow-up based on previous purchasing activity.
- Provide customer-related insights.

Example: "Show me the purchase history of Ravi."

### 7. Business Analytics Agent
Provides business performance insights.

Responsibilities:
- Calculate sales revenue.
- Summarize confirmed orders.
- Identify best-selling products.
- Analyze daily sales.
- Generate sales summaries for different periods.

Example: "Show my total revenue for the last 30 days."

### 8. Business Alerts & Recommendations Agent
Identifies operational issues that require attention.

Responsibilities:
- Detect low finished product stock.
- Identify raw materials below reorder levels.
- Identify expired and upcoming expiry batches.
- Highlight important business warnings.
- Recommend actions based on available business information.

Example: "Check all business alerts."

### 9. Smart Business Recommendations Agent
Analyzes information from multiple business functions to support decision-making.

Responsibilities:
- Analyze inventory and raw material conditions.
- Review production recommendations.
- Examine sales performance.
- Consider batch expiry warnings.
- Prioritize important business issues.
- Provide practical recommendations.

Example: "Analyze my overall business and tell me what I should prioritize today."

## 5. System Architecture

The system follows a Supervisor–Specialist Multi-Agent Architecture.

```text
                    BUSINESS OWNER
                          |
                          v
                  STREAMLIT DASHBOARD
                          |
                          v
                   SUPERVISOR AGENT
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
       SALES           ORDER           INVENTORY
       AGENT          AGENT              AGENT
          |               |               |
          +---------------+---------------+
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
     PRODUCTION         BATCH &        CUSTOMER
      PLANNING          EXPIRY       INTELLIGENCE
       AGENT            AGENT           AGENT
          |               |               |
          +---------------+---------------+
                          |
             +------------+------------+
             |                         |
             v                         v
       BUSINESS ANALYTICS       BUSINESS ALERTS
            AGENT                   AGENT
             |                         |
             +------------+------------+
                          |
                          v
                 SMART RECOMMENDATIONS
                        AGENT
                          |
                          v
                   BUSINESS DATA
                          |
             +------------+------------+
             |            |            |
             v            v            v
          PRODUCTS     INVENTORY     ORDERS
             |
       RAW MATERIALS
             |
          BATCHES
```

The Supervisor Agent coordinates the specialized agents and returns their results to the user through the dashboard.

## 6. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Large Language Model | Groq – `openai/gpt-oss-120b` |
| AI Agent Tool Calling | Groq Function Calling |
| Backend Logic | Python |
| Frontend Dashboard | Streamlit |
| Data Processing | Pandas |
| Data Storage (current implementation) | CSV Files |
| Environment Configuration | Python dotenv |
| Data Validation | Python validation and structured checks |
| Development Environment | Visual Studio Code |

## 7. Project Structure

```text
FoodBiz_AI/
│
├── backend/
│   ├── agents/
│   │   ├── sales_agent.py
│   │   ├── order_agent.py
│   │   ├── inventory_agent.py
│   │   ├── production_agent.py
│   │   ├── customer_agent.py
│   │   ├── analytics_agent.py
│   │   ├── alert_agent.py
│   │   ├── recommendation_agent.py
│   │   ├── supervisor_agent.py
│   │   └── batch_expiry_agent.py
│   │
│   ├── tools/
│   │   ├── product_tools.py
│   │   ├── order_tools.py
│   │   ├── production_tools.py
│   │   ├── customer_tools.py
│   │   ├── analytics_tools.py
│   │   ├── alert_tools.py
│   │   └── recommendation_tools.py
│   │
│   ├── config/
│   ├── database/
│   └── main.py
│
├── frontend/
│   └── dashboard/
│       └── app.py
│
├── data/
│   ├── products.csv
│   ├── inventory.csv
│   ├── raw_materials.csv
│   ├── orders.csv
│   └── batches.csv
│
├── tests/
│
├── requirements.txt
├── .env
└── .gitignore
```

*Note: The tree represents the intended organization. Keep the actual filenames and folders in your repository if they differ.*

## 8. How the System Works

The general workflow is:

1. The business owner opens the FoodBiz AI dashboard.
2. The user enters a natural-language request.
3. The Supervisor Agent understands the request.
4. It selects the appropriate specialist agent.
5. The specialist agent calls the required Python tools.
6. The tools retrieve or update the relevant business data.
7. The specialist agent interprets the tool results.
8. The Supervisor returns the response to the dashboard.

### Example: Customer Order Workflow

```text
Customer Order Request
         |
         v
    Supervisor Agent
         |
         v
    Sales / Order Agent
         |
         v
   Check Product Details
         |
         v
   Check Available Stock
         |
         v
    Generate Order Preview
         |
         v
    Customer Confirmation
         |
         v
      Save Order
         |
         v
   Update Inventory
         |
         v
    Display Confirmation
```

The order is saved and inventory is updated only after confirmation.

## 9. Key Features

- Natural-language business interaction.
- Nine specialized AI agents.
- Centralized Supervisor Agent.
- Product catalogue and price lookup.
- Customer order processing.
- Finished product inventory monitoring.
- Raw material stock monitoring.
- Production planning recommendations.
- Batch and expiry tracking.
- Customer purchase history.
- Sales and revenue analytics.
- Automated business alerts.
- AI-powered business recommendations.
- Streamlit-based business dashboard.

## 10. Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Visual Studio Code.
- Groq API key.
- Internet connection for Groq API access.

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd FoodBiz_AI
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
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

Do not upload your `.env` file or expose your API key on GitHub.

### Step 5: Run the Dashboard

From the project root:

```bash
python -m streamlit run frontend/dashboard/app.py
```

Open the local URL displayed in the terminal.

## 11. Business Use Case

Consider a traditional pickle manufacturer called **Godavari Ruchulu**.

The manufacturer produces Mango Pickle, Gongura Pickle, Tomato Pickle, and other traditional products.

The business owner uses FoodBiz AI to manage daily operations.

**Scenario 1 – Customer Enquiry**

A customer asks about the price of Mango Pickle. The Sales Agent retrieves the price from the product catalogue.

**Scenario 2 – Order Processing**

A customer requests 10 packs of Gongura Pickle. The Order Management Agent prepares the order, requests confirmation, and updates inventory after the order is confirmed.

**Scenario 3 – Inventory Monitoring**

The Inventory Agent identifies products whose stock has reached or fallen below their reorder levels.

**Scenario 4 – Production Planning**

The Production Planning Agent analyzes available inventory and recommends which products need production.

**Scenario 5 – Expiry Monitoring**

The Batch & Expiry Agent identifies batches that are approaching their recorded expiry dates.

**Scenario 6 – Customer Analysis**

The Customer Intelligence Agent retrieves purchase history and identifies potential repeat-order follow-ups.

**Scenario 7 – Business Performance**

The Business Analytics Agent provides revenue summaries and best-selling product information.

**Scenario 8 – Business Alerts**

The Business Alerts Agent combines stock and expiry warnings to highlight operational issues.

**Scenario 9 – Business Decision Support**

The Smart Recommendations Agent analyzes available business information and suggests which issues the owner should prioritize.

Through these capabilities, FoodBiz AI helps a traditional food manufacturer manage important business operations from one conversational dashboard.

## 12. Benefits

- Reduces repetitive manual business calculations.
- Makes business information easier to access.
- Helps identify inventory shortages.
- Improves visibility into customer orders.
- Supports production planning.
- Helps monitor batch expiry information.
- Provides useful sales insights.
- Supports faster and more informed business decisions.
- Brings multiple specialized AI capabilities into one system.

## 13. Current Limitations

- The current implementation uses CSV files for data storage.
- The system depends on the availability of the Groq API.
- Business insights depend on the accuracy and completeness of entered data.
- Production planning is based on inventory and reorder information; it does not automatically determine recipes or ingredient quantities.
- Expiry monitoring depends on correctly recorded batch expiry dates.
- Recommendations are decision-support suggestions and require business-owner approval.
- The current implementation does not automatically purchase raw materials or initiate manufacturing.

## 14. Future Enhancements

- PostgreSQL database integration.
- Secure user authentication and role-based access.
- Real-time business notifications.
- WhatsApp integration for customer communication.
- Advanced sales forecasting.
- Production planning using verified recipes and bill-of-materials data.
- Supplier and purchase order management.
- Cloud deployment.
- Detailed business performance reports.

## 15. Conclusion

FoodBiz AI demonstrates how Agentic AI can be applied to real-world traditional food manufacturing businesses.

By combining nine specialized agents under a central Supervisor Agent, the system brings product enquiries, order processing, inventory monitoring, production planning, customer intelligence, sales analytics, business alerts, and decision support into one platform.

The primary goal is to help small and medium-sized traditional food manufacturers reduce manual work, improve operational visibility, and make better business decisions using AI.

**FoodBiz AI – Making Traditional Food Businesses Smarter with Agentic AI.**
