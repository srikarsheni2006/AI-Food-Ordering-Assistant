# AI Food Ordering Assistant

A conversational ordering project for customers who want to find dishes, check prices, change their cart and confirm an order in plain English.

**Example request:** “I have ₹150. What vegetarian dishes are available? Add one dosa and two idlis.”

The assistant uses semantic search to find relevant dishes. Python services handle price checks, totals and order processing. This separation lets the language model interpret a request while the application controls what gets saved.

[Project status](#project-status) · [Architecture](#architecture) · [Local setup](#local-setup) · [Testing](#testing) · [Roadmap](#roadmap)

## Project status

**In development.** The following milestones come from local development runs. They do not establish that the complete web application is ready for deployment.

| Area | Evidence or current scope |
| --- | --- |
| Database | A connection check succeeded against the MySQL database `food_lab`. |
| Menu indexing | A local run stored five documents in the ChromaDB collection `food_menu`. |
| Cart | A service test produced ₹120 initially and ₹90 after a quantity change. |
| Inventory | A local integration check rejected an unavailable dosa. |
| Automated tests | A reported run passed 29 tests in 38.306 seconds. Coverage was not measured. |
| Groq in Docker | A previous container run failed with a network connectivity error. Retest before a live demo. |
| Streamlit and receipts | The project presentation uses an illustrative UI. The complete browser-to-PDF flow still needs verification. |
| Customer and admin login | Planned for the Streamlit interface. |

## Example conversation

This walkthrough uses sample prices and availability. Actual results depend on the current menu and inventory.

| Speaker | Message |
| --- | --- |
| Customer | Suggest vegetarian food under ₹150. |
| Assistant | Veg dosa is ₹60 and idli is ₹30. Both are available. |
| Customer | Add one dosa and two idlis. |
| Assistant | One dosa and two idlis come to ₹120. |
| Customer | Remove one idli. |
| Assistant | Your cart now has one dosa and one idli. The total is ₹90. Confirm this order? |
| Customer | Yes, confirm. |
| Assistant | Your order is confirmed. You can download the receipt. |

The last reply assumes that checkout succeeded and the receipt is ready. Adding an item to the cart does not place an order.

## Architecture

The diagram shows the intended request flow. The Python backend coordinates the model, retrieval service and ordering tools.

```mermaid
flowchart TD
    User[Customer] <--> UI[Streamlit chat and cart]
    UI <--> Backend[Python orchestrator]
    Backend <--> Model[GPT-OSS 120B via Groq]
    Backend <--> Search[RAG retrieval service]
    Search <--> Vector[(ChromaDB)]
    Menu[Menu records] --> Index[MiniLM indexing]
    Index --> Vector
    Backend <--> Client[Python MCP client]
    Client <--> Server[FastMCP server]
    Server <--> Tools[Price, availability and cart tools]
    Tools <--> DB[(MySQL)]
    Server --> Gate{Confirmed cart?}
    Gate -->|No| Review[Request confirmation]
    Review --> UI
    Gate -->|Yes| Order[Order transaction]
    Order <--> DB
    Order -->|Committed| PDF[ReportLab receipt]
    PDF --> UI
    Order -->|Rolled back| Error[Explain failure and refresh cart]
    Error --> UI
```

### Component responsibilities

| Component | Technology | Responsibility |
| --- | --- | --- |
| Interface | Streamlit | Display chat history, cart quantities, confirmation and receipt downloads. |
| Orchestrator | Python | Validate input, route requests and enforce order rules. |
| Language model | OpenAI GPT-OSS 120B through Groq | Interpret requests, propose structured tool calls and explain results. |
| Retrieval | Python, all-MiniLM-L6-v2, ChromaDB | Match requests to menu descriptions using embeddings. |
| Tool layer | Python MCP SDK and FastMCP | Connect the backend to approved operations and validate arguments. |
| Transactional storage | MySQL | Maintain prices, stock, carts and orders. |
| Receipt generation | ReportLab | Produce a PDF from a committed order. |
| Development | Docker Compose, Git and GitHub | Run local services and track changes. |

### How menu search works

1. Prepare menu documents containing dish names, dietary categories and available ingredient information.
2. Encode the documents with `all-MiniLM-L6-v2` and store them in ChromaDB.
3. Retrieve candidates for the customer's request using retrieval-augmented generation (RAG).
4. Match each candidate to its menu record by dish code. Check dietary restrictions, current price and stock before recommending it.
5. Apply the customer's budget to the requested quantities. Ask for clarification if the budget could mean either a per-item limit or a whole-order limit.

The sample index contains veg dosa, egg dosa, idli, paneer and pongal. An indexed dish can still be sold out. Missing allergen information should be disclosed as unknown. A similarity match alone cannot establish that a dish is safe for a customer with an allergy.

### Ordering tools

The Model Context Protocol (MCP) connects the Python client to the FastMCP server. These labels describe operations and may differ from the names registered in code.

| Operation | Expected behavior |
| --- | --- |
| Check availability | Compare requested quantity with live stock. |
| Retrieve dish price | Read the current unit price from MySQL. |
| Update cart | Add, remove or change quantities for the current customer. |
| Calculate order total | Sum each unit price multiplied by its quantity. |
| Create order | Require confirmation and save the order together with its inventory changes. |

### Checkout and failure handling

The intended checkout flow protects the customer from stale prices and the restaurant from overselling.

1. Show the customer the exact items, quantities and total.
2. Require explicit confirmation for that cart. A later edit invalidates the confirmation.
3. Start a MySQL transaction and lock the inventory rows for the selected dishes using `SELECT ... FOR UPDATE`.
4. Recheck availability and prices. If the total changes, roll back and ask the customer to approve the revised amount.
5. Save the order and its line items, then deduct stock in the same transaction. Roll back if any database operation fails.
6. Commit the transaction before reporting success. Generate the receipt from the saved order.

If PDF generation fails after commit, the order remains valid. Receipt recovery should use the existing order ID. A retry must never create another order.

## Local setup

These PowerShell examples follow the development layout with a `foodorder` directory. Adjust paths and configuration names to match your checkout. The commands below cover service checks. The Streamlit entry point has yet to be verified.

### Prerequisites

- Python 3.12 for the local development environment
- MySQL with the project schema and sample menu data
- A Groq API key for model requests
- Docker Desktop with Compose for the container workflow

### 1. Prepare the Python environment

From the repository root, locate the dependency file and setup scripts.

```powershell
Get-ChildItem -Recurse -File -Include requirements.txt,setup.sql,db_test.py,rag_service.py,llm_service.py
```

If the scripts and dependency file are inside `foodorder`, run the following commands.

```powershell
Set-Location .\foodorder
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, invoke the interpreter directly with `.\.venv\Scripts\python.exe` in place of `python`.

### 2. Configure the services

Use the repository's environment template if available. Otherwise, check the variable names read by the Python configuration and Compose files. This example illustrates the values needed for a local MySQL instance.

```dotenv
GROQ_API_KEY=replace_with_your_key
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=food_lab
DB_USER=food_app
DB_PASSWORD=replace_with_your_local_password
```

Keep credentials in a local `.env` file excluded from Git. Use the Compose database service name, such as `mysql`, when the application runs inside the same Compose network. The intended Groq model ID is `openai/gpt-oss-120b`.

### 3. Check the database

Review the SQL setup script before applying it to a development database. Use a separate test database for checks that modify inventory. In MySQL, inspect the available tables before running the service tests.

```sql
USE food_lab;
SHOW TABLES;
```

An empty table list means the schema still needs to be initialized. A successful connection alone does not verify that the menu exists.

### 4. Run the service checks

From the directory containing the Python scripts, run each check separately.

```powershell
python db_test.py
python rag_service.py
python llm_service.py
```

| Script | What to check |
| --- | --- |
| `db_test.py` | The connection succeeds and reports the intended database. |
| `rag_service.py` | The index contains the expected dish codes and metadata. The sample run used `chroma_data` and `food_menu`. |
| `llm_service.py` | The configured Groq model responds successfully. This check requires outbound connectivity. |

### 5. Docker Compose alternative

From the directory containing the Compose file, run the following commands if the services are named `app` and `mysql`.

```powershell
docker compose config --services
docker compose up -d
docker compose ps
docker compose exec app python db_test.py
docker compose exec app python llm_service.py
```

Check the app startup command before opening the browser. A container running `sleep infinity` keeps the development environment available without starting Streamlit.

Once the Streamlit entry file is available, run `python -m streamlit run app.py` from its directory, replacing `app.py` with the actual filename. Open [localhost:8501](http://localhost:8501) once the server starts.

## Testing

For a project using Python's standard unittest discovery, run this from the test discovery root with the test database configured.

```powershell
python -m unittest discover -v
```

Check that the output lists the expected tests. A run that discovers zero tests provides no coverage.

### Acceptance checklist

| Scenario | Expected result |
| --- | --- |
| Vegetarian request | Egg dosa is excluded. |
| One ₹60 dosa and two ₹30 idlis | Cart total is ₹120. |
| Remove one idli | Cart total becomes ₹90. |
| Dish is indexed but sold out | The assistant explains the shortage and offers available alternatives. |
| Allergen data is incomplete | The assistant states that it cannot verify the restriction. |
| Customer cancels before confirmation | No order is saved and stock stays unchanged. |
| Price changes during checkout | The revised amount requires fresh confirmation. |
| Two customers request the last item | Only one transaction can purchase it. |
| Database write fails | Partial order and stock changes are rolled back. |
| Receipt generation fails | The existing order remains available for receipt regeneration. |

## Troubleshooting

| Symptom | First check |
| --- | --- |
| MySQL access denied | Verify the configured user, password, connection host and database permissions. |
| Menu table missing | Confirm that the schema was initialized in the same database used by the app. |
| ChromaDB returns no dishes | Check the collection name, persistence directory and indexing output. |
| Groq reports network unreachable | Check outbound connectivity from the application container as well as the host. |
| Port 8501 is mapped but the page does not load | Verify that Streamlit is running and listening on the container's network interface. |

## Roadmap

- Complete the Streamlit customer and admin interfaces with role-based access.
- Verify checkout and PDF downloads in a live end-to-end demonstration.
- Add duplicate-order protection for repeated confirmation requests.
- Integrate online payments.
- Support multilingual voice ordering.
- Personalize recommendations using customer order history.
- Build a restaurant analytics dashboard.

## Team

| Name | Role |
| --- | --- |
| Sri Karsheni S | Team lead |
| Sankareeshwari S | Team member |
| Vishwa V | Team member |
| Steena Ruya M | Team member |
