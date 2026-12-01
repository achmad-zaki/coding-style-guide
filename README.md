# Coding Standards

Personal coding standards, architectural guidelines, and development best practices for building clean, maintainable, scalable, and production-ready software.

This repository serves as my personal engineering handbook, providing consistent development conventions across different technologies, frameworks, and application architectures.

It is designed for both manual development and AI-assisted development using tools such as Codex, OpenCode, and other AI coding agents.

## Philosophy

Good software is not defined by how complex its architecture is, but by how easy it is to understand, maintain, extend, and verify.

The standards in this repository are guided by the following principles:

- **KISS** — Keep implementations simple and understandable.
- **YAGNI** — Build only what is currently needed.
- **DRY** — Avoid unnecessary duplication.
- **Single Responsibility** — Give each module a clear responsibility.
- **Separation of Concerns** — Keep business logic, data access, and presentation separate.
- **Consistency over Preference** — Follow established conventions throughout the project.
- **Security by Default** — Consider security from the beginning.
- **Performance by Design** — Optimize based on actual needs and measurements.
- **No Overengineering** — Avoid unnecessary abstractions, dependencies, and architectural layers.

## Objectives

- Establish consistent coding conventions across projects.
- Maintain predictable and organized project structures.
- Improve code readability and maintainability.
- Reduce repetitive architectural decisions.
- Prevent unnecessary complexity and technical debt.
- Provide clear technical guidelines for AI coding agents.
- Accelerate development without compromising software quality.

## Available Standards

| Technology | Architecture       | Status    | Documentation                                               |
| ---------- | ------------------ | --------- | ----------------------------------------------------------- |
| Next.js    | Fullstack Monolith | Available | [Coding Style](./nextjs/fullstack-monolith/CODING-STYLE.md) |

Additional standards will be introduced as new technologies and architectures are adopted.

## Repository Structure

```text
coding-standards/
├── README.md
└── nextjs/
    └── fullstack-monolith/
        └── CODING-STYLE.md
```

Each technology may contain multiple coding standards depending on its application architecture and development requirements.

## What Each Standard Covers

Each `CODING-STYLE.md` may include:

- Development principles
- Technology stack
- Application architecture
- Project folder structure
- Naming conventions
- Language-specific coding conventions
- API design and implementation
- Database conventions
- Authentication and authorization
- Validation and error handling
- Frontend architecture
- State management
- Component organization
- Security best practices
- Performance optimization
- Testing strategies
- Code formatting and linting
- Dependency management
- Git conventions
- Implementation examples
- Common anti-patterns
- Definition of Done

The scope of each document depends on the technology and architecture it describes.

## How to Use

1. Select the technology and architecture that match your project.
2. Copy the corresponding `CODING-STYLE.md` into your project root.
3. Review the standards and adjust them only when project-specific requirements justify a deviation.
4. Follow the documented conventions throughout development.
5. Reference the document in `AGENTS.md` when using AI coding agents.

### Recommended Project Documentation

| Document          | Responsibility                                        |
| ----------------- | ----------------------------------------------------- |
| `PRD.md`          | Product requirements, features, and business rules    |
| `DESIGN.md`       | UI/UX guidelines and design system                    |
| `CODING-STYLE.md` | Technical architecture and coding conventions         |
| `AGENTS.md`       | AI coding agent instructions and development workflow |

These documents serve different purposes and should complement each other without unnecessary duplication.

## AI-Assisted Development

This repository is designed to support AI-assisted software development while maintaining human control over technical decisions.

AI coding agents should:

- Read and follow the relevant coding standards before implementation.
- Understand the existing codebase before introducing changes.
- Follow established architectural patterns.
- Reuse existing components, utilities, and services.
- Avoid unnecessary abstractions and dependencies.
- Preserve existing application behavior.
- Request approval before introducing major architectural changes.
- Run relevant validation and testing before completing a task.
- Report errors, limitations, and unverified implementations.

AI should accelerate development, not introduce unnecessary complexity.

## Development Workflow

```text
Define Requirements
        |
        v
Establish Design
        |
        v
Select Coding Standards
        |
        v
Prepare Implementation Plan
        |
        v
Implement
        |
        v
Validate and Test
        |
        v
Review and Deliver
```

## Quality Standards

Every implementation should aim to be:

| Principle    | Expectation                                              |
| ------------ | -------------------------------------------------------- |
| Readable     | Easy to understand without unnecessary explanations      |
| Maintainable | Easy to modify without affecting unrelated functionality |
| Consistent   | Aligned with established project conventions             |
| Type-safe    | Uses appropriate type definitions and validation         |
| Secure       | Protects sensitive data and application resources        |
| Performant   | Avoids unnecessary computation and resource usage        |
| Testable     | Supports reliable verification of application behavior   |
| Scalable     | Can grow without requiring unnecessary complexity        |

## Versioning and Maintenance

This repository is a living collection of engineering standards.

Each document is maintained independently and may evolve based on:

- Framework and language updates.
- Changes in development practices.
- Lessons learned from real-world projects.
- Security and performance improvements.
- Improvements in AI-assisted development workflows.

Changes should be intentional, documented, and supported by clear technical reasoning.

Repository commits follow the Conventional Commits specification.

## Disclaimer

These standards are opinionated and reflect my personal development preferences and engineering decisions.

They are not intended to be universal rules for every software project. Different requirements, team structures, and technical constraints may justify different approaches.

The goal is consistency, simplicity, and maintainability — not rigid adherence to rules at the expense of practical solutions.

---

**Write clean code. Build with purpose. Keep it simple.**
