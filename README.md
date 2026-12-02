### Hi, I'm Thomás 👋

Software engineer at [Globoplay](https://globoplay.globo.com/), with a degree in Computer Engineering from [CEFET-MG](https://www.cefetmg.br/).
I'm currently going deep on **AI engineering**: multi-agent systems, evals, and the infrastructure that makes LLM apps reliable in production.

### 🤖 What I'm building

| Project | What it is |
|---|---|
| [**Chronicle**](https://github.com/thteixeirap/chronicle) | Event-sourced multi-agent orchestrator. A Planner, Researcher, Coder and Reviewer work only through events, so every thought, tool call and LLM response is recorded. You can replay a run without calling the LLM, fork it with another model or prompt, and debug it with time travel. Built with CQRS, transactional outbox, NATS JetStream, Temporal sagas, MCP and OpenTelemetry. |
| [**Magistrate**](https://github.com/thteixeirap/magistrate) | Eval and regression CI for AI agents. Every PR that changes a prompt, tool or model runs an eval suite and gets a comment with the quality, cost and latency diff: versioned datasets, LLM-as-judge with rubrics, and paired bootstrap confidence intervals for the verdict. It is Chronicle's eval engine. |

```mermaid
flowchart LR
  PR[Pull request<br/>prompt · tool · model] --> M[Magistrate<br/>eval CI]
  M -- runs cases --> C[Chronicle<br/>multi-agent runtime]
  C -- events + traces --> M
  M --> V[PR comment<br/>quality · cost · latency]
```

Both are spec-driven ([OpenSpec](https://github.com/Fission-AI/OpenSpec)), with every architecture decision written down as an ADR.

### 🧰 Stack

**AI engineering**

![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![LLM-as-judge](https://img.shields.io/badge/Evals-LLM--as--judge-6E40C9?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)

**Backend & infra**

![Python](https://img.shields.io/badge/Python_3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![NATS](https://img.shields.io/badge/NATS_JetStream-27AAE1?style=flat-square&logo=natsdotio&logoColor=white)
![Temporal](https://img.shields.io/badge/Temporal-000000?style=flat-square&logo=temporal&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**At Globoplay**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Apollo Federation](https://img.shields.io/badge/Apollo_Federation-311C87?style=flat-square&logo=apollographql&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

I work on the backend behind Globoplay's web and product experience: Node.js/TypeScript APIs and GraphQL subgraphs in an Apollo Federation, Redis caching, and the admin tools the editorial team uses to manage content. I also work on our AI-assisted development workflow: coding agents, spec-driven changes and automated MR review.

### 📚 Currently learning

- Agent evaluation: dataset design, judge calibration, and statistics for comparing runs
- Durable execution for agents (Temporal) and event sourcing as an audit log for LLM calls
- MCP servers and tool governance

### 📫 Contact

<a href="https://www.linkedin.com/in/thomas-teixeira-dev/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:thteixeirap@gmail.com"><img src="https://img.shields.io/badge/Gmail-333333?style=for-the-badge&logo=gmail&logoColor=white"/></a>
