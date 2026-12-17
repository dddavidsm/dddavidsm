<h1 align="center">David Sánchez</h1>
<p align="center"><strong>Full-Stack Developer · Engineering Software · Automation · Applied AI</strong></p>
<p align="center">Barcelona, Spain</p>
<p align="center">
  <a href="https://dddavidsm.github.io/dddavidsm/"><img src="https://img.shields.io/badge/Explore_my_portfolio-181717?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio"></a>
</p>

## About me

I build software that turns complex technical workflows into practical, reliable digital tools. My work spans web applications, process automation, engineering software and applied artificial intelligence.

- **Full-stack development:** from interfaces and APIs to databases and deployment.
- **Engineering software:** digital workflows, technical data collection and automated deliverables.
- **Automation:** replacing repetitive manual processes with maintainable software.
- **Applied AI:** exploring intelligent assistants, speech recognition and local-first solutions.

## Technologies & tools

**Languages & frontend**

[![Languages and frontend](https://skillicons.dev/icons?i=ts,js,py,php,java,html,css,react,nextjs,vue&perline=10)](https://skillicons.dev)

**Backend & data**

[![Backend and data](https://skillicons.dev/icons?i=nodejs,laravel,mysql,postgres,mongodb,supabase&perline=10)](https://skillicons.dev)

**Infrastructure & development**

[![Infrastructure and development](https://skillicons.dev/icons?i=git,github,gitlab,docker,nginx,vercel,cloudflare,vscode&perline=10)](https://skillicons.dev)

**AI & developer tooling**

![OpenAI](https://img.shields.io/badge/OpenAI-171717?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)

## Selected public work

| Project | Focus |
| --- | --- |
| [Personal portfolio](https://dddavidsm.github.io/dddavidsm/) | Professional profile and selected work |
| [Web app template](https://github.com/dddavidsm/web-app-template) | Web application development |
| [E-commerce dashboard](https://github.com/dddavidsm/ra9-dashboard-ecommerce) | Dashboard development |
| [Badia Padel Tour](https://github.com/dddavidsm/badiapadeltour-frontend-react) | React frontend development |

Professional projects involving proprietary software are not published as source code here.

## What I'm exploring

Local-first AI, intelligent document workflows, voice-driven interfaces and scalable tools for engineering teams.

---

<p align="center"><a href="https://dddavidsm.github.io/dddavidsm/">Portfolio</a> · <a href="https://github.com/dddavidsm?tab=repositories">Repositories</a></p>

<details>
<summary>Portfolio repository — technical documentation</summary>

### David Sánchez — Full-Stack Developer Portfolio

A production-oriented personal portfolio built as a software project rather than a single landing page.

#### Stack

- Next.js 16 App Router
- React 19
- TypeScript (`strict: true`)
- CSS design tokens and component-level layout classes
- Zod content validation
- Playwright + axe-core
- Lighthouse CI
- GitHub Actions
- Vercel-ready deployment

#### Information architecture

- `/` — editorial home
- `/work` — selected work index
- `/work/[slug]` — five evidence-based case studies
- `/about` — concise professional profile
- `/resume` — print-friendly resume
- custom 404, sitemap, robots, manifest and dynamic Open Graph images

#### Content model

Project copy lives in `lib/projects.ts` and is validated during build. Case studies are generated from structured records rather than duplicated page implementations.

#### Development

```bash
npm install
npm run dev
```

Quality checks:

```bash
npm run format:check
npm run lint
npm run typecheck
npm run validate:content
npm run build
npm run test:e2e
```

#### Design principles

The visual language is **Editorial Engineering**: large typography, restrained technical labels, warm neutral surfaces, project-specific accents and programmatic technical artwork. No terminal gimmicks, skill percentages or dashboard-style card grids.

#### Privacy

Private repositories were used only as evidence sources. No secrets, private endpoints, credentials or private source code are published here. Public source links are shown only when the underlying repository is public.

#### Deployment

Set `NEXT_PUBLIC_SITE_URL` to the canonical production URL on Vercel. The application contains no runtime database or external CMS dependency.


</details>
