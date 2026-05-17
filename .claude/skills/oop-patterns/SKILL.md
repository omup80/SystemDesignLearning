---
name: oop-patterns
description: OOP design patterns and SOLID principles reference for system design projects — Kotlin examples
---

# OOP Design Patterns & SOLID Principles Reference (Kotlin)

## SOLID PRINCIPLES

### S — Single Responsibility Principle
One class = one reason to change.
```kotlin
// WRONG — UserService does too much
class UserService {
    fun registerUser() {}
    fun sendWelcomeEmail() {}  // email concern
    fun saveToDatabase() {}    // persistence concern
}

// RIGHT — each class has one job
class UserService(private val repo: UserRepository, private val email: EmailService) {
    fun registerUser(user: User) { repo.save(user); email.sendWelcome(user) }
}
class EmailService   { fun sendWelcome(user: User) {} }
class UserRepository { fun save(user: User) {} }
```

### O — Open/Closed Principle
Open for extension, closed for modification.
```kotlin
// WRONG — must modify this class to add new payment type
class PaymentProcessor {
    fun process(type: String) {
        if (type == "CREDIT") { }
        else if (type == "PAYPAL") { }
        // must modify to add CRYPTO — violates OCP
    }
}

// RIGHT — add new payment by adding a new class, not modifying existing
interface PaymentStrategy { fun pay(amount: Double) }
class CreditCardPayment : PaymentStrategy { override fun pay(amount: Double) {} }
class PayPalPayment : PaymentStrategy { override fun pay(amount: Double) {} }
class CryptoPayment : PaymentStrategy { override fun pay(amount: Double) {} }
```

### L — Liskov Substitution Principle
Subclasses must be usable wherever the parent is used without breaking the program.
```kotlin
// RIGHT — use separate abstractions instead of problematic inheritance
interface Shape { fun area(): Double }
data class Rectangle(val width: Double, val height: Double) : Shape {
    override fun area() = width * height
}
data class Square(val side: Double) : Shape {
    override fun area() = side * side
}
```

### I — Interface Segregation Principle
Don't force a class to implement methods it doesn't use.
```kotlin
// WRONG — fat interface forces Robot to implement eat/sleep
interface Worker { fun work(); fun eat(); fun sleep() }

// RIGHT — split into focused interfaces
interface Workable { fun work() }
interface Feedable { fun eat(); fun sleep() }
class Human : Workable, Feedable { override fun work() {}; override fun eat() {}; override fun sleep() {} }
class Robot : Workable { override fun work() {} }
```

### D — Dependency Inversion Principle
High-level modules should not depend on low-level modules. Both depend on abstractions.
```kotlin
// WRONG — tightly coupled to MySQL implementation
class OrderService {
    private val repo = MySQLOrderRepository() // hard dependency
}

// RIGHT — depend on abstraction, inject through constructor
interface OrderRepository { fun save(order: Order) }
class OrderService(private val repo: OrderRepository) // interface injected
class MySQLOrderRepository : OrderRepository { override fun save(order: Order) {} }
```

---

## DESIGN PATTERNS

### Strategy Pattern
Define a family of algorithms, encapsulate each one, make them interchangeable.
**Use when:** Multiple ways to do the same thing.
**Real examples:** Rate Limiter (token bucket vs sliding window), Notification (SMS vs Email vs Push)
```kotlin
interface RateLimitStrategy {
    fun isAllowed(clientId: String): Boolean
}
class TokenBucketStrategy : RateLimitStrategy {
    override fun isAllowed(clientId: String): Boolean = TODO()
}
class SlidingWindowStrategy : RateLimitStrategy {
    override fun isAllowed(clientId: String): Boolean = TODO()
}

class RateLimiter(private val strategy: RateLimitStrategy) {
    fun check(clientId: String) = strategy.isAllowed(clientId)
}
```

### Factory / Factory Method Pattern
Create objects without specifying the exact class.
**Use when:** Object creation logic is complex or depends on conditions.
**Real examples:** Notification system, ID generator
```kotlin
interface Notification { fun send() }
class EmailNotification : Notification { override fun send() {} }
class SMSNotification : Notification { override fun send() {} }
class PushNotification : Notification { override fun send() {} }

object NotificationFactory {
    fun create(type: String): Notification = when (type) {
        "EMAIL" -> EmailNotification()
        "SMS"   -> SMSNotification()
        "PUSH"  -> PushNotification()
        else    -> throw IllegalArgumentException("Unknown type: $type")
    }
}
```

### Observer Pattern
When one object changes state, all dependents are notified.
**Use when:** One-to-many dependency, event-driven systems.
**Real examples:** Notification system, News Feed, Stock Exchange
```kotlin
interface EventListener<T> { fun onEvent(event: T) }

class EventPublisher<T> {
    private val listeners = mutableListOf<EventListener<T>>()
    fun subscribe(listener: EventListener<T>) { listeners.add(listener) }
    fun publish(event: T) { listeners.forEach { it.onEvent(event) } }
}
```

### Builder Pattern
Construct complex objects step by step.
**Kotlin tip:** Use `data class` with default values + named arguments instead for simple cases.
```kotlin
// Kotlin way — named arguments replace Builder in most cases
data class NotificationRequest(
    val to: String,
    val subject: String,
    val body: String,
    val type: NotificationType = NotificationType.EMAIL,
    val priority: Int = 1
)

// Usage — clean and readable without a Builder class
val request = NotificationRequest(
    to = "user@example.com",
    subject = "Welcome",
    body = "Hello!"
)
```

### Singleton Pattern
Ensure a class has only one instance.
**Kotlin tip:** Use `object` keyword — Kotlin handles singleton natively.
```kotlin
// Kotlin way — object declaration is a singleton
object AppConfig {
    val maxConnections = 100
}

// In Spring Boot — just use @Component, Spring manages singleton lifecycle
@Component
class RateLimiterConfig(@Value("\${rate.limit.max}") val maxRequests: Int)
```

### Decorator Pattern
Add behavior to objects dynamically without changing their class.
**Use when:** Adding logging/caching/retry around services.
```kotlin
interface DataStore {
    fun get(key: String): String?
    fun put(key: String, value: String)
}

class RedisStore : DataStore {
    override fun get(key: String): String? = TODO()
    override fun put(key: String, value: String) = TODO()
}

class CachingDataStore(private val wrapped: DataStore) : DataStore {
    private val cache = mutableMapOf<String, String>()
    override fun get(key: String) = cache.getOrPut(key) { wrapped.get(key) ?: "" }
    override fun put(key: String, value: String) { cache[key] = value; wrapped.put(key, value) }
}
```

### Command Pattern
Encapsulate a request as an object.
**Use when:** Queuing requests, undo/redo, audit logs.
```kotlin
interface Command { fun execute() }

class SendMessageCommand(
    private val service: MessageService,
    private val message: Message
) : Command {
    override fun execute() = service.send(message)
}
```

### Template Method Pattern
Define the skeleton of an algorithm, let subclasses fill in the steps.
**Use when:** Multiple classes share the same algorithm structure but differ in steps.
```kotlin
abstract class NotificationSender {
    fun send(notification: Notification) {  // template method
        validate(notification)
        format(notification)
        deliver(notification)      // subclass implements this
        logDelivery(notification)
    }
    protected abstract fun deliver(notification: Notification)
    private fun validate(n: Notification) {}
    private fun format(n: Notification) {}
    private fun logDelivery(n: Notification) {}
}

class EmailSender : NotificationSender() {
    override fun deliver(notification: Notification) { /* email-specific */ }
}
```

### Chain of Responsibility Pattern
Pass request along a chain of handlers until one handles it.
**Use when:** Multiple handlers, middleware pipelines.
```kotlin
abstract class RequestHandler {
    private var next: RequestHandler? = null
    fun setNext(handler: RequestHandler): RequestHandler { next = handler; return handler }
    open fun handle(request: Request) { next?.handle(request) }
}

class AuthHandler : RequestHandler() {
    override fun handle(request: Request) {
        if (!request.isAuthenticated) throw UnauthorizedException()
        super.handle(request)
    }
}

class RateLimitHandler : RequestHandler() {
    override fun handle(request: Request) {
        if (request.isRateLimited) throw RateLimitExceededException()
        super.handle(request)
    }
}
```

---

## SEALED CLASSES — Kotlin Superpower for System Design
Use `sealed class` to model states, results, and restricted hierarchies.
```kotlin
sealed class RateLimitResult {
    object Allowed : RateLimitResult()
    data class Denied(val retryAfterSeconds: Long) : RateLimitResult()
    data class Error(val reason: String) : RateLimitResult()
}

fun handleResult(result: RateLimitResult) = when (result) {
    is RateLimitResult.Allowed -> processRequest()
    is RateLimitResult.Denied  -> ResponseEntity.status(429).build()
    is RateLimitResult.Error   -> ResponseEntity.status(500).build()
}
```

---

## QUICK PATTERN SELECTOR

| Situation | Pattern to Use |
|-----------|---------------|
| Multiple algorithms for same task | Strategy |
| Creating objects with complex logic | Factory |
| One change should notify many | Observer |
| Object has many optional fields | data class with defaults + named args |
| Only one instance should exist | Kotlin `object` or Spring `@Component` |
| Add behavior without changing class | Decorator |
| Encapsulate a request as object | Command |
| Same algorithm, different steps | Template Method |
| Chain of processing steps | Chain of Responsibility |
| Restricted set of states/results | Sealed Class |
