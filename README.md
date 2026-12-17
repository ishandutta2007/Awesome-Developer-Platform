# Awesome-Developer-Platform

## Top Developer Platform Ecosystem



**Curated List of SaaS/Cloud Products & Open-Source GitHub Projects**  

*Focused on Internal Developer Platforms (IDPs), Git Forges & CI/CD, Self-Hosted PaaS, Backend-as-a-Service (BaaS), Serverless Runtimes & API Workspaces*  

**Last updated: December 2026**



This repository tracks notable **SaaS/cloud platforms** and **open-source projects** for **Developer Platforms**. These end-to-end ecosystems empower software engineers to host and review code, automate CI/CD pipelines, deploy full-stack web apps and serverless edge functions, provision databases and authentication, test APIs, and standardize service catalogs across organizations.



**Examples** include Intuit Developer Platform, GitHub, GitLab, Vercel, Twilio, Stripe Developers, Supabase, Firebase, Cloudflare Workers, and Postman (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, Internal Developer Portals (IDPs), Git forges, self-hosted Vercel/Heroku PaaS alternatives, open BaaS suites, edge runtimes, and Git-friendly API clients — ideal for platform engineers, full-stack developers, DevOps teams, and startup architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The broader Platform-as-a-Service (PaaS) and developer platform ecosystem is valued at roughly **$115B–$160B** (2025–2026), with Internal Developer Platforms (IDPs) alone accounting for **$7.3B–$10.4B** and growing at ~21%–24% CAGR. Market structure varies by layer: cloud PaaS is **heavily concentrated** among hyperscalers (AWS, Microsoft Azure, Google Cloud), whereas the IDP and developer tooling layer is **moderately fragmented** (the top five vendors hold under 40% share) due to open-source frameworks like Backstage and specialized SaaS point solutions.

## SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Firebase (Google Cloud)](https://google.com)** | End-to-end mobile and web application development platform providing Cloud Firestore, Authentication, Cloud Functions, Hosting, Crashlytics, and Remote Config. | ~$58.7B FY25 revenue ($70B+ run rate, Google Cloud segment) | Spark Plan: $0; Blaze Plan: Pay-as-you-go starting at ~$0.03 per 100K Firestore reads, ~$0.15/GiB storage, ~$0.15/GB hosting transfer | Spark (Free forever, no card): 50K reads/day, 20K writes/day, 20K deletes/day, 1 GiB Firestore, 50K Auth MAUs, 10 GB hosting, 360 MB/day transfer |
| **[Intuit Developer Platform](https://intuit.com)** | Comprehensive developer ecosystem providing REST APIs, SDKs, sandbox environments, OAuth 2.0 authentication, and an app marketplace for building integrations with QuickBooks and Intuit financial products. | $21.45B FY26 revenue (~$72B–$74B market cap) | Builder Tier: $0/mo; Paid tiers (e.g., Silver) start at ~$300/mo | Builder (Free forever, no card): Unlimited Core (write) API calls, up to 500,000 CorePlus (read) API calls/month, free sandbox companies |
| **[Stripe Developers](https://stripe.com)** | Industry-benchmark financial infrastructure and API platform for developers featuring interactive API docs, webhooks, Stripe CLI local testing, Workbench debugging, and multi-language SDKs. | ~$6.8B est. FY25 revenue ($159B+ valuation) | $0/mo base; 2.9% + $0.30 per successful US card transaction (1.5% + 20p in UK) | Free forever to set up with $0 monthly fee; unlimited free Test Mode / Sandbox transactions and webhooks |
| **[Twilio](https://twilio.com)** | Cloud communications developer platform offering programmable APIs and serverless runtimes for SMS, voice, video, WhatsApp, email (SendGrid), and customer authentication. | $5.83B TTM revenue (~$25B–$31B market cap) | Starts at $0.0083/SMS message (US) + $1.15/mo for local phone number | 30-day free trial (no card required): 100 free SMS/WhatsApp messages and 1 free trial phone number (verified numbers only) |
| **[Cloudflare Workers & Pages](https://cloudflare.com)** | Serverless edge computing platform running V8 isolates across hundreds of global cities with zero cold starts, D1 SQL databases, R2 object storage, and KV stores. | ~$2.99B FY26E revenue (~$110B–$125B market cap) | Workers Paid starts at $5/mo (includes 10M requests & 30M CPU ms/mo; $0.30 per extra 1M requests) | Free forever: Unlimited static bandwidth, 500 builds/mo, 100K Workers requests/day, 10ms CPU time/invocation, 128 MB memory |
| **[GitHub](https://github.com)** | World's leading cloud software development platform uniting Git repository hosting, pull requests, GitHub Actions CI/CD, GitHub Copilot AI coding, Codespaces, and package registries. | $2B+ ARR (Microsoft subsidiary) | Team: $4/user/mo; Enterprise: $21/user/mo | Free forever: Unlimited public & private repos, 2,000 Actions minutes/mo (private), 500 MB Packages storage |
| **[GitLab (SaaS / Enterprise)](https://gitlab.com)** | Unified DevSecOps platform combining source code management, built-in CI/CD pipelines, container registries, security scanning, and issue tracking in a single application. | $955.2M FY26 revenue (~$8.0B market cap) | Premium: $29/user/mo (billed annually); Ultimate: Custom | Free forever: Up to 5 users per private top-level group, 3 top-level groups, 400 CI/CD minutes/mo, 10 GiB storage/project |
| **[Vercel](https://vercel.com)** | Frontend cloud and developer experience platform offering instant Git-triggered preview deployments, global edge caching, serverless functions, and AI SDK integrations. | ~$700M est. annualized revenue ($9.3B valuation) | Pro: $20/user/mo (includes $20 monthly usage credit & 1 TB Fast Data Transfer) | Hobby (Free forever, non-commercial): 200 projects, 100 deployments/day, 100 GB bandwidth, 1M CDN requests, 4 CPU-hours |
| **[Postman](https://postman.com)** | Collaborative cloud API development platform uniting API design, automated testing, mock servers, shared team workspaces, and public API networks. | ~$270M–$313M est. ARR ($2.15B–$5.6B valuation) | Solo: $9/mo; Team: $19/user/mo; Enterprise: $49/user/mo (billed annually) | Free forever (1 user): Unlimited collection runs & mock servers, 1,000 API monitoring requests/mo, 50–100 AI credits/mo, up to 5 integrations |
| **[Supabase](https://supabase.com)** | Cloud Postgres developer platform delivering instant REST/GraphQL APIs, authentication, real-time subscriptions, file storage, pgvector, and Deno Edge Functions. | ~$170M est. ARR ($10.5B–$11B valuation) | Pro: $25/mo per org (includes $10 compute credit); Team: $599/mo | Free forever: 2 active projects, 500 MB database/project, 50,000 Auth MAUs, 1 GB file storage, 5 GB egress (pauses after 1 week of inactivity) |



## Open-Source GitHub Projects



- **[Backstage (Spotify)](https://github.com)**  

  CNCF open-source framework for building Internal Developer Portals (IDPs) featuring a centralized software catalog, golden-path scaffolder templates, TechDocs, and extensible plugins.



- **[Port / Kratix (Platform Orchestrator)](https://github.com)**  

  Open-source platform engineering framework enabling teams to build composable, self-service "as-a-Service" developer platforms on top of Kubernetes.



- **[GitLab Community Edition (CE)](https://gitlab.com)**  

  Self-hosted, open-source core of GitLab providing Git repository hosting, issue boards, wiki, code review, and integrated CI/CD runners on your own infrastructure.



- **[Forgejo](https://codeberg.org)**  

  Community-driven, lightweight, self-hosted open-source Git forge forked from Gitea featuring pull requests, Actions-compatible CI/CD, container/package registries, and federation.



- **[Gitea](https://github.com)**  

  Fast, painless, self-hosted all-in-one software development service written in Go offering Git hosting, code review, issue tracking, and built-in CI/CD pipelines.



- **[Coolify](https://github.com)**  

  Open-source, self-hostable Heroku, Netlify, and Vercel alternative enabling automatic Git deployments, SSL certificates, databases, and Docker services on any VPS.



- **[Dokploy](https://github.com)**  

  Modern open-source Platform-as-a-Service (PaaS) built on Docker and Traefik offering one-click app deployments, database management, and multi-server scaling.



- **[CapRover](https://github.com)**  

  Easy-to-use open-source PaaS and automated web server manager turning bare-metal or cloud VMs into a scalable Heroku-like deployment platform.



- **[Dokku](https://github.com)**  

  Lightweight, Docker-powered mini-Heroku PaaS supporting familiar `git push` deployments, buildpacks, and dozens of official database/cache plugins.



- **[Supabase (Self-Hosted Stack)](https://github.com)**  

  Complete open-source Backend-as-a-Service combining PostgreSQL, PostgREST, GoTrue auth, Realtime engine, Storage API, and Supabase Studio via Docker or Kubernetes.



- **[Appwrite](https://github.com)**  

  End-to-end open-source Backend-as-a-Service platform offering databases, OAuth/SSO authentication, blob storage, serverless functions, and real-time events.



- **[PocketBase](https://github.com)**  

  Single-binary open-source backend written in Go bundling an embedded SQLite database, real-time subscriptions, user auth, file storage, and an admin UI.



- **[workerd (Cloudflare Workers Runtime)](https://github.com)**  

  Open-source JavaScript and WebAssembly serverless runtime powering Cloudflare Workers, enabling developers to self-host isolate-based edge compute anywhere.



- **[Deno](https://github.com)**  

  Modern, secure open-source JavaScript and TypeScript runtime featuring built-in tooling, web-standard APIs, and self-hostable edge serverless execution.



- **[OpenFaaS](https://github.com)**  

  Open-source serverless functions platform making it simple to deploy event-driven functions and microservices to Kubernetes with auto-scaling and metrics.



- **[Bruno](https://github.com)**  

  Fast, Git-friendly, offline-first open-source API client storing collections in plain-text `.bru` files on your local filesystem as an alternative to Postman.



- **[Hoppscotch](https://github.com)**  

  Lightweight, open-source API development suite providing a sleek web and desktop interface for testing REST, GraphQL, WebSocket, SSE, and MQTT endpoints.



- **[Svix](https://github.com)**  

  Open-source enterprise-grade webhooks-as-a-service platform providing reliable webhook delivery, exponential backoff retries, signature verification, and a developer debugging portal.



- **[Woodpecker CI](https://github.com)**  

  Simple, extensible open-source CI/CD engine executing containerized pipelines triggered by GitHub, GitLab, Forgejo, or Gitea webhooks.



- **[Dagger](https://github.com)**  

  Programmable open-source CI/CD engine allowing developers to write portable, containerized build, test, and deployment pipelines in Go, Python, or TypeScript.



### Additional Strong Open-Source Options



- **[OneDev](https://github.com)** — Self-hosted Git server with built-in kanban, visual CI/CD pipeline editor, symbol navigation, and code search in a single package.

- **[SST (Serverless Stack)](https://github.com)** — Open-source framework for building full-stack serverless applications on AWS and Cloudflare with live local Lambda debugging.

- **[Novu](https://github.com)** — Open-source notification infrastructure platform unifying email, SMS, push, and in-app notifications with a developer-friendly API.

- **[Logto](https://github.com)** — Open-source Auth0/Firebase Auth alternative offering OIDC/OAuth 2.1, multi-tenancy, RBAC, and pre-built sign-in UIs.

- **[LocalStack](https://github.com)** — Open-source cloud service emulator providing a fully functional local AWS environment for offline development and testing.



**Frameworks for building custom systems**: Combine **Forgejo** or **GitLab CE** (Git hosting and CI/CD), **Backstage** (Internal Developer Portal and service catalog), **Coolify** or **Dokploy** (self-hosted PaaS and preview deployments), **Supabase** or **Appwrite** (Backend-as-a-Service), and **Bruno + Svix** (Git-native API testing and webhook infrastructure) for a complete, 100% open-source Developer Platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!
