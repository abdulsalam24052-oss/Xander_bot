<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:052E16,50:047857,100:10B981&height=220&section=header&text=Xanders%20AI%20Agent&fontSize=46&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Intelligent%20Restaurant%20Customer%20Support&descAlignY=60&descSize=17" width="100%" />

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)

<br/>

*A conversational AI system that connects restaurant customers with specialized, tool-enabled intelligent agents.*

Ask about the menu. Discover offers. Resolve order complaints.

<br/>

[![Stars](https://img.shields.io/github/stars/mmuzammilansari/Xanders_ai_agent?style=flat-square&color=F5C542)](https://github.com/mmuzammilansari/Xanders_ai_agent/stargazers)
[![Forks](https://img.shields.io/github/forks/mmuzammilansari/Xanders_ai_agent?style=flat-square&color=10B981)](https://github.com/mmuzammilansari/Xanders_ai_agent/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/mmuzammilansari/Xanders_ai_agent?style=flat-square&color=34D399)](https://github.com/mmuzammilansari/Xanders_ai_agent/commits)
[![Repository Size](https://img.shields.io/github/repo-size/mmuzammilansari/Xanders_ai_agent?style=flat-square&color=0D9488)](https://github.com/mmuzammilansari/Xanders_ai_agent)

<br/>

[About](#-about-the-project) •
[Experience](#-customer-experience) •
[AI Agents](#-intelligent-agent-system) •
[Architecture](#-system-architecture) •
[Setup](#-getting-started) •
[API](#-api-reference)

</div>

---

## 🍽️ About the Project

Restaurant customer support frequently involves repetitive questions about menus, prices, discounts, and order-related issues.

Traditional rule-based chatbots struggle when customers express the same request in different ways or require multiple conversational steps to complete a task.

*Xanders AI Agent* explores a different approach: a supervisor-based conversational AI system that routes customer requests to specialized agents with dedicated tools.

Rather than relying entirely on an LLM's internal knowledge, the agents interact with application-defined data and functions to retrieve menu information, validate order references, and record complaints.

The project combines natural-language interaction with structured backend operations, demonstrating how conversational AI can support practical business workflows.

> Xanders AI Agent is a demonstration project for restaurant customer support, not an official integration with a live restaurant ordering system.

---

## ✨ Customer Experience

<table>
<tr>
<td width="50%" valign="top">

### 📖 Explore the Menu

Ask natural-language questions about available food items and their prices in Pakistani rupees.

*Example*

> What food options are available?

The menu agent retrieves information using the application-defined menu tool.

</td>
<td width="50%" valign="top">

### 🎁 Discover Offers

Find available restaurant promotions through a dedicated offer agent.

*Example*

> Do you have any discounts today?

The offer agent retrieves the configured promotional information.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛎️ Resolve Complaints

Report order-related problems through a guided conversation.

*Example*

> I received the wrong order.

The complaint agent collects the required details, validates the order reference, and records the complaint.

</td>
<td width="50%" valign="top">

### 💬 Continue Conversations

Session-based persistence allows the application to load previous conversation messages.

*Example*

> What was the offer you mentioned earlier?

Previous conversation history provides context for the next interaction.

</td>
</tr>
</table>

---

## 💬 Example Conversation

The following illustrates the intended customer experience.

text
Customer
  Hello! Can you help me with my order?

Xanders AI
  Hello! Of course. How can I assist you?

Customer
  I received the wrong order.

Xanders AI
  I'm sorry to hear that.
  Could you provide your order ID?

Customer
  OR-1045

Xanders AI
  Thank you. Could you provide your name,
  contact number, and a description of the issue?

Customer
  [Provides the required information]

Xanders AI
  Your complaint has been recorded.


Illustrative conversation showing the complaint-handling workflow.

---

## 🧠 Intelligent Agent System

Xanders AI Agent follows a centralized supervisor architecture.

The supervisor interprets the customer's request and delegates the task to the appropriate worker agent.

<table>
<tr>
<td align="center" width="25%">

### 🧭

*Supervisor*

Intent recognition

Agent routing

General responses

</td>
<td align="center" width="25%">

### 📋

*Menu Agent*

Menu retrieval

Food information

Price inquiries

</td>
<td align="center" width="25%">

### 🛎️

*Complaint Agent*

Order validation

Information collection

Complaint logging

</td>
<td align="center" width="25%">

### 🎁

*Offer Agent*

Discount information

Promotion retrieval

Customer offers

</td>
</tr>
</table>

### Agent Tool Registry

| Tool | Agent | Purpose |
|---|---|---|
| fetch_menu | Menu | Retrieve configured menu items |
| validate_order_id | Complaint | Validate a supplied order reference |
| log_complaint | Complaint | Persist complaint details |
| get_discounts | Offer | Retrieve promotional information |

By providing dedicated tools, each agent can perform structured operations instead of relying exclusively on generated text.

---

## 🏗️ System Architecture

### High-Level Design

mermaid
flowchart TB

    CUSTOMER["👤 Customer"]

    subgraph FRONTEND["Customer Experience Layer"]
        CHAT["Next.js Chat Interface"]
        PROXY["Server-Side API Proxy"]
        CHAT --> PROXY
    end

    subgraph BACKEND["Application Layer"]
        API["FastAPI"]
        SERVICE["Conversation Service"]
        API --> SERVICE
    end

    subgraph INTELLIGENCE["Multi-Agent Intelligence"]
        SUP["🧭 Supervisor"]
        MENU["📋 Menu Agent"]
        COMPLAINT["🛎️ Complaint Agent"]
        OFFER["🎁 Offer Agent"]

        SUP --> MENU
        SUP --> COMPLAINT
        SUP --> OFFER
    end

    subgraph TOOLS["Business Tools"]
        MT["Fetch Menu"]
        VT["Validate Order"]
        CT["Log Complaint"]
        OT["Get Discounts"]
    end

    subgraph DATA["Data & Model Layer"]
        DB[("SQLite")]
        LLM["Groq / Ollama"]
    end

    CUSTOMER --> CHAT
    PROXY <-->|REST API| API
    SERVICE --> SUP

    MENU --> MT
    COMPLAINT --> VT
    COMPLAINT --> CT
    OFFER --> OT

    CT --> DB
    SERVICE <--> DB

    SUP --> LLM
    MENU --> LLM
    COMPLAINT --> LLM
    OFFER --> LLM

    classDef frontend fill:#047857,color:#FFFFFF,stroke:#34D399
    classDef backend fill:#0F766E,color:#FFFFFF,stroke:#2DD4BF
    classDef agent fill:#166534,color:#FFFFFF,stroke:#4ADE80
    classDef tool fill:#334155,color:#FFFFFF,stroke:#94A3B8
    classDef data fill:#B45309,color:#FFFFFF,stroke:#FBBF24

    class CHAT,PROXY frontend
    class API,SERVICE backend
    class SUP,MENU,COMPLAINT,OFFER agent
    class MT,VT,CT,OT tool
    class DB,LLM data


### Design Decisions

| Engineering Decision | Reason |
|---|---|
| Specialized AI agents | Separates business responsibilities and agent prompts |
| Centralized supervisor | Provides a single coordination point for customer requests |
| Tool-based operations | Connects generated responses with structured business functions |
| SQLite persistence | Supports local storage without a separate database server |
| Server-side proxy | Prevents backend credentials from being exposed in browser code |
| Configurable LLM provider | Supports experimentation with hosted and local models |

---

## 🔄 Conversation Lifecycle

mermaid
sequenceDiagram
    autonumber

    actor U as Customer
    participant F as Next.js
    participant B as FastAPI
    participant D as SQLite
    participant S as Supervisor
    participant A as Worker Agent
    participant T as Business Tool

    U->>F: Send message
    F->>B: Query and session ID
    B->>D: Load conversation history
    D-->>B: Previous messages
    B->>S: Execute conversation

    alt Specialized request
        S->>A: Delegate task
        A->>T: Execute business tool
        T-->>A: Return result
        A-->>S: Generate response
    else General conversation
        Note over S: Respond directly
    end

    S-->>B: Final answer
    B->>D: Persist conversation
    B-->>F: Answer and session ID
    F-->>U: Display response


---

## 🛎️ Complaint Handling Workflow

mermaid
flowchart TD

    START(["Customer Reports an Issue"])
    DETECT["Supervisor Routes to Complaint Agent"]
    COLLECT["Collect Name, Phone, Order ID & Issue"]
    VALIDATE{"Valid Order ID?"}
    RETRY["Request Correct Order ID"]
    LOG["Save Complaint to SQLite"]
    DONE(["Confirm Complaint Registration"])

    START --> DETECT
    DETECT --> COLLECT
    COLLECT --> VALIDATE

    VALIDATE -->|No| RETRY
    RETRY --> VALIDATE

    VALIDATE -->|Yes| LOG
    LOG --> DONE

    classDef start fill:#047857,color:#FFFFFF,stroke:#34D399
    classDef process fill:#0F766E,color:#FFFFFF,stroke:#2DD4BF
    classDef decision fill:#B45309,color:#FFFFFF,stroke:#FBBF24
    classDef complete fill:#166534,color:#FFFFFF,stroke:#4ADE80

    class START start
    class DETECT,COLLECT,RETRY,LOG process
    class VALIDATE decision
    class DONE complete


The complaint workflow demonstrates how conversational agents can collect structured information, perform validation, and persist business records.

---

## 🛠️ Technology Stack

<table>
<tr>
<td width="50%" valign="top">

### Frontend Engineering

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,nodejs" />

- Next.js
- React
- TypeScript
- Conversational UI
- Session Management

</td>
<td width="50%" valign="top">

### Backend Engineering

<img src="https://skillicons.dev/icons?i=python,fastapi,sqlite" />

- Python
- FastAPI
- SQLite
- REST API
- API Authentication

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Artificial Intelligence

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)

- Multi-agent orchestration
- Supervisor-based routing
- Tool calling
- Conversation context

</td>
<td width="50%" valign="top">

### Additional Components

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![Chroma](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square)

- Ollama local model support
- Chroma knowledge indexing
- Optional OpenRouter integration
- uv package management

</td>
</tr>
</table>

> Chroma-based knowledge indexing exists as a separate component. Retrieval-Augmented Generation is not currently connected to the active conversational agents.

---

## 📁 Repository Structure

<details open>
<summary><b>Backend implementation</b></summary>

<br/>

text
Backend/
├── core/
│   ├── database/
│   │   └── sqlite.py
│   └── settings.py
│
├── middlewares/
│   └── authenticate.py
│
├── modules/
│   ├── ai_agent/
│   │   ├── graph.py
│   │   ├── router.py
│   │   ├── schema.py
│   │   ├── service.py
│   │   ├── supervisor.py
│   │   └── tools.py
│   │
│   └── knowledge/
│       └── service.py
│
├── scripts/
├── tests/
├── main.py
└── pyproject.toml


| Component | Responsibility |
|---|---|
| supervisor.py | Multi-agent coordination |
| graph.py | LLM configuration and alternative single-agent graph |
| tools.py | Restaurant-specific business functions |
| service.py | Conversation execution and persistence |
| router.py | Chat and history API endpoints |
| schema.py | Request data models |
| knowledge/service.py | Knowledge indexing and retrieval utilities |
| sqlite.py | Message and complaint storage |

</details>

<details>
<summary><b>Frontend implementation</b></summary>

<br/>

text
Frontend/
└── src/
    ├── app/
    │   └── api/
    │       └── ai/
    ├── components/
    ├── hooks/
    │   └── use-chat.ts
    └── lib/
        ├── api.ts
        ├── backend.ts
        ├── contracts.ts
        └── storage.ts


The frontend manages conversations, chat sessions, message rendering, API communication, and local conversation shortcuts.

</details>

---

## 🗄️ Database Design

The application uses SQLite to maintain conversation history and customer complaints.

mermaid
erDiagram

    MESSAGES {
        integer id PK
        string session_id
        text message_json
    }

    COMPLAINTS {
        integer id PK
        string customer_name
        string order_id
        string phone
        text complaint
        string status
    }


| Entity | Purpose |
|---|---|
| messages | Stores conversation messages associated with a session |
| complaints | Stores customer complaints and their processing status |

New complaints are recorded with a default status of Pending.

The demo includes configured menu information, promotional offers, and valid sample order references.

---

## 🔌 API Reference

<div align="center">

| Method | Endpoint | Description |
|:---:|---|---|
| POST | /ai/chat | Process a customer message |
| GET | /ai/history | Retrieve conversation history |

</div>

### Send a Message

http
POST /ai/chat
Content-Type: application/json
X-API-KEY: YOUR_API_KEY


*Request*

json
{
  "query": "Do you have any discounts today?",
  "session_id": "customer-session-001"
}


*Illustrative response*

json
{
  "session_id": "customer-session-001",
  "answer": "Here are the currently configured restaurant offers."
}


### Retrieve Conversation History

http
GET /ai/history?session_id=customer-session-001
X-API-KEY: YOUR_API_KEY


<details>
<summary><b>Example response</b></summary>

<br/>

json
{
  "session_id": "customer-session-001",
  "messages": [
    {
      "role": "user",
      "content": "Hello!"
    },
    {
      "role": "ai",
      "content": "Hello! How can I help you?"
    }
  ]
}


</details>

### Interactive Documentation

FastAPI provides Swagger documentation at:

text
http://localhost:8000/docs


---

## 🚀 Getting Started

### Prerequisites

Before running the project, install:

- Python 3.11 or later
- Node.js 22.17 or later
- uv package manager
- A Groq API key

### Step 01 — Clone the Project

bash
git clone https://github.com/mmuzammilansari/Xanders_ai_agent.git

cd Xanders_ai_agent


### Step 02 — Backend Setup

bash
cd Backend

uv sync


Create a .env file:

dotenv
GROQ_API_KEY=your_groq_api_key

GROQ_MODEL=openai/gpt-oss-120b

AUTHENTICATED_KEY=your_secure_api_key

# Optional knowledge integration
OPENROUTER_API_KEY=


Start the FastAPI server:

bash
uv run fastapi dev main.py


### Step 03 — Frontend Setup

From the repository root, open a new terminal.

bash
cd Frontend

npm install


Create .env.local:

dotenv
BACKEND_URL=http://localhost:8000
BACKEND_API_KEY=your_secure_api_key


Use the same API key configured in the backend.

Start the application:

bash
npm run dev


### Step 04 — Launch

<div align="center">

| Application | Address |
|---|---|
| 💬 Chat Interface | http://localhost:3000 |
| ⚙️ Backend Server | http://localhost:8000 |
| 📘 API Documentation | http://localhost:8000/docs |

</div>

---

## 🤖 Running with a Local LLM

<details>
<summary><b>Configure Ollama instead of Groq</b></summary>

<br/>

The backend also supports a local model provider through Ollama.

Install [Ollama](https://ollama.com) and download a compatible model.

bash
ollama pull qwen3:4b


Run the Ollama server:

bash
ollama serve


Configure the environment:

dotenv
OLLAMA_MODEL=qwen3:4b


In modules/ai_agent/service.py, change:

python
build_supervisor("groq")


To:

python
build_supervisor("ollama")


Model performance and tool-calling reliability depend on the selected local model and available hardware.

</details>

---

## 🧪 Testing

### Backend

bash
cd Backend

uv run python -m unittest tests.test_agent


### Frontend

bash
cd Frontend

npm run lint
npm run typecheck
npm run build
npm test


These commands execute the project's available development checks and tests.

---

## 🛡️ Security & Current Scope

### Implemented Design

- API key authentication for protected backend requests.
- Server-side forwarding of backend credentials.
- Session-based conversation persistence.
- Structured order validation.
- Dedicated business tools for complaint registration.

### Current Limitations

> [!IMPORTANT]
> This application is a demonstration of multi-agent customer support rather than a production restaurant-management platform.

- Restaurant menu, discounts, and order references use configured demo data.
- User accounts and session ownership are not implemented.
- The API uses a shared authentication key.
- Knowledge retrieval is not connected to the active agent workflow.
- Complaint registration does not integrate with an external restaurant ordering system.

---

## 🌱 Future Enhancements

Potential directions for extending the platform:

- [ ] Restaurant administration dashboard
- [ ] Dynamic menu and pricing management
- [ ] Live order-management integration
- [ ] Customer authentication
- [ ] Secure session ownership
- [ ] Retrieval-Augmented Generation
- [ ] Multilingual customer support
- [ ] Voice-based interaction
- [ ] WhatsApp integration
- [ ] Complaint status tracking
- [ ] Human-agent escalation
- [ ] Conversation analytics

---

## 🎓 Engineering Concepts Demonstrated

<div align="center">

| Concept | Application |
|---|---|
| Multi-Agent Systems | Specialized conversational agents |
| Agent Orchestration | Centralized supervisor |
| Tool Calling | Structured restaurant operations |
| Context Management | Persistent conversation history |
| API Development | FastAPI REST endpoints |
| Full-Stack Engineering | Next.js and Python integration |
| Database Persistence | SQLite message and complaint storage |
| Local AI | Optional Ollama model execution |

</div>

---

## 🔗 Explore My Other Project

<table>
<tr>
<td>

### 🤖 AI Development Team

A collaborative multi-agent software development platform that transforms natural-language requirements into Python projects using planning, development, and review agents.

[![Explore Repository](https://img.shields.io/badge/Explore-Repository-2563EB?style=for-the-badge&logo=github)](https://github.com/mmuzammilansari/AI_Development_Team)

</td>
</tr>
</table>

---

## 👨‍💻 Developer

<div align="center">

<a href="https://github.com/abdulsalam24052-oss">
<img src="https://github.com/abdulsalam24052-oss" width="100" />
</a>

### Abdul Salam

Artificial Intelligence • Agentic AI • Full-Stack Development

(https://github.com/abdulsalam24052-oss)

</div>

---

<div align="center">

### Built around conversations. Powered by intelligent agents.

*Turning customer requests into meaningful business actions.*

If you find this project interesting, consider giving it a ⭐.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:10B981,50:047857,100:052E16&height=100&section=footer" width="100%" />

</div>
