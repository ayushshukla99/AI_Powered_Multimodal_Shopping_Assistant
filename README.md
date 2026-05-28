🛒 AI-Powered Multimodal Shopping Assistant

An agentic AI shopping assistant that enables users to discover, evaluate, and purchase products using natural language queries or image uploads. Built using a LangChain ReAct agent, Groq LLMs, and a SQLite-based e-commerce backend.

🚀 Features
💬 Conversational product search using natural language
🖼️ Multimodal search via image upload (vision LLM)
🧠 AI-powered filtering (price, category, organic constraints)
⭐ Automatic review aggregation and rating analysis
🛒 End-to-end mock checkout flow via chat
⚡ Agentic ReAct reasoning (plan → act → observe loop)
🧠 Problem It Solves

Traditional e-commerce systems require:

Manual filtering
Category browsing
Reading long review pages
Static UI-based navigation

This system replaces that with a single conversational interface where users can:

Describe what they want
Upload an image of a product
Instantly get filtered, ranked results
Complete purchase via chat
🏗️ System Architecture
User (Text / Image)
        ↓
Streamlit UI (app.py)
        ↓
LangChain ReAct Agent (shopping_agent.py)
        ↓
Tool Layer (Python Functions)
        ↓
SQLite Database (store.db)
        ↓
Groq LLM APIs (Qwen + LLaMA Vision)
Architecture Type:

Two-Tier Agentic System:

Presentation Layer → Streamlit
Intelligence Layer → LangChain + LLM + Tools
📁 Folder Structure
10_project_shopping_agent/
│
├── app.py                  # Streamlit UI layer
├── shopping_agent.py       # Core LangChain ReAct agent
├── reviews_api.py          # Rating aggregation logic
├── setup_db.py             # Database creation & seeding
├── store.db                # SQLite e-commerce database
├── uv.lock                # Dependency lock file
🧰 Tech Stack
Python 3.10+
Streamlit (UI)
LangChain (Agent orchestration)
SQLite (Database)
Groq API (LLM inference)
Pydantic / Python tools
Base64 + tempfile (image handling)
🤖 AI / LLM Models
🔹 Text Reasoning Model
Qwen 3-32B (via Groq)
Role:
Intent understanding
Tool selection
Response formatting
ReAct reasoning loop
🔹 Vision Model
LLaMA 4 Scout Vision (via Groq)
Role:
Product image understanding
Feature extraction (type, organic status, description)
Converts image → structured query
🔌 APIs / Services Used
Groq API
Ultra-fast inference for LLM + Vision models
LangChain
Tool orchestration + agent execution
SQLite
Local relational product + order storage
🔄 Agent Workflow (ReAct)
Observation
Parses user text or image input
Reasoning
Decides next action (search, rating, checkout, image analysis)
Action (Tool Call)
search_products()
get_rating()
describe_product_image()
checkout()
Iteration
Repeats until final answer is formed
Response Formatting

Outputs structured product list:

#1 Product Name (ID: 12) - $10 ★4.5 - Organic
🛍️ Shopping Workflow
Text Flow
User enters query
Agent extracts constraints
SQL search executed
Ratings fetched per product
Ranked results displayed
User selects product → checkout
Image Flow
User uploads image
Image → Base64 encoding
Vision model extracts product intent
Converted into search query
Same flow as text search
🗄️ Database Schema
products
id (PK)
name
category
price
description
is_organic
reviews
id (PK)
product_id (FK)
rating
reviewer_name
review_text
orders
id (PK)
product_id (FK)
product_name
price
ordered_at
🔐 Authentication Flow
❌ No authentication system
Chat stored in st.session_state
Orders are anonymous entries in SQLite
🔁 Backend–Frontend Interaction
Streamlit handles UI + session state

Each user input triggers:

agent.invoke(messages)
Agent executes tools synchronously
Final response returned to UI
UI renders chat + product results
🧩 Key Functions
shopping_agent.py
search_products() → SQL product retrieval
get_rating() → average rating computation
checkout() → order insertion
describe_product_image() → vision-based product extraction
reviews_api.py
Aggregated rating computation per product
setup_db.py
Creates schema + seeds product dataset
🧠 State Management

Managed using:

st.session_state.messages → chat history
pending_image → image processing trigger flag
🚀 Deployment Flow
pip install -r requirements.txt
python setup_db.py
streamlit run app.py
⚙️ Environment Variables
GROQ_API_KEY=your_key
LANGSMITH_API_KEY=optional_tracing
GOOGLE_API_KEY=unused_here
⚠️ Security Concerns
No authentication layer
Prompt injection vulnerability (LLM override attempts)
API keys stored in .env
No user isolation (shared DB state)
SQLite is not production-safe for concurrency
📉 Performance Bottlenecks
Sequential rating calls per product
Synchronous agent execution
Vision API latency for image processing
SQLite write lock limitations
🧪 Missing Features
User authentication system
Persistent user carts
Vector-based semantic search (ChromaDB / FAISS)
Streaming responses (LangChain async)
Batch rating queries optimization
Real payment gateway integration
📌 Summary

This project demonstrates a full agentic AI commerce system combining:

LLM reasoning (ReAct agent)
Tool use (SQL + Python functions)
Multimodal input (text + image)
End-to-end shopping workflow