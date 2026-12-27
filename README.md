<!-- ============ HEADER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Kanupriya%20Prachande&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Building%20AI%20that%20people%20can%20trust&descAlignY=58&descSize=18" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=700&lines=Final-year+CS+student+%40+AISSMS+COE%2C+Pune;I+build+secure%2C+trustworthy+AI+systems;Multi-agent+AI+%7C+Full-stack+%7C+Cybersecurity;Learning+by+building.+Shipping+what+I+learn." alt="Typing SVG" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-LINKEDIN-ID)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kanupriyaprachande@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-0f2027?style=for-the-badge&logo=vercel&logoColor=white)](YOUR-PORTFOLIO-LINK)
[![Blog](https://img.shields.io/badge/Blog-FF5722?style=for-the-badge&logo=hashnode&logoColor=white)](YOUR-BLOG-LINK)

<img src="https://komarev.com/ghpvc/?username=KanupriyaPrachande&label=Profile%20Views&color=2c5364&style=flat-square" alt="profile views" />

</div>

---

## 👋 About Me

<table>
<tr>
<td width="58%" valign="top">

I'm a final-year Computer Science student who learns by building and ships what I build.

My work sits where **AI meets trust**: agents that respect permissions, systems that explain their decisions, and products that are live and usable, not just demos on localhost. I'm most interested in the part of AI engineering that rarely makes the headlines: security, reliability, and getting the details right.

</td>
<td width="42%" valign="top">

**At a glance**

| | |
|---|---|
| 🎓 **Education** | B.E. Computer Science, AISSMS COE Pune · CGPA 8.97 |
| 🧭 **Focus** | Multi-agent AI · Full-stack · Cybersecurity |
| 🛠️ **Core stack** | Python · FastAPI · React · Next.js |
| 📍 **Based in** | Pune, India |
| 💼 **Status** | Open to internships & full-time roles, 2027 |

</td>
</tr>
</table>

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,100:2c5364&height=2" width="40%" />

<p>I believe a great software engineer understands the <b>whole picture</b>, from writing clean code, to training models, to deploying them on the cloud.<br/>That's the journey I'm on: combining <b>AI/ML + Software Engineering + Cloud + DevOps</b> to build things that actually matter.</p>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=500&size=26&duration=3500&pause=2500&color=38BDF8&center=true&vCenter=true&width=700&height=45&lines=Don%27t+be+a+know-it-all%3B;be+a+learn-it-all." alt="Don't be a know-it-all; be a learn-it-all." />

<sub><b>— SATYA NADELLA</b></sub>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:2c5364,100:0f2027&height=2" width="40%" />

</div>

<br/>

### ⚙️ How I Build

| Principle | What it means in practice |
|-----------|---------------------------|
| 🔒 **Secure by design** | Permissions are enforced in the backend, never left to the model's judgement |
| 🔍 **Explainable over opaque** | AI suggests, deterministic rules verify, and every decision can be traced |
| 🚀 **Shipped, not shelved** | Auth, deployment, and real users from day one |

---

## 🚀 Featured Projects

### 🏛️ Scheme Sarthi
**Autonomous multi-agent system that matches citizens to government welfare schemes and drafts their applications.**

| | |
|---|---|
| **Problem** | India has 1,500+ Central and State schemes, scattered across hundreds of sites. Millions of eligible citizens never claim them. |
| **Solution** | A four-agent pipeline: document intake → semantic matching → eligibility verification → application drafting. |

```mermaid
flowchart LR
    A["Citizen documents"] --> B["Netra<br/>Gemini Vision intake"]
    B --> C["Disha<br/>Vector scheme matching"]
    C --> D["Praman<br/>Rule-based eligibility"]
    D --> E["Lekhak<br/>Application draft"]
```

**Engineering highlights**
- **Hybrid matching:** vector similarity ranks relevance, then deterministic rules decide eligibility, so every result is explainable.
- **Multimodal intake:** Aadhaar, income and caste certificates, and ration cards are parsed into a structured profile with no manual typing.
- **Real multi-user auth:** Google and email sign-in via Firebase, with a private profile per citizen.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

[🔗 Live Demo](https://scheme-sarthi.vercel.app) · [💻 Source Code](https://github.com/KanupriyaPrachande/Scheme_Sarthi)

<br/>

---

### 🔐 MCP Tool Agent
**A permission-aware AI agent whose access can't be spoofed by the LLM.**

| | |
|---|---|
| **Problem** | LLM agents with tool access can be prompt-injected into reading or changing data they shouldn't. |
| **Solution** | The backend, not the model, decides what each role can see and do. |

```mermaid
flowchart LR
    U["User"] --> F["Next.js frontend"]
    F --> B["FastAPI backend<br/>signed JWT role"]
    B --> A["LangGraph agent"]
    A --> M["MCP server over stdio"]
    M --> D[("SQLite<br/>row filters, column masks,<br/>authorizer")]
    B -. "SSE" .-> L["Live audit timeline"]
```

**Engineering highlights**
- **Spoof-proof roles:** the user's role is injected from a signed JWT on the server, so the model can't escalate its own access.
- **Defense in depth:** row filters, column masks, and a SQLite authorizer across 3 roles (HR, Manager, Intern).
- **Human in the loop:** write operations need explicit approval, and every action lands in an audit trail.
- **Hardened and tuned:** validated against prompt-injection attempts, and agent loops cut from **8+ to 1–2 queries** per question.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-2c5364?style=flat-square)

[🔗 Live Demo](YOUR-MCP-DEMO-LINK) · [💻 Source Code](YOUR-MCP-REPO-LINK)

<br/>

---

### 🌍 TrendCipher
**Multilingual video intelligence: YouTube in 50+ languages, distilled into English insights.**

| | |
|---|---|
| **Problem** | Valuable video content is locked behind language barriers, and raw transcripts don't tell you what matters. |
| **Solution** | A multi-agent pipeline that translates, summarizes, and analyzes any video into structured insights. |

```mermaid
flowchart LR
    Y["YouTube video"] --> S["Data collection<br/>YouTube API + BrightData"]
    S --> T["Translation agent"]
    T --> U["Summarization agent"]
    U --> V["Analysis agent"]
    V --> O["Sentiment, topics,<br/>1–10 trend score"]
```

**Engineering highlights**
- **Specialized agents:** CrewAI splits translation, summarization, and analysis into separate agents, each with one job.
- **Structured output:** sentiment, topic extraction, and a 1–10 trend score, rather than a wall of text.
- **Deployed:** live on Streamlit Cloud.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square)
![LLaMA 3](https://img.shields.io/badge/LLaMA_3-0467DF?style=flat-square&logo=meta&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

[🔗 Live Demo](YOUR-TRENDCIPHER-DEMO-LINK) · [💻 Source Code](YOUR-TRENDCIPHER-REPO-LINK)

<br/>

---

### 💸 BillBuddy
**ADD ONE LINE: what BillBuddy does and who it helps.**

| | |
|---|---|
| **Problem** | ADD the problem it solves. |
| **Solution** | ADD your approach in one line. |

```mermaid
flowchart LR
    A["Input"] --> B["ADD component"]
    B --> C["ADD component"]
    C --> D["Output"]
```

**Engineering highlights**
- ADD a key technical decision or feature
- ADD a result, metric, or something you're proud of

![ADD](https://img.shields.io/badge/ADD-YOUR_STACK-2c5364?style=flat-square)

[🔗 Live Demo](YOUR-BILLBUDDY-DEMO-LINK) · [💻 Source Code](YOUR-BILLBUDDY-REPO-LINK)

---

## 🛠️ Tech Arsenal

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=python,cpp,js,html,css&theme=dark" />

**Frameworks & Libraries**

<img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,fastapi,tailwind,tensorflow,sklearn&theme=dark" />

**Databases**

<img src="https://skillicons.dev/icons?i=postgres,firebase,sqlite,elasticsearch&theme=dark" />

**DevOps & Tools**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,jenkins,githubactions,git,vercel&theme=dark" />

</div>

<details>
<summary><b>🧠 AI / ML specialties (click to expand)</b></summary>
<br/>

![Multi-Agent Systems](https://img.shields.io/badge/Multi--Agent_Systems-CrewAI_|_LangGraph_|_Google_ADK-0f2027?style=flat-square)
![LLMs](https://img.shields.io/badge/LLMs-Gemini_|_LLaMA_3-203a43?style=flat-square)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-MCP-2c5364?style=flat-square)
![Vector Search](https://img.shields.io/badge/Vector_Search-Qdrant-38BDF8?style=flat-square)
![NLP](https://img.shields.io/badge/NLP-Deep_Learning-0A66C2?style=flat-square)

</details>

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=KanupriyaPrachande&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KanupriyaPrachande&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" />

<img src="https://streak-stats.demolab.com?user=KanupriyaPrachande&theme=tokyonight&hide_border=true&background=0d1117" />

</div>

---

## 🎯 Currently

- 🔭 Building multi-agent AI systems that are secure and explainable
- 🌱 Exploring ML for cybersecurity and trustworthy AI
- 💼 Open to **internships & full-time roles (2027)**: software engineering, AI/ML, security
- 📫 Reach me at **kanupriyaprachande@gmail.com**

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%" />

</div>
