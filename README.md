# 🏦 Banking Policy AI Assistant — Azure Enterprise Edition

> **Enterprise RAG system** powered by Azure OpenAI, Azure AI Search, and Microsoft Copilot Studio — enabling bank employees to get instant, cited answers from internal policy documents through a conversational AI agent.

## 🎯 The Problem

In banking environments, employees spend **hours searching through PDF policy documents** to find answers about capital requirements, KYC procedures, lending criteria, and compliance rules. Manual searching is slow, error-prone, and creates bottlenecks during audits and customer onboarding.

## 🚀 The Solution

A **Copilot Studio-powered AI assistant** that lets employees ask questions in natural language and receive accurate, source-cited answers from internal banking policies — in seconds.

### Sample Interactions

| Question | Answer | Source |
|----------|--------|--------|
| "What is the minimum CET1 ratio required?" | The minimum CET1 ratio is 4.5% | Capital Adequacy Policy, Section 2.1 |
| "What documents are required for expatriate customers?" | Passport, Visa, Emirates ID | KYC & AML Policy |
| "What is the maximum LTV for home loans?" | 85% (UAE Nationals, 1st property), 75% (Expatriates, 1st property) | Lending Policy, Section 2.2 |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│              MICROSOFT COPILOT STUDIO                │
│          "Banking Policy AI Assistant"               │
│                                                      │
│   User asks a question in natural language           │
│                      ↓                               │
│   ┌────────────────────────────────────┐             │
│   │     Azure AI Search                │             │
│   │     Index: banking-policy-index    │             │
│   │     • Hybrid search (keyword +     │             │
│   │       vector/semantic)             │             │
│   │     • Semantic ranker enabled      │             │
│   │     • 3 banking policy PDFs        │             │
│   │       chunked & vectorized         │             │
│   └────────────────┬───────────────────┘             │
│                    ↓                                  │
│   ┌────────────────────────────────────┐             │
│   │     Azure OpenAI (GPT-4)          │             │
│   │     • RAG: context + question      │             │
│   │     • Grounded answer generation   │             │
│   │     • Source citation included     │             │
│   └────────────────────────────────────┘             │
│                    ↓                                  │
│   Agent returns cited answer to the user             │
└─────────────────────────────────────────────────────┘
```

### Data Flow

**Indexing (one-time):**
1. Banking policy PDFs stored in Azure Blob Storage
2. Azure AI Search indexer cracks PDFs, extracts text
3. Text chunked into ~500 token segments
4. Each chunk vectorized using `text-embedding-ada-002`
5. Stored in `banking-policy-index` with hybrid search enabled

**Query (every interaction):**
1. User asks a question in Copilot Studio
2. Query sent to Azure AI Search (hybrid: keyword + vector)
3. Top relevant chunks retrieved with semantic ranking
4. Chunks + question sent to Azure OpenAI (GPT-4)
5. Grounded answer generated with policy citations
6. Response displayed in Copilot Studio with source references

## 🔧 Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **LLM** | Azure OpenAI (GPT-4) | Answer generation with grounding |
| **Embeddings** | text-embedding-ada-002 | Document chunk vectorization |
| **Vector Store** | Azure AI Search (Free tier) | Hybrid search with semantic ranker |
| **Document Store** | Azure Blob Storage | Banking policy PDF storage |
| **Frontend** | Microsoft Copilot Studio | Conversational AI interface |
| **Search Type** | Hybrid (keyword + vector + semantic ranking) | Maximum retrieval accuracy |

## 📄 Knowledge Base

Three banking policy documents covering core banking operations:

| Document | Content | Key Topics |
|----------|---------|------------|
| **Capital Adequacy & Risk Management Policy** | Regulatory capital requirements | CET1 ratios, Tier 1 capital, risk governance, reporting |
| **KYC & AML Policy** | Customer due diligence procedures | Document requirements, risk ratings, transaction monitoring, sanctions |
| **Retail & Corporate Lending Policy** | Loan products and criteria | Personal loans, home loans, auto loans, approval authorities |

## 🔄 Open Source vs Enterprise Comparison

This project exists in **two versions** to demonstrate versatility across technology stacks:

| Aspect | Project 1 (Open Source) | Project 1a (Azure Enterprise) |
|--------|------------------------|-------------------------------|
| **LLM** | Google Gemini | Azure OpenAI (GPT-4) |
| **Vector Store** | ChromaDB | Azure AI Search |
| **Search Type** | Vector only | Hybrid (keyword + vector + semantic) |
| **Frontend** | Streamlit | Microsoft Copilot Studio |
| **Document Store** | Local filesystem | Azure Blob Storage |
| **Deployment** | Local Python server | Cloud-managed (no server needed) |
| **User Management** | None | Azure AD / Entra ID |
| **Admin Control** | None | Power Platform Admin Center |
| **Channels** | Web browser only | Teams, Web, SharePoint, Mobile |
| **Analytics** | Custom logging | Built-in conversation analytics |
| **Cost** | API costs only | Pay-per-use Azure services |

**Why two versions?** In enterprise environments, choosing the right architecture matters. The open-source version demonstrates core RAG concepts and coding proficiency. The Azure enterprise version shows production-ready deployment skills with managed services, security, and governance — which is what banks and large organizations actually need.

## 🔐 Enterprise Features

- **Grounded Responses** — AI only answers from provided policy documents, preventing hallucination
- **Source Citations** — Every answer includes the policy name, document reference, and section number
- **Hybrid Search** — Combines keyword matching with semantic understanding for better accuracy
- **Semantic Ranker** — Deep neural network re-ranking for the most relevant results
- **Managed Infrastructure** — No servers to maintain; Azure handles scaling and availability
- **Enterprise Governance** — Copilot Studio provides admin controls, DLP policies, and audit logging

## 💰 Cost Analysis

| Resource | Tier | Monthly Cost |
|----------|------|-------------|
| Azure AI Search | Free | $0 |
| Azure OpenAI (GPT-4) | Pay-per-use | ~$1-5 |
| Azure Blob Storage | Standard LRS | ~$0.01 |
| Copilot Studio | Trial / Pay-as-you-go | $0 (trial) |
| **Total** | | **~$1-5/month** |

## 🎓 Skills Demonstrated

- **RAG Architecture** — End-to-end retrieval-augmented generation pipeline
- **Azure AI Services** — OpenAI, AI Search, Blob Storage integration
- **Microsoft Copilot Studio** — Enterprise conversational AI platform
- **Hybrid Search** — Combining keyword and vector search strategies
- **Document Processing** — PDF ingestion, chunking, and vectorization
- **Prompt Engineering** — System prompts for grounded, cited responses
- **Enterprise Architecture** — Choosing appropriate services for production deployment
- **Cost Optimization** — Maximizing capability while minimizing Azure spend

## 📸 Screenshots

> *Screenshots of the working Copilot Studio agent demonstrating Q&A across all three policy documents are available in the `/screenshots` folder.*

## 🔗 Related Projects

- **[Banking Policy RAG Assistant (Open Source)](https://github.com/krishnaveniraji/banking-policy-rag)** — The open-source version using Gemini + ChromaDB + Streamlit
- **[Invoice Processing AI Agent](https://github.com/krishnaveniraji/invoice-processing-agent)** — Automated invoice extraction with UAE VAT compliance

## 👩‍💻 Author

**Krishnaveni Raji**
- 15+ years in enterprise applications (SharePoint, .NET, Power Platform)
- Transitioning to AI Solutions Architecture
- Specializing in Microsoft AI stack for banking and enterprise

---

*Built as part of my AI Solutions Architect portfolio — demonstrating both open-source and enterprise Azure implementations of the same business solution.*
