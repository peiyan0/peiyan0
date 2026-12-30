<div align="center">
  <img src="./header.svg" alt="Peiyan How — Cloud Engineering, Solution Architecture & Applied AI" width="100%" />

  <br /><br />

  <a href="https://peiyan.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-0F172A?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/howpeiyan">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/peiyan0?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-1E293B?style=flat-square&logo=github&logoColor=F8FAFC" alt="Repositories" />
  </a>
</div>

---

### Core Architecture Focus

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>☁️ Cloud &amp; AWS Infrastructure</h4>
      <p>Multi-tier VPC design (public/private/DB subnets), EC2 with IMDSv2 &amp; KMS gp3, ALB, Auto Scaling Groups, RDS MySQL (PITR/snapshots), Secrets Manager, SSM Session Manager, S3 lifecycle, CloudWatch, and CloudFormation IaC.</p>
    </td>
    <td width="33%" valign="top">
      <h4>🏗️ Solution Architecture &amp; FinOps</h4>
      <p>Architecture Decision Records (ADRs), cost-constrained design, unit economics modeling, root-cause latency tuning, DBMS query optimization, and compliance-aligned architectures (Malaysia PDPA Act A1727).</p>
    </td>
    <td width="33%" valign="top">
      <h4>🧠 Applied AI &amp; Trust</h4>
      <p>Differentially private LLM unlearning &amp; auditing, local hybrid RAG (Ollama), multimodal computer vision (CLIP, YOLO, ONNX), NLP summarization, and WCAG 2.2 AA accessible AI interfaces.</p>
    </td>
  </tr>
</table>

---

### System Architecture Snapshot

```mermaid
flowchart LR
  subgraph Edge["Edge & Web Layer"]
    UI["React / TypeScript / Canvas"]
  end
  subgraph Cloud["AWS Cloud & API Layer"]
    ALB["ALB & Auto Scaling"]
    API["FastAPI / Flask / PHP-FPM"]
    IaC["CloudFormation & FinOps"]
  end
  subgraph AI["AI & Data Layer"]
    INF["PyTorch / ONNX / CLIP / Ollama"]
    DB["RDS MySQL / MongoDB / APCu"]
  end
  subgraph Gov["Governance & Compliance"]
    SEC["Secrets Manager · SSM · KMS"]
    VER["DP Unlearning · Ed25519 · PDPA"]
  end

  UI --> ALB --> API --> INF
  API --> DB
  Cloud -.-> SEC
  AI -.-> VER
  IaC -.-> Cloud
```

---

### Featured Systems & Latest Repositories

| Project | Architecture & Engineering Highlights | Impact / Stack |
| :--- | :--- | :--- |
| **[AWS Cloud Architecture Optimization](https://github.com/peiyan0/MAC5013-FinalProject)** | Production-minded multi-tier **AWS** architecture under a strict **\$125/mo budget cap**. Diagnosed baseline collapse (IMDSv2/Secrets Manager/RDS per-request calls) and codified the revised tier in **CloudFormation** (`CREATE_COMPLETE` in 33s) with ADRs, unit economics (`$0.00421/1k` normal, `$0.00070/1k` peak), and Malaysia PDPA (Act A1727) data-residency analysis. | **p95: 2,723 ms → 3.69 ms (-99.86%)**<br>**0.00% errors · 89.57 req/s**<br>`AWS` `CloudFormation` `RDS` `EC2` `ASG` `SSM` |
| **[Verifiable-LLM-Unlearning](https://github.com/peiyan0/Verifiable-LLM-Unlearning)** | 4-zone, fail-closed **DP2U** unlearning pipeline (`microsoft/phi-2`, 4-bit NF4 + LoRA, Opacus DP-SGD) isolating the unlearning engine from the black-box **HAMIATCM** MIA auditor via `TrustBoundaryProxy`. Includes **Ed25519-signed**, SHA-256 hash-chained audit ledger, AES-256-GCM at rest, automated exact-retraining fallback, GDPR Art. 35 DPIA, 72h breach runbook, and Malaysia PDPA s. 38 mapping (`pytest`: 20/20). | **Token-F1: 1.000 ± 0.000**<br>**64.4% retrain time (778s vs 1,207s)**<br>`PyTorch` `Opacus` `LoRA` `Ed25519` `GDPR` |
| **[VibeMatch AI](https://github.com/peiyan0/VibeMatch-AI)** | Multimodal creator tool using **OpenAI CLIP** zero-shot classification to analyze video mood, energy, and semantics and match 100% monetization-safe CC0 tracks. | `Python` `CLIP` `OpenCV` `Streamlit` |
| **[ChromaShift](https://github.com/peiyan0/ChromaShift)** | Full-stack hybrid edge/cloud AI accessibility platform ([Live Demo](https://chromashift-py.vercel.app/) · [HF Models](https://huggingface.co/peiyan2/cvd-onnx-models)): **YOLO26-seg** semantic masking, region-aware LMS Daltonization, optical-flow video stabilization, PyMuPDF vector PDF recoloring, and Bayesian calibration wizard (< 5 steps) on FastAPI + PostgreSQL + Redis + Docker. | **95.0% accuracy (n=26) · −25.85% TCT**<br>**SUS 4.21/5 · ΔE₀₀ 9.63 · SSIM 0.87**<br>`React` `TypeScript` `FastAPI` `ONNX` `Docker` |
| **[AI Stats Toolkit](https://github.com/peiyan0/ai-stats-toolkit)** | Privacy-first predictive analytics suite featuring automated assumption audits and a local hybrid RAG interpreter powered by **Ollama**. WCAG 2.2 AA compliant. | `Python` `Flask` `Ollama` `Scikit-Learn` |
| **[DBMS Query Optimization](https://github.com/peiyan0/dbms-query-optimization-analysis)** | IEEE-format Systematic Literature Review ([Live Report](https://peiyan0.github.io/dbms-query-optimization-analysis/)) benchmarking 10 query optimization paradigms across RDBMS, NewSQL & NoSQL (TPC-H/TPC-DS) with a **Three-Layer Hybrid Architecture** and workload decision tree. | **40–78% CBO latency ↓**<br>**2.8–3.4× parallel speedup**<br>`Python` `Jupyter` `SQL/NoSQL` `Matplotlib` |
| **[StopFrame](https://github.com/peiyan0/StopFrame)** | Client-side video-to-stop-motion studio offloading frame processing and temporal downsampling directly to the browser via HTML5 Canvas. | `React` `Vite` `Canvas API` `Framer Motion` |

<sub>More work: <a href="https://github.com/peiyan0/python-text-summarizer">python-text-summarizer</a> (Hugging Face NLP) · <a href="https://github.com/peiyan0/full-stack-movie-api">full-stack-movie-api</a> (Spring Boot, React, MongoDB) · <a href="https://github.com/peiyan0/scala-data-analysis">scala-data-analysis</a> (50k+ record Scala pipeline)</sub>

---

### Technical Stack

- **Cloud & IaC:** `AWS` (VPC, EC2, ALB, ASG, RDS MySQL, S3, Secrets Manager, SSM, KMS, CloudWatch, CloudFormation) · `Docker` · `Vercel` · `Hugging Face Spaces`
- **Languages:** `Python` · `TypeScript` · `JavaScript` · `SQL` · `Java` · `Scala` · `PHP`
- **AI, ML & Data:** `PyTorch` · `Opacus (DP-SGD)` · `PEFT / LoRA` · `Hugging Face` · `CLIP` · `ONNX` · `YOLO` · `OpenCV` · `TensorFlow.js` · `Ollama` · `Scikit-Learn` · `PostgreSQL` · `Redis` · `MongoDB`
- **Backend & Web:** `FastAPI` · `Flask` · `Spring Boot` · `React` · `WebGL` · `Vite` · `Tailwind CSS` · `Framer Motion` · `Streamlit`

---

### GitHub Activity

<div align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=peiyan0&rank_icon=github&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true" alt="Peiyan's GitHub Stats" height="165" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs?username=peiyan0&layout=compact&langs_count=6&theme=tokyonight&hide_border=true" alt="Top Languages" height="165" />
</div>

<br />

<div align="center">
  <sub>Open to discussions on cloud architecture, cost/performance optimization, and verifiable AI systems.</sub>
</div>
