# 📣 Distributed Job Events Notifier

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Topic%20Exchange-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![AWS](https://img.shields.io/badge/AWS-DynamoDB%20%7C%20S3%20%7C%20SNS-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)

A production-grade distributed **publish/subscribe notification system** built for **COEN 317 – Distributed Systems**. It puts real distributed systems concepts to work on a running microservices platform: a Membership & Coordination Protocol (MCP), the Gossip Protocol, Bully Leader Election, Publisher-Side Filtering, Popularity-Based Routing, and Lamport Logical Clocks.

Event organizers, companies, and career centers publish events (hackathons, jobs, career fairs, workshops); students and professionals receive **real-time notifications** over WebSocket, email, and SMS.

> **New here?** Start with the [Setup Guide](SETUP_GUIDE.md), then follow the [Quick Start Checklist](QUICK_START_CHECKLIST.md) step by step.

---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Distributed Systems Concepts](#-distributed-systems-concepts)
- [Technology Stack](#-technology-stack)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [API Documentation](#-api-documentation)
- [Testing](#-testing)
- [Distributed Systems Properties](#-distributed-systems-properties-addressed)
- [Project Structure](#-project-structure)
- [Documentation](#-documentation)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Key Features

- **Microservices architecture** — seven independently deployable services with event-driven communication
- **Five distributed algorithms** — MCP, Gossip Protocol, Bully Leader Election, Publisher-Side Filtering, and Lamport Logical Clocks
- **Real-time delivery** — in-app notifications over WebSocket, plus email and SMS via AWS SNS
- **3-node replicas** — the Publisher and Dispatcher services each run three replicas coordinated by leader election
- **Intelligent filtering** — publisher-side filtering trims network traffic before messages reach the broker
- **Priority routing** — popularity tracking pushes high-demand topics to the front of the queue
- **Fault tolerant** — automatic re-election, gossip-based state recovery, and failure detection
- **Cloud-native** — containerized for Docker Compose locally and AWS EKS (Kubernetes) in production

## 🏗️ Architecture

### High-Level Architecture

```mermaid
flowchart TB
    UI["🌐 React Frontend<br/>:3000 → nginx :80"]
    GW["🚪 API Gateway<br/>:5000 · JWT auth & routing"]

    subgraph Pub["Publisher Service ×3 · leader election"]
        P1[":5003"]
        P2[":5013"]
        P3[":5023"]
    end

    subgraph Disp["Notification Dispatcher ×3 · leader election + gossip"]
        D1[":5004"]
        D2[":5014"]
        D3[":5024"]
    end

    AUTH["🔐 Auth Service<br/>:5001"]
    SUB["🔔 Subscription Service<br/>:5002"]
    GOSSIP["🗣️ Gossip Agent<br/>:5006 · MCP membership"]
    MQ(["🐇 RabbitMQ<br/>events.topic exchange"])
    REDIS[("⚡ Redis<br/>notification cache")]
    AWS["☁️ AWS · DynamoDB · S3 · SNS"]

    UI -->|REST| GW
    UI <-->|WebSocket| Disp
    GW --> AUTH
    GW --> SUB
    GW --> Pub
    GW --> Disp
    Pub -->|publish| MQ
    MQ -->|consume| Disp
    Disp --> REDIS
    Pub <-->|gossip / MCP| GOSSIP
    Disp <-->|gossip / MCP| GOSSIP
    AUTH --> AWS
    SUB --> AWS
    Pub --> AWS
    Disp --> AWS
```

### Services

| Service | Port(s) | Replicas | Responsibilities |
| --- | --- | --- | --- |
| **API Gateway** | 5000 | 1 | Single public entry point, JWT auth, routing to internal services |
| **Auth Service** | 5001 | 1 | Registration, login, JWT issuance, user storage in DynamoDB |
| **Subscription Service** | 5002 | 1 | Topic subscriptions, wildcard matching (`*`, `#`), channel preferences |
| **Publisher Service** | 5003 / 5013 / 5023 | 3 | Event CRUD, **publisher-side filtering**, S3 media, publishes to RabbitMQ; leader-elected |
| **Notification Dispatcher** | 5004 / 5014 / 5024 | 3 | Consumes from RabbitMQ, **WebSocket** push + email/SMS, Redis cache, **Bully leader election** |
| **Gossip Agent** | 5006 | 1 | **Gossip protocol** + **MCP** membership and state dissemination |
| **Frontend (Web)** | 3000 → 80 | 1 | React SPA served by nginx |

Backing services: **RabbitMQ** (`events.topic` exchange, management UI on 15672) and **Redis** (notification cache).

## 🔧 Distributed Systems Concepts

### 1. Membership & Coordination Protocol (MCP)

**Location**: `backend/libs/mcp/__init__.py`

- Tracks health of all nodes in the system
- Handles JOIN, LEAVE, and HEARTBEAT events
- Failure detection: `alive → suspect → dead` transitions
- Soft-state membership (not persisted)

### 2. Gossip Protocol

**Location**: `backend/libs/gossip/__init__.py`

- **Push-pull gossip** for state dissemination
- Exchanges membership, popularity, and event data
- Eventual consistency through epidemic-style propagation
- Configurable fanout and gossip interval

### 3. Leader Election (Bully Algorithm)

**Location**: `backend/libs/leader_election/__init__.py`

**IMPORTANT NOTE**: This is **application-level** leader election, separate from Kubernetes control plane election. Used for coordinating distributed tasks among notification dispatcher nodes.

- Highest-ID node becomes leader
- Automatic re-election on leader failure
- Leader-only tasks:
  - Periodic cleanup of old notifications
  - Aggregation of popularity metrics to DynamoDB
  - Global health monitoring

### 4. Publisher-Side Filtering

**Location**: `backend/libs/filtering/__init__.py`

Key distributed systems optimization:
- Filters subscribers **before** publishing to RabbitMQ
- Reduces network traffic and processing overhead
- Supports topic matching with wildcards
- Location and level-based filtering

### 5. Popularity-Based Routing

**Location**: `backend/libs/popularity/__init__.py`

- Tracks topic view/subscription counts
- Assigns priority: low/medium/high
- High-priority notifications processed first
- Periodically persisted to DynamoDB by leader

### 6. Lamport Logical Clocks

**Location**: `backend/libs/timestamps/__init__.py`

- Assigns a monotonically increasing logical timestamp to every event
- Establishes a causal ordering of events across nodes without synchronized wall clocks
- Increments on local events and takes `max(local, received) + 1` on message receipt
- Keeps event ordering consistent even under network delay or clock skew

## 🛠️ Technology Stack

### Backend
- **Language**: Python 3.11
- **Framework**: Flask
- **Message Broker**: RabbitMQ (topic exchange)
- **Messaging Protocol**: AMQP

### Frontend
- **Framework**: React 18
- **Routing**: React Router
- **HTTP Client**: Axios

### Cloud & Infrastructure
- **Platform**: AWS EKS (Kubernetes)
- **Database**: AWS DynamoDB
- **Storage**: AWS S3
- **Notifications**: AWS SNS
- **Containerization**: Docker
- **Orchestration**: Kubernetes

## 📋 Prerequisites

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose
- kubectl (for Kubernetes deployment)
- AWS Account with:
  - DynamoDB access
  - S3 bucket
  - SNS topic
  - EKS cluster (optional, for production)

## 🚀 Getting Started

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/distributed-job-events-notifier.git
cd distributed-job-events-notifier
```

### 2. Set Up AWS Resources

Create DynamoDB tables:

```bash
# Users table
aws dynamodb create-table \
    --table-name Users \
    --attribute-definitions AttributeName=user_id,AttributeType=S AttributeName=email,AttributeType=S \
    --key-schema AttributeName=user_id,KeyType=HASH \
    --global-secondary-indexes "IndexName=EmailIndex,KeySchema=[{AttributeName=email,KeyType=HASH}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5}" \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# Subscriptions table
aws dynamodb create-table \
    --table-name Subscriptions \
    --attribute-definitions AttributeName=user_id,AttributeType=S AttributeName=topic,AttributeType=S \
    --key-schema AttributeName=user_id,KeyType=HASH AttributeName=topic,KeyType=RANGE \
    --global-secondary-indexes "IndexName=TopicIndex,KeySchema=[{AttributeName=topic,KeyType=HASH}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5}" \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# Events table
aws dynamodb create-table \
    --table-name Events \
    --attribute-definitions AttributeName=event_id,AttributeType=S \
    --key-schema AttributeName=event_id,KeyType=HASH \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# TopicPopularity table
aws dynamodb create-table \
    --table-name TopicPopularity \
    --attribute-definitions AttributeName=topic,AttributeType=S \
    --key-schema AttributeName=topic,KeyType=HASH \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

### 3. Local Development with Docker Compose

Create `.env` file:

```bash
# AWS Configuration
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key

# JWT Secret
JWT_SECRET=your-very-long-and-secure-secret-key

# AWS Resources
EVENT_MEDIA_BUCKET=your-s3-bucket-name
NOTIFICATIONS_SNS_TOPIC_ARN=arn:aws:sns:us-east-1:123456789:notifications
```

Start all services (spins up the full 3-node topology — Redis, RabbitMQ, and 3 replicas each of the Publisher and Dispatcher services):

```bash
cd deployment/docker
docker-compose up --build
```

Access the application:
- **Frontend**: http://localhost:3000
- **API Gateway**: http://localhost:5000
- **WebSocket (notifications)**: ws://localhost:5004/ws/notifications
- **RabbitMQ Management**: http://localhost:15672 (guest / guest)

### 4. Production Deployment on Kubernetes

See detailed guide: [deployment/k8s/README.md](deployment/k8s/README.md)

Quick start:

```bash
# Build and push images
export REGISTRY="your-ecr-repo"
# ... build commands

# Deploy to K8s
cd deployment/k8s
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secrets.yaml
kubectl apply -f .
```

## 📚 API Documentation

### Authentication

#### Register
```http
POST /auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "+1234567890",
  "role": "student"
}
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}

Response:
{
  "success": true,
  "token": "eyJ...",
  "user": {...}
}
```

### Subscriptions

#### Get Available Topics
```http
GET /subscriptions/topics
```

#### Create Subscription
```http
POST /subscriptions
Authorization: Bearer <token>
Content-Type: application/json

{
  "topic": "hackathon.aiml",
  "channels": ["app", "email"],
  "filters": {
    "locations": ["San Francisco", "Remote"],
    "levels": ["beginner", "intermediate"]
  }
}
```

### Events

#### Create Event (Organizer/Admin only)
```http
POST /events
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "AI/ML Hackathon 2024",
  "description": "Join us for 48 hours of coding...",
  "topic": "hackathon.aiml",
  "start_time": 1734567890,
  "location": "San Francisco, CA",
  "level": "beginner"
}
```

#### Publish Event
```http
POST /events/{event_id}/publish
Authorization: Bearer <token>

Response:
{
  "success": true,
  "subscribers_count": 150,
  "priority": "high"
}
```

## 🧪 Testing

### Test User Flow

1. **Register** as a student
2. **Login** to get JWT token
3. **Subscribe** to topics (e.g., `hackathon.aiml`, `jobs.internship`)
4. **Browse events**
5. **Register** as an organizer (separate account)
6. **Create and publish** an event
7. **Check notifications** in the first account

### Test Distributed Features

```bash
# Check MCP membership
curl http://localhost:5006/mcp/membership

# Check gossip statistics
curl http://localhost:5006/gossip/stats

# Check leader election status
curl http://localhost:5004/election/status

# View topic popularity
# (Inspect DynamoDB TopicPopularity table)
```

## 🎓 Distributed Systems Properties Addressed

### 1. Heterogeneity
- Multiple languages/technologies: Python, JavaScript, RabbitMQ, DynamoDB, S3
- Standard protocols: HTTP/REST, AMQP, JSON
- Multi-platform: Web, mobile-ready API

### 2. Openness
- RESTful APIs with clear documentation
- Standard authentication (JWT)
- Extensible microservices architecture

### 3. Security
- JWT-based authentication
- Role-based access control (student, organizer, admin)
- AWS IAM integration for service-level security

### 4. Failure Handling & Fault Tolerance
- Leader election for automatic failover
- Gossip protocol for state recovery
- RabbitMQ message persistence and acknowledgments
- Kubernetes health checks and auto-restart

### 5. Concurrency
- Multiple instances of each service
- Thread-safe data structures in MCP/Gossip
- Optimistic locking in DynamoDB

### 6. Quality of Service (QoS)
- Priority-based message processing
- RabbitMQ delivery guarantees
- At-least-once notification delivery

### 7. Scalability
- Horizontal scaling via Kubernetes HPA
- Stateless services (except RabbitMQ)
- Distributed state via gossip

### 8. Transparency
- **Location**: Clients unaware of service locations
- **Migration**: Pods can move across nodes
- **Replication**: Multiple service instances
- **Concurrency**: Hidden from clients
- **Failure**: Automatic recovery

## 📂 Project Structure

```
distributed-job-events-notifier/
├── backend/
│   ├── libs/
│   │   ├── mcp/               # Membership & Coordination Protocol
│   │   ├── gossip/            # Gossip protocol
│   │   ├── leader_election/   # Bully algorithm
│   │   ├── filtering/         # Publisher-side filtering
│   │   ├── popularity/        # Popularity tracking
│   │   └── timestamps/        # Lamport logical clocks
│   ├── api_gateway/
│   ├── auth_service/
│   ├── subscription_service/
│   ├── publisher_service/
│   ├── notification_dispatcher/   # includes websocket_manager.py
│   ├── gossip_agent/
│   ├── tests/                 # Unit tests for all algorithms
│   └── requirements.txt
├── frontend/
│   └── web/                   # React application
├── deployment/
│   ├── docker/
│   │   └── docker-compose.yml
│   ├── k8s/                   # Kubernetes manifests
│   └── monitoring/            # Prometheus + Grafana
├── postman/                   # API collection
├── scripts/                   # Seed data & feature tests
├── docs/
│   ├── ARCHITECTURE.md
│   └── DESIGN.md
└── README.md
```

## 📖 Documentation

| Document | Description |
| --- | --- |
| [SETUP_GUIDE.md](SETUP_GUIDE.md) | Full setup instructions for first-time AWS users |
| [QUICK_START_CHECKLIST.md](QUICK_START_CHECKLIST.md) | Step-by-step launch checklist |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture deep dive |
| [docs/DESIGN.md](docs/DESIGN.md) | Design decisions and algorithm details |
| [3_NODE_DISTRIBUTED_IMPLEMENTATION.md](3_NODE_DISTRIBUTED_IMPLEMENTATION.md) | 3-node replica architecture |
| [ROLES_AND_ARCHITECTURE_EXPLAINED.md](ROLES_AND_ARCHITECTURE_EXPLAINED.md) | Roles and service responsibilities |
| [PUSH_NOTIFICATIONS_SETUP.md](PUSH_NOTIFICATIONS_SETUP.md) | Real-time push notification setup |
| [deployment/k8s/README.md](deployment/k8s/README.md) | Kubernetes deployment guide |
| [deployment/monitoring/README.md](deployment/monitoring/README.md) | Prometheus & Grafana monitoring |

## 🤝 Contributing

This is a university project. For academic integrity, please do not copy directly — use it as a reference for understanding distributed systems concepts.

## 📝 License

Released for educational purposes as part of the COEN 317 – Distributed Systems course.

## 🙏 Acknowledgments

- COEN 317 – Distributed Systems course materials
- AWS, Flask, React, and RabbitMQ documentation and communities

---

**Built for COEN 317 – Distributed Systems**

