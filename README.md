# TEMY — AI-Powered Development Across the SDLC

---

## Slide 1: AI Powered SDLC vs Development Activities

AI enhances every stage of the software development lifecycle — from the first requirement to long-term maintenance. Instead of replacing developers, AI acts as an always-available expert assistant that handles repetitive work, catches issues early, and keeps the team focused on decisions that matter.

| # | Stage | What AI helps with |
|---|-------|--------------------|
| 1 | **Requirements** | Ambiguity detection, decomposition, acceptance criteria, impact analysis |
| 2 | **Technical Design** | Architecture selection, API contracts, schema design, tech specs |
| 3 | **Code** | Autocompletion, feature implementation, refactoring, legacy migration |
| 4 | **Testing** | Unit / integration / E2E generation, performance tests, maintenance |
| 5 | **Deployment** | CI/CD configuration, release notes, infrastructure as code |
| 6 | **Maintenance** | Debugging, code review, documentation, security & performance audits |

**AI Tools across all stages:** GitHub Copilot / Cursor, Playwright MCP Server, Rovo (Atlassian Jira AI), GitHub Integration / MCP

---

## Slide 2: Stage 1 — Requirements

**Analyze & clarify requirements before a single line of code is written**

### 1. Ambiguity & Gap Detection

Feed user stories or Jira tickets into AI to surface vague language, missing acceptance criteria, undefined edge cases, and contradictions. AI generates clarification questions ranked by impact, so the team resolves unknowns before sprint planning — not mid-development.

### 2. Requirements Decomposition & Estimation

AI breaks down high-level features into implementable tasks with suggested story points based on codebase complexity, existing architecture, and dependencies. Particularly effective for large epics where manual decomposition misses hidden complexity.

### 3. Acceptance Criteria Generation

From a feature description, AI drafts acceptance criteria in Given/When/Then format covering happy paths, error scenarios, and boundary conditions. Ensures alignment between product, dev, and QA from day one — reduces the "that's not what I meant" feedback loop.

### 4. Impact Analysis & Dependency Mapping

AI scans the codebase to identify which modules, services, APIs, and tables will be affected by a new requirement. Highlights breaking changes and integration risks before implementation starts — turning sprint 2 surprises into sprint 0 known risks.

**AI Tools:** GitHub Copilot / Cursor + Rovo (Atlassian Jira AI) / Jira MCP

**Potential Productivity Boost:** Rework from unclear requirements: reduced by 30–40%. Clarification questions & acceptance criteria: 2-3x faster.

---

## Slide 3: Stage 2 — Technical Design

**Translate requirements into architecture decisions and technical specs with AI-assisted reasoning**

### 1. Architecture & Approach Selection

AI evaluates requirements against the existing architecture and suggests approaches — extend a service, create a new one, or refactor a shared module. It compares trade-offs between complexity, performance, and maintainability, giving the team a reasoned starting point instead of a blank whiteboard.

### 2. API Design & Contract Generation

AI generates RESTful or GraphQL endpoint definitions with consistent naming, request/response schemas, error handling, and pagination — aligned with the project's existing API style. Contract-first generation enables frontend and backend teams to work in parallel from day one.

### 3. Database Schema & Migration Planning

AI proposes schema changes — tables, columns, indexes, relationships — based on requirements and the current database structure. Generates migration scripts with zero-downtime deployment, backward compatibility checks, and rollback strategies. Especially valuable for complex schemas where manual migrations are error-prone.

### 4. Technical Specification Drafting

AI produces structured design docs with component diagrams, data flows, sequence diagrams (Mermaid/PlantUML), and integration points — all derived from requirements and codebase context. Reduces spec writing from hours to minutes while maintaining consistency across the team.

**AI Tools:** GitHub Copilot / Cursor

**Potential Productivity Boost:** Technical design phase: shortened by 40–60%. API contract and schema generation: 2-3x faster.

---

## Slide 4: Stage 3 — Code

**Write, refactor, and ship production code faster with AI as a pair programming partner**

### 1. Intelligent Code Suggestions & Autocompletion

AI provides context-aware completions from single lines to entire functions, analyzing imports, types, and patterns used in the project. Goes beyond snippets — it understands architecture and generates code that fits the existing codebase. Biggest gains on boilerplate: CRUD operations, data mappings, configurations. Time savings: 25–40%.

### 2. Feature Implementation (Agentic Mode)

Describe a feature in natural language and AI implements it across multiple files — models, services, controllers, routes, and UI components. Agent mode follows existing conventions and wires new code into the current architecture automatically. Especially effective for standard integrations (payments, auth, third-party APIs). Reduces scaffolding from hours to minutes.

### 3. Refactoring & Technical Debt Reduction

AI identifies code smells, duplication, and outdated patterns, then proposes refactorings with full awareness of side effects across the project. From extract-method to architectural changes — migrating to hooks, introducing design patterns, modularizing a monolith.

### 4. Legacy Code Modernization & Migration

AI accelerates technology transitions — JS to TypeScript, framework upgrades, REST to GraphQL — by understanding old code semantics and transforming to the new stack while preserving business logic. For large codebases, AI handles 70–80% automatically. Especially valuable for legacy projects needing modernization.

**AI Tools:** GitHub Copilot / Cursor

**Potential Productivity Boost:** Code writing: 25–40% faster. Feature scaffolding: up to 3–4x. Legacy migration: 50–75% automated.

---

## Slide 5: Stage 4 — Testing

**Generate, maintain, and improve tests across all levels of the testing pyramid**

### 1. Unit Test Generation

AI analyzes function signatures, business logic, and type definitions to generate unit tests covering happy paths, edge cases, error handling, and boundary conditions. Produces parameterized tests with proper mock/stub setup following project conventions. These tests also help eliminate future regression issues when the code is updated, providing a safety net for ongoing development. Boost: up to 2x.

### 2. Integration & API Test Generation

AI generates integration tests verifying interactions between services, databases, and external APIs — including fixtures, seed data, and mock configurations. For API testing, creates suites covering schema validation, negative scenarios, auth edge cases, and rate limiting. Also assists with stress-testing and performance test configuration, generating load scenarios and structured reports with bottleneck analysis.

### 3. E2E Test Scaffolding & Page Objects

AI drafts E2E test scenarios for critical user journeys and generates page object models, selectors, and helpers for Playwright and Cypress. While E2E tests need more human oversight due to UI variability, AI eliminates the tedious parts — page objects, test infrastructure, reusable utilities. Developers focus on logic and stability.

### 4. Test Maintenance & Flakiness Resolution

AI diagnoses broken tests by comparing code diffs with failures and proposes targeted fixes. For flaky tests, analyzes failure patterns across CI runs to identify timing issues and race conditions. Can be integrated into CI pipeline — automatically detecting broken tests on each push and suggesting fixes via PR comments, without manual intervention.

**AI Tools:** GitHub Copilot / Cursor, Playwright MCP Server, Playwright Agents

**Potential Productivity Boost:** Unit tests: 2-3x. API tests: 30–50% faster. Test maintenance: reduced by 40–60%.

---

## Slide 6: Stage 5 — Deployment

**Automate release workflows, reduce deployment risk, and keep stakeholders informed**

### 1. CI/CD Pipeline Configuration & Optimization

AI generates and maintains CI/CD configurations (GitHub Actions, GitLab CI, Jenkins) tailored to the project's stack — build, test, lint, security scan, and deploy stages. When pipelines slow down, AI analyzes logs and suggests optimizations: parallelization, caching, conditional execution. Reduces dependency on a dedicated DevOps engineer for routine pipeline work.

### 2. Release Notes & Changelog Generation

AI analyzes commit history, merged PRs, and Jira tickets to produce structured release notes — grouped by feature, bugfix, and breaking change. Generates both technical changelogs and user-facing summaries. Eliminates the "who remembers what we shipped?" scramble and ensures consistent documentation every release.

### 3. Infrastructure as Code & Environment Management

AI generates and updates IaC definitions (Terraform, Pulumi, CloudFormation) based on application requirements, keeping staging and production in sync. When new services are added, AI proposes infrastructure changes — load balancer rules, env variables, secrets, scaling policies. Reduces the "works on staging, breaks in production" problem.

**AI Tools:** GitHub Copilot / Cursor + GitHub Integration or MCP

**Potential Productivity Boost:** Pipeline setup and maintenance: 50–70% faster. Release documentation: fully automated.

---

## Slide 7: Stage 6 — Maintenance

**Keep the codebase healthy, knowledge accessible, and the team productive long-term**

### 1. Debugging & Troubleshooting

AI accelerates incident resolution by analyzing stack traces, logs, and runtime behavior to pinpoint root causes across multi-service systems. Developers paste an error and get a concrete fix tailored to the codebase. MCP integrations allow AI to read logs, CI results, and monitoring data directly. Resolution time reduced by 30–50%.

### 2. Code Review & Quality Assurance

AI reviews every PR for bugs, convention violations, performance pitfalls, and security issues before a human reviewer sees the code. Leaves inline comments with fix suggestions, so reviewers focus on architecture and business logic. Shrinks feedback loop from hours to seconds and ensures consistent quality under tight deadlines.

### 3. Documentation & Knowledge Management

AI generates and maintains docs at every level — inline comments, docstrings, READMEs, API docs, and architecture decision records. Updates automatically when code changes. Also serves as a cross-repo knowledge keeper: "how does auth work?" or "which services depend on this?" — accurate answers with file references. Reduces bus factor and onboarding time.

### 4. Performance Optimization & Security Auditing

AI analyzes code for performance bottlenecks (N+1 queries, missing indexes, inefficient algorithms) and security vulnerabilities (OWASP Top 10, improper input validation). Unlike static analyzers with fixed rules, AI understands semantic context and catches issues conventional tools miss. Integrated into CI/CD, this turns optimization and security into a proactive practice.

**AI Tools:** GitHub Copilot / Cursor + GitHub Integration or MCP

**Potential Productivity Boost:** Debugging: reduced by 30–50%. Code review: 2–3x faster. Documentation: 2–3x faster, always up to date.


---

# Slide: Coding Assistants — Key Selection Criteria

---

## GitHub Copilot (GitHub/Microsoft) vs Cursor (AI Code Editor by Anysphere)

| Criteria | GitHub Copilot | Cursor |
|---|---|---|
| **Security / Privacy** | Commercial data protection in business context (no code/prompt data retained or used for training) | Privacy Mode for business users (zero data retention; workspace code used to generate response then deleted from servers) |
| **Autocompletion** | Inline suggestions based on full codebase context | Inline suggestions based on full codebase context |
| **Multi-file / Repo understanding** | Strong, context-aware | Advanced: auto-indexes full repo for deep reasoning across files. precise context selection, codebase-wide semantic search, advanced context window management |
| **Refactoring Tools** | Advanced: "edit this function" file-level and repo-level edits supported | Advanced: "edit this function" file-level and repo-level edits supported |
| **Agents / Workflows** | Agent mode, Background Agents, can be executed from browser, creates PRs from issues. Agent Skills. Subagents (experimental) | Agent mode, CLI Agent (terminal-based), can be executed from browser. Agent Skills. Subagents |
| **GitHub Integration** | **Native & deep:** AI-powered PR code review, automated PR summaries, @copilot mentions to trigger fixes, coding agent creates PRs directly, release notes generation — all built into GitHub.com | Via GitHub MCP Server or standard Git workflows. No native GitHub.com integration — review and automation require third-party tools or manual setup |
| **IDE Support** | VS Code, Visual Studio, JetBrains, Xcode, Eclipse, Android Studio, Neovim/Vim | Cursor IDE only (VS Code fork). For other IDEs: CLI Agent available as alternative — enables AI-assisted coding from any terminal/IDE, but with a more basic interface and less refined UX for daily workflows |
| **Pricing (indicative)** | Business: $19/user/mo; Enterprise: $39/user/mo (includes premium request allowances) | Teams: ~$32–40/user/mo (annual vs monthly); Enterprise: custom pricing. Note: usage-based model since June 2025 — actual costs may vary with heavy usage |

---

### Key Takeaways for Selection

**Choose GitHub Copilot when:**
- Your team uses GitHub as the primary platform and wants native integration across the full development workflow (code → PR → review → deploy)
- You need broad IDE support — especially for teams using JetBrains, Xcode, or Android Studio
- You want AI-powered PR code review and coding agents integrated directly into GitHub.com

**Choose Cursor when:**
- Deep codebase understanding and advanced context management are critical (large monorepos, complex architectures)
- Your team is comfortable working in a VS Code-based environment (or using CLI Agent for terminal workflows)
- Advanced agentic management wanted

**Hybrid approach:**
Many teams use both — GitHub Copilot for everyday coding, PR reviews, and GitHub workflow automation + Cursor for complex refactoring, architecture-level changes, and codebase-wide reasoning tasks.

---

# Slide: Security & Privacy — AI Usage Policy

---

**TEMY takes privacy and security seriously. Here's how we ensure responsible AI adoption across development teams:**

### 1. Licensed Tools with Enterprise-Grade Privacy

Only licensed AI tools are used with proper privacy policies and security standards. Business/Enterprise plans ensure no code or prompt data is retained or used for model training. All tools are vetted for SOC 2, GDPR, and data residency compliance before adoption.

### 2. Sensitive Data Protection

Sensitive data — secrets, credentials, PII, proprietary business logic — is blacklisted from AI indexing and context. .gitignore, .cursorignore, and repository-level exclusion rules prevent confidential files from being sent to AI providers.

### 3. Security Policies & Guardrails at Team Level

Security policies and guardrails are automatically injected at the team/organization level. Administrators control which AI features are enabled, which models are accessible, and what data can be shared — enforced centrally, not left to individual developer discipline.

### 4. Regular Security Awareness Training

Engineers are regularly trained to be aware of security risks specific to AI-assisted development and mitigation strategies — including prompt injection risks, code review of AI-generated output, and handling of sensitive context.

### 5. AI Output Review as Standard Practice

All AI-generated code goes through the same review process as human-written code — PR reviews, automated testing, and static analysis. AI assists but never bypasses the team's quality and security gates.

---

# Slide: Case Study — FinTech Project (US)

---

A digital banking platform combining account management, payments, card issuing, and compliance reporting for a US-based neobank.

| Activity | AI tool used | Efforts without AI (estimate) | Efforts with AI | Boost of productivity |
|---|---|---|---|---|
| New payment flow implementation (models, services, controllers, API endpoints, UI) | Cursor | 5 man-days | 3 man-days | Up to 40% |
| API contract generation for 12 endpoints (OpenAPI specs, request/response schemas, error handling) | Cursor | 14 man-hours | 3 man-hours | Up to 5x |
| Legacy migration: JavaScript → TypeScript for core banking module (~8K LOC) | Cursor | 9 man-days | 3 man-days (with review) | Up to 3x |
| Code review automation across team PRs (convention checks, security flags, performance pitfalls) | GitHub Copilot (PR review) | 45 min/PR average | 20 min/PR average | Up to 2x |
| CI/CD pipeline setup — build, test, lint, security scan, deploy stages (GitHub Actions) | GitHub Copilot + GitHub Integration | 3 man-days | 1 man-day | Up to 3x |

---
