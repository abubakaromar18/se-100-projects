# SE 100 Projects

**100 software engineering projects showcasing major concepts and coding skills: one complete, tested project a day.**

This repository is a long-running portfolio series. Each project is a small but real piece of software. It is built to demonstrate a specific software engineering idea, such as a design pattern, a concurrency model or an architectural style, and it's written the way production code should be: clean structure, error handling, configuration and automated tests that actually run.

The projects progress from **Starter** to **Intermediate** to **Advanced**. They span many languages and ecosystems, so the collection as a whole shows both breadth and depth.

---

## What each project includes

Every folder under [`projects/`](projects/) is self-contained and follows the same standard:

| Part | What you'll find |
|---|---|
| **Source code** | Idiomatic code in the project's language, with separation of concerns, clear naming and comments that explain *why* |
| **Tests** | Automated unit and integration tests, runnable with one command |
| **Build files** | The ecosystem's standard tooling (`package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml`, `pom.xml`, `.csproj`, `CMakeLists.txt`, `Makefile`, …) |
| **README** | What it does, the concepts it demonstrates, design decisions and trade-offs, an architecture sketch, build/run/test steps, example output and ideas for extensions |

## Concepts covered

- **Foundations:** data structures and algorithms, complexity, recursion, memory management
- **Design:** object-oriented and functional programming, SOLID, Gang of Four design patterns, clean and hexagonal architecture, refactoring
- **Testing:** TDD, unit, integration and property-based testing, mocking and test doubles
- **Concurrency:** threads, async/await, actors, channels, locks, lock-free structures, parallelism
- **Networking and APIs:** TCP/UDP, HTTP, REST, gRPC, WebSockets, rate limiting, API design
- **Data:** SQL, indexing, transactions, ORMs, caching, key-value stores, event sourcing
- **Distributed systems:** message queues, consensus, replication, consistent hashing, retries and idempotency
- **Systems:** compilers and interpreters, parsers, virtual machines, operating-system concepts, file systems
- **Security (defensive):** authentication, hashing, encryption, input validation, secure coding
- **DevOps and operations:** containers, CI pipelines, configuration, logging, metrics, tracing, profiling and performance

## Languages

| Language | Projects |
|---|---|
| Python | 20 |
| Java | 20 |
| C# | 20 |
| C / C++ | 20 |
| SQL | 10 |
| Shell scripting (Bash) | 10 |

## Repository layout

```
se-100-projects/
├── README.md        ← this file, plus the table of built projects
├── PROJECTS.md      ← the full list of 100 projects, ticked off as they're built
└── projects/
    ├── 001-…/
    ├── 002-…/
    └── …
```

## Running a project

Open any project folder and follow its README. Most projects build and test with the ecosystem's standard commands, for example:

```bash
cd projects/NNN-project-name
# Python
pip install -e . && pytest
# Java
mvn test            # or: ./gradlew test
# C#
dotnet test
# C / C++
cmake -B build && cmake --build build && ctest --test-dir build
# SQL
make test           # runs the schema, seed data and query tests
# Shell
bats tests/
```

## How this repo is built

The projects are generated on a daily schedule with an AI coding assistant (Claude), following a fixed quality bar: complete working code, passing tests and documentation for every project. The goal is to study and showcase how core software engineering concepts look in real, runnable code.

Companion repos: [cs-projects](https://github.com/abubakaromar18/cs-projects) · [software-engineering](https://github.com/abubakaromar18/software-engineering) · [Gaming_Development](https://github.com/abubakaromar18/Gaming_Development)

---

## Built projects

| # | Project | Stack | Level |
|---|---|---|---|
