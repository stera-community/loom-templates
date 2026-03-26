# Loom Templates

[![Built with Stera Loom](https://img.shields.io/badge/Built%20with-Stera%20Loom-7c3aed?style=for-the-badge)](https://github.com/stera-ai/loom)

Ready-to-use starter templates for [Stera Loom](https://github.com/stera-ai/loom). Each template is a working project that you can customize with Loom — describe your modifications and Loom builds on top.

## How to Use

1. Open Stera Loom
2. Browse templates (or describe what you want)
3. Tell Loom: *"Start from the nextjs-dashboard template but add user authentication and a billing page"*
4. Loom reads the template, plans modifications, and builds your custom version
5. Deploy to GitHub with one click

## Templates

### Web

| Template | Stack | Description |
|---|---|---|
| [nextjs-saas-starter](templates/nextjs-saas-starter/) | Next.js, Tailwind, Prisma | SaaS boilerplate with auth, dashboard, and API routes |
| [react-landing-page](templates/react-landing-page/) | React, Vite, Tailwind | Modern landing page with sections, CTA, and responsive design |
| [fastapi-fullstack](templates/fastapi-fullstack/) | FastAPI, React, PostgreSQL | Full-stack app with API backend and React frontend |

### API & Backend

| Template | Stack | Description |
|---|---|---|
| [express-api](templates/express-api/) | Express, TypeScript, Prisma | REST API with auth, validation, and database |
| [fastapi-microservice](templates/fastapi-microservice/) | FastAPI, SQLAlchemy, Docker | Microservice with health checks, OpenAPI docs, and Docker |
| [go-cli-tool](templates/go-cli-tool/) | Go, Cobra | CLI tool scaffold with commands, flags, and config |

### Automation

| Template | Stack | Description |
|---|---|---|
| [github-bot](templates/github-bot/) | Node.js, Probot | GitHub bot that responds to issues, PRs, and webhooks |
| [discord-bot](templates/discord-bot/) | Python, discord.py | Discord bot with slash commands and event handlers |
| [cron-pipeline](templates/cron-pipeline/) | Python, APScheduler | Scheduled data pipeline with retry and logging |

### AI & Data

| Template | Stack | Description |
|---|---|---|
| [ai-chat-app](templates/ai-chat-app/) | Next.js, OpenAI SDK | Chat interface with streaming, history, and system prompts |
| [data-dashboard](templates/data-dashboard/) | Streamlit, Pandas | Interactive data visualization dashboard |

---

## Contributing a Template

1. Build a project with Stera Loom that could be a good starting point for others
2. Open an issue describing the template
3. We'll review and add it

### Template Requirements

- Must be a working, runnable project
- Clear README with setup instructions
- Must include `loom.json` manifest
- Keep dependencies minimal — templates should be easy to extend
- Include a `CUSTOMIZE.md` describing what parts to modify

---

*Templates are maintained by the [Stera](https://stera.se) community.*
