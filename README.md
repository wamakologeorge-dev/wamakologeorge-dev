<div align="center">

# George Wamakolo

### Creator and developer of Amosclaud

**Building an autonomous software-programming ecosystem: a programming language, Self-Agent Programmer, SpaceCodeMe development computer, and self-hosted developer platform.**

</div>

## What I am building

My primary project is **Amosclaud**.

The goal is larger than an AI chat assistant or a deployment dashboard. Amosclaud is being developed as a complete programming environment where a developer can create software, work with repositories and files, use a cloud or self-hosted terminal, run and debug programs, verify changes, collaborate with an autonomous programmer, and operate applications from one platform.

```text
Developer
   ↓
Amosclaud
   ├── Programming Language (.amos)
   ├── Self-Agent Programmer
   ├── SpaceCodeMe
   ├── Terminal + Runtime
   ├── Repositories + Projects
   ├── Build / Test / Debug / Verify
   ├── Applications + Integrations
   └── Deployment + Observability
```

## Amosclaud Programming Language

I am establishing **Amosclaud Programming Language** as a real language project with `.amos` source files.

The target toolchain includes a lexer, parser, AST, executable runtime, functions, modules, packages, tests, formatter, diagnostics, debugger, language-server/editor integration, standard library, package management, interoperability with existing languages, and governed agent-programming constructs.

The language is under active design and implementation. I distinguish the specification from features that have actually been implemented and verified.

## Amosclaud Self-Agent Programmer

The **Amosclaud Self-Agent Programmer** is designed to go beyond generating code in chat. With explicit workspace authority it should be able to:

- understand a software objective;
- inspect a repository;
- create and edit files;
- use the terminal;
- build and run software;
- execute tests and quality checks;
- debug failures;
- repair code;
- verify the result with real evidence;
- prepare governed commits and pull requests;
- work with deployments and runtime diagnostics when authorized.

The goal is autonomous engineering with verification and permissions, not unrestricted access and not text-only claims of success.

## SpaceCodeMe

**Amosclaud SpaceCodeMe** is the development-computer/workspace direction of the platform: files, editors, persistent terminals, project tools, ports, problems, connectors, debugging, Git operations, agent collaboration and execution environments accessible through the Amosclaud experience.

I want Amosclaud itself to be the developer's control center. GitHub, model providers and hosting services can be connected tools without becoming the identity of the Amosclaud product.

## Local-first and self-hosted

A core design goal is that Amosclaud can operate on developer-controlled infrastructure. Projects, workspaces, storage, execution and agents should be able to run on authorized local or self-hosted computers while optionally connecting to hosted Amosclaud services.

The platform currently uses and integrates existing infrastructure while the native Amosclaud runtime, application, action, token, workspace and execution contracts continue to develop.

## Engineering principles

**Real execution over simulated success.** Generated code is not finished software until relevant commands and verification produce evidence.

**Developer authority.** Agents receive bounded permissions instead of assuming unrestricted access.

**Provider independence.** External services are integrations. The architecture should remain capable of operating on Amosclaud-controlled or developer-controlled infrastructure.

**One programming ecosystem.** Language, agent, workspace, terminal, repositories, applications, execution, verification and deployment should cooperate instead of behaving like unrelated products.

## Main project

### Amosclaud

The main repository contains the evolving autonomous programming platform, including Python services, APIs, repository tooling, cloud-terminal foundations, autonomous-agent components, verification and repair systems, Docker/self-hosting support, pipeline orchestration, telemetry and developer tooling.

Repository: https://github.com/wamakologeorge-dev/amosclaude-clean

Website: https://amosclaud.com

## Current direction

```text
.amos source / developer request
             ↓
     Amosclaud Programmer
             ↓
        SpaceCodeMe
             ↓
 files + terminal + runtimes
             ↓
 build + test + debug + repair
             ↓
         verification
             ↓
 application / patch / PR / deployment
```

Amosclaud is under active development. I prefer to describe unfinished capabilities as under development rather than present roadmap work as already complete.

## Technology

The project currently works across Python, FastAPI, Docker, web technologies, repository automation, CI/CD, AI/model integrations, execution runtimes, storage and self-hosted infrastructure. The technology stack can evolve as the native Amosclaud language and runtime mature.

## Vision

I am building toward a future where a developer can open Amosclaud and say what they want to create—or write it directly in Amosclaud code—and the platform can provide the programming environment and authorized autonomous programmer needed to turn that objective into verified software.

<div align="center">

### Build. Run. Debug. Repair. Verify. Operate.

**Amosclaud — software programming with an autonomous engineering partner.**

</div>
