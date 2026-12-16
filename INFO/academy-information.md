<!-- Source: 438c8736-a2e2-81c4-bc63-e47e49717041 | 00 — Academy Information & Resource Library -->

# 00 — Academy Information & Resource Library

This is the reference library for the Software Engineering Academy. Daily work belongs in the individual Day pages. The overall schedule belongs in <b>01 — Plans & Roadmaps</b>.

## Learning direction

- Primary: full-stack software engineering.
- Complementary: AI-integrated application engineering.
- Supporting foundations: computer science, security, systems, and infrastructure.

## Standard stack

| Layer | Default | Supporting tools |
| --- | --- | --- |
| Frontend | React + TypeScript + Vite | Tailwind CSS, React Router, TanStack Query, Zustand, Zod |
| Backend | Node.js + TypeScript + Express | REST, middleware, OpenAPI |
| Database | PostgreSQL + SQL | Prisma, migrations, indexes, transactions |
| Auth | Secure sessions or Supabase Auth when appropriate | OAuth, RBAC, password hashing |
| Testing | Vitest, React Testing Library | Playwright, API testing |
| DevOps | Linux, Git, GitHub Actions, Docker | Vercel, Supabase, Neon |
| AI | LLM APIs + Python fundamentals | embeddings, RAG, tool calling, evaluation |
| CS practice | C++ | DSA, algorithms, systems fundamentals |

Do not add frameworks without a project requirement. Learn SQL directly before leaning on an ORM.

## Competency map

### Languages and web foundations

JavaScript (ES6+, modules, closures, prototypes, promises, async/await, event loop); TypeScript (types, interfaces, unions, generics, narrowing); SQL; semantic HTML; CSS (box model, Flexbox, Grid, responsive design); Python; Bash; C++.

Later: Java, Go, Rust. Not during this intensive.

### Frontend

DOM/browser fundamentals; components, props, state, hooks, context, composition; routing; forms and validation; API integration; loading/empty/success/error states; client/server state; responsive design; accessibility; rendering and performance; lazy loading; cookies and browser storage; component testing.

### Backend

HTTP/HTTPS, DNS; REST methods and status codes; Node runtime and event loop; Express routing and middleware; controllers/services; validation and error handling; logging; authentication vs authorization; sessions/JWT/OAuth; RBAC; pagination; uploads; caching; rate limiting; background jobs; WebSockets; API contracts and versioning.

### Databases

Tables, data types, primary/foreign keys; relationships; constraints; joins; grouping; subqueries and CTEs; normalization; indexes and query plans; ACID; transactions and isolation; Prisma models/migrations; pooling; backup/restore; access control; MongoDB when an existing project needs it.

### Architecture and engineering

Requirements, user stories, acceptance criteria; SDLC; Agile/iterative development; UML, ERDs, sequence/component diagrams; layered architecture, MVC, modular monoliths; separation of concerns; SOLID, DRY, KISS, YAGNI; Factory, Strategy, Observer, Adapter, Repository, Dependency Injection; event-driven design; queues; reliability, scalability, maintainability, technical debt and trade-offs.

### Testing and quality

Unit, integration, component, API and E2E testing; Vitest, React Testing Library, Playwright; mocks and fixtures; regression tests; debugging; browser devtools; logs and stack traces; linting, formatting, static analysis and code review.

### Security

OWASP Top 10; SQL injection, XSS, CSRF, IDOR, broken access control; password hashing; secure sessions; authorization checks; HTTPS/TLS; CORS; input validation; secrets; rate limiting; least privilege; dependency audits; audit logs; backup and recovery.

### Linux, DevOps and cloud

Filesystem, permissions, processes and services; shell and environment variables; networking, ports and DNS; SSH; Git branches/merges/rebases/PRs; GitHub Actions; Docker images, containers, volumes and networks; CI/CD; deployments, rollbacks, reverse proxies, logs, monitoring and backups.

### AI engineering

LLMs, tokens and context windows; prompt design; structured output; tool calling; embeddings; semantic search; vector stores; RAG; agent workflows, state and memory; evaluation; hallucination handling; guardrails; privacy, latency and cost; Python and LLM APIs.

### Computer science

Arrays, strings, linked lists, stacks, queues, hash maps, trees, graphs, heaps; searching, sorting, recursion and Big O; OS processes, threads, memory and scheduling; TCP/IP, DNS, HTTP and TLS; CPU, RAM, storage and caching; concurrency and race conditions; discrete math.

## Learning resources

### Core curriculum

- [Full Stack Open](https://fullstackopen.com/en/) — primary practical web-development curriculum.
- [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development) — web platform and browser fundamentals.
- [Harvard CS50x](https://cs50.harvard.edu/x/) — computer science foundations.
- [roadmap.sh](https://roadmap.sh/) — competency maps and topic sequencing.
- [The Odin Project](https://www.theodinproject.com/) — structured web-development path.
- [MIT Missing Semester](https://missing.csail.mit.edu/) — command line, tools and developer workflows.

### Official technical documentation

- [JavaScript Guide — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React Learn](https://react.dev/learn)
- [Node.js Learn](https://nodejs.org/en/learn)
- [Express documentation](https://expressjs.com/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [Prisma documentation](https://www.prisma.io/docs)
- [Git documentation](https://git-scm.com/doc)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Playwright documentation](https://playwright.dev/docs/intro)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

### YouTube resource collections

- [SDLC explained](https://www.youtube.com/results?search_query=software+development+life+cycle+SDLC+explained+beginner)
- [Neso Academy Software Engineering](https://www.youtube.com/results?search_query=Neso+Academy+Software+Engineering+SDLC)
- [JavaScript fundamentals](https://www.youtube.com/results?search_query=JavaScript+fundamentals+beginner+full+course)
- [TypeScript fundamentals](https://www.youtube.com/results?search_query=TypeScript+beginner+full+course)
- [React fundamentals](https://www.youtube.com/results?search_query=React+official+fundamentals+beginner)
- [Node and Express fundamentals](https://www.youtube.com/results?search_query=Node.js+Express+REST+API+beginner)
- [SQL and PostgreSQL](https://www.youtube.com/results?search_query=PostgreSQL+SQL+beginner+course)
- [System design fundamentals](https://www.youtube.com/results?search_query=system+design+fundamentals+beginner)
- [Docker fundamentals](https://www.youtube.com/results?search_query=Docker+beginner+course)

Use one assigned resource at a time. Prefer official documentation as the source of truth. A YouTube search link is a collection of options, not an endorsement of every result.

## AI tool responsibilities

- ChatGPT: tutor, curriculum guide, technical discussion, quizzes and review.
- Claude: architecture critique and codebase review.
- Gemini: research and documentation comparison.
- Antigravity: multi-file implementation after the plan is approved.
- Codex: isolated implementation tasks and independent review.
- GitHub Copilot: inline completion and editor assistance.

Workflow: plan → challenge design → implement one task → inspect diff → test → document → commit. Do not let multiple agents edit the same files or branch simultaneously. Treat AI output as untrusted until reviewed and tested.

## Note-taking template

For each concept, record:

1. Concept and problem solved.
2. How it works internally.
3. Minimal example and syntax.
4. Architecture connections.
5. Implementation steps.
6. Failure cases and debugging.
7. Security considerations.
8. Project where it is applied.
9. Assessment: explain, implement, debug, test.
10. Official references.

A note is not complete merely because it exists. Link it to an implementation task and evidence.
