# Hi, I'm Altamash Ahmad 👋

### Full-stack software engineer focused on API security

[![Portfolio](https://img.shields.io/badge/Portfolio-059669?style=for-the-badge&logo=vercel&logoColor=white)](https://altamashportfolio-inky.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/altamash9648/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/altamash_96/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:altamashahmadajaz2@gmail.com)

I build production web apps and APIs with Node.js, NestJS, TypeScript and PostgreSQL. My focus is application security: broken access control, authentication flaws, race conditions and missing rate limits. I prove every fix with an exploit test.

- 💼 **Now:** Full Stack Software Developer at **Zylo** (formerly Kimbo), Abu Dhabi, since Sep 2025. I co-architected the customer and operations ERP (NestJS, PostgreSQL, Prisma), using row locking and 15-minute reservations to prevent double bookings.
- 🧠 **Before:** **Ekai** (Jun 2024 – Aug 2025), a Slack-native enterprise AI assistant with OAuth 2.0 and JWT authentication. **Quvor** (Jul 2023 – Mar 2024), React commerce pages for a European product team.
- 🤖 **Also:** AI model evaluation on contract for Mercor, Outlier AI and Alignerr.
- 🎓 B.Tech in Electrical Engineering, Jamia Millia Islamia (GPA 8.71/10). 235+ LeetCode problems solved.
- 📍 Abu Dhabi, UAE. Open to US relocation and remote roles.

---

### 🛡️ Featured projects

#### [API Security Lab](https://github.com/AltamashAhmad/api-security-lab)
A booking API with five flaws from the OWASP API Security Top 10, an attack script that proves each one, and the fix that blocks it. Plain Node.js with no dependencies; 26 tests and CI on Node 22 and 24.
- Reading another user's booking: HTTP 200 before the fix, 404 after. Forged `alg: none` and expired JWTs: 200 before, 401 after.
- 20 parallel requests for one slot created 20 bookings before the fix and 1 after.
- A failed-login limit blocks 25 of 30 password guesses with HTTP 429.

#### [One Point Interview AI](https://github.com/AltamashAhmad/one-point-interview-ai)
An AI mock-interview platform (React 19, Express 5, Firebase) using Groq, Gemini and OpenRouter, with failover on HTTP 429 before the first streamed token.
- Security: Firebase Auth and App Check, Firestore rules, Helmet, CORS, per-user rate limiting and prompt-injection defenses; 166 backend tests.
- A bank of 8,177 company-tagged questions (1,864 unique problems from 464 companies) with a rule-based evaluation scorecard.

#### [Rate-Limited Analytics API](https://github.com/AltamashAhmad/Rate_Limiter_for_API_Service)
An Express and Redis API with per-user limits per minute and per hour for Free, Standard and Premium tiers, plus hashtag extraction and sentiment analysis.

#### [Property Listing System](https://github.com/AltamashAhmad/Property-Listing-System)
A REST API in Node.js and TypeScript with MongoDB, Redis caching and JWT authentication: property search with filters, favourites, and recommendations between users.

#### [Drone Survey Management System](https://github.com/AltamashAhmad/Drone-Survey-Management-System)
A React and Material UI dashboard with a Node.js, Express and PostgreSQL backend: mission planning (grid, crosshatch and perimeter patterns), fleet management and live mission tracking over Socket.io.

---

### 🛠️ Tools I use

| Area | Tools |
| :--- | :--- |
| **Security** | OWASP API Security Top 10, OWASP ZAP, JWT and OAuth 2.0 hardening, rate limiting, prompt-injection defenses |
| **Backend** | Node.js, Express, NestJS, TypeScript, Python, PostgreSQL, Prisma, Redis, MongoDB, Firebase |
| **Frontend** | React, Next.js, Tailwind CSS |
| **Testing and delivery** | node:test, Jest, Supertest, Postman, Docker, GitHub Actions, AWS |
| **AI** | LLM apps across Groq, Gemini and OpenRouter; rubric-based evaluation of model output |

---

📫 The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/altamash9648/) or [email](mailto:altamashahmadajaz2@gmail.com).
