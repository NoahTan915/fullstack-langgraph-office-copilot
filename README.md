# Multi-Agent Service Platform

An AI-powered, voice-enabled office assistant that brings multiple administrative workflows into one intelligent platform. Built using **FastAPI, LangGraph, LangChain, and Next.js**, the system uses specialized AI agents to understand natural-language requests and automate tasks such as email management, meeting scheduling, reminders, web research, and document question-answering.

---

## Overview

The Multi-Agent Service Platform is designed to simplify everyday office operations through natural-language and voice-based interactions.

Instead of switching between multiple applications to manage emails, schedule meetings, set reminders, or retrieve information from documents, users can interact with a centralized AI assistant.

The system uses an intent classifier to understand user requests and a LangGraph-powered supervisor to route them to specialized agents responsible for executing specific tasks.

### Key Highlights

- **Multi-Agent Architecture:** Specialized AI agents coordinated through LangGraph.
- **Voice Interaction:** Voice-to-text processing using a locally running Whisper model.
- **Intelligent Intent Classification:** Categorizes requests into 12 distinct intent categories.
- **Email Automation:** Gmail integration for retrieving, searching, summarizing, composing, and sending emails.
- **Calendar Management:** Natural-language meeting scheduling through Google Calendar.
- **WhatsApp Notifications:** Reminder notifications using Twilio.
- **Document Intelligence:** Retrieval-Augmented Generation (RAG) for PDF-based question answering.
- **Spam Detection:** Machine-learning-based email spam classification.

---

## Features

### 1. AI Conversational Assistant
- Natural-language interaction through text and voice.
- General-purpose question answering.
- Web research capabilities.
- Context-aware request handling.
- Clarification handling for ambiguous requests.

### 2. Email Management
- Retrieve and search Gmail messages.
- View individual email details.
- Generate AI-powered inbox summaries.
- Classify emails as spam using a trained scikit-learn model.
- Generate structured email drafts.
- Edit and send emails through Gmail integration.

### 3. Calendar & Meeting Scheduling
- Retrieve upcoming calendar events.
- Schedule meetings using natural-language instructions.
- Extract event details and convert dates into ISO timestamps.
- Integrate with Google Calendar API v3.
- Generate event confirmation links.

### 4. Reminders & Notifications
- Create reminders through natural-language requests.
- Schedule reminders using calendar functionality.
- Send WhatsApp notifications through Twilio.
- View reminders through a dedicated workspace.

### 5. Document Intelligence (RAG)
- Upload PDF documents.
- Extract document text using PyPDFLoader.
- Split documents into overlapping text chunks.
- Generate embeddings and store them in ChromaDB.
- Retrieve relevant document sections using similarity search.
- Generate answers grounded in retrieved document content.

---

## System Architecture

The platform follows a three-layer architecture.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript | User interface and interaction |
| Backend | Python, FastAPI, Pydantic | API handling and application logic |
| AI Orchestration | LangGraph, LangChain | Agent coordination and request routing |

### Request Processing Workflow

1. **User Input:** The user submits a request through text or voice.
2. **Speech Recognition:** Voice input is transcribed using a local Whisper model.
3. **Intent Classification:** The intent classifier identifies the user's objective.
4. **Supervisor Routing:** The LangGraph supervisor selects the appropriate specialized agent.
5. **Task Execution:** The selected agent performs the requested operation using the relevant integrations.
6. **Response Generation:** The result is returned in an appropriate format and displayed in the frontend.

The system also incorporates confidence-based routing. Requests with a classification confidence below the configured threshold of 0.6 are directed to clarification handling instead of being routed based on guesswork.

### Agent Architecture

| Agent | Responsibility |
|---|---|
| Intent Agent | Classifies user requests into predefined intent categories. |
| Supervisor Agent | Coordinates and routes requests using LangGraph. |
| Assistant Agent | Handles general questions, conversations, and research. |
| Email Agent | Manages email retrieval, searching, summarization, and spam processing. |
| Composer Agent | Generates structured email drafts. |
| Reminder Agent | Handles calendar scheduling and reminder workflows. |
| Document Agent | Processes PDFs and performs document-based question answering. |

---

## Technology Stack

### Frontend
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Lucide React

### Backend
- Python 3.11+
- FastAPI
- Uvicorn
- Pydantic v2

### AI & Machine Learning
- LangGraph
- LangChain Core
- OpenAI GPT-4o-mini
- Scikit-learn
- Pandas
- Joblib

### Voice & Document Processing
- OpenAI Whisper (local base model)
- PyPDFLoader
- LangChain Text Splitters
- ChromaDB

### External Integrations
- Gmail API
- Google Calendar API v3
- Twilio API
- Web Search API

---

## Project Structure

```text
multi-agent-service-platform/
│
├── app/
│   ├── main.py
│   ├── config.py
│   │
│   ├── agents/
│   │   ├── intent_agent.py
│   │   ├── supervisor_agent.py
│   │   ├── assistant_agent.py
│   │   ├── email_agent.py
│   │   ├── composer_agent.py
│   │   ├── reminder_agent.py
│   │   └── document_agent.py
│   │
│   ├── models/
│   │   ├── spam_classifier.pkl
│   │   └── train_classifier.py
│   │
│   ├── routes/
│   │   ├── agent_routes.py
│   │   ├── email_routes.py
│   │   ├── calendar_routes.py
│   │   └── media_routes.py
│   │
│   └── utils/
│       ├── calendar_helper.py
│       ├── gmail_helper.py
│       ├── vector_db.py
│       ├── voice_helper.py
│       ├── notifier.py
│       └── logger.py
│
├── frontend/
│   └── src/
│       ├── app/
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       └── types/
│
├── tests/
│   └── test_routing_and_intents.py
│
├── requirements.txt
└── .env
```

---

## Getting Started

### Prerequisites

Make sure the following are installed:

- Python 3.11 or higher
- Node.js and npm
- Git
- Gmail API credentials
- Google Calendar API credentials
- OpenAI API key
- Twilio credentials (for WhatsApp notifications)

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/multi-agent-service-platform.git

cd multi-agent-service-platform
```

### 2. Backend Setup

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```powershell
venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and API credentials according to your local configuration.

Start the FastAPI server using the application's configured entry point.

### 3. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will be available at the local address displayed by Next.js.

---

## Testing & Verification

The project includes automated tests and frontend build verification.

### Backend Testing

The test suite covers:

- Intent classification.
- Supervisor routing.
- Clarification handling.
- Calendar fallback parsing.
- Email search functionality.

**Reported result: 30 test cases passed.**

Run the tests using:

```bash
python -m unittest discover -s tests
```

### Frontend Build Verification

The Next.js production build was tested across the application's seven routes.

**Reported result: Production build completed with zero errors.**

---

## Development Phases

The platform was developed incrementally across two major phases.

### Phase 1 — Request Understanding & Modern UI

- Introduced a dedicated intent classification system.
- Defined 12 explicit intent categories.
- Implemented confidence-based routing.
- Added clarification handling for ambiguous requests.
- Restricted email composition to relevant requests.
- Replaced the initial Streamlit prototype with a Next.js application.
- Introduced typed and voice-based interactions.

### Phase 2 — Connected Workflows

- Integrated Gmail for email management.
- Implemented Google Calendar event retrieval and scheduling.
- Added reminder creation and WhatsApp notifications.
- Implemented PDF upload and document-based question answering.
- Connected the frontend to the FastAPI backend.
- Introduced dedicated workspaces for different application modules.

---

## Security Considerations

- Store API keys, OAuth credentials, and access tokens in environment variables or an appropriate secrets manager.
- Never commit `.env` files, OAuth tokens, or sensitive credentials to version control.
- Configure API permissions according to the required application functionality.
- Review generated email drafts before sending them.

---

## Future Scope

Potential areas for further development include:

- Expanding the agent network with additional specialized agents.
- Improving contextual memory across conversations.
- Introducing more advanced workflow automation.
- Enhancing agent evaluation and monitoring.
- Improving document retrieval and response accuracy.
- Expanding integrations with additional productivity services.

---

## Author

**Dhruv Upadhye**

Artificial Intelligence & Machine Learning Engineering
