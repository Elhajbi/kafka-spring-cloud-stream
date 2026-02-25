# Kafka Spring Cloud Stream

A Spring Boot application demonstrating event-driven architecture and real-time stream processing using **Apache Kafka** and **Spring Cloud Stream**.

The project implements a page event tracking and analytics system that publishes page view events to Kafka topics, processes them with Kafka Streams (windowed aggregation), and exposes real-time analytics via Server-Sent Events (SSE).

## Architecture

```
┌─────────────────────┐
│  pageEventSupplier  │  (Generates random events every 200ms)
│  (Supplier)         │
└──────────┬──────────┘
           │
           ▼ (T3 topic)
┌──────────────────────────────────────┐
│   KStreamFunction (Function)         │
│   - Filter duration > 100ms          │
│   - Group by page name               │
│   - Tumbling window: 5 seconds       │
│   - Count per window                 │
│   - State Store: "count-store"       │
└──────────┬──────────┬────────────────┘
           │          │
        (T4 topic)  (State Store)
                      │
                      ▼
          ┌───────────────────────┐
          │  GET /analytics       │
          │  (Server-Sent Events) │
          └───────────────────────┘

┌─────────────────────┐
│ pageEventConsumer   │  (Logs events to console)
│ (Consumer)          │
└──────────▲──────────┘
           │ (T1 topic)
           │
    GET /publish?name=...&topic=T1
```

## Tech Stack

| Technology | Version |
|---|---|
| Java | 21 |
| Spring Boot | 4.0.1 |
| Spring Cloud | 2025.1.0 |
| Spring Cloud Stream | Kafka & Kafka Streams Binders |
| Apache Kafka | 7.3.0 (Confluent) |
| Docker & Docker Compose | - |
| Maven | 3.x (wrapper included) |
| Lombok | - |

## Project Structure

```
src/main/java/org/example/kafkaspringcloudstream/
├── KafkaSpringCloudStreamApplication.java   # Main entry point
├── controllers/
│   └── PageEventController.java             # REST endpoints (publish & analytics)
├── events/
│   └── PageEvent.java                       # Event model (Java record)
└── handlers/
    └── PageEventHandler.java                # Stream function definitions
```

## Prerequisites

- **Java 21**
- **Docker & Docker Compose**

## Getting Started

### 1. Start Kafka Infrastructure

```bash
docker-compose up -d
```

This starts **Zookeeper** and a **Kafka Broker** (ports `2181` and `9092`).

### 2. Build the Project

```bash
./mvnw clean package -DskipTests
```

### 3. Run the Application

```bash
./mvnw spring-boot:run
```

The application starts on `http://localhost:8080`.

## API Endpoints

### Publish a Page Event

```
GET /publish?name={pageName}&topic={topicName}
```

**Example:**

```bash
curl "http://localhost:8080/publish?name=homepage&topic=T1"
```

### Real-Time Analytics (SSE)

```
GET /analytics
```

Returns a continuous stream of windowed event counts per page name, updated every second.

```bash
curl "http://localhost:8080/analytics"
```

## Kafka Topics

| Topic | Role |
|---|---|
| `T1` | Input for `pageEventConsumer` (manual publish) |
| `T3` | Output from `pageEventSupplier` / Input for `KStreamFunction` |
| `T4` | Output from `KStreamFunction` (aggregated counts) |

## Real-Time Dashboard

The application includes a built-in web dashboard at `http://localhost:8080/` that visualizes page event counts in real time using [SmoothieChart](http://smoothiecharts.org/). It connects to the `/analytics` SSE endpoint and plots live data for pages `P1` and `P2`.

## Screenshot

![Analytics Result](screenshots/result.png)

## Stop

```bash
docker-compose down
```