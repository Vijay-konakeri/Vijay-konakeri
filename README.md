<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:312E81,100:6366F1&height=200&section=header&text=Vijay%20Konakeri&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=AI%20Engineer%20%C2%B7%20LLMs%20%C2%B7%20RAG%20%C2%B7%20Agentic%20Systems&descSize=18&descAlignY=60" width="100%"/>

<p>
  <a href="https://vijaykonakeri.dev"><img src="https://img.shields.io/badge/Portfolio-6366F1?style=flat-square&logo=googlechrome&logoColor=white"/></a>
  <a href="https://linkedin.com/in/vijay-konakeri"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="https://medium.com/@vijay.bk698"><img src="https://img.shields.io/badge/Medium-12100E?style=flat-square&logo=medium&logoColor=white"/></a>
  <a href="https://twitter.com/vijaykonakeri"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=flat-square&logo=twitter&logoColor=white"/></a>
  <a href="mailto:vijay.bk698@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
</p>

**I design and ship LLM-powered systems that hold up in production.**
<br/>
Retrieval, agents, fine-tuning, and the APIs and infrastructure around them.

</div>

<br/>

## 🔭 What I Work On

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Retrieval-Augmented Generation
Hybrid search, chunking strategies, re-ranking and evaluation loops, built on **Pinecone**, **ChromaDB**, **Weaviate** and **FAISS**.

</td>
<td width="50%" valign="top">

### 🤖 Agentic Systems
Multi-agent workflows with tool use, planning and memory, orchestrated with **LangChain** and custom control loops.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ Fine-tuning & Optimization
Parameter-efficient adaptation of open models (**Llama-2**, **Mistral**) with **LoRA / PEFT**, tuned for quality, latency and cost.

</td>
<td width="50%" valign="top">

### 🚀 Deployment & Serving
Inference APIs with **FastAPI** and **Flask**, containerized with **Docker** and deployed on **AWS SageMaker** and **Azure**.

</td>
</tr>
</table>

<br/>

## 🧩 How I Think About RAG

A simplified view of the pipeline pattern I build and iterate on:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#312E81','primaryTextColor':'#ffffff','primaryBorderColor':'#6366F1','lineColor':'#818CF8','secondaryColor':'#1E1B4B','tertiaryColor':'#0F172A','fontFamily':'ui-sans-serif, system-ui'}}}%%
flowchart LR
    A[📄 Documents] --> B[Chunk & Embed]
    B --> C[(Vector Store)]
    Q[💬 User Query] --> R[Retriever]
    C --> R
    R --> RR[Re-ranker]
    RR --> L[🧠 LLM]
    L --> O[✅ Grounded Answer]
    O -.-> E[Evaluation & Feedback]
    E -.-> R
```

<br/>

## 🛠️ Tech Stack

<div align="center">

| | |
|:--|:--|
| **Languages** | ![Python](https://skillicons.dev/icons?i=py) |
| **LLM & ML** | ![PyTorch](https://skillicons.dev/icons?i=pytorch) ![TensorFlow](https://skillicons.dev/icons?i=tensorflow) ![sklearn](https://skillicons.dev/icons?i=sklearn) ![HuggingFace](https://img.shields.io/badge/🤗-Hugging_Face-FFD21E?style=flat-square&labelColor=000) ![LangChain](https://img.shields.io/badge/🦜-LangChain-121212?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) |
| **Vector Search** | ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white) ![Chroma](https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat-square) ![Weaviate](https://img.shields.io/badge/Weaviate-00C9A7?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-0081CB?style=flat-square&logo=meta&logoColor=white) |
| **Backend** | ![FastAPI](https://skillicons.dev/icons?i=fastapi) ![Flask](https://skillicons.dev/icons?i=flask) ![React](https://skillicons.dev/icons?i=react) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **Cloud & Infra** | ![AWS](https://skillicons.dev/icons?i=aws) ![Azure](https://skillicons.dev/icons?i=azure) ![Docker](https://skillicons.dev/icons?i=docker) ![Kubernetes](https://skillicons.dev/icons?i=kubernetes) |
| **Data** | ![Pandas](https://skillicons.dev/icons?i=pandas) ![NumPy](https://skillicons.dev/icons?i=numpy) |

</div>

<br/>

## 📌 Featured Projects

<!-- Replace the placeholders below with your real repositories. Pinned-repo cards pull name, description and language automatically. -->

<div align="center">

<a href="https://github.com/Vijay-konakeri/YOUR-REPO-1">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Vijay-konakeri&repo=YOUR-REPO-1&theme=tokyonight&hide_border=true&bg_color=0F172A" width="48%"/>
</a>
<a href="https://github.com/Vijay-konakeri/YOUR-REPO-2">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Vijay-konakeri&repo=YOUR-REPO-2&theme=tokyonight&hide_border=true&bg_color=0F172A" width="48%"/>
</a>

<a href="https://github.com/Vijay-konakeri/YOUR-REPO-3">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Vijay-konakeri&repo=YOUR-REPO-3&theme=tokyonight&hide_border=true&bg_color=0F172A" width="48%"/>
</a>
<a href="https://github.com/Vijay-konakeri/YOUR-REPO-4">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Vijay-konakeri&repo=YOUR-REPO-4&theme=tokyonight&hide_border=true&bg_color=0F172A" width="48%"/>
</a>

</div>

<br/>

## 📊 GitHub Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Vijay-konakeri&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0F172A&title_color=818CF8&icon_color=6366F1" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vijay-konakeri&layout=compact&theme=tokyonight&hide_border=true&bg_color=0F172A&title_color=818CF8" height="165"/>

</div>

<br/>

## ✍️ Writing

I write about building with LLMs on [Medium](https://medium.com/@vijay.bk698), covering practical RAG, evaluation and deployment lessons.

<br/>

## 🤝 Collaborate

Open to **AI collaborations**, **open-source contributions** and **technical conversations** about LLMs and agentic systems.

<div align="center">

<a href="mailto:vijay.bk698@gmail.com"><img src="https://img.shields.io/badge/Get_in_touch-6366F1?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,50:312E81,100:0F172A&height=100&section=footer" width="100%"/>

</div>
