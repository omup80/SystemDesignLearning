---
name: code-review
description: Run a structured code review on the current system checking OOP, distributed design, and code quality
disable-model-invocation: true
---

# Code Review Checklist

Run a thorough review of the recent implementation and check each section.
Report findings as: 🔴 Critical / 🟡 Warning / 🟢 Suggestion

---

## 1. OOP & SOLID Principles

### Single Responsibility
- [ ] Does each class have exactly one reason to change?
- [ ] Is business logic in the service layer (not controllers, not repositories)?
- [ ] Are email/SMS/notification concerns separated from business logic?

### Open/Closed
- [ ] Can new behavior be added without modifying existing classes?
- [ ] Are there if-else or switch chains that should be a Strategy or Factory?

### Liskov Substitution
- [ ] Can every subclass substitute its parent without breaking the program?
- [ ] Do any overridden methods weaken preconditions or strengthen postconditions?

### Interface Segregation
- [ ] Are there fat interfaces forcing classes to implement unused methods?
- [ ] Should any interface be split into smaller, focused interfaces?

### Dependency Inversion
- [ ] Do high-level classes depend on abstractions (interfaces), not concrete classes?
- [ ] Is there any `new ConcreteClass()` inside a service that should be injected?

---

## 2. Design Patterns

- [ ] Is the right pattern used for the problem?
- [ ] Is Strategy used where there are multiple interchangeable algorithms?
- [ ] Is Factory used where object creation is complex?
- [ ] Is Observer used for event-driven dependencies?
- [ ] Is there any pattern misuse — unnecessary complexity added?

---

## 3. Spring Boot Conventions

- [ ] Constructor injection everywhere — no `@Autowired` on fields
- [ ] All services have interfaces — no direct implementation dependencies
- [ ] No business logic in `@RestController` classes
- [ ] All endpoints return `ResponseEntity<?>` with correct HTTP status codes
- [ ] `@Valid` used on all request body parameters
- [ ] `GlobalExceptionHandler` handles exceptions — no raw try-catch in controllers
- [ ] `@Slf4j` for logging — no `System.out.println()` anywhere
- [ ] No hardcoded values — use `@Value` or `application.yml` for config

---

## 4. Distributed Systems Design

- [ ] Is the rate limiting strategy correct for the use case?
- [ ] Are Redis operations atomic where needed (Lua scripts)?
- [ ] Is caching strategy appropriate (cache-aside / write-through / TTL)?
- [ ] Is there a risk of cache stampede or thundering herd?
- [ ] Are message queue consumers idempotent (safe to process same message twice)?
- [ ] Is there proper retry logic with exponential backoff?
- [ ] Are there any single points of failure in the design?
- [ ] Is the CAP trade-off explicit and correct for this system?

---

## 5. Code Quality

- [ ] No magic numbers — named constants used
- [ ] Method length under ~20 lines (if longer, should it be split?)
- [ ] Meaningful names — no single-letter variables outside loops
- [ ] No dead code or commented-out blocks
- [ ] No `TODO` comments left without tracking issue
- [ ] Custom exceptions used instead of generic `RuntimeException`
- [ ] Proper null checks or Optional usage

---

## 6. Testing

- [ ] Unit tests present for all service methods
- [ ] Test naming follows: `methodName_StateUnderTest_ExpectedBehavior`
- [ ] Happy path covered
- [ ] Edge cases covered: null input, empty collections, boundary values
- [ ] Failure scenarios covered: exceptions, invalid input
- [ ] No test depends on another test (tests are independent)
- [ ] Mocks used correctly — not mocking what should be tested

---

## 7. Security (Basic)

- [ ] No secrets, passwords, or API keys hardcoded
- [ ] No sensitive data in logs
- [ ] Input validation present on all public endpoints
- [ ] No SQL string concatenation (use parameterized queries / JPA)

---

## Summary Format

After reviewing, respond with:

### Review Summary for {SystemName}

**🔴 Critical Issues** (must fix before completing)
- (list)

**🟡 Warnings** (should fix, affects quality)
- (list)

**🟢 Suggestions** (nice to have, learning opportunities)
- (list)

**✅ What Was Done Well**
- (list — always include this section)

**Patterns/Principles to add to LEARNING_TRACKER.md:**
- (list what was learned or reinforced this session)
