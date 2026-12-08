# Irfan Ahmed

**Agentic AI Engineer · Senior Technical Project Manager**

Islamabad, Pakistan · irfan.pak@gmail.com · +92 300 9542170 · [linkedin.com/in/gurupak](https://www.linkedin.com/in/gurupak) · [github.com/gurupak](https://github.com/gurupak)

---

## Summary

Agentic AI engineer and technical project manager with 25+ years in software delivery, including 15+ years in automotive SaaS for US dealerships. I build agentic AI systems that run in production, not just in demos: autonomous agents, RAG pipelines and LLM integrations that sit inside real business workflows. I own both architecture and delivery, from requirement docs and services to enterprise API integrations and the Linux infrastructure they run on. I focus on what makes agents reliable: guardrails, observability and fallback paths. I'm currently building with the Model Context Protocol (MCP) and Claude Skills.

---

## Skills

- **Agentic AI:** OpenAI Agents SDK, LangGraph, CrewAI, Model Context Protocol (MCP), Claude Code Skills and Hooks, RAG, n8n, local models via Ollama
- **Backend:** Python, FastAPI, SQLModel, Pydantic, httpx, PostgreSQL, MySQL
- **Frontend:** Next.js 15/16 (App Router, Middleware), React, TypeScript, Tailwind CSS, shadcn/ui, Drizzle ORM, Better Auth, three.js
- **Infrastructure:** AWS EC2, Docker, nginx, Kubernetes, RabbitMQ, Linux server administration, GitHub Actions
- **Quality:** pytest, mypy (strict), Vitest, Playwright, spec-driven development
- **Delivery:** Project lifecycle management, requirements and RFPs, client negotiation, team leadership, ISO 9001 documentation

---

## Experience

### PROCARMA · Senior Project Manager & Agentic AI Engineer
*Automotive SaaS for US dealerships · United States · Jan 2011 – Present*

- Own the architecture and delivery of a multi-application platform serving US car dealerships, from requirement docs through build, integration and operations.
- Shipped **3 AI agents to production** for internal PROCARMA teams: a campaign agent that schedules and sets up broadcast campaigns, a customer agent that answers questions on customer and contract details, and an analytics agent for sales data analysis.
- Built them with the OpenAI Agents SDK, LangGraph, CrewAI and MCP, with guardrails that keep each agent in its domain and fallbacks for when a model is unavailable or wrong.
- Delivered and maintain **12+ Next.js applications in production**.
- Built a data pipeline that **replaced a recurring manual Excel reporting cycle**.
- Integrated dealer management systems (DMS) and payment gateways with the platform's services.
- Run the Linux infrastructure (AWS EC2, Docker, nginx), including full incident response when servers were compromised.
- Led backend development of the PROCARMA website and mobile app development on iOS and Android, plus a metaverse implementation on Vuzix smart glasses.

### EmergentSoft · Senior Project Manager
*Jul 2010 – Present*

- Manage all technical activities and the complete project lifecycle.
- Lead project negotiations with clients from first contact through delivery.

### Digital Prodigy · Project Manager
*Mar 2008 – May 2010*

- Negotiated projects and RFP details with clients.
- Managed the technical department to deliver projects within time, cost and scope across the software development lifecycle.

### Islamabad Software Factory · Project Manager
*Sep 2000 – Oct 2007*

- Headed the software development department: hiring, evaluation and team management.
- Worked directly with international clients, and supported business development with quotes and proposals.
- Implemented ISO 9001:2000 documentation, and led system analysis and design, project implementation and client training.

---

## Selected Projects

### Knowledge System of Record with MCP agent interface
*MCP · Node.js · Docker · Vercel*
- Set up a governed knowledge base that serves both people (a static site) and AI agents (an MCP server that answers with citations and declines when the record doesn't cover the question).
- Governance rules control who can approve and take down each document.

### Project Schedule (Gantt) App · PROCARMA
*Next.js App Router · TypeScript · Drizzle ORM · Better Auth · Postgres · Vitest · Playwright*
- Customer-facing Gantt chart with day/week/month zoom, virtualised timelines and route protection via Next.js Middleware.
- Built spec-first, with unit tests, end-to-end tests, accessibility linting and bundle-size checks.

### Mail-Lab: newsletter CLI · [github.com/gurupak/mail-lab-subscribers](https://github.com/gurupak/mail-lab-subscribers)
*Python · uv · Pydantic · httpx*
- Validates subscriber lists, checks each issue against six written email rules, and sends with limited concurrency.
- Idempotency keys stop duplicate sends on retry, retries cover only 500, 429 and timeouts, and a Claude Code hook blocks risky tool calls.

### AI Email Campaign Studio · [github.com/gurupak/email-marketing-studio](https://github.com/gurupak/email-marketing-studio)
*Claude Code Skills · Hooks · Resend*
- Claude Code workspace that plans and writes dealer email campaigns in a brand voice, with a personalisation skill per lead group.
- A send-guard hook blocks any email to real addresses.

### Lecture Transcriber
*Python · faster-whisper (GPU) · PySide6 · yt-dlp*
- Desktop app that downloads or records lectures and produces timed transcripts with local speech-to-text on GPU.

### Daily 3D Golf Game
*Next.js 16 · shadcn/ui · three.js · Web Workers*
- Browser game with a daily course, leaderboards, shareable rounds with generated social images, and a course editor.
- Terrain is generated in a Web Worker so the frame loop stays smooth.

---

## Education

- **EMS, Information Technology** · Preston University · 2006 – 2007
- **Bachelor of Computer Sciences** · NCCS · 1997 – 2000

---

## Certifications & Training

- PCAP: Programming Essentials in Python
- AI for Everyone
- FDE-102 Claude Architecture Certificate · Panaversity · *in progress* · [github.com/gurupak/FDE-102](https://github.com/gurupak/FDE-102)

**Languages:** English (Professional Working)
