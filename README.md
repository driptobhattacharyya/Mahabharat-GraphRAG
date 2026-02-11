# Mahabharata GraphRAG Chatbot

An intelligent chatbot built on the Mahabharata epic using Hybrid RAG (Retrieval-Augmented Generation) with graph and vector databases for enhanced context understanding.

## 🎯 Project Goal

Build a sophisticated Q&A system that can answer questions about the Mahabharata by combining:
- **Graph Database (Neo4j)**: For logical relationships between characters, events, and locations
- **Vector Database (Pinecone)**: For semantic search across narrative content
- **Agentic Retrieval**: LLM intelligently decides which database(s) to query based on question type

## 🏗️ Architecture

### Technology Stack
- **LLM**: Google Gemini Flash 3 (free tier)
- **Graph DB**: Neo4j Aura (free tier)
- **Vector DB**: Pinecone (free tier)
- **Agent Framework**: LangGraph
- **Backend**: FastAPI
- **Frontend**: Next.js (optional)
- **Deployment**: Railway/Render (backend), Vercel (frontend)

### Data Flow
```
User Question 
    ↓
Query Classifier (Gemini)
    ↓
Agent decides: Graph DB | Vector DB | Both
    ↓
Retrieve relevant context
    ↓
Gemini generates answer with citations
    ↓
Response to user
```

## 📊 Graph Database Schema

### Node Types
- **Character**: Humans, gods, sages, demons
  - Properties: `name`, `aliases[]`, `titles[]`, `dynasty`, `nature` (divine/mortal)
- **Event**: Births, curses, battles, marriages
  - Properties: `description`, `chapter`, `parva`, `caused_by_reason`
- **Location**: Forests, kingdoms, hermitages
  - Properties: `name`, `type`
- **Object**: Weapons, celestial items
  - Properties: `name`, `type`, `powers`

### Relationship Types
- **Genealogical**: `CHILD_OF`, `PARENT_OF`, `MARRIED_TO`, `SIBLING_OF`
- **Supernatural**: `CURSED_BY`, `BLESSED_BY`
- **Conflict/Alliance**: `KILLED_BY`, `FOUGHT_WITH`, `ALLIED_WITH`
- **Participation**: `PARTICIPATED_IN` (Character → Event)
- **Location**: `OCCURRED_AT` (Event → Location)
- **Causality**: `CAUSED_BY` (Event → Event) - for causal chains

## 🔍 Vector Database Strategy

### Chunking
- 200-300 token chunks with 50 token overlap
- Semantic boundaries (paragraph-based, not arbitrary)

### Metadata (for filtered retrieval)
```json
{
  "parva": "Adi Parva",
  "chapter": 1,
  "entities": ["Shantanu", "Ganga", "Vashistha"],
  "chunk_type": "narrative|dialogue|commentary",
  "themes": ["curse", "marriage", "battle"],
  "word_count": 250
}
```

## 🎓 Source Data

- **Text**: Mahabharata summary from Kaggle (3,119 lines)
- **Structure**: 18 Parvas, each with multiple chapters
- **Format**: Each chapter has title, main text, and commentary section

## 🚀 Key Features

### Intelligent Routing
The agent automatically decides retrieval strategy:
- **Factual questions** → Graph database
  - "Who is Shantanu's wife?"
  - "How many children did Pandu have?"
- **Thematic questions** → Vector database
  - "Explain the concept of karma in Chapter 1"
  - "What is the significance of Bhishma's vow?"
- **Complex questions** → Both databases
  - "Why did Ganga kill her children?" (needs relationships + narrative)

### Out-of-Scope Detection
- Classifier LLM filters non-Mahabharata questions upfront
- Polite decline instead of hallucination

### Observability
- Logs which database(s) were queried
- Tracks retrieval scores and reasoning paths
- Helps with debugging and evaluation

## 📁 Project Structure
```
mahabharata-graphrag/
├── README.md
├── IMPLEMENTATION_PLAN.md
├── notebooks/
│   └── prepare_databases.ipynb    # Data preparation (ONE notebook)
├── data/
│   ├── raw/
│   │   └── mahabharata_text.txt
│   └── sample_output.json         # First 3 chapters for demo
├── app/                            # Production chatbot
│   ├── main.py                     # FastAPI server
│   ├── agent.py                    # LangGraph agent logic
│   ├── config.py                   # DB connections, API keys
│   └── tools/
│       ├── neo4j_tool.py           # Neo4j MCP wrapper
│       └── pinecone_tool.py        # Pinecone MCP wrapper
├── tests/
│   ├── test_questions.py           # 30 evaluation questions
│   └── evaluation.py               # Metrics and analysis
├── requirements.txt
└── .env.example
```

## 🔧 Setup Instructions

### Prerequisites
```bash
# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Fill in: GEMINI_API_KEY, NEO4J_URI, NEO4J_PASSWORD, PINECONE_API_KEY
```

### Database Preparation (One-time)
```bash
# Run the notebook to populate databases
jupyter notebook notebooks/data_preparation.ipynb

# This will:
# 1. Parse Parva text
# 2. Extract entities and relationships with Gemini
# 3. Resolve co-references across chapters
# 4. Load data into Neo4j and Pinecone
```

### Run the Chatbot
```bash
# Start backend
cd app
python main.py

# Frontend (optional)
cd frontend
npm run dev
```

## 📈 Evaluation

### Test Set: 30 Questions
- **10 Factual** (graph-focused): "Who is Arjuna's father?"
- **10 Thematic** (vector-focused): "What does Bhishma's vow teach us?"
- **10 Complex** (hybrid): "Trace the curse of the Vasus"

### Metrics
- **Answer Correctness**: LLM-as-judge scoring (1-5)
- **Routing Accuracy**: Did agent choose correct database(s)?
- **Retrieval Precision**: Did it fetch relevant context?

### Results
_(To be filled after evaluation)_

## 🎯 What Makes This Non-Mediocre

1. **Hybrid Architecture**: Not just vector search - demonstrates understanding of knowledge graphs
2. **Intelligent Routing**: Agent makes smart decisions, not brute-force querying
3. **Proper Evaluation**: Quantitative metrics, not just anecdotal testing
4. **Clean Code**: Well-documented, reproducible, production-ready structure
5. **Depth**: Deep dive into ONE area (choose: query optimization, retrieval strategy, or evaluation rigor)


## 🔮 Future Enhancements

- [ ] Multi-hop reasoning over graph (e.g., "How is X related to Y?")
- [ ] Conversational memory for follow-up questions
- [ ] Citation tracking (show which chapter/verse answer came from)
- [ ] Support for Sanskrit transliteration queries

## 📝 License

Educational project - source text from public domain Mahabharata summary.

## 🙏 Acknowledgments

- Mahabharata text from Kaggle dataset
- Inspired by modern RAG architectures and knowledge graphs

---

**Status**: 🚧 In Development (Current phase: Database preparation)