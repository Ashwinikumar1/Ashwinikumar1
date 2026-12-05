# Ashwini Kumar

Solution Acceleration Architect at Google Cloud. I build AI agents that run in production: voice agents wired into contact centres, multi-agent research systems, and agents that sit on top of enterprise systems like Oracle HCM and Genesys. Most of my work is on Gemini, the Agent Development Kit (ADK), A2A and MCP.

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?style=flat&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)

## Writing

I write about agent engineering on the Google Cloud Blog:

| Post | Code |
|---|---|
| [Build a real-time voice agent with Gemini & ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-a-real-time-voice-agent-with-gemini-adk) | [NavigoAI_Voice_Agent_ADk](https://github.com/Ashwinikumar1/NavigoAI_Voice_Agent_ADk) |
| [Build a deep research agent with Google ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-a-deep-research-agent-with-google-adk) | [leadGenerationAgentADK](https://github.com/Ashwinikumar1/leadGenerationAgentADK) |
| [Unlock AI agent collaboration: convert ADK agents for A2A](https://cloud.google.com/blog/products/ai-machine-learning/unlock-ai-agent-collaboration-convert-adk-agents-for-a2a) | [A2A-MCP-ADK-Integration](https://github.com/Ashwinikumar1/A2A-MCP-ADK-Integration) |
| [Build multi-agentic systems using Google ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-multi-agentic-systems-using-google-adk) | [google-adk-workflows](https://github.com/Ashwinikumar1/google-adk-workflows) |

## Projects

**Voice**
- [adk-voice-agent-genesys](https://github.com/Ashwinikumar1/adk-voice-agent-genesys): a contact-centre voice agent. Genesys Cloud streams call audio over AudioHook to an adapter on Cloud Run, which bridges it to an ADK agent on Gemini Live. There's a [write-up](https://github.com/Ashwinikumar1/adk-voice-agent-genesys/blob/main/docs/BLOG.md) on the adapter design, barge-in and latency.
- [NavigoAI_Voice_Agent_ADk](https://github.com/Ashwinikumar1/NavigoAI_Voice_Agent_ADk): a voice travel assistant using Gemini native audio, Google Search grounding and the Google Maps MCP server.

**Agents for enterprise workflows**
- [adk-recruiting-agent-oracle-hcm](https://github.com/Ashwinikumar1/adk-recruiting-agent-oracle-hcm): a recruiting copilot on Oracle Recruiting Cloud. It ranks resumes against a requisition, drafts pre-screening and reference emails, and creates candidates. Deploys to Vertex AI Agent Engine.
- [adk-food-research-agent](https://github.com/Ashwinikumar1/adk-food-research-agent): a plan → research → critique loop for food and beverage product research, with cited sources from the web, Google Scholar and patents.
- [A2A-MCP-ADK-Integration](https://github.com/Ashwinikumar1/A2A-MCP-ADK-Integration): an ADK agent with Firecrawl MCP tools exposed over A2A, plus an orchestrator that discovers and calls it.
- [cymbal-navigation-agent](https://github.com/Ashwinikumar1/cymbal-navigation-agent): a travel and event planner on Maps Places and Directions, with an eval set and an Agent Engine deployment.

**Patterns and teaching**
- [google-adk-workflows](https://github.com/Ashwinikumar1/google-adk-workflows) and [leadGenerationAgentADK](https://github.com/Ashwinikumar1/leadGenerationAgentADK): sequential, parallel, dispatcher and self-critic patterns, plus a hierarchical research agent. Co-authored with Neeraj Agrawal.
- [Scaler](https://github.com/Ashwinikumar1/Scaler): the material I use to teach agents, starting from what an LLM can't do alone and working up to multi-agent patterns.
- [ce-sample-hr-vacation](https://github.com/Ashwinikumar1/ce-sample-hr-vacation): a Cloud Run + AlloyDB app behind an internal load balancer, all in Terraform.

**Data science and ML**
- [Time_Series_Darts](https://github.com/Ashwinikumar1/Time_Series_Darts): benchmarking Prophet, ARIMA, N-BEATS and TCN forecasters with Darts and W&B sweeps.
- [NLP-DL](https://github.com/Ashwinikumar1/NLP-DL): NLP and deep learning experiments, from word2vec recommenders to seq2seq translation in PyTorch.
- [Data_Science_Training](https://github.com/Ashwinikumar1/Data_Science_Training): a 12-session data science course I ran.
- [Leet-Code-Solutions](https://github.com/Ashwinikumar1/Leet-Code-Solutions): annotated solutions.

## Stack

Gemini, Vertex AI, ADK, Agent Engine, A2A, MCP, Gemini Live · Cloud Run, GKE, BigQuery, Cloud Storage, Firestore, Secret Manager, Cloud Build, Terraform · Python, PyTorch, TensorFlow, scikit-learn, pandas · Genesys Cloud, Oracle HCM, Microsoft Entra
