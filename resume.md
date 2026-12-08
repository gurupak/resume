# Irfan Ahmed

**Agentic AI Engineer**

Islamabad, Pakistan · irfan.pak@gmail.com · +92 300 9542170 · [linkedin.com/in/gurupak](https://www.linkedin.com/in/gurupak) · [github.com/gurupak](https://github.com/gurupak)

---

## Summary

Agentic AI engineer who ships AI agents into real business workflows, with the guardrails, grounding evals and fallback paths that make them safe to run. Backed by 25+ years of software delivery and project leadership, 15+ of them building automotive SaaS for US dealerships, owning everything from requirements and enterprise API integrations to the Linux infrastructure underneath. Currently building MCP apps and Claude Skills.

---

## Skills

- **Agentic AI:** OpenAI Agents SDK, LangGraph, CrewAI, Model Context Protocol (MCP), Claude Code Skills and Hooks, RAG (Qdrant), guardrails, grounding evals, n8n, local models via Ollama
- **Backend:** Python, FastAPI, SQLModel, Pydantic, httpx, PostgreSQL, MySQL
- **Frontend:** Next.js 15/16 (App Router, Middleware), React, TypeScript, Tailwind CSS, shadcn/ui, Drizzle ORM, Better Auth, three.js
- **Infrastructure:** AWS EC2, Docker, nginx, Kubernetes, RabbitMQ, Linux server administration, GitHub Actions
- **Quality:** pytest, mypy (strict), Vitest, Playwright, spec-driven development
- **Delivery:** Project lifecycle management, stakeholder management, requirements and RFPs, client negotiation, team leadership, ISO 9001

---

## Experience

### EmergentSoft / PROCARMA · Senior Project Manager & Agentic AI Engineer
*Automotive SaaS for US dealerships · Islamabad, Pakistan / United States · Jul 2010 – Present*

*Joined EmergentSoft in 2010 with PROCARMA as its client. The two now operate as one company: EmergentSoft locally, PROCARMA in the US.*

- Built **Broadcast AI**, an agent that schedules and sets up broadcast campaigns. It's **used daily by a 3-person team** and saves **1–2 days of manual setup** per campaign.
- Shipped a second agent for customer and contract lookups. A third, for sales data analysis, is **in development as an MCP app**.
- Build agents with the OpenAI Agents SDK, LangGraph, CrewAI and MCP, with guardrails that keep each one in its domain and fallbacks for when a model is unavailable or wrong.
- Lead a **team of 15** and own the architecture and delivery of a multi-application platform serving **500+ US car dealerships**, with **12+ Next.js applications in production**.
- Built a data pipeline that **replaced a recurring manual Excel reporting cycle**, and integrated dealer management systems (DMS) and payment gateways.
- Run the Linux infrastructure (AWS EC2, Docker, nginx), including full incident response when servers were compromised.
- Led backend development of the website, iOS and Android apps, and a metaverse implementation on Vuzix smart glasses.

### Digital Prodigy · Project Manager
*Mar 2008 – May 2010*

- Managed the technical department to deliver client projects within time, cost and scope, and handled RFPs and negotiations.

### Career break · Professional development
*Oct 2007 – Feb 2008*

### Islamabad Software Factory · Project Manager
*Sep 2000 – Oct 2007*

- Headed the software development department: hiring, team management and delivery for international clients.
- Implemented ISO 9001:2000 documentation, and led system analysis, design and client training.

---

## Selected Projects

### Galaxy View: 3D astronomy explorer with an AI guide · [github.com/gurupak/galaxy-view](https://github.com/gurupak/galaxy-view)
*Next.js 16 · React Three Fiber · FastAPI · SQLModel · OpenAI Agents SDK · Better Auth · Neon Postgres*
- **Nova**, an AI guide built on the OpenAI Agents SDK, answers questions and flies the camera, changes time speed and resets the view through 4 validated tools.
- Layered guardrails: rate limits, prompt-injection checks, PII redaction, a topic classifier, capped tool calls and grounding evals against NASA facts. A failed answer is regenerated once, then replaced with an honest "I'd rather not guess".
- True-scale explorer with 29,811 stars and ~3,200 small bodies placed from NASA/JPL data, plus lessons with server-side grading and live progress over SSE.

### Knowledge System of Record with MCP agent interface
*MCP · Node.js · Docker · Vercel*
- Governed knowledge base served to people as a site and to AI agents as an MCP server that answers with citations and declines when the record doesn't cover the question.

### Email automation with Claude Code · [email-marketing-studio](https://github.com/gurupak/email-marketing-studio) · [mail-lab-subscribers](https://github.com/gurupak/mail-lab-subscribers)
*Claude Code Skills and Hooks · Python · Pydantic · httpx*
- Claude Code studio that writes dealer campaigns in a brand voice, with a personalisation skill per lead group and a send-guard hook that blocks emails to real addresses.
- Companion Python CLI that validates subscribers, checks issues against written rules, and sends with idempotency keys and selective retries so nothing goes out twice.

### Project Schedule (Gantt) App · PROCARMA
*Next.js App Router · TypeScript · Drizzle ORM · Better Auth · Vitest · Playwright*
- Customer-facing Gantt chart with zoomable, virtualised timelines and route protection via Next.js Middleware, built spec-first with unit and end-to-end tests.

### Daily 3D Golf Game
*Next.js 16 · shadcn/ui · three.js · Web Workers*
- Browser game with a daily course, leaderboards, shareable rounds with generated social images, and a course editor. Terrain is built in a Web Worker to keep the frame loop smooth.

---

## Education

- **EMS, Information Technology** · Preston University · 2006 – 2007
- **Bachelor of Computer Science (BCS)** · NCCS · 1997 – 2000

---

## Certifications

- PCAP: Programming Essentials in Python
- AI for Everyone

**Languages:** English (Professional Working), Urdu (Native)

*Ongoing coursework: Claude Architecture (FDE-102), [github.com/gurupak/FDE-102](https://github.com/gurupak/FDE-102)*
