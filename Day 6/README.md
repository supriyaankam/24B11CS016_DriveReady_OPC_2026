
# Day 6 – Workflows, Planning and LangGraph

## Project: VulnAgent – AI-Based Vulnerability Assessment and Prioritization Agent

## 1. Overview

On Day 6, I learned about AI workflows, planning, and LangGraph. I applied these concepts to my VulnAgent project to create a structured workflow that handles different types of cybersecurity requests.

The workflow identifies the user's intent and routes the request to the appropriate processing node.

## 2. Objectives

- Understand the difference between workflows and agents.
- Learn how to create workflows using LangGraph.
- Understand workflow states, nodes, and edges.
- Implement conditional routing.
- Integrate an LLM into a multi-step workflow.
- Connect the workflow with the Day 5 RAG knowledge base.

## 3. Technologies Used

- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM (`openai/gpt-oss-120b`)
- Sentence Transformers
- FAISS

## 4. Implementation

### A. Workflow State

Created a `VulnAgentState` using `TypedDict` to maintain:

- User message
- Detected intent
- Generated response

### B. Intent Classification

Implemented a Python-based classifier to identify three types of requests:

1. **Assessment:** Analyze a supplied vulnerability description.
2. **Knowledge:** Answer general cybersecurity questions.
3. **Other:** Handle greetings and unrelated requests.

### C. Workflow Nodes

Created four nodes:

| Node | Responsibility |
|---|---|
| Classify | Identifies the user's intent |
| Assessment | Analyzes supplied vulnerability descriptions |
| Knowledge | Answers cybersecurity questions |
| Other | Handles greetings and unrelated requests |

### D. Conditional Routing

Implemented conditional edges in LangGraph to route requests based on the detected intent.

- Assessment requests go to the Assessment node.
- Knowledge requests go to the Knowledge node.
- Other requests go to the Other node.

### E. RAG Integration

Integrated the Day 5 Retrieval-Augmented Generation (RAG) implementation.

The workflow uses the existing FAISS knowledge base and Sentence Transformer embeddings to retrieve relevant cybersecurity information before generating responses.

### F. LLM Integration

Integrated Groq's `openai/gpt-oss-120b` model to generate responses for vulnerability assessments and cybersecurity knowledge questions.

## 5. Workflow Architecture

```text
              START
                |
                v
        Classify User Request
                |
         Conditional Routing
          /      |       \
         /       |        \
        v        v         v
   Assessment Knowledge  Other
        |        |         |
        v        v         v
       END      END       END
```

## 6. Testing

Tested the workflow using the following inputs:

| Test Input | Expected Route |
|---|---|
| Analyze this vulnerability: SQL injection in a login form. | Assessment |
| What is XSS and how can developers prevent it? | Knowledge |
| What is IDOR and how can developers prevent it? | Knowledge |
| Hello VulnAgent! | Other |

The workflow was also tested using an interactive input loop.

## 7. Key Learnings

- Understanding AI workflows and planning.
- Creating structured application state using `TypedDict`.
- Building workflows using LangGraph.
- Implementing nodes and edges.
- Using conditional edges for request routing.
- Integrating RAG into a multi-step workflow.
- Connecting LLM responses with workflow execution.

## 8. Outcome

Successfully implemented a LangGraph-based workflow for VulnAgent.

The system can classify incoming requests, route them to the appropriate processing node, retrieve relevant cybersecurity knowledge, and generate defensive security responses.

## 9. Future Improvements

- Implement LLM-based intent classification.
- Add more specialized cybersecurity agents.
- Improve vulnerability prioritization.
- Integrate structured vulnerability assessment outputs.
- Add assessment history and reporting.

---

**Project:** VulnAgent – AI-Based Vulnerability Assessment and Prioritization Agent

**Day:** 6

**Focus:** Workflows, Planning and LangGraph
