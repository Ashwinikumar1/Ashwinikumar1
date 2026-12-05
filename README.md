# Ashwini Kumar

**Applied AI architect · 13 years in ML, NLP and LLMs · Google Cloud Applied AI**

I build AI systems that companies actually run. Today that means multi-agent and real-time voice systems on Gemini and ADK for large enterprises across APAC. Before that I led LLM and semantic-search work at Optum AI Labs, and spent a decade before that shipping NLP and ML models in insurance, retail analytics and enterprise software. What I care about most is the gap between a model that works in a demo and one a business can depend on.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashwini-k-01a381a9/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Silver_Medal-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/ashwinik)
[![Google Cloud Blog](https://img.shields.io/badge/Google_Cloud_Blog-4_posts-4285F4?style=flat&logo=googlecloud&logoColor=white)](#writing)
![Google Cloud Professional ML Engineer](https://img.shields.io/badge/GCP-Professional_ML_Engineer-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Email](https://img.shields.io/badge/ashwinikumar081@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)

---

## What I've shipped

**Agents in production (Google Cloud, 2024 – present)**
- A multi-agent employee assistant that connects HR, IT service desk and internal tools, live for **50,000 employees** at one of India's largest conglomerates.
- An ambient document-processing agent for a global insurer. No one prompts it. It runs in **three countries at 99%+ accuracy** and cut turnaround from two days to near real time (about **\$20M** projected value).
- A real-time voice agent integrated with a telecom contact centre's telephony, live across four workflows with **p95 end-to-end latency under 1.5 s**.
- A parallel multi-agent research system that lets an FMCG R&D team do new-product discovery in hours. It started as a hackathon prototype.
- A custom vision model for signature verification on degraded bank scans (**90%+ accuracy**) after off-the-shelf models failed, plus the bank's multi-agent reference architecture on MCP and A2A.
- The agentic AI curriculum for Google Cloud's APAC AI-expert program: **900+ engineers trained** (rated 4.5/5), later adopted globally.

**LLMs and NLP (Optum AI Labs, 2022 – 2024)**
- Semantic provider search with Falcon-7B query expansion, HNSW vector search and ICD-aware ranking: **+20% Recall@8**. Quantized the model and moved inference to CTranslate2 for a **3× speed-up**, which is what got it to production.
- Fine-tuned Llama 2 to extract ICD-9/ICD-10 codes from unstructured EHR notes: **+20% recall** over a BERT baseline.
- A multi-task model mapping EHR, claims and benefits data to FHIR, saving **30,000+ hours** of manual work a year.

**Earlier (2013 – 2022):** a BiLSTM-CRF contract NER model at 88% F1 and a Siamese-embedding RFP QA system (Aurigo); BERT cause-of-loss classifiers over 500K claims and a fraud model saving about \$2M a year (AIG); a customer-targeting ML framework that became a product (Dunnhumby).

---

## Writing

Four posts on the Google Cloud Blog, each with code:

| Post | Code |
|---|---|
| [Build a real-time voice agent with Gemini & ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-a-real-time-voice-agent-with-gemini-adk) | [NavigoAI_Voice_Agent_ADk](https://github.com/Ashwinikumar1/NavigoAI_Voice_Agent_ADk) |
| [Build a deep research agent with Google ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-a-deep-research-agent-with-google-adk) | [leadGenerationAgentADK](https://github.com/Ashwinikumar1/leadGenerationAgentADK) |
| [Unlock AI agent collaboration: convert ADK agents for A2A](https://cloud.google.com/blog/products/ai-machine-learning/unlock-ai-agent-collaboration-convert-adk-agents-for-a2a) | [A2A-MCP-ADK-Integration](https://github.com/Ashwinikumar1/A2A-MCP-ADK-Integration) |
| [Build multi-agentic systems using Google ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-multi-agentic-systems-using-google-adk) | [google-adk-workflows](https://github.com/Ashwinikumar1/google-adk-workflows) |

---

## Projects

### Voice AI
| Repo | What it is |
|---|---|
| [adk-voice-agent-genesys](https://github.com/Ashwinikumar1/adk-voice-agent-genesys) | Contact-centre voice agent. Genesys Cloud streams call audio over AudioHook to an adapter on Cloud Run, which bridges it to an ADK agent on Gemini Live. Covers audio transcoding, barge-in and session lifecycle. Includes a [technical write-up](https://github.com/Ashwinikumar1/adk-voice-agent-genesys/blob/main/docs/BLOG.md). |
| [NavigoAI_Voice_Agent_ADk](https://github.com/Ashwinikumar1/NavigoAI_Voice_Agent_ADk) | Voice travel assistant on Gemini native audio with Google Search grounding and the Google Maps MCP server. |

### Agents for industry
| Repo | Industry | What it is |
|---|---|---|
| [adk-healthcare-prior-auth-agent](https://github.com/Ashwinikumar1/adk-healthcare-prior-auth-agent) | Healthcare | Prior-authorization agent: checks a request against payer policy criteria, masks PHI before model calls, routes denials to clinician review, writes an audit trail. |
| [adk-insurance-claims-agent](https://github.com/Ashwinikumar1/adk-insurance-claims-agent) | Insurance | Claims agent: first-notice-of-loss intake, multimodal damage assessment, fraud-signal scoring and handoff to a human adjuster. |
| [adk-retail-location-intelligence](https://github.com/Ashwinikumar1/adk-retail-location-intelligence) | Retail | Site-selection agent: scores candidate locations on demographics, footfall and competitor density with explainable weights. |
| [adk-recruiting-agent-oracle-hcm](https://github.com/Ashwinikumar1/adk-recruiting-agent-oracle-hcm) | HR | Recruiting copilot on Oracle Recruiting Cloud: ranks resumes against a requisition, drafts pre-screening and reference emails, creates candidates. Deploys to Agent Engine. |
| [adk-food-research-agent](https://github.com/Ashwinikumar1/adk-food-research-agent) | FMCG R&D | Plan → research → critique loop over web, Google Scholar and patents, with cited sources. |

### Agent architecture and protocols
| Repo | What it is |
|---|---|
| [A2A-MCP-ADK-Integration](https://github.com/Ashwinikumar1/A2A-MCP-ADK-Integration) | An ADK agent with Firecrawl MCP tools exposed over A2A, plus an orchestrator that discovers and calls remote agents. |
| [google-adk-workflows](https://github.com/Ashwinikumar1/google-adk-workflows) · [leadGenerationAgentADK](https://github.com/Ashwinikumar1/leadGenerationAgentADK) | Sequential, parallel, dispatcher and self-critic patterns, and a hierarchical research agent. Co-authored with Neeraj Agrawal. |
| [cymbal-navigation-agent](https://github.com/Ashwinikumar1/cymbal-navigation-agent) | Travel and event planner on Maps Places/Directions, with an eval set and an Agent Engine deployment. |
| [ce-sample-hr-vacation](https://github.com/Ashwinikumar1/ce-sample-hr-vacation) | Cloud Run + AlloyDB behind an internal load balancer, provisioned with Terraform. |

### ML, NLP and forecasting
| Repo | What it is |
|---|---|
| [NLP-DL](https://github.com/Ashwinikumar1/NLP-DL) | NLP and deep learning: word2vec and SBERT recommenders, topic modelling, RNN/LSTM classifiers and seq2seq translation in PyTorch. |
| [Time_Series_Darts](https://github.com/Ashwinikumar1/Time_Series_Darts) | Benchmarking Prophet, ARIMA, N-BEATS and TCN forecasters with Darts, covariates and W&B sweeps. |
| [Data_Science_Training](https://github.com/Ashwinikumar1/Data_Science_Training) | A 12-session data science course I taught: statistics, regression, clustering, recommenders, NLP. |
| [Leet-Code-Solutions](https://github.com/Ashwinikumar1/Leet-Code-Solutions) | Annotated algorithm solutions. |

---

## Skills

| Area | |
|---|---|
| **GenAI & agents** | Gemini, ADK, Vertex AI Agent Engine, multi-agent and ambient agents, MCP, A2A, LangChain, RAG, GraphRAG, evals and observability |
| **Voice** | Gemini Live, real-time streaming, telephony integration (Genesys AudioHook), STT/TTS |
| **LLMs & NLP** | Llama 2, Falcon, BERT, XLNet, fine-tuning, quantization, CTranslate2, NER, embeddings |
| **Retrieval** | Semantic and vector search, HNSW, FAISS, ChromaDB, Vertex AI Search |
| **ML** | PyTorch, TensorFlow, XGBoost, LightGBM, computer vision, time series |
| **Cloud** | Google Cloud (Vertex AI, Cloud Run, BigQuery, Firestore, Workflows, IAP, Cloud Trace), AWS, Kubernetes, Terraform |
| **Languages** | Python, SQL, PySpark |

**Education:** M.Tech, Data Science and Engineering, BITS Pilani · B.Tech, Computer Science
**Certification:** Google Cloud Professional Machine Learning Engineer
**Kaggle:** silver medal ([profile](https://www.kaggle.com/ashwinik))

---

Open to conversations about applied AI, LLM systems and agent architecture. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/ashwini-k-01a381a9/).
