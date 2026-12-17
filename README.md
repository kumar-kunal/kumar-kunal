<div align="center">

<img src="./banner.svg" alt="Kunal Kumar, Senior Backend Engineer" width="100%">

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-thekumarkunal-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/thekumarkunal)
[![Email](https://img.shields.io/badge/Email-Say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kunal.sawarn@gmail.com)
<!-- Add your LeetCode username, then remove the comment markers
[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/YOUR_USERNAME/)
-->

### I build backends that stay calm when traffic doesn't.

</div>

---

### `GET /kunal`

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "role": "Lead Consultant @ Thoughtworks",
  "location": "Bengaluru, India",
  "experience": "7+ years",
  "domains": ["SaaS", "fintech", "logistics", "consulting", "real-time comms"],
  "superpower": "owning systems end to end: ADR → production → on-call",
  "also": ["TDD / XP", "mentoring", "cost-aware cloud design"]
}
```

### 📊 Production metrics

<div align="center">

| 📞 10,000+ | 📦 100K+ | 🗂️ 1M+ | ⚡ 30% |
|:---:|:---:|:---:|:---:|
| calls a day supported | shipments processed daily | records per file ingested | better agent connect efficiency |

</div>

### 🛰️ Systems I've worked on

<details open>
<summary><b>📈 End-to-end analytics platform</b> · Thoughtworks · now</summary>
<br>

- **Infra tracking:** metrics across the infrastructure
- **Product usage:** portal and user activity across multiple portals and devices, on an in-house tracking tool
- **Data growth:** database growth tracking
- **Stack:** TypeScript, React, Node.js, AWS Lambda, Step Functions, Glue, Spark, Redshift, RDS, Redis, QuickSight

<sub>Design view: a simplified take on how this scales.</sub>

```mermaid
flowchart LR
    SDK["In-house tracker<br/>portals and devices"] --> API["API Gateway<br/>+ Lambda"]
    API <--> R[("Redis<br/>dedupe")]
    API --> F["Data Firehose"]
    F --> S3[("S3 raw")]
    COL["Infra and DB<br/>collectors"] --> S3
    SF["Step Functions"] -. orchestrates .-> G["Glue + Spark"]
    S3 --> G
    G --> RS[("Redshift")]
    RS --> QS["QuickSight"]
```

</details>

<details open>
<summary><b>🎙️ Sales dialer and real-time conversations</b> · Regie.ai · until June 2026</summary>
<br>

- **Live calling:** parallel dialer, salesfloor, live listen
- **Live intelligence:** transcripts, objection detection, answering machine detection
- **Automation:** auto workflows, prospecting, CRM sync
- **Video:** in-house WebRTC conferencing with screen sharing

<sub>Design view: a simplified take on how this scales.</sub>

```mermaid
flowchart LR
    D["Dialer<br/>orchestrator"] --> T["Telephony"]
    T <--> M["Media servers"]
    M <--> FL["Salesfloor and<br/>live listen"]
    M --> STT["Streaming<br/>speech-to-text"]
    STT --> AI["Objection<br/>detection"]
    STT --> UI["Live transcript"]
    AI --> UI
    D --> BUS{{"Event bus"}}
    STT --> BUS
    BUS --> W["Auto workflows<br/>and prospecting"]
    BUS --> C["CRM sync<br/>retries + DLQ"]
```

</details>

<details>
<summary><b>🗂️ High-volume ingestion</b> · Thoughtworks · earlier stint</summary>
<br>

- Stream-based Node.js parsers for XML, CSV, TXT and PDF with a tiny memory footprint
- Event-driven workflows on Azure Functions and Service Bus

</details>

<details>
<summary><b>🚚 Shipment execution engine</b> · Shipsy</summary>
<br>

- Co-architected real-time order orchestration and routing
- Notification service on BullMQ and AWS SES with priority queues and zero message loss

</details>

<details>
<summary><b>💳 Digital lending</b> · Amazon Pay</summary>
<br>

- Onboarding and real-time credit eligibility on AWS
- Automated KYC pipeline with OCR, SQS and dead-letter queues
- Retries, idempotency keys and circuit breakers for partner integrations
- Refund reconciliation that flags mismatches and auto-retries failures

</details>

<details>
<summary><b>🎫 Helpdesk automation</b> · Freshworks</summary>
<br>

- REST APIs, webhooks and CRM sync
- Queue-based ticket workflows and multi-tenant analytics backends

</details>

### 🧬 How I think about a system

```mermaid
flowchart LR
    A([Problem]) --> B[ADR<br/>decide in writing]
    B --> C[TDD<br/>prove it]
    C --> D[Ship<br/>canary first]
    D --> E[Observe<br/>SLOs and traces]
    E -->|learn| A
```

### 🧰 The toolbox

**Languages**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-familiar-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-familiar-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**Data and messaging**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Redshift](https://img.shields.io/badge/Redshift-8C4FFF?style=flat-square)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![SQS/SNS](https://img.shields.io/badge/SQS%2FSNS-FF4F8B?style=flat-square)
![BullMQ](https://img.shields.io/badge/BullMQ-D63A2F?style=flat-square)

**Cloud and reliability**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square)
![Step Functions](https://img.shields.io/badge/Step_Functions-FF4F8B?style=flat-square)
![Glue](https://img.shields.io/badge/Glue-8C4FFF?style=flat-square)
![QuickSight](https://img.shields.io/badge/QuickSight-4053D6?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**AI and LLM**<br>
`RAG` · `embeddings & vector search` · `agentic workflows` · `MCP` · `prompt engineering` · `evals & guardrails`

---

<div align="center">

```bash
$ kunal --open-to "hard problems in distributed systems, real-time and AI infrastructure"
```

**If it has queues, retries and a 3 a.m. failure mode, let's talk.**

</div>
