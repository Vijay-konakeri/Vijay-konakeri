<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:0B3A53,100:00B8D9&height=200&section=header&text=Vijay%20Konakeri&fontSize=60&fontColor=E6EDF3&fontAlignY=38&desc=Applied%20Research%20in%20LLM%20Systems%20%C2%B7%20Retrieval%20%C2%B7%20Agents&descSize=18&descAlignY=60&descColor=7EE7FF"/>

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=900&color=00B8D9&center=true&vCenter=true&width=700&lines=Retrieval-augmented+generation+at+enterprise+scale;Multi-agent+orchestration+and+tool+protocols+(MCP%2C+A2A);Parameter-efficient+fine-tuning+(LoRA%2FQLoRA);Evaluation%2C+observability+and+guardrails+for+LLMs" alt="Research focus"/>

<br/>

[![Portfolio](https://img.shields.io/badge/portfolio-vijaykonakeri.dev-00B8D9?style=flat-square&labelColor=0D1117)](https://vijaykonakeri.dev)
[![LinkedIn](https://img.shields.io/badge/linkedin-vijay--konakeri-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0D1117)](https://linkedin.com/in/vijay-konakeri)
[![Medium](https://img.shields.io/badge/writing-medium-E6EDF3?style=flat-square&logo=medium&logoColor=white&labelColor=0D1117)](https://medium.com/@vijay.bk698)
[![Twitter](https://img.shields.io/badge/twitter-@vijaykonakeri-1DA1F2?style=flat-square&logo=twitter&logoColor=white&labelColor=0D1117)](https://twitter.com/vijaykonakeri)
[![Email](https://img.shields.io/badge/contact-vijay.bk698@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white&labelColor=0D1117)](mailto:vijay.bk698@gmail.com)

</div>

---

## `> abstract`

I study and build **reliable LLM systems**: how to ground language models in enterprise knowledge, coordinate them as agents, adapt them cheaply, and measure whether they actually work. My work sits at the intersection of **information retrieval, agent design and LLM evaluation**, with a bias toward systems that survive contact with production.

> **Guiding question:** *What does it take for a language model to be accurate, auditable and useful inside a real organisation?*

---

## `> research areas`

| # | Area | Questions I work on | Methods & tooling |
|:-:|:-----|:--------------------|:------------------|
| **01** | **Retrieval & Grounding** | How do we keep answers faithful across thousands of heterogeneous documents? | Hybrid & semantic search, reranking, query optimisation, GraphRAG, multimodal RAG |
| **02** | **Agentic Systems** | How should agents plan, delegate, call tools and defer to humans? | LangGraph, MCP, A2A protocol, human-in-the-loop orchestration |
| **03** | **Model Adaptation** | How far can small, targeted updates move a model's behaviour? | LoRA, QLoRA, PEFT, open-source LLMs (Llama, Qwen, Mistral) |
| **04** | **Evaluation & Safety** | How do we detect hallucination, regressions and prompt injection before users do? | DeepEval, LangSmith, Langfuse, MLflow, guardrails |
| **05** | **Context Engineering** | What information, in what shape, should reach the model at inference time? | Prompt design, context assembly, metadata filtering |

---

## `> system view`

A simplified view of the retrieval-and-generation architecture I iterate on:

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#0B3A53','primaryTextColor':'#E6EDF3','primaryBorderColor':'#00B8D9','lineColor':'#00B8D9','secondaryColor':'#161B22','tertiaryColor':'#0D1117','fontFamily':'monospace'}}}%%
flowchart LR
    A[Enterprise documents] --> B[Chunking and embeddings]
    B --> C[(Vector store<br/>Pinecone / Chroma / Azure AI Search)]
    Q[User query] --> R[Query rewriting]
    R --> H[Hybrid retrieval + rerank]
    C --> H
    H --> G[LLM with grounded context]
    G --> V[Guardrails and evaluation]
    V --> O[Answer with sources]
    V -. traces and metrics .-> M[LangSmith / Langfuse / MLflow]
```

---

## `> selected work`

### 1 · Retrieval over enterprise knowledge
**Problem:** Teams could not reliably search thousands of internal documents.
**Approach:** Semantic-search RAG pipelines on Pinecone and ChromaDB with tuned chunking and retrieval.
**Result:** **85%+ retrieval accuracy** across **4,000+ documents**.

### 2 · Codular — an AI coding assistant for VS Code
**Problem:** Repetitive code generation, debugging and test-writing slowed engineering teams.
**Approach:** A VS Code assistant built on Azure OpenAI GPT-4o covering generation, debugging and test-case creation.
**Result:** **~35% reduction in development time** for **50+ internal developers**.

### 3 · RFP Assistant
**Problem:** Client proposals were slow to assemble from scattered material.
**Approach:** RAG-based retrieval with automated PowerPoint generation (GPT, Flask, LangChain, `python-pptx`).
**Result:** Faster proposal turnaround from retrieval straight to a finished deck.

### 4 · Synthetic Data Generator (SDG)
**Problem:** Testing needed realistic data without exposing real records.
**Approach:** LLM-driven synthetic data generation integrated into the testing workflow.
**Result:** Accelerated test cycles.

### 5 · Inference infrastructure
Low-latency, highly available inference APIs with CI/CD on **AWS** (SageMaker, Lambda, Docker, GitHub Actions) and **Azure AI Foundry**.

---

## `> methods & instruments`

<div align="center">

**Models & APIs**

![OpenAI](https://img.shields.io/badge/OpenAI-0D1117?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_Claude-0D1117?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-0D1117?style=flat-square&logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-0D1117?style=flat-square&logo=huggingface&logoColor=FFD21E)
![PyTorch](https://img.shields.io/badge/PyTorch-0D1117?style=flat-square&logo=pytorch&logoColor=EE4C2C)

**Orchestration & Retrieval**

![LangChain](https://img.shields.io/badge/LangChain-0D1117?style=flat-square&logo=langchain&logoColor=00B8D9)
![LangGraph](https://img.shields.io/badge/LangGraph-0D1117?style=flat-square&logoColor=00B8D9)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-0D1117?style=flat-square&logoColor=00B8D9)
![Pinecone](https://img.shields.io/badge/Pinecone-0D1117?style=flat-square&logo=pinecone&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-0D1117?style=flat-square&logoColor=FF6B6B)
![Weaviate](https://img.shields.io/badge/Weaviate-0D1117?style=flat-square&logoColor=00C9A7)
![FAISS](https://img.shields.io/badge/FAISS-0D1117?style=flat-square&logo=meta&logoColor=0081CB)

**Evaluation & Observability**

![DeepEval](https://img.shields.io/badge/DeepEval-0D1117?style=flat-square&logoColor=00B8D9)
![LangSmith](https://img.shields.io/badge/LangSmith-0D1117?style=flat-square&logoColor=00B8D9)
![Langfuse](https://img.shields.io/badge/Langfuse-0D1117?style=flat-square&logoColor=00B8D9)
![MLflow](https://img.shields.io/badge/MLflow-0D1117?style=flat-square&logo=mlflow&logoColor=0194E2)

**Systems & Deployment**

![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi&logoColor=009688)
![React](https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react&logoColor=61DAFB)
![AWS](https://img.shields.io/badge/AWS-0D1117?style=flat-square&logo=amazonaws&logoColor=FF9900)
![Azure](https://img.shields.io/badge/Azure-0D1117?style=flat-square&logo=microsoftazure&logoColor=0078D4)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=2496ED)

</div>

---

## `> currently exploring`

- Agent-to-agent protocols and interoperable tool ecosystems (MCP, A2A)
- GraphRAG and knowledge-graph-augmented retrieval
- Vision-language models and multimodal retrieval
- Automated evaluation of agent trajectories, not just final answers
- Defences against prompt injection in tool-using agents

---

## `> writing & open source`

Technical notes on LLM systems are published on [Medium](https://medium.com/@vijay.bk698). I contribute to open-source AI/ML projects; see my [GitHub](https://github.com/Vijay-konakeri) for current work.

---

## `> activity`

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Vijay-konakeri&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00B8D9&icon_color=00B8D9&text_color=C9D1D9" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vijay-konakeri&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00B8D9&text_color=C9D1D9" alt="Top languages"/>

</div>

---

## `> collaboration`

Open to **research collaborations, applied-AI consulting and technical talks** on LLM systems, retrieval and agents.

<div align="center">

[![Contact](https://img.shields.io/badge/Start_a_conversation-00B8D9?style=for-the-badge&logo=gmail&logoColor=0D1117)](mailto:vijay.bk698@gmail.com)

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00B8D9,50:0B3A53,100:0D1117&height=100&section=footer"/>

</div>
