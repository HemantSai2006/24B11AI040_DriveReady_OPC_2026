# Day 5 – Building a Knowledge-Based AI Agent Using ChromaDB and RAG

## Objective

The objective of Day 5 is to improve the Sweet Crumbs Home Bakery AI Agent by adding a knowledge base using ChromaDB and Retrieval-Augmented Generation (RAG).

The agent retrieves relevant business information from stored facts, uses tools to answer customer questions, remembers conversations using thread IDs, and avoids generating unsupported information.

## Business Details

**Business Name:** Sweet Crumbs Home Bakery

The knowledge base contains information about:

- Bakery introduction and menu.
- Cake and cupcake prices.
- Eggless cake availability.
- Advance order requirements.
- Business operating hours.
- Price calculations.
- Delivery-related information.

## Tasks

1. Store 15–20 business facts in ChromaDB, with one fact per document.
2. Create a `search_business_knowledge` tool with a docstring describing the supported topics.
3. Integrate the search tool with the Day-4 AI Agent and add a checkpointer.
4. Test conversation memory using two different `thread_id` values.
5. Ask questions outside the knowledge base and check whether the agent hallucinates.
6. Strengthen the system prompt with rules to prevent unsupported answers.
7. Run knowledge retrieval tests and calculate the pass percentage.

## Implementation

### 1. Installing Required Libraries

Installed the required Python libraries for building the knowledge-based agent.

```python
!pip install -U langchain langchain-groq langgraph chromadb sentence-transformers gspread
```

### 2. Setting Up the Groq LLM

Configured the Groq language model to generate responses.

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0.2
)
```

### 3. Creating the Business Knowledge Base

Created a collection of business facts about Sweet Crumbs Home Bakery.

Each business fact is stored as a separate document in ChromaDB.

The knowledge base includes:

- Bakery information.
- Menu and prices.
- Eggless cake availability.
- Advance order requirements.
- Working hours.
- Price calculations.
- Delivery information.

### 4. Integrating ChromaDB

Used the Sentence Transformers model `all-MiniLM-L6-v2` to convert business facts into embeddings.

ChromaDB stores the documents and their embeddings for similarity-based retrieval.

```python
from sentence_transformers import SentenceTransformer
import chromadb

embedding_model = SentenceTransformer(
    "all-MiniLM-L6-v2"
)

client = chromadb.PersistentClient(
    path="/content/sweet_crumbs_chroma"
)

collection = client.get_or_create_collection(
    name="sweet_crumbs_knowledge",
    metadata={"hnsw:space": "cosine"}
)
```

### 5. Creating the Knowledge Search Tool

Created a tool named `search_business_knowledge`.

This tool searches the ChromaDB collection and retrieves relevant business information based on the customer's question.

The tool's docstring describes the topics available in the knowledge base.

### 6. Integrating Tools with the AI Agent

Integrated the knowledge search tool with the existing Day-4 tools.

The agent uses the following tools:

- `get_price` – Retrieves product prices.
- `is_open` – Checks business operating hours.
- `log_order` – Records customer orders.
- `search_business_knowledge` – Retrieves information from ChromaDB.

### 7. Adding Conversation Memory

Added a checkpointer using LangGraph's `InMemorySaver`.

```python
from langgraph.checkpoint.memory import InMemorySaver

checkpointer = InMemorySaver()
```

The agent uses different thread IDs to maintain separate customer conversations.

**Testing:**

- Customer 1 introduces themselves as Ravi and later asks for their name.
- Customer 2 asks for their name without introducing themselves.

This verifies that conversation memory is maintained separately for each thread.

### 8. Preventing Hallucinations

Tested the agent with questions about information that was not available in the knowledge base.

Example:

**Question:** Do you sell sugar-free keto cakes?

The agent should not invent an answer. It should respond:

```text
I'll check with the owner.
```

Additional system prompt rules were added to ensure the agent only provides supported information.

### 9. Testing the Knowledge Base

Created test cases to check whether the knowledge retrieval system returns the expected information.

The tests cover:

- Product prices.
- Eggless cake availability.
- Advance order requirements.
- Business hours.
- Menu information.
- Delivery-related questions.
- Unsupported questions.

The test program calculates the number of passed tests and the overall pass percentage.

```text
Pass Percentage = (Passed Tests / Total Tests) × 100
```

The target is to achieve at least 80% test accuracy.

## Result

Successfully developed a knowledge-based Sweet Crumbs AI Agent using ChromaDB and Retrieval-Augmented Generation (RAG).

The agent can:

- Store and retrieve business facts using ChromaDB.
- Search relevant information using embeddings.
- Use multiple
