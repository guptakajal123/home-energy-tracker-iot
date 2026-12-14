# ⚡ HOME ENERGY INTELLIGENCE

<div align="center">

**A living energy network for the connected home**

[![Java](https://img.shields.io/badge/Java-21-FF6B6B?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-7C4DFF?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Kafka](https://img.shields.io/badge/Kafka-Event_Streams-00C2A8?style=for-the-badge&logo=apachekafka&logoColor=white)](https://kafka.apache.org/)
[![InfluxDB](https://img.shields.io/badge/InfluxDB-Time_Series-22A7F0?style=for-the-badge&logo=influxdb&logoColor=white)](https://www.influxdata.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)

<br />

<img src="assets/energy-grid.svg" alt="Animated home energy intelligence dashboard" width="100%" />

<p>
  <a href="#-architecture"><strong>Architecture</strong></a> ·
  <a href="#-live-data-flow"><strong>Data Flow</strong></a> ·
  <a href="#-microservices"><strong>Services</strong></a> ·
  <a href="#-quick-start"><strong>Quick Start</strong></a> ·
  <a href="#-roadmap"><strong>Roadmap</strong></a>
</p>

</div>

<br />

<table>
<tr>
<td width="25%" align="center">

### 📡 INGEST

Receive device readings

</td>
<td width="25%" align="center">

### 🌊 STREAM

Move events through Kafka

</td>
<td width="25%" align="center">

### 📈 ANALYZE

Store and aggregate usage

</td>
<td width="25%" align="center">

### 💡 INSIGHT

Explain, alert, optimize

</td>
</tr>
</table>

<div align="center">

> **At a glance:** Java 21 microservices collect smart-device readings, publish asynchronous usage events, store time-series data in InfluxDB, deliver threshold alerts, and turn recent consumption into local AI-generated insights.

</div>

---

## 🌈 Project Status

| Component | Status | What it does |
|:---|:---:|:---|
| 👤 **User Service** | ✅ | User CRUD, email validation, and alert preferences |
| 📱 **Device Service** | ✅ | Device CRUD and active device discovery |
| 📥 **Ingestion Service** | ✅ | HTTP ingestion plus continuous and parallel simulators |
| 📊 **Usage Service** | ✅ | Kafka consumption, InfluxDB storage, hourly aggregation, and alerts |
| ✉️ **Alert Service** | ✅ | Email alerts and persisted delivery results |
| 🤖 **Insight Service** | ✅ | Ollama-powered summaries and energy-saving tips |
| 🐳 **Local Infrastructure** | ✅ | MySQL, Kafka, Kafka UI, InfluxDB, and Mailpit |
| 🖥️ **Frontend UI** | 🚧 | Planned; this repository currently provides backend services and tools |

> [!NOTE]
> This is a local-development project. Authentication, authorization, idempotency, alert deduplication, dead-letter handling, and production observability are planned improvements—not production-ready guarantees.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[("Smart Devices<br/>or Simulator")] -->|HTTP POST| B["Ingestion<br/>:8082"]
    B -->|energy-usage-topic| C["Usage<br/>:8084"]
    C --> D[("InfluxDB<br/>Time Series")]
    C --> E["Device<br/>:8083"]
    C --> F["User<br/>:8081"]
    C -->|energy-alerts| G["Alert<br/>:8085"]
    G --> H["Mailpit<br/>Inbox"]
    C -->|X-day usage| I["Insight<br/>:8086"]
    I -->|Spring AI| J["Ollama<br/>qwen2.5-coder:3b"]

    style A fill:#0ea5e9,stroke:#38bdf8,color:#fff
    style B fill:#7c3aed,stroke:#a78bfa,color:#fff
    style C fill:#db2777,stroke:#f472b6,color:#fff
    style D fill:#059669,stroke:#34d399,color:#fff
    style E fill:#ea580c,stroke:#fb923c,color:#fff
    style F fill:#2563eb,stroke:#60a5fa,color:#fff
    style G fill:#dc2626,stroke:#f87171,color:#fff
    style H fill:#0891b2,stroke:#22d3ee,color:#fff
    style I fill:#7c3aed,stroke:#c4b5fd,color:#fff
    style J fill:#4f46e5,stroke:#818cf8,color:#fff
```

---

## 🔄 Live Data Flow

```mermaid
sequenceDiagram
    autonumber
    participant D as Device or Simulator
    participant I as Ingestion
    participant K as Kafka
    participant U as Usage
    participant T as InfluxDB
    participant A as Alert
    participant AI as Ollama

    D->>I: POST energy reading
    I->>K: Publish usage event
    K-->>U: Consume usage event
    U->>T: Store measurement
    U->>U: Aggregate previous-hour usage
    U->>A: Publish alert when threshold is exceeded
    A-->>D: Email notification via Mailpit
    U->>AI: Supply recent usage when insight is requested
    AI-->>D: Return overview or saving tips
```

---

## 🧩 Microservices

### 👤 User Service · `8081`

> Manages users and the thresholds used to trigger consumption alerts.

| Method | Endpoint | Purpose |
|:---|:---|:---|
| `POST` | `/api/v1/user/create` | Create a user |
| `GET` | `/api/v1/user/{id}` | Retrieve a user |
| `PUT` | `/api/v1/user/{id}` | Update a user |
| `DELETE` | `/api/v1/user/{id}` | Delete a user |

**Storage:** MySQL with Spring Data JPA and Flyway.

---

### 📱 Device Service · `8083`

> Associates devices with users and exposes active device IDs.

| Method | Endpoint | Purpose |
|:---|:---|:---|
| `POST` | `/api/v1/device/create` | Register a device |
| `GET` | `/api/v1/device/{id}` | Retrieve a device |
| `PUT` | `/api/v1/device/{id}` | Update a device |
| `DELETE` | `/api/v1/device/{id}` | Delete a device |
| `GET` | `/api/v1/device/ids` | List active device IDs |

**Storage:** MySQL with Spring Data JPA and Flyway.

---

### 📥 Ingestion Service · `8082`

> Receives readings and publishes usage events to `energy-usage-topic`.

```http
POST /api/v1/ingestion
Content-Type: application/json
```

```json
{
  "deviceId": 1,
  "energyConsumption": 4.25,
  "timestamp": "2026-12-02T02:35:12Z"
}
```

The simulator supports continuous and parallel data-generation modes.

---

### 📊 Usage Service · `8084`

> The analytics engine for consumption data.

- Consumes `energy-usage-topic`
- Stores points in the `energy_usage` InfluxDB measurement
- Recalculates a rolling previous-hour window every 10 seconds
- Resolves device ownership and alert preferences
- Publishes threshold violations to `energy-alerts`

```http
GET /api/v1/usage/{userId}?days=7
```

Returns the user's devices and aggregated consumption for the requested 1-30 day insight window.

---

### ✉️ Alert Service · `8085`

> Consumes threshold alerts and sends local email notifications.

- Builds an email from the alert event
- Sends through Spring Mail
- Records delivery success or failure in MySQL
- Mailpit captures local SMTP messages

**Push notifications and in-app alerts are not implemented yet.**

---

### 🤖 Insight Service · `8086`

> Uses Ollama and Spring AI to transform usage history into understandable recommendations.

| Method | Endpoint | Result |
|:---|:---|:---|
| `GET` | `/api/v1/insight/overview/{userId}` | Consumption overview and total usage |
| `GET` | `/api/v1/insight/saving-tips/{userId}` | 3-5 practical saving tips |

**Default AI model:** `qwen2.5-coder:3b`
**Default window:** 3 days · **Supported range:** 1-30 days

```json
{
  "userId": 1,
  "savingTipsInsights": null,
  "energyOverview": "Total consumption is 12.450 kWh. The highest-consuming device is Refrigerator.",
  "energyUsage": 12.45
}
```

---

## 🎛️ Local Infrastructure

| Tool or Service | Address | Purpose |
|:---|:---|:---|
| MySQL | `localhost:3307` | User, device, and alert data |
| Kafka | `localhost:9094` | External event broker |
| Kafka UI | http://localhost:8080 | Topic and event inspection |
| InfluxDB | http://localhost:8072 | Usage time-series storage |
| Alert Service | http://localhost:8085 | Threshold email API |
| Insight Service | http://localhost:8086 | AI insight API |
| Ollama | http://localhost:11434 | Local AI model API |
| Mailpit SMTP | `localhost:1025` | Local email capture |
| Mailpit Inbox | http://localhost:8025 | Captured email UI |

---

## 🚀 Quick Start

### Requirements

- Docker Desktop
- Java 21
- Maven 3.9+ or the included Maven Wrapper
- Git
- Ollama

### 1 · Install the local AI model

```bash
ollama pull qwen2.5-coder:3b
ollama serve
```

The model and insight window can be changed in:

- `insight-service/src/main/resources/application.properties`
- `number.of.days.for.insight`

### 2 · Configure environment variables

Create a project-root `.env` file:

```env
MYSQL_ROOT_PASSWORD=<mysql-password>
INFLUXDB_USERNAME=<username>
INFLUXDB_PASSWORD=<password>
INFLUXDB_ORG=<organization>
INFLUXDB_BUCKET=<bucket>
INFLUXDB_RETENTION=<retention>
INFLUXDB_TOKEN=<token>
```

> [!WARNING]
> `.env` and `.env.*` are ignored by Git. Never commit real passwords or tokens.

### 3 · Start infrastructure

```bash
docker compose up -d
docker compose ps
```

### 4 · Start the services

Open a separate terminal for each service:

```bash
cd user-service/user-service && ./mvnw spring-boot:run
```

```bash
cd device-service && ./mvnw spring-boot:run
```

```bash
cd ingestion-service/ingestion-service && ./mvnw spring-boot:run
```

```bash
cd usage-service/usage-service && ./mvnw spring-boot:run
```

```bash
cd alert-service && ./mvnw spring-boot:run
```

```bash
cd insight-service && ./mvnw spring-boot:run
```

On Windows PowerShell, use `mvnw.cmd spring-boot:run`.

### 5 · Verify the stack

Open Kafka UI, InfluxDB, and Mailpit, then send a reading to the ingestion endpoint:

```bash
curl -X POST http://localhost:8082/api/v1/ingestion \
  -H "Content-Type: application/json" \
  -d '{"deviceId":1,"energyConsumption":4.25,"timestamp":"2026-12-02T02:35:12Z"}'
```

### 6 · Stop infrastructure

```bash
# Preserve data
docker compose down

# Remove containers and stored volumes
docker compose down -v
```

---

## 🧪 Simulator Modes

| Mode | Property | Behavior |
|:---|:---|:---|
| **Continuous** | `simulation.mode=continuous` | Sends requests at each configured interval |
| **Parallel** | `simulation.mode=parallel` | Sends work across 10 worker threads |

Parallel mode is enabled in the default configuration.

---

## 🗂️ Project Structure

```text
home-energy-tracker-iot/
├── assets/
├── docker/
├── docker-compose.yml
├── user-service/
├── device-service/
├── ingestion-service/
├── usage-service/
├── alert-service/
└── insight-service/
```

---

## 🗺️ Roadmap

<table>
<tr>
<td width="33%" valign="top">

### 🛡️ Reliability

- Event IDs and idempotency
- Alert deduplication
- Retries and dead-letter handling
- Unit and timestamp policies
- Bounded HTTP/Kafka dependencies

</td>
<td width="33%" valign="top">

### 🔐 Security & Operations

- Authentication and authorization
- TLS and secret management
- Health, readiness, metrics, tracing
- Consistent validation and errors
- API documentation

</td>
<td width="33%" valign="top">

### ✨ Product & Delivery

- Frontend energy dashboard
- End-to-end test suite
- Dockerized microservices
- Push and in-app alerts
- Reports and multi-user households

</td>
</tr>
</table>

---

<div align="center">

**Built for visibility. Designed for smarter energy decisions.**

[![Latest README Commit](https://img.shields.io/badge/Latest_commit-9f98d19-7C4DFF?style=flat-square)](https://github.com/guptakajal123/home-energy-tracker-iot/commit/9f98d19)
[![Project](https://img.shields.io/badge/Home-Energy_Tracker-00C2A8?style=flat-square)](https://github.com/guptakajal123/home-energy-tracker-iot)

</div>
