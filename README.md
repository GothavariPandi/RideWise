
# 🛵 RideWise Assist

**An AI-Powered Customer Support and Operations Assistant**

RideWise Assist is an intelligent conversational assistant designed to help customers and support agents access booking information, payment details, refund information, charges, and company policies through natural language queries.

The application uses a Large Language Model (LLM), a Python-based orchestration layer, a SQLite database, and policy documents to provide relevant, data-grounded responses.

## 🚀 Features

- **Customer Support:** Answer questions about bookings, payments, refunds, and additional charges.
- **Support Agent Assistance:** Retrieve booking and payment information and operational statistics.
- **Natural Language Interaction:** Users can ask questions in simple conversational language.
- **Database Integration:** Retrieves information from the provided SQLite database.
- **Policy-Based Responses:** Uses predefined business rules and policy documents to answer policy-related questions.
- **LLM Integration:** Connects to an OpenAI-compatible API endpoint.
- **Tool-Based Execution:** Uses application tools to retrieve records and perform supported calculations.
- **Session Management:** Supports customer and support-agent sessions, new conversations, and user switching.
- **Security:** Loads API credentials through environment variables instead of hardcoding secrets.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive chat interface |
| SQLite | Database storage and retrieval |
| OpenAI Python SDK | LLM API integration |
| JSON | Rules and structured configuration |
| Python-dotenv | Environment variable management |

## 🏗️ Project Architecture

The application follows a modular architecture that separates the user interface, orchestration, LLM communication, database access, and policy management.

### Architecture Diagram

```text
              USER
                |
                v
       STREAMLIT CHAT UI
             (app.py)
                |
                v
        ASSISTANT AGENT
           (agent.py)
                |
        +-------+-------+
        |               |
        v               v
    LLM CLIENT       GUARDRAILS
     (llm.py)       (guardrails.py)
        |
        v
   OPENAI-COMPATIBLE
       LLM API
        |
        v
    TOOL CALLS
     (tools.py)
        |
   +----+----------+
   |               |
   v               v
 DATABASE       POLICY ENGINE
 (db.py)       (policy_rules.py)
   |               |
   v               v
 SQLite DB      RULES & POLICIES
```

### Architecture Components

1. **Streamlit UI:** Provides the customer and support-agent interface for submitting questions and viewing responses.

2. **Assistant Agent:** Coordinates user requests, model responses, and tool execution.

3. **LLM Client:** Communicates with the configured OpenAI-compatible endpoint and normalizes model responses.

4. **Tools:** Provides application functions that the assistant can invoke to retrieve relevant information.

5. **Database Layer:** Retrieves booking and payment information from the provided SQLite database.

6. **Policy Engine:** Handles policy and business-rule-related queries using the available rules and policy documents.

7. **Guardrails:** Provides application-level checks to support safe and controlled execution.

## 📁 Project Structure

```text
ridewise-assist/
│
├── data/
│   ├── policies/
│   ├── ridewise.db
│   └── rules.json
│
├── docs/
│
├── ridewise/
│   ├── __init__.py
│   ├── agent.py
│   ├── calculators.py
│   ├── config.py
│   ├── db.py
│   ├── guardrails.py
│   ├── llm.py
│   ├── policy_index.py
│   ├── policy_rules.py
│   ├── prompts.py
│   └── tools.py
│
├── scripts/
├── tests/
│
├── .env.example
├── .gitignore
├── app.py
├── DECISIONS.md
├── README.md
└── requirements.txt
```

## ⚙️ Installation and Setup

### Prerequisites

- Python installed on your system.
- pip package manager.
- Git (for cloning the repository).
- Valid LLM API credentials.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ridewise-assist.git
```

Navigate to the project directory:

```bash
cd ridewise-assist
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root directory, alongside `app.py`.

Copy the variable names from `.env.example` and configure your credentials.

Example:

```env
LLM_API_KEY=your_api_key
LLM_MODEL=your_supported_model_name
LLM_BASE_URL=
LLM_TIMEOUT_SECONDS=45
LLM_TOOL_MODE=native
ASSISTANT_NOW_UTC=
USE_REAL_CLOCK=0
```

**Important:**

- Replace the example values with your actual API credentials.
- Use an empty `LLM_BASE_URL` to use the default OpenAI API endpoint.
- If using another OpenAI-compatible provider, configure its base URL.
- Never commit or upload the `.env` file to GitHub.
- The `.env.example` file contains variable names only and can safely be committed.

The application loads these variables through Python's environment-variable configuration.

### Step 5: Run the Application

From the project root directory, execute:

```bash
streamlit run app.py
```

Streamlit will start the application and provide a local URL, typically:

```text
http://localhost:8501
```

Open this URL in your browser.

## 💬 How to Use

### Customer

1. Select **Customer** from the sidebar.
2. Enter your customer ID.
3. Click **Start session**.
4. Ask questions about your bookings, payments, refunds, or charges.

Example queries:

- Why was I charged a late fee on my last booking?
- Show my upcoming bookings.
- What is the refund policy?

### Support Agent

1. Select **Support agent**.
2. Click **Start session**.
3. Ask questions about booking and payment information or operational statistics.

Example query:

- How many bookings were cancelled at each hub?

## 🔐 Security and Configuration

- API credentials are stored in environment variables.
- The `.env` file is excluded from version control.
- The provided SQLite database is treated as a read-only snapshot and is not modified by the application.
- Configuration values are maintained centrally in `ridewise/config.py`.
- LLM communication uses configurable timeouts and retry handling.

## 🧪 Testing

The project includes a `tests/` directory for application testing.

Install the project dependencies and run the available tests using:

```bash
python -m pytest
```

## 📌 Notes

- The database represents a provided data snapshot.
- The default application time is based on the latest event time in the database unless configured otherwise.
- All displayed application times use IST.
- A valid LLM API configuration is required for AI-powered responses.

## 👩‍💻 Project

**Project Name:** RideWise Assist  
**Interface:** Streamlit  
**Backend:** Python  
**Database:** SQLite  
**LLM Integration:** OpenAI-compatible API

