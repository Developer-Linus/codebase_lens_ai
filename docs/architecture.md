# CodebaseLens Architecture

## 1. Core Idea

> **CodebaseLens = Graph Engine + Intelligence Layer + Interactive Client**

- A **live graph of code**
- With **intelligent walkers (analysis agents)**
- Exposed via APIs to a **visual and queryable UI**

---

## 2. High-Level Architecture

```text
                ┌──────────────────────────────┐
                │        Frontend (UI)         │
                │   React + jac-client        │
                └─────────────┬────────────────┘
                              │
                              ▼
                ┌──────────────────────────────┐
                │        API Gateway           │
                │   (FastAPI / Node)           │
                └─────────────┬────────────────┘
                              │
                              ▼
        ┌────────────────────────────────────────────┐
        │          Jac Backend (Core Engine)         │
        │                                            │
        │  Graph Model + Walkers + AI Integration    │
        └─────────────┬──────────────────────────────┘
                      │
      ┌───────────────┼───────────────────────┐
      ▼               ▼                       ▼
Code Ingestion   Graph Storage         AI/LLM Layer
(AST parsing)    (Jac runtime)         (LLM services)
```

---

## 3. Core Components

### A. Code Ingestion Layer

#### Purpose (Ingestion)

Turn raw code into structured graph data.

#### Responsibilities (Ingestion)

- Parse repositories (Python, JavaScript)
- Extract:
  - functions
  - classes
  - imports
  - calls

- Detect relationships

#### Tools

- Python AST
- Babel (JavaScript)
- Tree-sitter

#### Output

Feeds the **Jac graph**.

---

### B. Graph Engine (Jac Core)

Built with Jac.

#### Node Types

- Repository
- Module
- File
- Function
- Service

#### Edge Types

- calls
- imports
- depends_on
- invokes

---

### C. Intelligence Layer (Walkers)

Provides system-level analysis.

#### Dependency Analyzer

- Traverses upstream and downstream
- Builds dependency trees

#### Impact Analyzer

- Input: changed node
- Output: affected nodes and severity

#### Execution Tracer

- Simulates call paths
- Identifies deep chains

#### Performance Analyzer

- Uses metadata (latency, frequency)
- Detects bottlenecks

#### AI Insight Walker

- Converts graph results into human-readable explanations

---

### D. AI Layer

#### Purpose (AI)

Turn graph data into understandable insights.

#### Functions

- Summarization
- Root cause explanation
- Natural language queries

#### Flow (AI)

```text
Walker → Graph Data → Prompt → LLM → Explanation
```

---

### E. API Layer

#### Purpose (API)

Expose Jac intelligence to the frontend.

#### Suggested Stack

- FastAPI (Python)
- Node.js (alternative)

#### Endpoints

| Endpoint      | Function         |
| ------------- | ---------------- |
| /dependencies | Dependency graph |
| /impact       | Impact analysis  |
| /trace        | Execution paths  |
| /performance  | Bottlenecks      |
| /ask          | AI query         |

---

### F. Frontend (jac-client)

#### Stack

- React
- jac-client
- Graph visualization (React Flow or D3)

#### Responsibilities (Frontend)

- Render graph
- Accept queries
- Display insights

---

## 4. Data Flow (End-to-End)

### Example: What breaks if a function changes?

```text
User → UI
   ↓
jac-client calls API
   ↓
API triggers impact analyzer walker
   ↓
Walker traverses graph
   ↓
Results returned
   ↓
AI layer summarizes
   ↓
UI visualizes affected nodes
```

---

## 5. Scalability Design

### Key Challenges

- Large repositories (millions of nodes)
- Complex traversals

### Solutions

#### Incremental Graph Updates

- Only update changed files

#### Caching

- Cache walker results

#### Graph Partitioning

- Split by service or module

#### Async Processing

- Use queues (Celery or Kafka)

---

## 6. Real-Time System Updates

### Sources

- Git hooks
- CI/CD pipelines

### Flow (Realtime)

```text
Code change → Ingestion → Graph update → Cache refresh
```

---

## 7. Multi-User and Team Support

- Workspace per repository
- Role-based access control
- API tokens

---

## 8. MVP vs Production

### MVP

- Single repository
- Basic graph
- Two walkers (dependency and impact)
- Simple UI

### Production

- Multi-repository support
- AI insights
- Performance metrics
- Real-time updates

---

## 9. Design Principles

### Graph First

Everything revolves around relationships.

### Walkers Equal Intelligence

Keep core logic inside Jac walkers.

### UI as Visualization Layer

Frontend should remain lightweight.

### AI as Explanation Layer

Graph performs reasoning, AI explains results.
