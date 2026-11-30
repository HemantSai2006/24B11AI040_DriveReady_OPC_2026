# Day 6 – Building a Workflow-Based AI Agent Using LangGraph

## Objective

The objective of Day 6 is to build a workflow-based AI agent for Sweet Crumbs Home Bakery using LangGraph.

The agent classifies customer messages into different intents and automatically routes them to the appropriate handler.

The workflow contains three branches:

- FAQ – Handles questions about prices, timings and bakery policies.
- Order – Handles cake ordering and order-related requests.
- Other – Handles greetings and unrelated messages.

## Tasks

1. Draw the workflow diagram and represent every decision using a diamond.
2. Create a `TypedDict` to define the state required by the workflow.
3. Build an intent classifier using `Literal` values.
4. Create a LangGraph workflow with at least three nodes and one conditional edge.
5. Visualize the graph in Google Colab.
6. Test every branch using real customer messages.
7. Save the streamed output in the notebook.

## Implementation

### 1. Drawing the Workflow

Designed the workflow for Sweet Crumbs Home Bakery.

The workflow starts with a customer message and classifies the message into one of three intents.

```text
             START
                |
                v
       Classify Customer Message
                |
                v
        +----------------+
        |  What is the   |
        |     intent?    |
        +----------------+
           /     |     \
          /      |      \
         v       v       v
       FAQ     Order    Other
         |       |       |
         v       v       v
       FAQ     Order   General
      Agent    Agent   Response
         |       |       |
         +-------+-------+
                 |
                 v
                END
```

### 2. Creating the Workflow State

Used Python `TypedDict` to define the state of the workflow.

The state contains three keys:

- `message` – Stores the customer's message.
- `intent` – Stores the classified intent.
- `reply` – Stores the agent's response.

```python
from typing_extensions import TypedDict

class BakeryState(TypedDict):
    message: str
    intent: str
    reply: str
```

### 3. Creating the Intent Classifier

Used Pydantic and `Literal` to restrict the classifier to three possible intents.

```python
from typing import Literal
from pydantic import BaseModel, Field

class Intent(BaseModel):
    intent: Literal["order", "faq", "other"] = Field(
        description="order = wants to buy or book cakes; "
                    "faq = asks about prices, timings or policies; "
                    "other = greetings or anything unrelated to the bakery"
    )

classifier = llm.with_structured_output(Intent)
```

The classifier identifies the customer's intention and returns one of the three predefined values.

### 4. Creating the FAQ and Order Agents

Created two specialized agents for handling customer requests.

**FAQ Agent:**
- Answers questions about bakery policies.
- Uses `search_faq` to retrieve information.
- Uses `get_price` for prices.
- Uses `is_open` for business timings.
- Avoids guessing unsupported information.

**Order Agent:**
- Collects customer order details.
- Uses `get_price` to calculate totals.
- Uses `log_order` to save confirmed orders.
- Checks that required order information is available before saving.

### 5. Creating Workflow Nodes

Created four nodes using Python functions.

1. `classify` – Identifies the customer's intent.
2. `answer_faq` – Sends FAQ questions to the FAQ Agent.
3. `take_order` – Sends order requests to the Order Agent.
4. `other` – Handles greetings and unrelated messages.

### 6. Building the LangGraph Workflow

Used `StateGraph` to create the workflow.

The workflow starts at the classification node. A conditional edge routes the message to the appropriate node based on the detected intent.

```python
from langgraph.graph import StateGraph, START, END

def route(state: BakeryState) -> str:
    return state["intent"]

builder = StateGraph(BakeryState)

builder.add_node("classify", classify)
builder.add_node("faq", answer_faq)
builder.add_node("order", take_order)
builder.add_node("other", other)

builder.add_edge(START, "classify")

builder.add_conditional_edges(
    "classify",
    route,
    {
        "order": "order",
        "faq": "faq",
        "other": "other"
    }
)

builder.add_edge("faq", END)
builder.add_edge("order", END)
builder.add_edge("other", END)

graph = builder.compile()
```

### 7. Visualizing the Graph

Used the graph visualization feature to display the workflow in Google Colab.

```python
from IPython.display import Image, display

display(
    Image(graph.get_graph().draw_mermaid_png())
)
```

Compared the generated graph with the paper workflow diagram to verify that the nodes and conditional routing were connected correctly.

### 8. Testing Every Branch

Tested the workflow using different customer messages.

```python
tests = [
    "Do you deliver to my area?",
    "I'm Ravi, book 2 eggless plum cakes for 24 Dec",
    "Good morning!",
    "Is the plum cake nut-free?"
]

for msg in tests:
    print("\nCustomer:", msg)

    for step in graph.stream(
        {"message": msg},
        stream_mode="updates"
    ):
        print("  ", step)
```

The test messages cover all three workflow branches:

| Customer message | Expected branch |
|---|---|
| Do you deliver to my area? | FAQ |
| Book 2 eggless plum cakes | Order |
| Good morning! | Other |
| Is the plum cake nut-free? | FAQ |

### 9. Streaming the Workflow Output

Used `graph.stream()` with `stream_mode="updates"` to observe the execution of each node.

The streamed output shows:

- The intent classification result.
- The selected workflow branch.
- The response generated by the selected agent.

This helps verify that the workflow follows the expected execution path.

## Result

Successfully developed a workflow-based AI agent for Sweet Crumbs Home Bakery using LangGraph.

The system can:

- Classify customer messages into FAQ, Order and Other intents.
- Route messages using conditional edges.
- Handle FAQs using a specialized FAQ Agent.
- Handle cake orders using a specialized Order Agent.
- Generate a visual representation of the workflow.
- Stream execution updates for testing and debugging.

## Technologies Used

- **Programming Language:** Python
- **LLM:** Groq
- **Agent Framework:** LangChain
- **Workflow Framework:** LangGraph
- **Structured Output:** Pydantic
- **State Management:** TypedDict
- **Environment:** Google Colab

## Notes

- The FAQ and Order agents reuse the tools developed in previous days.
- The classifier uses three predefined intents: `order`, `faq` and `other`.
- The conditional edge determines which branch executes.
- All three branches connect to the END node.
- The streamed output is used to verify the workflow execution.
