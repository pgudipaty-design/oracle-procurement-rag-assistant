# Oracle Fusion Procurement Knowledge Assistant

### Mastering Agentic AI — Week 2 Project
**The Gen Academy | Track 1 — Low-Code Implementation**

## 1. Project Overview

This project implements an enterprise Retrieval-Augmented Generation (RAG) application that enables business users, functional consultants and implementation specialists to ask natural-language questions about Oracle Fusion Cloud Procurement.

The application retrieves relevant information from official Oracle documentation and generates grounded responses with source citations.

The solution uses n8n as the workflow orchestration platform, Pinecone as the vector database, OpenRouter for model access, and a hybrid retrieval architecture combining semantic search, keyword search, Reciprocal Rank Fusion (RRF) and model-based reranking.

## 2. Business Objectives

- Reduce the time spent searching extensive ERP documentation.
- Provide contextual answers to functional and technical questions.
- Support Oracle Fusion implementation and configuration activities.
- Improve answer reliability through document grounding and citations.
- Identify retrieval limitations and hallucination risks through structured evaluation.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Workflow orchestration | n8n Cloud |
| Vector database | Pinecone |
| Model API gateway | OpenRouter |
| Embedding model | OpenAI text-embedding-3-small |
| Embedding dimensions | 1,536 |
| Keyword retrieval | BM25 |
| Hybrid ranking | Reciprocal Rank Fusion |
| Reranking model | bge-reranker-v2-m3 |
| Answer generation | GPT-4o-mini |
| Programming | JavaScript and JSON |
| User interface | n8n Chat |

## 4. Knowledge Repository

The application uses two official Oracle Fusion Cloud Procurement 26D documents.

| Document | Indexed chunks |
|---|---:|
| Implementing Procurement | 1,297 |
| Using Procurement | 998 |
| **Total** | **2,295** |

Source documents:

- [Oracle Fusion Implementing Procurement 26D](https://docs.oracle.com/en/cloud/saas/procurement/26d/oapro/implementing-procurement.pdf)
- [Oracle Fusion Using Procurement 26D](https://docs.oracle.com/en/cloud/saas/procurement/26d/oaprc/using-procurement.pdf)

The original documents are not distributed within this repository.

## 5. Solution Architecture

### Document Ingestion Pipeline

```mermaid
flowchart TD
    A[Oracle Procurement PDF] --> B[HTTP Request]
    B --> C[Extract PDF Text]
    C --> D[Chunk Document]
    D --> E[Batch Processing]
    E --> F[Generate Embeddings]
    F --> G[Prepare Pinecone Payload]
    G --> H[Upsert into Pinecone]
```

### Hybrid Retrieval and Answer Generation

```mermaid
flowchart TD
    A[User Question] --> B[Generate Question Embedding]
    B --> C[Dense Vector Search]
    A --> D[BM25 Keyword Search]
    C --> E[Reciprocal Rank Fusion]
    D --> E
    E --> F[Top 10 Candidates]
    F --> G[BGE Reranking Model]
    G --> H[Top 5 Relevant Chunks]
    H --> I[Prepare RAG Context]
    I --> J[GPT-4o-mini]
    J --> K[Grounded Answer with Citations]
```

## 6. Technical Configuration

| Parameter | Configuration |
|---|---|
| Chunk size | 2,000 characters |
| Chunk overlap | 300 characters |
| Ingestion batch size | 20 |
| Embedding dimensions | 1,536 |
| Vector similarity metric | Cosine |
| Pinecone namespace | procurement-26d |
| Dense baseline retrieval | Top 5 |
| Hybrid retrieval candidates | Top 10 |
| RRF rank constant | 60 |
| Reranking output | Top 5 |
| LLM temperature | 0.1 |

## 7. Repository Structure

```text
oracle-procurement-rag-assistant/
├── README.md
└── workflows/
    ├── implementing-procurement-ingestion.json
    ├── using-procurement-ingestion.json
    ├── dense-retrieval-baseline.json
    └── hybrid-rerank-retrieval.json
```

## 8. Setup Instructions

### Prerequisites

- n8n account or compatible n8n environment
- OpenRouter account and API key
- Pinecone account and API key
- Pinecone document index supporting dense vector and full-text search

### Configuration

1. Download the four workflow JSON files from the workflows directory.
2. Import each workflow into n8n.
3. Configure OpenRouter and Pinecone credentials using n8n credential management.
4. Create a compatible Pinecone document index with a 1,536-dimensional dense embedding field using cosine similarity.
5. Configure full-text search for the title and chunk_text fields.
6. Include the document metadata fields: title, source, release and chunk_number, along with the document identifier.
7. Replace YOUR-PINECONE-INDEX-HOST in the HTTP Request nodes with the actual Pinecone index host.
8. Use the procurement-26d namespace consistently across all workflows.
9. Ensure the Pinecone environment supports the document search, hybrid RRF and reranking API features used by the workflows.
10. Execute both document ingestion workflows.
11. Open the Hybrid Retrieval workflow and launch the n8n Chat interface.
12. Enter an Oracle Fusion Procurement question.

API keys and account-specific credentials have been excluded from the published workflow files. The sanitized exports require environment-specific configuration before execution.

## 9. Evaluation Methodology

The application was stress-tested using 15 questions covering:

- Direct factual questions
- Technical configuration questions
- Cross-document retrieval
- Ambiguous business requirements
- Troubleshooting scenarios
- Exact technical identifiers
- Out-of-domain questions
- False-premise questions
- Organization-specific information
- Hallucination prevention and abstention

The evaluation considered retrieval relevance, answer accuracy, completeness, groundedness, source citations, token consumption and generation cost.

Questions 1–11 were initially evaluated using dense vector retrieval. Questions 12–15 were evaluated using the enhanced hybrid retrieval and reranking architecture. Some earlier tests focused on retrieval quality rather than complete answer validation.

## 10. Hybrid Retrieval Performance

Question 12 tested retrieval of the exact Oracle profile option PO_ASL_VALIDATION_FOR_BPA.

| Metric | BM25 Only | Hybrid + RRF | Hybrid + Reranking |
|---|---:|---:|---:|
| Chunks passed to LLM | 5 | 10 | 5 |
| Correct chunk rank | 1 | 1 | 1 |
| Total LLM tokens | 2,603 | 4,774 | 2,775 |
| LLM generation cost | $0.0005718 | $0.00089565 | $0.0005922 |
| Answer accuracy | Correct | Correct | Correct |

Compared with hybrid retrieval without reranking, the enhanced architecture achieved:

- 50% reduction in context chunks
- 41.9% reduction in LLM token consumption
- 33.9% reduction in LLM generation cost
- Maintained answer accuracy for the evaluated question

These cost figures exclude embedding, database retrieval and reranking charges. The results represent an individual test case rather than an aggregate performance benchmark.

## 11. Key Findings and Failure Analysis

The evaluation demonstrated that hybrid retrieval and reranking can support accurate retrieval of technical documentation and grounded answer generation.

However, several limitations were identified:

- Complex multi-part questions can produce incomplete answers.
- Semantically related chunks are not necessarily sufficient to answer a specific configuration question.
- Reranking does not eliminate all irrelevant content.
- The LLM can occasionally generate unsupported configuration recommendations.
- Company-specific approval hierarchies and employee information cannot be determined from standard Oracle documentation alone.

The final test successfully demonstrated knowledge boundary recognition by refusing to invent company-specific approval information.

## 12. Future Enhancements

- Query decomposition for complex multi-part questions.
- Context relevance filtering and calibrated retrieval thresholds.
- Automated evaluation of retrieval precision and answer groundedness.
- Improved document chunking based on sections and headings.
- Enhanced hallucination detection and answer validation.
- Integration with organization-specific policies and procedures.
- Role-based access control for enterprise knowledge repositories.
- Centralized logging and RAG observability.
- Automated document ingestion and version management.
- Evaluation of all 15 questions against the final hybrid architecture.

## 13. Conclusion

This project demonstrates how a low-code RAG architecture can transform extensive ERP documentation into an interactive enterprise knowledge assistant.

The implementation combines semantic search, keyword retrieval, reciprocal rank fusion, model-based reranking and grounded LLM generation to support Oracle Fusion Procurement users.

The evaluation also highlights the importance of retrieval quality, knowledge boundaries, answer validation and continuous improvement when developing enterprise AI applications.

---

**Project:** Enterprise Policy Q&A Bot — Oracle Fusion Procurement Knowledge Assistant

**Program:** Mastering Agentic AI — The Gen Academy

**Assignment:** Week 2 — Retrieval
