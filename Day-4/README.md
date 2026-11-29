# Day 4 – Building a Tool-Calling Bakery AI Agent

## Objective

To build a tool-calling AI agent for Sweet Crumbs Home Bakery using LangChain and Groq. The main objective is to create custom business tools, validate customer orders using Pydantic, save order details in Google Sheets, and allow the AI agent to use tools to answer customer questions and manage orders.

## Business Details

**Business Name:** Sweet Crumbs Home Bakery

Business information used in the project:

- Plum Cake – ₹500
- Chocolate Cake – ₹650
- Cupcake – ₹80
- Orders require 24 hours' advance notice.
- All cakes have eggless versions.
- Monday to Saturday: 9 AM to 8 PM.
- Sunday: 10 AM to 6 PM.

## Implementation

### 1. Installing Required Libraries

Installed the required Python libraries for LangChain, Groq and Google Sheets integration.

```python
!pip install -q langchain langchain-groq gspread
```

### 2. Configuring Groq API

Configured the Groq API key using Google Colab Secrets and initialized the language model.

```python
import os
from google.colab import userdata, auth

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")

from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0.2,
    max_retries=3
)
```

### 3. Connecting Google Sheets

Used Google authentication and the `gspread` library to connect to Google Sheets.

Created a spreadsheet named **Sweet Crumbs Orders** to store customer order information.

```python
auth.authenticate_user()

import gspread
from google.auth import default

creds, _ = default()
gc = gspread.authorize(creds)

sh = gc.create("Sweet Crumbs Orders")
ws = sh.sheet1

ws.append_row([
    "name", "item", "qty",
    "date", "eggless", "total"
])

print("Sheet ready:", sh.url)
```

### 4. Creating the Business Data and Pydantic Model

Created Python dictionaries to store the bakery menu prices and opening hours.

Used Pydantic's `BaseModel` and `Field` to define and validate customer order details.

```python
from typing import Literal
from pydantic import BaseModel, Field

MENU = {
    "plum cake": 500,
    "chocolate cake": 650,
    "cupcake": 80
}

class Order(BaseModel):
    """A cake order taken from a customer's chat message."""

    name: str = Field(description="Customer's first name")

    item: Literal[
        "plum cake",
        "chocolate cake",
        "cupcake"
    ] = Field(description="Menu item")

    qty: int = Field(description="How many", ge=1)

    date: str = Field(
        description="Pickup date as the customer said it"
    )

    eggless: bool = Field(
        description="True if the customer asked for eggless"
    )
```

### 5. Creating Custom Tools Using @tool

Used LangChain's `@tool` decorator to convert Python functions into tools that the AI agent can use.

**Tool 1: get_price**

Calculates the total price of a bakery item based on its quantity.

**Tool 2: is_open**

Checks the bakery's opening hours for a particular day.

```python
from langchain.tools import tool

@tool
def get_price(item: str, qty: int = 1) -> str:
    """Get the total price in rupees for a quantity of one menu item."""

    price = MENU.get(item.lower().strip())

    if price is None:
        return f"Item not available. We have: {', '.join(MENU)}."

    return f"{qty} x {item} = Rs {price * qty}"


@tool
def is_open(day: str) -> str:
    """Check the bakery's opening hours for a day of the week."""

    hours = HOURS.get(day.lower().strip())

    return (
        f"Open {hours} on {day}."
        if hours
        else f"'{day}' is not a day of the week."
    )
```

### 6. Creating the Order Logging Tool

Created a third tool named `log_order` to save customer orders in Google Sheets.

The tool uses the Pydantic `Order` class to validate the customer's information before saving it.

```python
@tool
def log_order(
    name: str,
    item: str,
    qty: int,
    date: str,
    eggless: bool
) -> str:
    """Save a confirmed cake order to the Orders sheet."""

    try:
        order = Order(
            name=name,
            item=item.lower().strip(),
            qty=qty,
            date=date,
            eggless=eggless
        )

    except Exception as e:
        return f"Could not save the order: {e}"

    total = MENU[order.item] * order.qty

    ws.append_row([
        order.name,
        order.item,
        order.qty,
        order.date,
        "yes" if order.eggless else "no",
        total
    ])

    return (
        f"Saved: {order.qty} x {order.item} "
        f"for {order.name} on {order.date}, Rs {total}."
    )
```

### 7. Creating the LangChain AI Agent

Used LangChain's `create_agent()` function to create an AI agent with three business tools.

```python
from langchain.agents import create_agent

SYSTEM = """
ROLE: You are the friendly order assistant for Sweet Crumbs Home Bakery.

FACTS:
Orders need 24 hours' notice.
All cakes have eggless versions.

RULES:
Always use get_price for prices and is_open for timings.
Never guess them.
Before log_order, make sure you have name, item,
quantity and pickup date.
After saving, read the order back with the total.

FORMAT:
Under 60 words, friendly,
English or Telugu matching the customer.
"""

agent = create_agent(
    model=llm,
    tools=[get_price, is_open, log_order],
    system_prompt=SYSTEM
)
```

### 8. Implementing Chat History

Created a chat function to maintain conversation history between customer messages.

```python
history = []

def chat(text: str) -> str:
    global history

    try:
        result = agent.invoke({
            "messages": history + [
                {"role": "user", "content": text}
            ]
        })

        history = result["messages"]

        return history[-1].content

    except Exception as e:
        print("Agent error:", e)
        return "Sorry, I'm a little busy. Please try again."
```

### 9. Testing the Bakery AI Agent

Tested the agent with customer questions about bakery timings, product prices and placing orders.

```python
print(chat(
    "Are you open on Sunday? How much are 2 chocolate cakes?"
))

print(chat(
    "I'm Ravi. Please book 2 eggless chocolate cakes for 24 Dec."
))
```

The agent can select the appropriate tools, retrieve information and save order details in Google Sheets.

## Result

- Successfully initialized the Groq language model.
- Connected Google Sheets to store bakery orders.
- Created a Pydantic model to validate customer order details.
- Created custom tools using LangChain's `@tool` decorator.
- Implemented `get_price` to calculate product prices.
- Implemented `is_open` to check bakery opening hours.
- Implemented `log_order` to save customer orders in Google Sheets.
- Created a LangChain agent using `create_agent()`.
- Implemented conversation history to maintain customer interactions.

## Notes

- The model used was `openai/gpt-oss-20b`.
- The initial temperature was set to `0.2`.
- The Groq API key was configured using Google Colab Secrets.
- Google Sheets was used as the order storage system.
- Pydantic was used for validating customer order details.
- The agent was created with three tools: `get_price`, `is_open`, and `log_order`.
- Google authentication is required to access the spreadsheet.
- Running the order tool saves a real record in Google Sheets.
