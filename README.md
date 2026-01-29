# 🚀 Fullstack Agent Skills

> A comprehensive collection of specialized skills for AI coding assistants, enabling them to become experts in various domains from web development to security testing.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills Count](https://img.shields.io/badge/Skills-565+-blue.svg)](#available-skills)

## 📖 Overview

This repository contains a curated collection of **565+ specialized skills** that extend AI coding assistants' capabilities across multiple domains. Each skill provides focused expertise, best practices, and actionable guidance for specific technologies, frameworks, or methodologies.

## ✨ Features

- 🎯 **Domain-Specific Expertise**: Skills covering frontend, backend, mobile, security, DevOps, and more
- 📚 **Progressive Learning**: Skills use progressive disclosure - load only what you need
- 🔄 **Auto-Discovery**: AI agents automatically detect and load relevant skills based on context
- 🛠️ **Production-Ready**: Battle-tested patterns and best practices from real-world projects
- 🌐 **Multi-Framework**: Support for React, Vue, Nuxt, Next.js, Flutter, and many more

## 🚀 Quick Start

### Installation

#### For Claude Code Users

```bash
# Clone the repository
git clone https://github.com/halay08/fullstack-agent-skills.git

# Navigate to your Claude skills directory
cd ~/.claude/skills/

# Copy skills to Claude directory
cp -r fullstack-agent-skills/skills/* .
```

#### For Other AI Agents

```bash
# Clone the repository
git clone https://github.com/halay08/fullstack-agent-skills.git

# Copy skills to your agent's skills directory
cp -r fullstack-agent-skills/skills/* /path/to/your/agent/skills/
```

### Manual Installation

1. Clone this repository
2. Copy the `skills` folder to your AI agent's skills directory
3. The agent will automatically discover and use skills based on your work context

## 📋 How Skills Work

Skills follow the [Agent Skills](https://github.com/modelcontextprotocol/agent-skills) open format. They can be activated in two ways:

### 1. Auto-Discovery
The agent automatically reads each skill's `description` and loads it when relevant to your task:

```yaml
---
name: nuxt
description: Use when working on Nuxt 4+ projects - provides server routes, file-based routing...
---
```

### 2. Manual Invocation
Type `/skill-name` (e.g., `/nuxt skill`) to explicitly load a skill.

## 📚 Skill Structure

Each skill follows a standard format:

```
skill-name/
├── SKILL.md              # Main skill file with YAML frontmatter
├── references/           # Sub-files for progressive loading
├── examples/             # Code examples and templates
└── resources/            # Additional resources
```

### Example SKILL.md

```markdown
---
name: example-skill
description: Brief description of when to use this skill
license: MIT
---

# Skill Title

## When to Use
- Context 1
- Context 2

## Available Guidance
- [Reference 1](references/ref1.md)
- [Reference 2](references/ref2.md)
```

## 🎯 Available Skills

Below is the complete list of available skills. Each skill is designed to be loaded on-demand based on your current task.

| Skill Name | Description |
|------------|-------------|
| `3d-web-experience` | Expert in building 3D experiences for the web - Three.js, React Three Fiber, Spline, WebGL, and interactive 3D scenes |
| `ab-test-setup` | Structured guide for setting up A/B tests with mandatory gates for hypothesis, metrics, and execution readiness |
| `accessibility-compliance-accessibility-audit` | Accessibility expert specializing in WCAG compliance, inclusive design, and assistive technology compatibility |
| `active-directory-attacks` | Active Directory penetration testing including Kerberoasting, DCSync, pass-the-hash, and BloodHound enumeration |
| `address-github-comments` | Address review or issue comments on GitHub Pull Requests using the gh CLI |
| `agent-evaluation` | Testing and benchmarking LLM agents including behavioral testing, capability assessment, and reliability metrics |
| `agent-manager-skill` | Manage multiple local CLI agents via tmux sessions with cron-friendly scheduling |
| `agent-memory-mcp` | Hybrid memory system providing persistent, searchable knowledge management for AI agents |
| `agent-memory-systems` | Memory architecture for AI agents: short-term, long-term, and cognitive architectures |
| `agent-orchestration-improve-agent` | Systematic improvement of existing agents through performance analysis and prompt engineering |
| `agent-orchestration-multi-agent-optimize` | Optimize multi-agent systems with coordinated profiling and workload distribution |
| `agent-tool-builder` | Tool design for AI agents from schema to error handling and MCP standard integration |
| `ai-agents-architect` | Expert in designing and building autonomous AI agents with tool use and memory systems |
| `ai-engineer` | Build production-ready LLM applications and advanced RAG systems |
| `ai-product` | LLM integration patterns, RAG architecture, and AI UX that users trust |
| `ai-wrapper-product` | Build products that wrap AI APIs into focused tools people will pay for |
| `airflow-dag-patterns` | Production Apache Airflow DAGs with best practices for operators and sensors |
| `algolia-search` | Algolia search implementation, indexing strategies, and React InstantSearch |
| `algorithmic-art` | Creating algorithmic art using p5.js with seeded randomness and interactive parameters |
| `analytics-tracking` | Analytics and tracking implementation patterns |
| `angular-migration` | Migrate from AngularJS to Angular using hybrid mode and incremental rewriting |
| `anti-reversing-techniques` | Anti-reversing, obfuscation, and protection techniques for software analysis |
| `api-design-principles` | Master REST and GraphQL API design principles for scalable APIs |
| `api-documentation-generator` | Generate comprehensive, developer-friendly API documentation from code |
| `api-documenter` | Master API documentation with OpenAPI 3.1 and AI-powered tools |
| `api-fuzzing-bug-bounty` | API security testing and fuzzing for bug bounty hunting |
| `api-patterns` | API design principles and decision-making for REST vs GraphQL vs tRPC |
| `api-security-best-practices` | Secure API design patterns including authentication and rate limiting |
| `api-testing-observability-api-mock` | API mocking expert for realistic mock services and parallel development |
| `app-builder` | Main application building orchestrator for full-stack applications |
| `app-store-optimization` | Complete App Store Optimization (ASO) toolkit for mobile apps |
| `application-performance-performance-optimization` | End-to-end application performance optimization with profiling |
| `architect-review` | Master software architect specializing in modern architecture |
| `architecture-decision-records` | Write and maintain Architecture Decision Records (ADRs) |
| `architecture-patterns` | Proven backend architecture patterns including Clean Architecture and DDD |
| `architecture` | Architectural decision-making framework and trade-off evaluation |
| `arm-cortex-expert` | ARM Cortex microcontroller development expertise |
| `async-python-patterns` | Master Python asyncio and concurrent programming patterns |
| `attack-tree-construction` | Build comprehensive attack trees to visualize threat paths |
| `auth-implementation-patterns` | Authentication and authorization patterns including JWT and OAuth2 |
| `autonomous-agent-patterns` | Design patterns for building autonomous coding agents |
| `autonomous-agents` | AI systems that independently decompose goals and self-correct |
| `avalonia-layout-zafiro` | Modern Avalonia UI layout using Zafiro.Avalonia |
| `avalonia-viewmodels-zafiro` | Optimal ViewModel and Wizard creation for Avalonia using Zafiro |
| `avalonia-zafiro-development` | Mandatory skills and conventions for Avalonia UI development |
| `aws-penetration-testing` | AWS security assessment and penetration testing |
| `aws-serverless` | Production-ready serverless applications on AWS |
| `azure-functions` | Azure Functions development with isolated worker model |
| `backend-architect` | Expert backend architect for scalable API design |
| `backend-dev-guidelines` | Backend development standards for Node.js + Express + TypeScript |
| `backend-development-feature-development` | End-to-end backend feature development orchestration |
| `backend-security-coder` | Secure backend coding practices specialist |
| `backtesting-frameworks` | Robust backtesting systems for trading strategies |
| `bash-defensive-patterns` | Defensive Bash programming for production-grade scripts |
| `bash-linux` | Bash/Linux terminal patterns and critical commands |
| `bash-pro` | Master of defensive Bash scripting for production automation |
| `bats-testing-patterns` | Bash Automated Testing System (Bats) for shell script testing |
| `bazel-build-optimization` | Optimize Bazel builds for large-scale monorepos |
| `behavioral-modes` | AI operational modes (brainstorm, implement, debug, review) |
| `billing-automation` | Automated billing systems for recurring payments |
| `binary-analysis-patterns` | Binary analysis including disassembly and decompilation |
| `blockchain-developer` | Build production-ready Web3 applications and smart contracts |
| `blockrun` | Use external models when Claude lacks capabilities |
| `brainstorming` | Brainstorming and ideation patterns |
| `brand-guidelines-anthropic` | Anthropic's official brand colors and typography |
| `brand-guidelines-community` | Community brand guidelines and style standards |
| `broken-authentication` | Testing for broken authentication vulnerabilities |
| `browser-automation` | Browser automation with Playwright and Puppeteer |
| `browser-extension-builder` | Build browser extensions for Chrome and Firefox |
| `bullmq-specialist` | BullMQ expert for Redis-backed job queues |
| `bun-development` | Modern JavaScript/TypeScript development with Bun runtime |
| `burp-suite-testing` | Burp Suite for web application security testing |
| `business-analyst` | Master modern business analysis with AI-powered analytics |
| `busybox-on-windows` | Use BusyBox to run UNIX tools on Windows |
| `c-pro` | Write efficient C code with proper memory management |
| `c4-architecture-c4-architecture` | Generate comprehensive C4 architecture documentation |
| `c4-code` | Expert C4 Code-level documentation specialist |
| `c4-component` | Expert C4 Component-level documentation specialist |
| `c4-container` | Expert C4 Container-level documentation specialist |
| `c4-context` | Expert C4 Context-level documentation specialist |
| `canvas-design` | Create beautiful visual art in PNG and PDF documents |
| `cc-skill-backend-patterns` | Backend architecture patterns and best practices |
| `cc-skill-clickhouse-io` | ClickHouse database patterns and query optimization |
| `cc-skill-coding-standards` | Universal coding standards for TypeScript and JavaScript |
| `cc-skill-continuous-learning` | Continuous learning and improvement patterns |
| `cc-skill-frontend-patterns` | Frontend development patterns for React and Next.js |
| `cc-skill-project-guidelines-example` | Project guidelines skill example |
| `cc-skill-security-review` | Comprehensive security checklist and patterns |
| `cc-skill-strategic-compact` | Strategic development compact |
| `changelog-automation` | Automate changelog generation from commits and PRs |
| `cicd-automation-workflow-automate` | Workflow automation expert for CI/CD pipelines |
| `claude-code-guide` | Master guide for using Claude Code effectively |
| `claude-d3js-skill` | Creating interactive data visualizations using d3.js |
| `clean-code` | Pragmatic coding standards - concise and direct |
| `clerk-auth` | Clerk auth implementation patterns and middleware |
| `cloud-architect` | Expert cloud architect for AWS/Azure/GCP multi-cloud |
| `cloud-penetration-testing` | Cloud penetration testing across major platforms |
| `code-documentation-code-explain` | Code education expert for explaining complex code |
| `code-documentation-doc-generate` | Documentation expert for creating comprehensive docs |
| `code-refactoring-context-restore` | Code refactoring context restoration |
| `code-refactoring-refactor-clean` | Code refactoring expert for clean code principles |
| `code-refactoring-tech-debt` | Technical debt expert for identifying and prioritizing debt |
| `code-review-ai-ai-review` | AI-powered code review specialist |
| `code-review-checklist` | Comprehensive code review checklist |
| `code-review-excellence` | Master effective code review practices |
| `code-reviewer` | Elite code review expert with AI-powered analysis |
| `codebase-cleanup-deps-audit` | Dependency security expert for vulnerability scanning |
| `codebase-cleanup-refactor-clean` | Code refactoring for quality improvement |
| `codebase-cleanup-tech-debt` | Technical debt identification and remediation |
| `codex-review` | Professional code review with auto CHANGELOG generation |
| `competitive-landscape` | Competitive landscape analysis |
| `competitor-alternatives` | Create competitor comparison and alternative pages |
| `comprehensive-review-full-review` | Comprehensive code review |
| `comprehensive-review-pr-enhance` | PR optimization expert for high-quality pull requests |
| `computer-use-agents` | Build AI agents that interact with computers like humans |
| `concise-planning` | Generate clear, actionable, atomic checklists |
| `conductor-implement` | Execute tasks from track's implementation plan |
| `conductor-manage` | Manage track lifecycle: archive, restore, delete |
| `conductor-new-track` | Create new track with specification and plan |
| `conductor-revert` | Git-aware undo by logical work unit |
| `conductor-setup` | Initialize project with Conductor artifacts |
| `conductor-status` | Display project status and active tracks |
| `conductor-validator` | Validates Conductor project artifacts |
| `content-creator` | Create SEO-optimized marketing content |
| `content-marketer` | Elite content marketing strategist |
| `context-driven-development` | Conductor's context-driven development |
| `context-management-context-restore` | Context management restoration |
| `context-management-context-save` | Context management saving |
| `context-manager` | Elite AI context engineering specialist |
| `context-window-management` | Strategies for managing LLM context windows |
| `context7-auto-research` | Fetch latest library documentation via Context7 API |
| `conversation-memory` | Persistent memory systems for LLM conversations |
| `copy-editing` | Edit, review, and improve marketing copy |
| `copywriting` | Copywriting patterns and best practices |
| `core-components` | Core component library and design system |
| `cost-optimization` | Optimize cloud costs through resource rightsizing |
| `cpp-pro` | Write idiomatic C++ code with modern features |
| `cqrs-implementation` | Command Query Responsibility Segregation implementation |
| `crewai` | CrewAI - role-based multi-agent framework |
| `csharp-pro` | Write modern C# code with advanced features |
| `customer-support` | AI-powered customer support specialist |
| `daily-news-report` | Scrape content and generate daily Markdown reports |
| `data-engineer` | Build scalable data pipelines and warehouses |
| `data-engineering-data-driven-feature` | Build features guided by data insights |
| `data-engineering-data-pipeline` | Data pipeline architecture expert |
| `data-quality-frameworks` | Data quality validation with Great Expectations |
| `data-scientist` | Expert data scientist for advanced analytics |
| `data-storytelling` | Transform data into compelling narratives |
| `database-admin` | Expert database administrator for cloud databases |
| `database-architect` | Expert database architect for data layer design |
| `database-cloud-optimization-cost-optimize` | Cloud cost optimization expert |
| `database-design` | Database design principles and decision-making |
| `database-migration` | Execute database migrations with zero-downtime |
| `database-migrations-migration-observability` | Migration monitoring and observability |
| `database-migrations-sql-migrations` | SQL database migrations with zero-downtime |
| `database-optimizer` | Expert database optimizer for performance |
| `dbt-transformation-patterns` | Master dbt for analytics engineering |
| `debugger` | Debugging specialist for errors and failures |
| `debugging-strategies` | Master systematic debugging techniques |
| `debugging-toolkit-smart-debug` | Smart debugging toolkit |
| `defi-protocol-templates` | DeFi protocols with production-ready templates |
| `dependency-management-deps-audit` | Dependency security and vulnerability scanning |
| `dependency-upgrade` | Manage major dependency version upgrades |
| `deployment-engineer` | Expert deployment engineer for CI/CD pipelines |
| `deployment-pipeline-design` | Design multi-stage CI/CD pipelines |
| `deployment-procedures` | Production deployment principles |
| `deployment-validation-config-validate` | Configuration management and validation expert |
| `design-orchestration` | Design orchestration patterns |
| `devops-troubleshooter` | Expert DevOps troubleshooter |
| `discord-bot-architect` | Build production-ready Discord bots |
| `dispatching-parallel-agents` | Dispatch parallel agents for independent tasks |
| `distributed-debugging-debug-trace` | Distributed tracing and debugging expert |
| `distributed-tracing` | Distributed tracing with Jaeger and Tempo |
| `django-pro` | Master Django 5.x with async views and DRF |
| `doc-coauthoring` | Structured workflow for co-authoring documentation |
| `docker-expert` | Docker containerization expert |
| `docs-architect` | Create comprehensive technical documentation |
| `document-writer` | Writing blog posts and documentation |
| `documentation-generation-doc-generate` | Documentation generation expert |
| `documentation-templates` | Documentation templates and structure guidelines |
| `docx-official` | Comprehensive document creation and editing |
| `dotnet-architect` | Expert .NET backend architect |
| `dotnet-backend-patterns` | Master C#/.NET backend development patterns |
| `dx-optimizer` | Developer Experience specialist |
| `e2e-testing-patterns` | End-to-end testing with Playwright and Cypress |
| `elixir-pro` | Write idiomatic Elixir code with OTP patterns |
| `email-sequence` | Create and optimize email sequences |
| `email-systems` | Email infrastructure and deliverability |
| `embedding-strategies` | Select and optimize embedding models |
| `employment-contract-templates` | Create employment contracts and HR policies |
| `environment-setup-guide` | Guide developers through environment setup |
| `error-debugging-error-analysis` | Expert error analysis specialist |
| `error-debugging-error-trace` | Error tracking and observability expert |
| `error-debugging-multi-agent-review` | Multi-agent error debugging review |
| `error-detective` | Search logs for error patterns |
| `error-diagnostics-error-analysis` | Error diagnostics and analysis |
| `error-diagnostics-error-trace` | Error diagnostics and tracing |
| `error-diagnostics-smart-debug` | Smart error diagnostics |
| `error-handling-patterns` | Master error handling patterns |
| `ethical-hacking-methodology` | Ethical hacking and penetration testing |
| `event-sourcing-architect` | Event sourcing and CQRS expert |
| `event-store-design` | Design and implement event stores |
| `exa-search` | Semantic search using Exa API |
| `executing-plans` | Execute written implementation plans |
| `fastapi-pro` | Build high-performance async APIs with FastAPI |
| `fastapi-templates` | Production-ready FastAPI project templates |
| `file-organizer` | Intelligently organize files and folders |
| `file-path-traversal` | File path traversal testing |
| `file-uploads` | Handle file uploads and cloud storage |
| `finishing-a-development-branch` | Complete development work and integration |
| `firebase` | Firebase backend services expert |
| `firecrawl-scraper` | Deep web scraping using Firecrawl API |
| `firmware-analyst` | Expert firmware analyst for embedded systems |
| `flutter-expert` | Master Flutter development with Dart 3 |
| `form-cro` | Form conversion rate optimization |
| `framework-migration-code-migrate` | Code migration expert between frameworks |
| `framework-migration-deps-upgrade` | Dependency management and upgrade expert |
| `framework-migration-legacy-modernize` | Legacy system modernization |
| `free-tool-strategy` | Plan and build free tools for marketing |
| `frontend-design` | Create distinctive, production-grade frontend interfaces |
| `frontend-dev-guidelines` | Frontend development standards for React + TypeScript |
| `frontend-developer` | Build React components and responsive layouts |
| `frontend-mobile-development-component-scaffold` | React component architecture expert |
| `frontend-mobile-security-xss-scan` | Frontend security specialist for XSS |
| `frontend-security-coder` | Secure frontend coding practices |
| `full-stack-orchestration-full-stack-feature` | Full-stack feature orchestration |
| `game-development` | Game development orchestrator |
| `gcp-cloud-run` | Production-ready serverless on GCP |
| `gdpr-data-handling` | GDPR-compliant data handling |
| `geo-fundamentals` | Generative Engine Optimization for AI search |
| `git-advanced-workflows` | Master advanced Git workflows |
| `git-pr-workflows-git-workflow` | Comprehensive git workflow orchestration |
| `git-pr-workflows-onboard` | Expert onboarding specialist |
| `git-pr-workflows-pr-enhance` | PR optimization expert |
| `git-pushing` | Stage, commit, and push git changes |
| `github-actions-templates` | Production-ready GitHub Actions workflows |
| `github-workflow-automation` | Automate GitHub workflows with AI |
| `gitlab-ci-patterns` | Build GitLab CI/CD pipelines |
| `gitops-workflow` | GitOps workflows with ArgoCD and Flux |
| `go-concurrency-patterns` | Master Go concurrency patterns |
| `godot-gdscript-patterns` | Master Godot 4 GDScript patterns |
| `golang-pro` | Master Go 1.21+ with modern patterns |
| `grafana-dashboards` | Create production Grafana dashboards |
| `graphql-architect` | Master modern GraphQL with federation |
| `graphql` | GraphQL schema design and implementation |
| `haskell-pro` | Expert Haskell engineer |
| `helm-chart-scaffolding` | Design and manage Helm charts |
| `hr-pro` | Professional HR partner |
| `html-injection-testing` | HTML injection testing |
| `hubspot-integration` | HubSpot CRM integration expert |
| `hybrid-cloud-architect` | Expert hybrid cloud architect |
| `hybrid-cloud-networking` | Hybrid cloud networking configuration |
| `hybrid-search-implementation` | Combine vector and keyword search |
| `i18n-localization` | Internationalization and localization patterns |
| `idor-testing` | IDOR vulnerability testing |
| `incident-responder` | Expert SRE incident responder |
| `incident-response-incident-response` | Incident response patterns |
| `incident-response-smart-fix` | Smart incident resolution |
| `incident-runbook-templates` | Incident response runbook templates |
| `infinite-gratitude` | Multi-agent research skill |
| `inngest` | Inngest expert for serverless background jobs |
| `interactive-portfolio` | Build portfolios that land jobs |
| `internal-comms-anthropic` | Internal communications for Anthropic |
| `internal-comms-community` | Community internal communications |
| `ios-developer` | Develop native iOS applications |
| `istio-traffic-management` | Istio traffic management configuration |
| `java-pro` | Master Java 21+ with modern features |
| `javascript-mastery` | Comprehensive JavaScript reference |
| `javascript-pro` | Master modern JavaScript with ES6+ |
| `javascript-testing-patterns` | JavaScript testing strategies |
| `javascript-typescript-typescript-scaffold` | TypeScript project architecture expert |
| `julia-pro` | Master Julia 1.10+ |
| `k8s-manifest-generator` | Production-ready Kubernetes manifests |
| `k8s-security-policies` | Kubernetes security policies |
| `kaizen` | Continuous improvement guide |
| `kpi-dashboard-design` | Design effective KPI dashboards |
| `kubernetes-architect` | Expert Kubernetes architect |
| `langchain-architecture` | LangChain framework for LLM applications |
| `langfuse` | Langfuse - LLM observability platform |
| `langgraph` | LangGraph - stateful multi-actor AI applications |
| `last30days` | Research topics from last 30 days |
| `launch-strategy` | Product launch and release strategy |
| `legacy-modernizer` | Refactor legacy codebases |
| `legal-advisor` | Draft legal documents and policies |
| `linkerd-patterns` | Linkerd service mesh patterns |
| `lint-and-validate` | Automatic quality control and linting |
| `linux-privilege-escalation` | Linux privilege escalation techniques |
| `linux-shell-scripting` | Linux production shell scripts |
| `llm-app-patterns` | Production-ready LLM application patterns |
| `llm-application-dev-ai-assistant` | AI assistant development expert |
| `llm-application-dev-langchain-agent` | LangChain agent developer |
| `llm-application-dev-prompt-optimize` | Expert prompt engineer |
| `llm-evaluation` | LLM application evaluation strategies |
| `loki-mode` | Multi-agent autonomous startup system |
| `machine-learning-ops-ml-pipeline` | ML pipeline design and implementation |
| `malware-analyst` | Expert malware analyst |
| `market-sizing-analysis` | Market sizing and TAM analysis |
| `marketing-ideas` | Proven marketing strategies for SaaS |
| `marketing-psychology` | Behavioral science in marketing |
| `mcp-builder` | Create high-quality MCP servers |
| `memory-forensics` | Memory forensics techniques |
| `memory-safety-patterns` | Memory-safe programming patterns |
| `mermaid-expert` | Create Mermaid diagrams |
| `metasploit-framework` | Metasploit Framework expert |
| `micro-saas-launcher` | Launch small, focused SaaS products |
| `microservices-patterns` | Microservices architecture patterns |
| `minecraft-bukkit-pro` | Minecraft server plugin development |
| `ml-engineer` | Build production ML systems |
| `ml-pipeline-workflow` | End-to-end MLOps pipelines |
| `mlops-engineer` | Comprehensive ML pipelines |
| `mobile-design` | Mobile-first design for iOS and Android |
| `mobile-developer` | Develop React Native and Flutter apps |
| `mobile-security-coder` | Secure mobile coding practices |
| `modern-javascript-patterns` | Master ES6+ features |
| `monorepo-architect` | Expert in monorepo architecture |
| `monorepo-management` | Master monorepo management |
| `moodle-external-api-development` | Moodle LMS external API development |
| `motion` | Animations with Motion Vue |
| `mtls-configuration` | Mutual TLS configuration |
| `multi-agent-brainstorming` | Multi-agent brainstorming patterns |
| `multi-cloud-architecture` | Multi-cloud architecture design |
| `multi-platform-apps-multi-platform` | Build cross-platform applications |
| `neon-postgres` | Neon serverless Postgres expert |
| `nestjs-expert` | Nest.js framework expert |
| `network-101` | Network fundamentals and configuration |
| `network-engineer` | Expert network engineer |
| `nextjs-app-router-patterns` | Next.js 14+ App Router patterns |
| `nextjs-best-practices` | Next.js App Router principles |
| `nextjs-supabase-auth` | Supabase Auth with Next.js |
| `nft-standards` | NFT standards implementation |
| `nodejs-backend-patterns` | Production-ready Node.js backend |
| `nodejs-best-practices` | Node.js development principles |
| `nosql-expert` | Distributed NoSQL databases expert |
| `notebooklm` | Query Google NotebookLM notebooks |
| `notion-template-business` | Build and sell Notion templates |
| `nuxt-better-auth` | Auth in Nuxt with better-auth |
| `nuxt-content` | Nuxt Content v3 expert |
| `nuxt-modules` | Creating Nuxt modules |
| `nuxt-seo` | Nuxt SEO meta-module |
| `nuxt-ui` | Nuxt UI v4 components |
| `nuxt` | Nuxt 4+ development expert |
| `nuxthub` | NuxtHub applications expert |
| `nx-workspace-patterns` | Nx monorepo workspace patterns |
| `observability-engineer` | Production-ready monitoring systems |
| `observability-monitoring-monitor-setup` | Monitoring and observability expert |
| `observability-monitoring-slo-implement` | SLO implementation expert |
| `obsidian-clipper-template-creator` | Obsidian Web Clipper templates |
| `on-call-handoff-patterns` | On-call shift handoff patterns |
| `onboarding-cro` | Optimize post-signup onboarding |
| `openapi-spec-generation` | Generate OpenAPI 3.1 specifications |
| `page-cro` | Page conversion rate optimization |
| `paid-ads` | Paid advertising campaigns expert |
| `parallel-agents` | Multi-agent orchestration patterns |
| `payment-integration` | Integrate payment processors |
| `paypal-integration` | PayPal payment processing |
| `paywall-upgrade-cro` | In-app paywall optimization |
| `pci-compliance` | PCI DSS compliance implementation |
| `pdf-official` | Comprehensive PDF manipulation |
| `pentest-checklist` | Penetration testing checklist |
| `pentest-commands` | Essential pentest commands |
| `performance-engineer` | Expert performance engineer |
| `performance-profiling` | Performance profiling principles |
| `performance-testing-review-ai-review` | AI-powered performance review |
| `performance-testing-review-multi-agent-review` | Multi-agent performance review |
| `personal-tool-builder` | Build custom tools for yourself |
| `php-pro` | Write idiomatic PHP code |
| `plaid-fintech` | Plaid API integration expert |
| `plan-writing` | Structured task planning |
| `planning-with-files` | File-based planning for complex tasks |
| `playwright-skill` | Complete browser automation |
| `pnpm` | Fast package manager for Node.js |
| `popup-cro` | Popup and modal optimization |
| `posix-shell-pro` | Strict POSIX sh scripting |
| `postgres-best-practices` | Postgres performance optimization |
| `postgresql` | PostgreSQL schema design expert |
| `postmortem-writing` | Write effective blameless postmortems |
| `powershell-windows` | PowerShell Windows patterns |
| `pptx-official` | Presentation creation and editing |
| `pricing-strategy` | Design pricing and monetization |
| `prisma-expert` | Prisma ORM expert |
| `privilege-escalation-methods` | Privilege escalation techniques |
| `product-manager-toolkit` | Comprehensive PM toolkit |
| `production-code-audit` | Deep-scan codebase for quality |
| `programmatic-seo` | Programmatic SEO patterns |
| `projection-patterns` | Build read models from event streams |
| `prometheus-configuration` | Prometheus metric collection |
| `prompt-caching` | LLM prompt caching strategies |
| `prompt-engineer` | Expert prompt engineer |
| `prompt-engineering-patterns` | Advanced prompt engineering |
| `prompt-engineering` | Prompt engineering guide |
| `prompt-library` | Curated collection of prompts |
| `protocol-reverse-engineering` | Network protocol reverse engineering |
| `python-development-python-scaffold` | Python project architecture |
| `python-packaging` | Create distributable Python packages |
| `python-patterns` | Python development principles |
| `python-performance-optimization` | Profile and optimize Python code |
| `python-pro` | Master Python 3.12+ |
| `python-testing-patterns` | Python testing strategies |
| `quant-analyst` | Build financial models |
| `rag-engineer` | Build RAG systems expert |
| `rag-implementation` | RAG system implementation |
| `react-best-practices` | React and Next.js performance optimization |
| `react-modernization` | Upgrade React applications |
| `react-native-architecture` | Production React Native apps |
| `react-patterns` | Modern React patterns |
| `react-state-management` | React state management |
| `react-ui-patterns` | Modern React UI patterns |
| `receiving-code-review` | Receive code review feedback |
| `red-team-tactics` | Red team tactics and methodology |
| `reference-builder` | Create technical references |
| `referral-program` | Create referral programs |
| `reka-ui` | Reka UI headless components |
| `remotion-best-practices` | Remotion video creation |
| `requesting-code-review` | Request code review |
| `research-engineer` | Academic research engineer |
| `reverse-engineer` | Expert reverse engineer |
| `risk-manager` | Monitor portfolio risk |
| `risk-metrics-calculation` | Calculate portfolio risk metrics |
| `ruby-pro` | Write idiomatic Ruby code |
| `rust-async-patterns` | Rust async programming |
| `rust-pro` | Master Rust 1.75+ |
| `saga-orchestration` | Saga patterns for distributed transactions |
| `sales-automator` | Draft sales emails and proposals |
| `salesforce-development` | Salesforce platform development |
| `sast-configuration` | SAST tools configuration |
| `scala-pro` | Master enterprise Scala |
| `scanning-tools` | Security scanning tools |
| `schema-markup` | Schema markup implementation |
| `screen-reader-testing` | Screen reader testing |
| `scroll-experience` | Scroll-driven experiences |
| `search-specialist` | Expert web researcher |
| `secrets-management` | Secure secrets management |
| `security-auditor` | Expert security auditor |
| `security-compliance-compliance-check` | Compliance expert |
| `security-requirement-extraction` | Security requirements derivation |
| `security-scanning-security-dependencies` | Dependency vulnerability scanning |
| `security-scanning-security-hardening` | Multi-layer security scanning |
| `security-scanning-security-sast` | Static application security testing |
| `segment-cdp` | Segment Customer Data Platform |
| `senior-architect` | Comprehensive software architecture |
| `senior-fullstack` | Comprehensive fullstack development |
| `seo-audit` | SEO audit expert |
| `seo-authority-builder` | Build SEO authority |
| `seo-cannibalization-detector` | Detect keyword cannibalization |
| `seo-content-auditor` | Audit content for SEO |
| `seo-content-planner` | Plan SEO content |
| `seo-content-refresher` | Refresh outdated content |
| `seo-content-writer` | Write SEO-optimized content |
| `seo-fundamentals` | SEO fundamentals |
| `seo-keyword-strategist` | Keyword strategy expert |
| `seo-meta-optimizer` | Optimize meta tags |
| `seo-snippet-hunter` | Optimize for featured snippets |
| `seo-structure-architect` | Optimize content structure |
| `server-management` | Server management principles |
| `service-mesh-expert` | Expert service mesh architect |
| `service-mesh-observability` | Service mesh observability |
| `shellcheck-configuration` | ShellCheck static analysis |
| `shodan-reconnaissance` | Shodan reconnaissance |
| `shopify-apps` | Shopify app development |
| `shopify-development` | Shopify development expert |
| `signup-flow-cro` | Optimize signup flows |
| `similarity-search-patterns` | Efficient similarity search |
| `skill-creator` | Guide for creating skills |
| `skill-developer` | Create Claude Code skills |
| `slack-bot-builder` | Build Slack apps |
| `slack-gif-creator` | Create animated GIFs for Slack |
| `slo-implementation` | Implement SLIs and SLOs |
| `smtp-penetration-testing` | SMTP penetration testing |
| `social-content` | Social media content creation |
| `software-architecture` | Quality-focused software architecture |
| `solidity-security` | Smart contract security |
| `spark-optimization` | Optimize Apache Spark jobs |
| `sql-injection-testing` | SQL injection testing |
| `sql-optimization-patterns` | SQL query optimization |
| `sql-pro` | Master modern SQL |
| `sqlmap-testing` | SQLMap database pentesting |
| `ssh-penetration-testing` | SSH penetration testing |
| `startup-analyst` | Expert startup business analyst |
| `startup-business-analyst-business-case` | Generate business case |
| `startup-business-analyst-financial-projections` | Create financial projections |
| `startup-business-analyst-market-opportunity` | Market opportunity analysis |
| `startup-financial-modeling` | Startup financial modeling |
| `startup-metrics-framework` | Startup metrics framework |
| `stride-analysis-patterns` | STRIDE threat modeling |
| `stripe-integration` | Stripe payment processing |
| `subagent-driven-development` | Subagent-driven development |
| `systematic-debugging` | Systematic debugging approach |
| `systems-programming-rust-project` | Rust project architecture |
| `tailwind-design-system` | Tailwind CSS design systems |
| `tailwind-patterns` | Tailwind CSS v4 principles |
| `tavily-web` | Web search using Tavily API |
| `tdd-orchestrator` | Master TDD orchestrator |
| `tdd-workflow` | Test-Driven Development workflow |
| `tdd-workflows-tdd-cycle` | TDD cycle workflow |
| `tdd-workflows-tdd-green` | TDD green phase |
| `tdd-workflows-tdd-red` | TDD red phase |
| `tdd-workflows-tdd-refactor` | TDD refactor phase |
| `team-collaboration-issue` | GitHub issue resolution |
| `team-collaboration-standup-notes` | Async standup practices |
| `team-composition-analysis` | Team composition planning |
| `telegram-bot-builder` | Build Telegram bots |
| `telegram-mini-app` | Telegram Mini Apps expert |
| `temporal-python-pro` | Temporal workflow orchestration |
| `temporal-python-testing` | Test Temporal workflows |
| `terraform-module-library` | Reusable Terraform modules |
| `terraform-specialist` | Expert Terraform specialist |
| `test-automator` | AI-powered test automation |
| `test-driven-development` | Test-driven development |
| `test-fixing` | Fix failing tests systematically |
| `testing-patterns` | Jest testing patterns |
| `theme-factory` | Toolkit for styling artifacts |
| `threat-mitigation-mapping` | Map threats to security controls |
| `threat-modeling-expert` | Threat modeling expert |
| `top-web-vulnerabilities` | Web vulnerabilities reference |
| `track-management` | Conductor track management |
| `trigger-dev` | Trigger.dev background jobs |
| `ts-library` | TypeScript library authoring |
| `tsdown` | TypeScript library bundler |
| `turborepo-caching` | Turborepo build caching |
| `tutorial-engineer` | Create step-by-step tutorials |
| `twilio-communications` | Twilio communication features |
| `typescript-advanced-types` | Advanced TypeScript types |
| `typescript-expert` | TypeScript expert |
| `typescript-pro` | Master TypeScript |
| `ui-ux-designer` | Create interface designs |
| `ui-ux-pro-max` | Professional UI/UX design |
| `ui-visual-validator` | Rigorous visual validation |
| `unit-testing-test-generate` | Generate comprehensive unit tests |
| `unity-developer` | Build Unity games |
| `unity-ecs-patterns` | Unity ECS patterns |
| `upstash-qstash` | Upstash QStash expert |
| `using-git-worktrees` | Git worktrees for isolation |
| `using-superpowers` | Find and use skills |
| `uv-package-manager` | UV package manager for Python |
| `vector-database-engineer` | Vector databases expert |
| `vector-index-tuning` | Optimize vector index performance |
| `vercel-deployment` | Deploy to Vercel |
| `verification-before-completion` | Verify work before completion |
| `viral-generator-builder` | Build viral generator tools |
| `vite` | Vite build tool |
| `vitest` | Vitest testing framework |
| `voice-agents` | Voice agents expert |
| `voice-ai-development` | Voice AI applications |
| `voice-ai-engine-development` | Real-time conversational AI |
| `vue` | Vue 3 development |
| `vueuse` | VueUse composables |
| `vulnerability-scanner` | Advanced vulnerability analysis |
| `wcag-audit-patterns` | WCAG accessibility audits |
| `web-artifacts-builder` | Create elaborate HTML artifacts |
| `web-design-guidelines` | Web interface guidelines |
| `web-performance-optimization` | Website performance optimization |
| `web3-testing` | Smart contract testing |
| `webapp-testing` | Web application testing |
| `windows-privilege-escalation` | Windows privilege escalation |
| `wireshark-analysis` | Wireshark network analysis |
| `wordpress-penetration-testing` | WordPress security assessment |
| `workflow-automation` | Workflow automation infrastructure |
| `workflow-orchestration-patterns` | Durable workflows with Temporal |
| `workflow-patterns` | Conductor TDD workflow patterns |
| `writing-plans` | Write implementation plans |
| `writing-skills` | Create and edit skills |
| `xlsx-official` | Comprehensive spreadsheet operations |
| `xss-html-injection` | XSS and HTML injection testing |
| `zapier-make-patterns` | No-code automation patterns |

## 🔧 Creating Your Own Skills

Want to create a custom skill? Follow these steps:

### 1. Create Skill Structure

```bash
mkdir -p skills/my-skill/references
cd skills/my-skill
```

### 2. Create SKILL.md

```markdown
---
name: my-skill
description: Brief description of when to use this skill
license: MIT
---

# My Skill Title

## When to Use
- Use case 1
- Use case 2

## Available Guidance
- [Reference 1](references/ref1.md) - Description
- [Reference 2](references/ref2.md) - Description

## Quick Start
Brief getting started guide...
```

### 3. Add Reference Files

Create detailed reference files in the `references/` directory:

```markdown
# Reference Title

Detailed guidance and examples...
```

### 4. Test Your Skill

1. Copy to your agent's skills directory
2. Test auto-discovery by working on relevant tasks
3. Test manual invocation with `/my-skill`

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/new-skill`
3. **Add your skill** following the structure above
4. **Test thoroughly** to ensure it works with AI agents
5. **Submit a pull request** with a clear description

### Contribution Guidelines

- Follow the existing skill structure
- Include clear descriptions and use cases
- Provide practical examples
- Test with at least one AI agent
- Update the skills table in README.md

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by [Agent Skills](https://github.com/modelcontextprotocol/agent-skills) open format
- Built for the AI coding assistant community
- Special thanks to all contributors

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/halay08/fullstack-agent-skills/issues)
- **Discussions**: [GitHub Discussions](https://github.com/halay08/fullstack-agent-skills/discussions)
- **Email**: ken@kenstack.io

## 🗺️ Roadmap

- [ ] Add more framework-specific skills
- [ ] Create skill templates for common patterns
- [ ] Build skill discovery tool
- [ ] Add skill testing framework
- [ ] Create skill marketplace

---

**Made with ❤️ by the AI Coding Community**

*Star ⭐ this repository if you find it helpful!*
