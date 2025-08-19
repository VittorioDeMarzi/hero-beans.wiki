## Description

This page provides a guide for setting up and using logging in our `Kotlin + Spring Boot` services deployed on `AWS`.

## **1. Why logging?**
* **Debugging:** understand what happened and why.
* **Operations:** investigate incidents in production.
* **Analytics:** measure flows and performance (with structured logs).

## **2. Log levels (rules)**
* **TRACE** – ultra‑detailed steps (usually off).

* **DEBUG** – developer details (enable locally / during incidents).

* **INFO** – key business events (default in prod).
  _Examples:_ order created, payment sent, user authenticated.

* **WARN** – something unexpected, but system continues.
  _Example:_ fallback used, slow external call.

* **ERROR** – failures that require attention; always log with exception.

**Do not log:** passwords, tokens, secrets.

## **3. Dependencies**
Spring Boot already brings SLF4J + Logback. Optionally add Kotlin Logging for nicer syntax.
```Kotlin
dependencies {
implementation("io.github.microutils:kotlin-logging-jvm:3.0.5")
}
```

## **4. Base configuration** (`application.properties`)
```Kotlin
# Global level
logging.level.root=INFO
# Our package (adjust)
logging.level.com.example=DEBUG
# Console pattern with MDC map
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level %logger{36} - %msg%n
```

## 5. Using Kotlin Logging
```Kotlin
import mu.KotlinLogging
private val log = KotlinLogging.logger {}


class OrderService {
fun placeOrder(id: Long) {
log.info { "Placing order id=$id" }
try { /* ... */ }
catch (ex: Exception) {log.error(ex) { "Failed order id=$id" }}
}
}
```












