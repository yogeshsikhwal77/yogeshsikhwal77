<div align="center">

<img src="assets/header.svg" width="100%" alt="Yogesh Sikhwal — AI and Software Engineering"/>

<br/><br/>

<a href="https://www.linkedin.com/in/yogesh-sikhwal-0198753b3">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:yogeshsikhwal77@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/yogeshsikhwal77">
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github

Here is your **final GitHub profile design**. We'll keep it modern, professional and consistent.

- Static header and footer with matching colours.
- Minimal emojis.
- Animated typing introduction and contribution snake.
- RepoPilot and FireLM as flagship projects.
- No technology icon boxes underneath individual projects.
- Dedicated technical skills section.
- Clean GitHub analytics.

You need to update only three files.

```text
yogeshsikhwal77/
├── assets/
│   ├── header.svg
│   └── footer.svg
└── README.md
```

# 1. `assets/header.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg"
     width="1200"
     height="260"
     viewBox="0 0 1200 260">

  <defs>
    <linearGradient id="background" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0D1117"/>
      <stop offset="100%" stop-color="#161B2E"/>
    </linearGradient>

    <linearGradient id="accent" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#60A5FA"/>
      <stop offset="100%" stop-color="#A78BFA"/>
    </linearGradient>

    <radialGradient id="glow">
      <stop offset="0%" stop-color="#6366F1" stop-opacity="0.12"/>
      <stop offset="100%" stop-color="#6366F1" stop-opacity="0"/>
    </radialGradient>

    <pattern id="grid"
             width="40"
             height="40"
             patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40"
            fill="none"
            stroke="#94A3B8"
            stroke-width="0.6"
            opacity="0.12"/>
    </pattern>

    <clipPath id="rounded">
      <rect width="1200" height="260" rx="16"/>
    </clipPath>
  </defs>

  <g clip-path="url(#rounded)">

    <!-- Background -->
    <rect width="1200" height="260" fill="url(#background)"/>
    <rect width="1200" height="260" fill="url(#grid)"/>

    <ellipse cx="1000" cy="100"
             rx="380" ry="250"
             fill="url(#glow)"/>

    <!-- Main accent -->
    <rect x="72" y="60"
          width="4" height="140"
          rx="2" fill="url(#accent)"/>

    <!-- Name -->
    <text x="100" y="110"
          font-family="Segoe UI, Arial, sans-serif"
          font-size="52"
          font-weight="700"
          letter-spacing="-1"
          fill="#F0F6FC">
      Yogesh Sikhwal
    </text>

    <!-- Professional identity -->
    <text x="102" y="154"
          font-family="Segoe UI, Arial, sans-serif"
          font-size="23"
          font-weight="500"
          fill="#A5B4FC">
      AI &amp; Software Engineering
    </text>

    <!-- Education -->
    <text x="102" y="192"
          font-family="Segoe UI, Arial, sans-serif"
          font-size="17"
          letter-spacing="0.8"
          fill="#94A3B8">
      IIT Jodhpur · B.Tech 2029
    </text>

    <!-- Right-side details -->
    <g font-family="Consolas, monospace"
       font-size="17">

      <text x="810" y="85" fill="#64748B">
        // areas of interest
      </text>

      <text x="810" y="123" fill="#60A5FA">
        Machine Learning
      </text>

      <text x="810" y="158" fill="#A78BFA">
        LLM Engineering
      </text>

      <text x="810" y="193" fill="#CBD5E1">
        Intelligent Systems
      </text>

    </g>

    <!-- Decorative elements -->
    <circle cx="1120" cy="38" r="4" fill="#60A5FA" opacity="0.7"/>
    <circle cx="1136" cy="38" r="4" fill="#818CF8" opacity="0.7"/>
    <circle cx="1152" cy="38" r="4" fill="#A78BFA" opacity="0.7"/>

    <!-- Bottom line -->
    <rect x="72" y="237"
          width="1056" height="1"
          fill="url(#accent)"
          opacity="0.45"/>

  </g>

</svg>
```

# 2. `assets/footer.svg`

A smaller matching footer without animation, unnecessary graphics or large text.

```svg
<svg xmlns="http://www.w3.org/2000/svg"
     width="1200"
     height="120"
     viewBox="0 0 1200 120">

  <defs>
    <linearGradient id="background" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0D1117"/>
      <stop offset="100%" stop-color="#161B2E"/>
    </linearGradient>

    <linearGradient id="accent" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#60A5FA"/>
      <stop offset="100%" stop-color="#A78BFA"/>
    </linearGradient>

    <pattern id="grid"
             width="40"
             height="40"
             patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40"
            fill="none"
            stroke="#94A3B8"
            stroke-width="0.6"
            opacity="0.1"/>
    </pattern>

    <clipPath id="rounded">
      <rect width="1200" height="120" rx="14"/>
    </clipPath>
  </defs>

  <g clip-path="url(#rounded)">

    <!-- Background -->
    <rect width="1200" height="120" fill="url(#background)"/>
    <rect width="1200" height="120" fill="url(#grid)"/>

    <!-- Top accent -->
    <rect x="72" y="18"
          width="1056" height="1"
          fill="url(#accent)"
          opacity="0.45"/>

    <!-- Left text -->
    <text x="72" y="59"
          font-family="Segoe UI, Arial, sans-serif"
          font-size="22"
          font-weight="600"
          fill="#E2E8F0">
      Yogesh Sikhwal
    </text>

    <text x="72" y="86"
          font-family="Segoe UI, Arial, sans-serif"
          font-size="15"
          fill="#94A3B8">
      AI · Software Engineering · Open Source
    </text>

    <!-- Right text -->
    <text x="1128" y="70"
          text-anchor="end"
          font-family="Consolas, monospace"
          font-size="17"
          fill="#A5B4FC">
      Learn. Build. Improve.
    </text>

  </g>

</svg>
```

# 3. `README.md` — Complete final version

````markdown
<div align="center">

<img src="assets/header.svg" width="100%" alt="Yogesh Sikhwal — AI and Software Engineering"/>

<br/><br/>

<a href="https://github.com/yogeshsikhwal77">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1200&color=818CF8&center=true&vCenter=true&width=650&height=40&lines=Training+Language+Models+from+Scratch;Building+Multi-Agent+AI+Systems;Exploring+AI+and+Financial+Technology;Building+End-to-End+Applications" alt="Current interests"/>
</a>

<br/>

<a href="https://www.linkedin.com/in/yogesh-sikhwal-0198753b3">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:yogeshsikhwal77@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/yogeshsikhwal77">
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/>
</a>
<img src="https://komarev.com/ghpvc/?username=yogeshsikhwal77&style=flat-square&color=6366F1&label=Profile+Views" alt="Profile views"/>

</div>

---

## About Me

I'm a second-year undergraduate at **IIT Jodhpur**, interested in
artificial intelligence, software engineering and financial technology.

My journey started with Python and machine learning and gradually
expanded into deep learning, language models and multi-agent systems.

I enjoy understanding how things work internally and building complete
applications around them, from training models on consumer hardware
to developing AI systems that can analyze and repair software.

- **Currently building** — Fiscoryn, an AI-powered financial intelligence platform.
- **Exploring** — LLM engineering, retrieval systems and autonomous agents.
- **Practicing** — Data structures and algorithms in C++.
- **Interested in** — Open-source development and applied AI research.
- **Looking for** — AI/ML and software engineering internships.

---

## Featured Projects

### RepoPilot — Multi-Agent AI Software Repair

![Release](https://img.shields.io/github/v/release/yogeshsikhwal77/RepoPilot?style=flat-square&color=6366F1)
![Agents](https://img.shields.io/badge/Agents-7-8B5CF6?style=flat-square)
![Tests](https://img.shields.io/badge/Tests-253%20Passed-22C55E?style=flat-square)
![Evaluation](https://img.shields.io/badge/Evaluation-SWE--bench%20Lite-F59E0B?style=flat-square)

A multi-agent AI system that analyzes Python repositories, retrieves
relevant source code, generates candidate patches and verifies them
through Docker-isolated testing.

Developed collaboratively to explore how language models, code
retrieval and executable feedback can work together to automate
software repair.

**Key features**

- Seven specialized agents coordinated through LangGraph.
- AST-based indexing, BM25 retrieval and vector similarity search.
- Dependency-aware source navigation and context selection.
- Evidence-grounded patch generation with reflection-based retries.
- Docker-isolated testing and patch verification.
- Interactive dashboard with workflow visualization and code review.

**Evaluation results**

| Evaluation | Result |
|---|---|
| Automated backend tests | 253 passed |
| Synthetic repair tasks | 5/5 |
| SWE-bench Lite development subset | 3/8 (37.5%) |
| SWE-bench Lite held-out subset | 3/12 (25%) |

The SWE-bench results cover selected subsets. Tasks without a generated
patch are included in the resolution rates.

**[Repository](https://github.com/yogeshsikhwal77/RepoPilot)** ·
**[Technical Documentation](https://github.com/yogeshsikhwal77/RepoPilot/blob/HEAD/docs/RepoPilot_Technical_Documentation.pdf)** ·
**[Architecture](https://github.com/yogeshsikhwal77/RepoPilot/blob/HEAD/docs/architecture.md)** ·
**[Evaluation](https://github.com/yogeshsikhwal77/RepoPilot/blob/HEAD/docs/evaluation.md)** ·
**[Release](https://github.com/yogeshsikhwal77/RepoPilot/releases/latest)**

---

### FireLM — Language Model from Scratch

![Release](https://img.shields.io/github/v/release/yogeshsikhwal77/FireLM?style=flat-square&color=6366F1)
![Parameters](https://img.shields.io/badge/Parameters-30.6M-F97316?style=flat-square)
![Training](https://img.shields.io/badge/Training-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Deployment](https://img.shields.io/badge/Deployment-Render-22C55E?style=flat-square)

An end-to-end language model engineering project covering the complete
lifecycle of a small language model, from tokenization and pretraining
to alignment, evaluation and deployment.

Built to understand the internal workings of Transformer language
models and the impact of different training stages.

**Key features**

- Decoder-only Transformer trained from scratch using PyTorch.
- Custom Byte Pair Encoding tokenizer.
- Supervised fine-tuning for instruction following.
- Two-stage Direct Preference Optimization.
- Comparative evaluation across four model checkpoints.
- FastAPI backend with CPU-based inference.

**Model specifications**

| Specification | Details |
|---|---|
| Architecture | Decoder-only Transformer |
| Parameters | 30.6 million |
| Training corpus | 67.6 million tokens |
| Vocabulary size | 10,000 |
| Training hardware | NVIDIA RTX 4050 Laptop GPU |
| Training stages | Pretraining, SFT and DPO |

**[Repository](https://github.com/yogeshsikhwal77/FireLM)** ·
**[Live Demo](https://firelm.onrender.com/)** ·
**[Architecture](https://yogeshsikhwal77.github.io/FireLM/model.html)** ·
**[Technical Documentation](https://github.com/yogeshsikhwal77/FireLM/blob/HEAD/docs/FireLM_documentation.pdf)** ·
**[Release](https://github.com/yogeshsikhwal77/FireLM/releases/latest)**

---

## Other Projects

| Project | Description | Technologies |
|---|---|---|
| **[Fiscoryn](https://github.com/yogeshsikhwal77/Fiscoryn)** | Financial intelligence platform under development | Python, FastAPI, ML |
| **[SpectraFi](https://github.com/yogeshsikhwal77/SpectraFi)** | Multimodal RAG assistant for financial documents | LangChain, Gemini, ChromaDB |
| **[AutoDataCleaner](https://github.com/yogeshsikhwal77/AutoDataCleaner)** | Automated data cleaning and preprocessing | Python, Pandas, NumPy |
| **[DSA Practice](https://github.com/yogeshsikhwal77/DSA-Practise)** | Data structures and algorithm implementations | C++ |

---

## Technical Skills

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=python,cpp,c,ts,js,php&perline=6" alt="Programming languages"/>

### Machine Learning & Deep Learning

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn&perline=6" alt="Machine learning frameworks"/>

<br/><br/>

<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/badge/Ollama-181717?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"/>
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>

### Generative AI & Agentic Systems

<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain"/>
<img src="https://img.shields.io/badge/LangGraph-6366F1?style=flat-square" alt="LangGraph"/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/>
<img src="https://img.shields.io/badge/LlamaIndex-8B5CF6?style=flat-square" alt="LlamaIndex"/>
<img src="https://img.shields.io/badge/RAG-0284C7?style=flat-square" alt="RAG"/>

<br/>

<img src="https://img.shields.io/badge/OpenAI-181717?style=flat-square&logo=openai&logoColor=white" alt="OpenAI"/>
<img src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
<img src="https://img.shields.io/badge/ChromaDB-F97316?style=flat-square" alt="ChromaDB"/>
<img src="https://img.shields.io/badge/Transformers-DB2777?style=flat-square" alt="Transformers"/>

### Full-Stack Development

<img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind,html,css,nodejs,fastapi&perline=8" alt="Full-stack development"/>

### Databases & Developer Tools

<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,git,github,docker,githubactions,vscode&perline=8" alt="Databases and developer tools"/>

</div>

---

## Areas of Interest

| AI Engineering | Software Engineering |
|---|---|
| Language Model Training | Full-Stack Development |
| Agentic AI Systems | Backend Engineering |
| Retrieval-Augmented Generation | System Design |
| Model Evaluation and Alignment | Developer Tools |
| AI in Financial Technology | Data Structures and Algorithms |

---

## GitHub Analytics

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=yogeshsikhwal77&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=818CF8&icon_color=818CF8&text_color=CBD5E1" alt="GitHub statistics"/>
<img width="41%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yogeshsikhwal77&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=818CF8&text_color=CBD5E1" alt="Most used languages"/>

<br/><br/>

<img width="65%" src="https://streak-stats.demolab.com?user=yogeshsikhwal77&theme=tokyonight&hide_border=true&background=0D1117&ring=818CF8&fire=A78BFA&currStreakLabel=818CF8&sideLabels=CBD5E1&dates=94A3B8" alt="GitHub contribution streak"/>

<br/><br/>

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=yogeshsikhwal77&bg_color=0D1117&color=94A3B8&line=818CF8&point=A78BFA&area=true&area_color=6366F1&hide_border=true&radius=10" alt="GitHub contribution activity"/>

</div>

---

## Contribution Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yogeshsikhwal77/yogeshsikhwal77/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/yogeshsikhwal77/yogeshsikhwal77/output/github-snake.svg"/>
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/yogeshsikhwal77/yogeshsikhwal77/output/github-snake-dark.svg"/>
</picture>

</div>

---

<div align="center">

## Let's Connect

I'm open to internships, open-source contributions and collaborations
in AI, machine learning and software engineering.

<br/>

<a href="https://www.linkedin.com/in/yogesh-sikhwal-0198753b3">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:yogeshsikhwal77@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/yogeshsikhwal77">
  <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/>
</a>

<br/><br/>

<img src="assets/footer.svg" width="100%" alt="Yogesh Sikhwal — Learn. Build. Improve."/>

</div>
