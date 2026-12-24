<div align="center">

<h1>Ishant Bhoyar</h1>
<h3>Full-stack developer building applied-AI and offline-first software</h3>

<a href="https://linkedin.com/in/ishant-bhoyar-555413214"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://leetcode.com/u/Ishant_57/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
<a href="https://www.geeksforgeeks.org/profile/ishantbhoyar59"><img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" /></a>
<a href="https://ishantportfolio.vercel.app/Ishant_Bhoyar_Resume.pdf"><img src="https://img.shields.io/badge/Resume-1F3864?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume" /></a>
<a href="https://ishantportfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:ishantbhoyar59@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br/><br/>
<img src="https://komarev.com/ghpvc/?username=ISHANT57&color=00d9ff&style=flat-square&label=Profile+Views" alt="Profile views" />

</div>

## About

I like taking a problem from idea to a working product, from the database and API to the interface people actually use. Most of my work sits in three areas: applied AI (retrieval-augmented generation and agents), software that keeps working without a network, and tools that make a daily job easier.

- **Now:** Software Developer Intern at [GoQii](https://goqii.com/in-en) (since June 2026), building a multi-tenant real-time messaging platform, clinical consultation transcription (SOAP notes and prescriptions) and a hospital patient platform.
- **Studying:** Computer Science at Sitare University (with SRMU), Lucknow, on a full scholarship. Graduating May 2027.
- **Problem solving:** 365 solved on LeetCode and 125 on GeeksforGeeks.
- **Interested in:** RAG and agent systems, offline-first apps, and developer tooling.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.alarsio.com"><img src="assets/cards/alarsio.jpg" alt="Alarsio" width="100%" /></a>
      <br/><b><a href="https://github.com/alarsio-labs/alarsio-web">Alarsio</a></b> · <a href="https://www.alarsio.com">Live</a>
      <br/>Operations platform for small Indian contractors. Supervisors record work with no internet and it syncs later. I owned identity and access and workforce, and co-owned wage summaries, until I left the team in December 2026 (59 merged PRs). Piloted with two construction businesses since November 2026.
      <br/><sub>TypeScript · Expo · Next.js · Supabase</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/cards/goqii-bridge.jpg" alt="GOQII Bridge" width="100%" />
      <br/><b>GOQII Bridge</b> · private repository
      <br/>Multi-tenant real-time messaging platform I built solo during my GoQii internship (65 merged PRs, 83 test files). Tenant isolation in one Prisma extension with a build-failing coverage test, fail-closed ClamAV scanning, and scoped, rotatable API keys.
      <br/><sub>TypeScript · Express · Socket.IO · Prisma · PostgreSQL · React</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://goqii-transcriber-web.vercel.app/"><img src="assets/cards/goqii-transcriber.jpg" alt="Goqii Transcriber" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/Goqii-Transcriber-">Goqii Transcriber</a></b> · <a href="https://goqii-transcriber-web.vercel.app/">Live</a>
      <br/>Records a consultation with the patient's consent, transcribes it and drafts SOAP notes, prescriptions and a visit summary for the doctor to sign off. Runs on a durable PostgreSQL job queue.
      <br/><sub>TypeScript · React · Node.js · PostgreSQL · AI</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://carenexusweb-q5ijcqplh-ishant57s-projects.vercel.app/"><img src="assets/cards/carenexus.jpg" alt="CareNexus" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/CareNexus">CareNexus</a></b> · <a href="https://carenexusweb-q5ijcqplh-ishant57s-projects.vercel.app/">Live</a>
      <br/>Multi-tenant platform for hospitals and clinics with a tenant, area and clinic hierarchy (707 clinics), dashboards, PostgreSQL-to-MySQL sync workers and a nightly rule-based patient risk score.
      <br/><sub>React · Node.js · PostgreSQL · MySQL</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ISHANT57/agentic-rag-pdf-chatbot"><img src="assets/cards/agentic-rag.jpg" alt="Agentic RAG PDF Chatbot" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/agentic-rag-pdf-chatbot">Agentic RAG PDF Chatbot</a></b>
      <br/>Chat with any PDF and get cited answers using local models on a free Colab T4. Benchmarked: hybrid search plus a re-ranker lifted evidence recall@5 from 0.80 to 0.96 (0.95 correctness, 36 questions). The agent mode only matched it, at about 4x the latency.
      <br/><sub>Python · LangGraph · Ollama · FAISS · Gradio</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://campus-brain-inky.vercel.app/sitare"><img src="assets/cards/campusbrain.jpg" alt="CampusBrain" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/CampusBrain">CampusBrain</a></b> · <a href="https://campus-brain-inky.vercel.app/sitare">Live</a>
      <br/>Multi-tenant RAG platform: an institution uploads its documents and gets cited answers. Each organisation has its own Qdrant collection, with hybrid search and a re-ranker.
      <br/><sub>FastAPI · React · Qdrant · Gemini · hybrid search</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://campus-agent-six.vercel.app/"><img src="assets/cards/campusagent.jpg" alt="CampusAgent" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/CampusAgent">CampusAgent</a></b> · <a href="https://campus-agent-six.vercel.app/">Live</a>
      <br/>Tool-calling agent for campus questions. It picks its tools, uses CampusBrain as its knowledge service, cites sources and streams its reasoning live. It chose the right first tool in 12 of 12 evaluation goals I wrote.
      <br/><sub>FastAPI · React · LLM tool calling · SSE</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ISHANT57/Gitabot_NYD_2026"><img src="assets/cards/gitabot.jpg" alt="GitaBot" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/Gitabot_NYD_2026">GitaBot</a></b>
      <br/>Question answering over the Bhagavad Gita, Ramayana and Mahabharata, using semantic search and retrieval-augmented generation. Shows the matching source passages next to each answer.
      <br/><sub>Python · Flask · FAISS · Mistral embeddings · Groq / Gemini</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ISHANT57/MedAI"><img src="assets/cards/medai.jpg" alt="MedAI" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/MedAI">MedAI</a></b>
      <br/>Triage assistant that turns free-text symptoms into a SOAP note and a referral decision, and checks prescriptions for safety issues.
      <br/><sub>React · Express · PostgreSQL · Gemini</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://leetcode-tracking-system-phi.vercel.app/"><img src="assets/cards/leetcode.jpg" alt="LeetCode Progress Tracker" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/LEETCODE-TRACKER">LeetCode Progress Tracker</a></b> · <a href="https://leetcode-tracking-system-phi.vercel.app/">Live</a>
      <br/>Tracks a student cohort's LeetCode practice with a daily sync, leaderboards, topic scores and problem recommendations. Dashboard load dropped from about 30 s to 1.5 s after replacing N+1 queries with bulk fetches.
      <br/><sub>React · TypeScript · Express · PostgreSQL</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sitare-github-tracking-system.onrender.com/"><img src="assets/cards/gittracker.jpg" alt="GitHub Activity Tracker" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/sitare-github-tracker">GitHub Activity Tracker</a></b> · <a href="https://sitare-github-tracking-system.onrender.com/">Live</a>
      <br/>Dashboard of student GitHub activity (commits, streaks, most improved) built on the GitHub REST API, with a scheduled sync.
      <br/><sub>React · TypeScript · GitHub API · Chart.js</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ISHANT57/kubernetes-workload-analyzer"><img src="assets/cards/k8s-analyzer.jpg" alt="Kubernetes Workload Analyzer" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/kubernetes-workload-analyzer">Kubernetes Workload Analyzer</a></b>
      <br/>Read-only analyzer that turns Prometheus and kube-state-metrics data into evidence-based findings: crash loops, OOM kills and over-provisioned workloads, ranked with confidence tiers. Built and tested on local kind clusters.
      <br/><sub>Go · React · Prometheus · Kubernetes</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ISHANT57/shipyard"><img src="assets/cards/shipyard.jpg" alt="Shipyard" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/shipyard">Shipyard</a></b>
      <br/>Local-first automation platform. It detects a repository's project type and runs lint, test, security and build stages in isolated containers, then reports whether it passed and why.
      <br/><sub>Go · Docker</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://zara-interpreter-ide-zbaf.onrender.com/"><img src="assets/cards/zara.jpg" alt="ZARA Interpreter" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/ZARA-Interpreter-Engine">ZARA Interpreter</a></b> · <a href="https://github.com/ISHANT57/Zara-Interpreter-IDE">Web IDE</a> · <a href="https://zara-interpreter-ide-zbaf.onrender.com/">Live</a>
      <br/>Tree-walking interpreter for ZARA, a small scripting language (tokenizer, recursive-descent parser, AST), plus a browser IDE that runs it.
      <br/><sub>Java · Spring Boot · React · TypeScript</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/cards/contest-arena.jpg" alt="Contest Arena" width="100%" />
      <br/><b>Contest Arena</b> · private repository
      <br/>Self-hosted DSA contest platform in the style of Codeforces. Submissions run in isolated Docker sandboxes against hidden tests, with a live leaderboard and 42 graph problems.
      <br/><sub>Go · PostgreSQL · React · Docker</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/cards/cps.jpg" alt="CPS Mock Exam" width="100%" />
      <br/><b>CPS Mock Exam</b> · private repository
      <br/>Practice exam platform for the CPS course (Git, Docker, shell, testing and CI). Besides questions it has hands-on labs that run real Git and Docker commands and check the result.
      <br/><sub>Python · JavaScript · Git · Docker</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/cards/aqi.jpg" alt="AQI Analysis Platform" width="100%" />
      <br/><b>AQI Analysis Platform</b> · private repository
      <br/>Real-time air-quality monitoring with historical trends, interactive maps and city-by-city comparison.
      <br/><sub>Python · Flask · Pandas · Chart.js</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://ishant57.github.io/learning-projects/"><img src="assets/cards/learning.jpg" alt="learning-projects" width="100%" /></a>
      <br/><b><a href="https://github.com/ISHANT57/learning-projects">learning-projects</a></b> · <a href="https://ishant57.github.io/learning-projects/">Live</a>
      <br/>Small projects for learning new tools, such as an inactivity alarm, an encrypted password manager extension and 3D device teardowns.
    </td>
  </tr>
</table>

## Learning and practice

- [**eurosat-label-efficiency**](https://github.com/ISHANT57/eurosat-label-efficiency): land-use classification of EuroSAT satellite images with few labels, comparing a CNN trained from scratch, a pretrained CNN and a ViT.
- [**NeetCodeSubmissions**](https://github.com/ISHANT57/NeetCodeSubmissions) and [**CodewithMik-solutions-**](https://github.com/ISHANT57/CodewithMik-solutions-): DSA practice in Python.
- [**Machine-Learning-**](https://github.com/ISHANT57/Machine-Learning-): notebooks from a machine-learning course playlist.
- [**myers-diff-algorithm**](https://github.com/ISHANT57/myers-diff-algorithm): an implementation of the Myers diff algorithm.

Everything else is in my [repositories](https://github.com/ISHANT57?tab=repositories) and on my [portfolio](https://ishantportfolio.vercel.app).

## Skills

<table>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=py,ts,js,go,java,cpp&perline=6" alt="Python, TypeScript, JavaScript, Go, Java, C++" /><br/><sub>Also: SQL</sub></td>
  </tr>
  <tr>
    <td><b>Web &amp; mobile</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,express,fastapi,flask,graphql,tailwind,vite&perline=9" alt="React, Next.js, Node.js, Express, FastAPI, Flask, GraphQL, Tailwind CSS, Vite" /><br/><sub>Also: React Native (Expo)</sub></td>
  </tr>
  <tr>
    <td><b>Data &amp; AI</b></td>
    <td><img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,supabase&perline=5" alt="PostgreSQL, MySQL, MongoDB, Redis, Supabase" /><br/><sub>Also: Qdrant, FAISS, RAG with Mistral and Gemini, LangGraph, Ollama, agents, semantic search</sub></td>
  </tr>
  <tr>
    <td><b>Tooling</b></td>
    <td><img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,kubernetes,prometheus,vercel&perline=7" alt="Git, GitHub, GitHub Actions, Docker, Kubernetes, Prometheus, Vercel" /><br/><sub>Also: Render, pnpm, Turborepo</sub></td>
  </tr>
</table>

## 📊 GitHub Analytics

<div align="center">

<table>
  <tr>
    <td valign="middle">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=ISHANT57&show_icons=true&hide_border=true&bg_color=0d1117&title_color=a855f7&icon_color=a855f7&text_color=ffffff&ring_color=a855f7" />
  <img src="https://github-stats-extended.vercel.app/api?username=ISHANT57&show_icons=true&hide_border=true&bg_color=ffffff&title_color=7c3aed&icon_color=7c3aed&text_color=1f2328&ring_color=7c3aed" alt="GitHub stats" width="420" />
</picture>
    </td>
    <td valign="middle">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=ISHANT57&layout=compact&hide_border=true&langs_count=8&bg_color=0d1117&title_color=a855f7&text_color=ffffff" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=ISHANT57&layout=compact&hide_border=true&langs_count=8&bg_color=ffffff&title_color=7c3aed&text_color=1f2328" alt="Most used languages" width="340" />
</picture>
    </td>
  </tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=ISHANT57&hide_border=true&background=0d1117&stroke=c9d1d9&ring=a855f7&fire=a855f7&currStreakNum=c084fc&sideNums=60a5fa&currStreakLabel=a855f7&sideLabels=60a5fa&dates=2dd4bf" />
  <img src="https://streak-stats.demolab.com/?user=ISHANT57&hide_border=true&background=ffffff&stroke=57606a&ring=7c3aed&fire=7c3aed&currStreakNum=7c3aed&sideNums=2563eb&currStreakLabel=7c3aed&sideLabels=2563eb&dates=0f766e" alt="GitHub streak" width="720" />
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ISHANT57&theme=tokyonight" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ISHANT57&theme=default" alt="GitHub activity summary" width="700" />
</picture>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./images/github-contribution-grid-snake.svg" />
  <img src="./images/github-contribution-grid-snake.svg" alt="Contribution snake" width="100%" />
</picture>

</div>

## Get in touch

The best way to reach me is on [LinkedIn](https://linkedin.com/in/ishant-bhoyar-555413214) or by [email](mailto:ishantbhoyar59@gmail.com).
