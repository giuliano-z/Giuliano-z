# Hey, I'm Giuliano

**Software Developer · Management systems and automations in real use · Founder of Zelwex**
Córdoba, Argentina · Software Engineering student @ Universidad Empresarial Siglo 21

---

> I built a system nobody used. Then I understood why — and that taught me more than any tutorial.

Since July 2025 I develop and operate a Django ERP for my family's health food store in Almafuerte, Córdoba. It handles inventory with FIFO batch tracking, wholesale purchasing, recipe costing, analytics and reporting. In production and daily use since December 2025.

The system worked from day one. It just wasn't being used — recording a sale took too long, so sales never got logged. More business logic wouldn't have fixed that. I built a barcode-scanner POS instead, and that's when it started running for real.

A correct system nobody uses is a system that failed.

What operating it taught me weighs as much as building it: 500+ automated tests, zero-downtime CI/CD, backups with tested restores, a postmortem for every incident and an inventoried tech debt. In October 2026 I handled a security incident at the hosting provider (environment variables exposed): backup, access audit and full credential rotation, with no service interruption. The code is private (real business data); 393 versions shipped in 16 months.

### Zelwex

Since October 2026 I run [Zelwex](https://zelwex.com), a venture with friends that gives a brand and backing to the projects that come up between us. Its first product is **Doki**, a WhatsApp appointment assistant for medical practices, built with Manuel Lana: it answers at any hour, understands text and voice notes, books with the right professional and confirms the appointment. In trial with its first clinic. `n8n` `WhatsApp Cloud API` `Gemini` `Google Calendar` `PostgreSQL` `Railway`

### About me

- Non-linear path: Electromechanical Technician, then three years of Medicine, then software. Left me with a habit worth keeping — diagnose before acting, assume nothing.
- Currently in my 3rd year of Software Engineering (8.22/10 GPA, merit scholarship). Intermediate degree in December 2026.
- Most of what I know I learned by shipping it: Docker, CI/CD, PostgreSQL tuning and automated testing all came from a system with real users and real consequences.
- I use AI (Claude Code) daily as a copilot: I review, test and measure what it generates before it reaches production.
- Interested in backend architecture, database optimization and applied security.
- Looking for my first role on an engineering team where I can learn from more experienced developers. Zelwex is part-time.

### Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

### Public projects

**⚽ [horizonte-de-gol](https://github.com/giuliano-z/horizonte-de-gol)** — Football prediction engine · [live site](https://web-production-3faf86b5.up.railway.app)
Layered model (Elo, Dixon-Coles, calibrated contextual factors) plus a vectorised Monte Carlo that plays a 48-team World Cup 100,000 times in ~1.5 s. Every layer is backtested out of sample: frozen before the 2026 World Cup, it had the real final as the most likely one. Clean architecture, `mypy --strict`, ~600 tests with Hypothesis, and a server-rendered site with no JavaScript and a strict CSP.
`Python` `NumPy` `SciPy` `FastAPI` `Hypothesis` `Docker`

**🔐 [stegomail](https://github.com/giuliano-z/stegomail)** — Private email messaging
Diffie-Hellman key exchange, AES-256-CBC encryption and LSB steganography over PNG images
`Python` `cryptography` `Pillow`

**✈️ [AerolineasPC21](https://github.com/giuliano-z/AerolineasPC21)** — Flight and booking system
Graph routing with Dijkstra, AVL trees for O(log n) bookings, balanced seat allocation
`Java` `Maven` `JUnit`

### Contact

[LinkedIn](https://www.linkedin.com/in/giulianozulatto/) · giulianodanielzulatto@gmail.com

Open to backend roles and technical collaborations.
