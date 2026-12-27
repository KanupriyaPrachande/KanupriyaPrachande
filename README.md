<!-- ============ HEADER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:BAE6FD,50:C7D2FE,100:E9D5FF&height=200&section=header&text=Kanupriya%20Prachande&fontSize=48&fontColor=0f172a&fontAlignY=38&desc=Building%20AI%20that%20people%20can%20trust&descAlignY=58&descSize=18" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=700&lines=Final-year+CS+student+%40+AISSMS+COE%2C+Pune;I+build+secure%2C+trustworthy+AI+systems;Multi-agent+AI+%7C+Full-stack+%7C+Cybersecurity;Learning+by+building.+Shipping+what+I+learn." alt="Typing SVG" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kanupriya-prachande-980b4b2b5/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kanupriyaprachande@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-0f2027?style=for-the-badge&logo=vercel&logoColor=white)](https://kanupriya-07.vercel.app/)
[![Blog](https://img.shields.io/badge/Blog-FF5722?style=for-the-badge&logo=hashnode&logoColor=white)](https://kanupriya-prachande.blogspot.com/)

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

<table width="100%">
<tr>
<td align="center">

<br/>


<br/>

<p>I believe a great software engineer understands the <b>whole picture</b>, from writing clean code, to training models, to deploying them on the cloud.<br/>That's the journey I'm on: combining <b>AI/ML + Software Engineering + Cloud + DevOps</b> to build things that actually matter.</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Georgia&weight=600&size=24&duration=1500&pause=3000&color=E2E8F0&center=true&vCenter=true&width=700&height=45&lines=Don%27t+be+a+know-it-all%3B+be+a+learn-it-all." />
  <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=600&size=24&duration=1500&pause=3000&color=0F172A&center=true&vCenter=true&width=700&height=45&lines=Don%27t+be+a+know-it-all%3B+be+a+learn-it-all." alt="Don't be a know-it-all; be a learn-it-all." />
</picture>

<sub><b>SATYA NADELLA</b></sub>

<br/>

</td>
</tr>
</table>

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

[🔗 Live Demo](https://mcp-tool-agent-five.vercel.app/) · [💻 Source Code](https://github.com/KanupriyaPrachande/MCP-tool-agent-)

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

[🔗 Live Demo](https://trendcipher-0912.streamlit.app/) · [💻 Source Code](https://github.com/KanupriyaPrachande/trendcipher)

<br/>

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

**AI & Agent Tools**

<img src="https://img.shields.io/badge/CrewAI-1E293B?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1E293B?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/Google_ADK-1E293B?style=for-the-badge&logo=google&logoColor=4285F4" />
<img src="https://img.shields.io/badge/Gemini-1E293B?style=for-the-badge&logo=googlegemini&logoColor=8E75B2" />
<img src="https://img.shields.io/badge/LLaMA_3-1E293B?style=for-the-badge&logo=meta&logoColor=0467DF" />
<img src="https://img.shields.io/badge/MCP-1E293B?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/Qdrant-1E293B?style=for-the-badge&logo=qdrant&logoColor=DC244C" />

</div>

---

## 🎯 Currently
 
🔭 Building multi-agent AI systems that are secure and explainable<br/>
🌱 Exploring ML for cybersecurity and trustworthy AI<br/>
💼 Open to **internships & full-time roles (2027)**: software engineering, AI/ML, security<br/>
📫 Reach me at **kanupriyaprachande@gmail.com**
 

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E9D5FF,50:C7D2FE,100:BAE6FD&height=100&section=footer" width="100%" />

</div>
