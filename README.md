<img src="assets/header.svg" width="100%" alt="Ananya Singh, seen through a camera viewfinder: a shutter opens on sunrise, star trails and a city at night">

Final-year Computer Engineering student at Thapar Institute (TIET), graduating in 2027. I like building systems and understanding how they work underneath, so right now I'm going deep into **backend engineering and system design**.

I'm also curious about where tech is heading. I know the basics of **ML, deep learning and NLP**, and I'm exploring **RAG and LLM-based apps** by building with them. New stack or new problem, I'm happy to learn it and adapt. When I'm not coding, I'm usually behind a camera. 📷

Previously a **Data Engineering Intern at Axis Bank** (Business Intelligence Unit, May–July 2026), where I built a data table governance framework in PySpark and SQL that validates schema, partition, storage and data-quality metadata and raises severity-based alerts.

**Looking for:** SDE internships, especially backend roles with a touch of AI

[LinkedIn](https://www.linkedin.com/in/ananya-singh-441973283/) · [LeetCode](https://leetcode.com/u/ElliteCoder_1110/) (280+ solved, C++) · [ananya8664@gmail.com](mailto:ananya8664@gmail.com)

## 🎞️ Contact sheet: my projects

Click a frame to open the repo.

<p align="center">
<a href="https://github.com/cakecheese1005/MeterVision"><img src="assets/metervision.svg" width="49%" alt="MeterVision: AI-assisted electricity meter reading"></a>
<a href="https://github.com/cakecheese1005/ReachInBox-Outbox-labs"><img src="assets/reachinbox.svg" width="49%" alt="ReachInbox: email scheduler that survives crashes"></a>
<a href="https://github.com/cakecheese1005/ucs503p-202526odd-teamkhabu"><img src="assets/rideshare.svg" width="49%" alt="RideShare: shared rides that cannot be overbooked"></a>
<a href="https://github.com/cakecheese1005/expense-reimbursement-system"><img src="assets/expense.svg" width="49%" alt="Expense System: approvals with a tamper-resistant trail"></a>
<a href="https://github.com/cakecheese1005/sentinelRag"><img src="assets/sentinelrag.svg" width="49%" alt="SentinelRAG: document Q&A with access control, in progress"></a>
</p>

## 🔍 Zooming in

### ⚡ [MeterVision](https://github.com/cakecheese1005/MeterVision)
AI-assisted electricity meter reading for PSPCL, Punjab's state power utility. Officers capture readings in an app that works offline, and suspicious ones go to human review.

- Safe retries: each reading carries a client-generated ID, so syncing twice never creates a duplicate
- The AI only suggests a reading; an officer confirms it and a reviewer approves it
- **My part (team project):** backend APIs, database design, and connecting the ML model and frontends to the backend

`FastAPI` `PostgreSQL` `Supabase` `ONNX` `React` `Flutter`

### 📬 [ReachInbox Scheduler](https://github.com/cakecheese1005/ReachInBox-Outbox-labs)
Email scheduler built on delayed queue jobs instead of cron, with the API and worker running as separate processes.

- In a 1,000-email test with the worker killed mid-run, no email was sent twice; jobs lost from Redis are rebuilt from PostgreSQL
- Atomic hourly rate limit per sender using Redis Lua; emails over the limit are rescheduled, not dropped

`TypeScript` `Express` `BullMQ` `Redis` `PostgreSQL` `Prisma` `React` `Docker`

### 🚗 [Campus RideShare](https://github.com/cakecheese1005/ucs503p-202526odd-teamkhabu)
Ride-sharing for Thapar students, to replace messy WhatsApp cab groups. Team project.

- Rides can't be overbooked: joins lock the row with `SELECT … FOR UPDATE`, and a test races more users than there are seats
- Rotating refresh tokens, stored only as hashes
- Ride recommendations based on route, time, free seats and how closely riders are connected

`Node.js` `Express` `PostgreSQL` `JWT` `Python` `Flask`

### 💸 [Expense Reimbursement System](https://github.com/cakecheese1005/expense-reimbursement-system)
Employees submit expense reports; approvers approve, reject and mark them paid.

- Nobody can approve their own report, and the server enforces it
- Append-only audit trail, protected by database triggers

`React` `Node.js` `Express` `PostgreSQL` `Zod`

### 🔐 [SentinelRAG](https://github.com/cakecheese1005/sentinelRag) *(in progress)*
Document Q&A backend designed so users only get answers from files they're allowed to read, with every quote checked against its source.

`FastAPI` `ChromaDB` `Gemini` `SQLite`

## 🎒 In the bag: tech stack

| | |
|---|---|
| **Languages** | C++, Python, JavaScript, TypeScript, SQL |
| **Backend** | FastAPI, Node.js, Express, REST APIs, JWT, OAuth 2.0 |
| **Data** | PostgreSQL, MySQL, Redis, PySpark |
| **Queues** | BullMQ, Celery |
| **AI** | LLM integration, RAG, ChromaDB, ML/DL/NLP basics |
| **Frontend** | React, Streamlit |
| **Tools** | Docker, Git, Postman |

## 🧪 In the darkroom: currently learning

Backend in depth, system design, RAG, NLP, Go and React

<!--
## 📷 Shot by me
Put 3 of your own photos in assets/photos/, then delete the arrow lines around this block.

<p align="center">
<img src="assets/photos/1.jpg" width="32%" alt="Describe photo 1">
<img src="assets/photos/2.jpg" width="32%" alt="Describe photo 2">
<img src="assets/photos/3.jpg" width="32%" alt="Describe photo 3">
</p>
-->
