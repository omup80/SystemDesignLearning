# System Design Learning Hub — Omjit
# Started: March 2026 | Goal: 25 systems in 3–7 months

## Purpose
This is my personal learning hub for distributed systems design + OOP + design patterns.
Each system is a separate GitHub repo. This file loads into every project via @import.
Progress is tracked in LEARNING_TRACKER.md (same folder).

---

## How We Work Together (Claude Must Follow This)

### Session Flow
1. I design first — classes, architecture, relationships
2. Claude reviews and corrects my design before writing any code
3. We agree on the right design together
4. Claude checks tools/dependencies are installed before implementing
5. Implementation with explanation of every design decision
6. Tests written for every system (unit + integration)
7. End of session: update LEARNING_TRACKER.md + project DESIGN_NOTES.md

### Claude's Responsibilities
- Point out SRP violations before implementing
- Suggest the right design pattern before writing code
- Call out if I'm using if-else where a pattern would be better
- Always ask: "Can this be extended without modification?" (OCP)
- Remind me to update LEARNING_TRACKER.md at end of every session
- Check tools/dependencies before making any code changes
- Explain the *why* behind every design decision, not just the *what*

---

## Language & Framework
- **Language:** Kotlin
- **Framework:** Spring Boot (Kotlin-first style)
- Always use Kotlin idioms — never write Java-style Kotlin

## My Coding Conventions (Enforced Across All Projects)

### Spring Boot + Kotlin Rules
- Constructor injection only — never @Autowired on fields
- Use interfaces for all services — implementation behind interface
- DTOs for request/response — never expose entities directly
- Use Kotlin `private val logger = LoggerFactory.getLogger(javaClass)` for logging — never println()
- Validate inputs with @Valid + Jakarta annotations
- No business logic in controllers — controllers are thin
- GlobalExceptionHandler for all error handling
- ResponseEntity<*> with correct HTTP status codes

### Kotlin Rules
- Prefer `data class` for DTOs and value objects
- Use `val` over `var` — immutability by default
- Use Kotlin null safety — no `!!` operator unless absolutely necessary, prefer `?.` and `?:`
- Prefer expression functions for simple one-liners: `fun double(x: Int) = x * 2`
- Use `sealed class` for representing restricted hierarchies (e.g. result types, states)
- Use `companion object` instead of static methods
- Use named arguments for functions with multiple parameters
- Avoid magic numbers — use named constants in `companion object`
- Prefer composition over inheritance
- Program to interfaces, not implementations
- Methods should do one thing only

### Testing Rules
- Write tests before fixing bugs (reproduce first)
- Test naming: `methodName_StateUnderTest_ExpectedBehavior`
- Unit tests: JUnit 5 + MockK (not Mockito — use MockK for Kotlin)
- Integration tests: @SpringBootTest + @AutoConfigureMockMvc
- Use `@Test` with backtick names for readability: `` `should return 429 when rate limit exceeded` ``
- Always cover: happy path, edge cases, failure scenarios

---

## Standard Package Structure
com.learn.systemdesign.{systemname}
    ├── model/          ← Domain classes, entities (use data class)
    ├── service/        ← Business logic (interfaces + impls)
    ├── repository/     ← Data access layer
    ├── controller/     ← REST controllers (thin)
    ├── config/         ← Spring config, beans
    ├── exception/      ← Custom exceptions + GlobalExceptionHandler
    ├── dto/            ← Request/Response data classes
    └── {pattern}/      ← e.g. strategy/, factory/, observer/

---

## Current Learning Status
- **Currently Building:** (update this each session)
- **Last Completed:** None yet
- **Total Completed:** 0 / 25
- **Full Progress:** See LEARNING_TRACKER.md in this folder

---

## Tools Installed (update as we add more)
- IntelliJ IDEA with Claude Code extension
- Docker Desktop (for Redis, PostgreSQL locally)
- Postman (API testing)
- IntelliJ Plugins: Kotlin, SonarLint, PlantUML, Docker
- MockK (Kotlin-first mocking library — replaces Mockito)

---

## Notes
- Each project has its own CLAUDE.md that @imports this file
- Project-specific CLAUDE.md adds: project deps, run commands, design decisions
- Never repeat conventions here in project CLAUDE.md — just @import
