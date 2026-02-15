# AIWiz MilkGuard - Design Specification

Version: 1.0  
Date: February 15, 2026  
Status: Draft

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## 1. System Architecture

### 1.1 High-Level Architecture

┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│  Mobile App (iOS/Android)  │  Web Dashboard  │  IoT Devices     │
│  - React Native            │  - React.js     │  - Embedded C    │
│  - Offline-first           │  - Redux        │  - MQTT Client   │
│  - Local ML inference      │  - Chart.js     │  - BLE/WiFi      │
└──────────────┬──────────────┴────────┬────────┴─────────┬────────┘
               │                       │                   │
               └───────────────────────┼───────────────────┘
                                       │
                                  API Gateway
                              (Kong / AWS API GW)
                                       │
┌──────────────────────────────────────┼──────────────────────────┐
│                        APPLICATION LAYER                         │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐            
│
│  │   Auth      │  │   Test       │  │  Analytics  │            │
│  │   Service   │  │   Service    │  │  Service    │            │
│  │  (Node.js)  │  │  (Python)    │  │  (Python)   │            │
│  └─────────────┘  └──────────────┘  └─────────────┘            
│
│                                                                   │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐            
│
│  │   Device    │  │  Notification│  │  Compliance │            │
│  │   Service   │  │   Service    │  │  Service    │            │
│  │  (Go)       │  │  (Node.js)   │  │  (Java)     │            │
│  └─────────────┘  └──────────────┘  └─────────────┘            
│
│                                                                   │
└──────────────────────────────────────┼──────────────────────────┘
                                       │
┌──────────────────────────────────────┼──────────────────────────┐
│                        AI/ML LAYER                               │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  
┌─────────────────────────────────────────────────────┐        
│
│  │         AI Inference Engine (Python/TensorFlow)     │        │
│  │  - Computer Vision Models (ResNet50, EfficientNet)  │        │
│  │  - Sensor Fusion Models (XGBoost, LightGBM)         │        │
│  │  - Multimodal Ensemble                              │        │
│  │  - Model Registry (MLflow)                          │        │
│  
└─────────────────────────────────────────────────────┘        
│
│                                                                   │
│  
┌─────────────────────────────────────────────────────┐        
│
│  │      Predictive Intelligence Engine (Python)        │        │
│  │  - Time Series Forecasting (Prophet, LSTM)          │        │
│  │  - Anomaly Detection (Isolation Forest)             │        │
│  │  - Risk Scoring (Random Forest)                     │        │
│  
└─────────────────────────────────────────────────────┘        
│
│                                                                   │
└──────────────────────────────────────┼──────────────────────────┘
                                       │
┌──────────────────────────────────────┼──────────────────────────┐
│                        DATA LAYER                                │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          
│
│  │  PostgreSQL  │  │   MongoDB    │  │  TimescaleDB │          │
│  │  (Relational)│  │  (Documents) │  │  (Time Series)│         │
│  └──────────────┘  └──────────────┘  └──────────────┘          
│
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          
│
│  │    Redis     │  │      S3      │  │  Elasticsearch│         │
│  │   (Cache)    │  │   (Objects)  │  │   (Search)    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘          
│
│                                                                   │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE LAYER                           │
├──────────────────────────────────────────────────────────────────┤
│  Kubernetes (EKS) │ Service Mesh (Istio) │ Monitoring (Prometheus)│
│  Message Queue (Kafka) │ Logging (ELK) │ Tracing (Jaeger)       │
└──────────────────────────────────────────────────────────────────┘


### 1.2 Architecture Principles

- **Microservices Architecture**: Independent, loosely coupled services
- **Event-Driven**: Asynchronous communication via message queues
- **API-First**: All functionality exposed via well-documented APIs
- **Cloud-Native**: Containerized, orchestrated, auto-scaling
- **Offline-First**: Mobile app functions without connectivity
- **Security by Design**: Zero-trust architecture, encryption everywhere
- **Observability**: Comprehensive logging, metrics, and tracing

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## 2. Module Specifications

### 2.1 Mobile Testing Application

Technology Stack:
- Framework: React Native 0.73+
- State Management: Redux Toolkit + RTK Query
- Local Database: SQLite (via react-native-sqlite-storage)
- ML Inference: TensorFlow Lite
- Camera: react-native-vision-camera
- Bluetooth: react-native-ble-plx
- Offline Sync: WatermelonDB

Key Components:

mobile-app/
├── src/
│   ├── screens/
│   │   ├── LoginScreen.tsx
│   │   ├── TestScreen.tsx
│   │   ├── ResultsScreen.tsx
│   │   ├── HistoryScreen.tsx
│   │   └── ProfileScreen.tsx
│   ├── components/
│   │   ├── CameraCapture.tsx
│   │   ├── SensorConnect.tsx
│   │   ├── TestReport.tsx
│   │   └── QRGenerator.tsx
│   ├── services/
│   │   ├── api.service.ts
│   │   ├── ml.service.ts
│   │   ├── bluetooth.service.ts
│   │   └── sync.service.ts
│   ├── store/
│   │   ├── auth.slice.ts
│   │   ├── test.slice.ts
│   │   └── device.slice.ts
│   └── utils/
│       ├── imageProcessing.ts
│       ├── validation.ts
│       └── encryption.ts


Features:
- Guided test workflow with step-by-step instructions
- Real-time image quality validation
- Automatic sensor data collection
- Local ML inference for instant preliminary results
- Offline queue with background sync
- Multi-language support via i18n
- Biometric authentication
- PDF report generation with digital signatures

### 2.2 AI Inference Engine

Technology Stack:
- Framework: Python 3.11, FastAPI
- ML Libraries: TensorFlow 2.15, PyTorch 2.1, scikit-learn
- Model Serving: TensorFlow Serving, TorchServe
- Model Registry: MLflow
- Feature Store: Feast
- Experiment Tracking: Weights & Biases

Model Architecture:

Computer Vision Pipeline:
Input Image (224x224x3)
    ↓
Preprocessing (normalization, augmentation)
    ↓
Feature Extraction (EfficientNet-B3)
    ↓
Multi-head Classification
    ├── Adulterant Type (16 classes)
    ├── Concentration Level (regression)
    └── Confidence Score (0-1)


Sensor Fusion Pipeline:
Sensor Data (pH, conductivity, temp, density, turbidity)
    ↓
Feature Engineering (ratios, deltas, rolling stats)
    ↓
Ensemble Model (XGBoost + LightGBM + Neural Network)
    ↓
Adulterant Detection + Concentration


Multimodal Fusion:
Vision Features + Sensor Features
    ↓
Late Fusion (weighted ensemble)
    ↓
Final Prediction (adulterant, concentration, confidence)


API Endpoints:
POST /v1/inference/analyze
POST /v1/inference/batch
GET  /v1/models/list
POST /v1/models/deploy
GET  /v1/models/{id}/metrics


Model Performance Targets:
- Inference latency: < 3 seconds (p95)
- Throughput: 100 requests/second per instance
- Model size: < 200MB for mobile deployment
- Accuracy: > 95% on validation set

### 2.3 IoT Device Integration Service

Technology Stack:
- Language: Go 1.21
- Protocol: MQTT (Eclipse Mosquitto)
- Device Management: AWS IoT Core
- Time-Series DB: TimescaleDB
- Message Queue: Apache Kafka

Device Communication:
IoT Device → MQTT Broker → Device Service → Kafka → Processing Pipeline
                                ↓
                          TimescaleDB (telemetry storage)


Device Types:
- Electrochemical sensors (pH, conductivity)
- Optical sensors (turbidity, color)
- Thermal sensors (temperature)
- Density meters
- Multi-sensor integrated units

Features:
- Device provisioning and authentication (X.509 certificates)
- Real-time telemetry ingestion (1Hz sampling rate)
- Device shadow for offline state management
- Firmware OTA updates
- Remote calibration
- Health monitoring and diagnostics
- Alert generation for sensor anomalies

API Endpoints:
POST /v1/devices/register
GET  /v1/devices/{id}/telemetry
POST /v1/devices/{id}/calibrate
POST /v1/devices/{id}/firmware
GET  /v1/devices/{id}/health


### 2.4 Analytics Dashboard

Technology Stack:
- Frontend: React 18, TypeScript
- State Management: Redux Toolkit
- UI Framework: Material-UI (MUI)
- Charts: Apache ECharts, D3.js
- Maps: Mapbox GL JS
- Data Grid: AG Grid
- Build Tool: Vite

Dashboard Modules:

Real-Time Monitoring:
- Live test feed with status indicators
- Geographic heatmap of test locations
- Active device status grid
- Alert notifications panel

Analytics Views:
- Adulteration trends (daily, weekly, monthly)
- Supplier quality scorecards
- Regional comparison charts
- Seasonal pattern analysis
- Adulterant type distribution

Reporting:
- Custom report builder
- Scheduled report generation
- Export to PDF, Excel, CSV
- Email distribution lists

Admin Panel:
- User management
- Role and permission configuration
- System configuration
- Audit log viewer

API Integration:
GraphQL API for flexible data queries
WebSocket for real-time updates
REST API for CRUD operations


### 2.5 Cloud Backend Services

#### 2.5.1 Authentication Service (Node.js)

Features:
- OAuth 2.0 / OpenID Connect
- JWT token generation and validation
- Multi-factor authentication (TOTP, SMS)
- SSO integration (SAML, LDAP)
- Session management
- Password policies and rotation

Endpoints:
POST /v1/auth/login
POST /v1/auth/logout
POST /v1/auth/refresh
POST /v1/auth/mfa/enable
POST /v1/auth/password/reset


#### 2.5.2 Test Service (Python/FastAPI)

Features:
- Test lifecycle management
- Result storage and retrieval
- Image processing pipeline
- Report generation
- Test validation and verification

Endpoints:
POST /v1/tests/create
GET  /v1/tests/{id}
PUT  /v1/tests/{id}/results
GET  /v1/tests/history
POST /v1/tests/{id}/report
GET  /v1/tests/{id}/verify


#### 2.5.3 Notification Service (Node.js)

Features:
- Multi-channel notifications (email, SMS, push, webhook)
- Template management
- Delivery tracking
- Retry logic with exponential backoff
- Rate limiting

Integrations:
- Email: Amazon SES
- SMS: Twilio, AWS SNS
- Push: Firebase Cloud Messaging
- Webhooks: Custom HTTP endpoints

#### 2.5.4 Compliance Service (Java/Spring Boot)

Features:
- Regulatory report generation (FSSAI, FDA, EU)
- Audit trail management
- Digital signatures (PKI)
- Blockchain integration for immutability
- Chain of custody tracking
- Compliance dashboard

Endpoints:
POST /v1/compliance/reports/generate
GET  /v1/compliance/audit-trail
POST /v1/compliance/sign
GET  /v1/compliance/verify/{hash}


### 2.6 Predictive Intelligence Engine

Technology Stack:
- Language: Python 3.11
- Framework: FastAPI
- ML Libraries: Prophet, statsmodels, scikit-learn
- Deep Learning: PyTorch (LSTM, Transformer)
- Feature Engineering: Featuretools

Prediction Models:

Risk Scoring Model:
- Input: Supplier history, test results, seasonal factors
- Output: Risk score (0-100) and risk category
- Algorithm: Gradient Boosting (XGBoost)

Adulteration Forecasting:
- Input: Historical test data, weather, market prices
- Output: Predicted adulteration probability by region/time
- Algorithm: Prophet + LSTM ensemble

Anomaly Detection:
- Input: Real-time test results, sensor telemetry
- Output: Anomaly flag and severity
- Algorithm: Isolation Forest + Autoencoder

Quality Degradation Prediction:
- Input: Initial quality, transport conditions, time
- Output: Predicted quality at destination
- Algorithm: Regression models with time-series features

Endpoints:
POST /v1/predict/risk-score
POST /v1/predict/adulteration-forecast
POST /v1/predict/anomaly-detection
POST /v1/predict/quality-degradation
GET  /v1/predict/insights


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## 3. Data Flow

### 3.1 Test Execution Flow

1. User initiates test on mobile app
2. App captures milk sample image
3. App validates image quality locally
4. App connects to IoT sensor via Bluetooth
5. Sensor streams telemetry data (5 seconds)
6. App performs local ML inference (preliminary result)
7. App uploads image + sensor data to cloud
8. Cloud inference engine processes data
9. Multimodal model generates final result
10. Result stored in database
11. Notification sent to user
12. PDF report generated
13. Analytics updated
14. Predictive models retrained (batch)


### 3.2 Offline Sync Flow

1. User performs test without internet
2. Test data stored in local SQLite database
3. App queues test for sync
4. When connectivity restored, background sync triggered
5. App uploads queued tests sequentially
6. Server validates and processes each test
7. Server returns cloud-generated results
8. App updates local database with server results
9. Conflict resolution (server wins)
10. User notified of sync completion


### 3.3 Real-Time Analytics Flow

1. Test completed and stored in PostgreSQL
2. Event published to Kafka topic
3. Stream processing (Kafka Streams) aggregates data
4. Aggregated metrics written to TimescaleDB
5. Analytics service queries TimescaleDB
6. Dashboard subscribes to WebSocket updates
7. Real-time charts updated in browser


### 3.4 Predictive Model Training Flow

1. Scheduled job triggers daily (Airflow)
2. Feature engineering pipeline extracts features
3. Features stored in Feast feature store
4. Training job fetches features + labels
5. Model training with cross-validation
6. Model evaluation against validation set
7. If performance > threshold, register in MLflow
8. A/B testing deployment (10% traffic)
9. Monitor performance metrics
10. Gradual rollout to 100% if successful


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## 4. Technology Stack

### 4.1 Frontend

| Component | Technology | Justification |
|-----------|------------|---------------|
| Mobile App | React Native | Cross-platform, large ecosystem, hot reload |
| Web Dashboard | React + TypeScript | Type safety, component reusability, 
performance |
| State Management | Redux Toolkit | Predictable state, DevTools, middleware 
support |
| UI Components | Material-UI | Comprehensive, accessible, customizable |
| Charts | Apache ECharts | Rich visualizations, performance, mobile-friendly |
| Maps | Mapbox GL JS | Custom styling, offline support, performance |

### 4.2 Backend

| Service | Technology | Justification |
|---------|------------|---------------|
| API Gateway | Kong | Plugin ecosystem, rate limiting, authentication |
| Auth Service | Node.js + Express | Fast, JWT libraries, OAuth support |
| Test Service | Python + FastAPI | Async support, automatic OpenAPI docs, type 
hints |
| Device Service | Go | Concurrency, performance, low memory footprint |
| Compliance Service | Java + Spring Boot | Enterprise features, security, 
transaction management |
| Notification Service | Node.js | Event-driven, non-blocking I/O |

### 4.3 AI/ML

| Component | Technology | Justification |
|-----------|------------|---------------|
| Deep Learning | TensorFlow, PyTorch | Industry standard, model zoo, mobile 
deployment |
| ML Framework | scikit-learn | Classical ML algorithms, preprocessing, 
pipelines |
| Gradient Boosting | XGBoost, LightGBM | High accuracy, fast training, feature 
importance |
| Model Serving | TensorFlow Serving | Production-ready, versioning, batching |
| Model Registry | MLflow | Experiment tracking, model versioning, deployment |
| Feature Store | Feast | Feature reuse, consistency, point-in-time correctness 
|

### 4.4 Data Storage

| Data Type | Technology | Justification |
|-----------|------------|---------------|
| Relational Data | PostgreSQL 15 | ACID compliance, JSON support, extensions |
| Document Store | MongoDB | Flexible schema, horizontal scaling, aggregation |
| Time-Series Data | TimescaleDB | PostgreSQL extension, automatic partitioning,
compression |
| Cache | Redis | In-memory speed, pub/sub, data structures |
| Object Storage | AWS S3 | Scalable, durable, lifecycle policies |
| Search | Elasticsearch | Full-text search, analytics, log aggregation |

### 4.5 Infrastructure

| Component | Technology | Justification |
|-----------|------------|---------------|
| Container Orchestration | Kubernetes (EKS) | Industry standard, auto-scaling, 
self-healing |
| Service Mesh | Istio | Traffic management, security, observability |
| Message Queue | Apache Kafka | High throughput, durability, stream processing 
|
| CI/CD | GitHub Actions, ArgoCD | GitOps, automation, rollback capabilities |
| Monitoring | Prometheus + Grafana | Metrics collection, alerting, 
visualization |
| Logging | ELK Stack | Centralized logging, search, analysis |
| Tracing | Jaeger | Distributed tracing, performance analysis |
| IaC | Terraform | Multi-cloud, version control, state management |

### 4.6 Security

| Component | Technology | Justification |
|-----------|------------|---------------|
| Secrets Management | HashiCorp Vault | Dynamic secrets, encryption as a 
service |
| Certificate Management | cert-manager | Automated TLS, Let's Encrypt 
integration |
| WAF | AWS WAF | DDoS protection, SQL injection prevention |
| SIEM | Splunk | Security monitoring, threat detection |
| Vulnerability Scanning | Trivy, Snyk | Container scanning, dependency checking
|

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## 5. API Specifications

### 5.1 REST API Design

Base URL: https://api.aiwiz-milkguard.com/v1

Authentication: Bearer token (JWT) in Authorization header

Standard Response Format:
json
{
  "success": true,
  "data": { ... },
  "error": null,
  "metadata": {
    "timestamp": "2026-02-15T10:30:00Z",
    "requestId": "req_abc123",
    "version": "1.0"
  }
}


Error Response Format:
json
{
  "success": false,
  "data": null,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Image quality too low",
    "details": { "minQuality": 0.7, "actual": 0.4 }
  },
  "metadata": { ... }
}


### 5.2 Key API Endpoints

#### Test Management API

POST /v1/tests
Request:
{
  "sampleId": "SAMPLE_2026021501",
  "location": { "lat": 19.0760, "lng": 72.8777 },
  "collectedBy": "user_123",
  "collectionTime": "2026-02-15T10:00:00Z",
  "imageUrl": "s3://bucket/images/sample_001.jpg",
  "sensorData": {
    "pH": 6.7,
    "conductivity": 4.5,
    "temperature": 25.3,
    "density": 1.032,
    "turbidity": 12.5
  }
}

Response:
{
  "testId": "test_xyz789",
  "status": "processing",
  "estimatedCompletionTime": "2026-02-15T10:00:30Z"
}


GET /v1/tests/{testId}/results
Response:
{
  "testId": "test_xyz789",
  "status": "completed",
  "result": {
    "isAdulterated": true,
    "adulterants": [
      {
        "type": "water",
        "concentration": 15.2,
        "unit": "percentage",
        "confidence": 0.96
      }
    ],
    "overallConfidence": 0.94,
    "qualityGrade": "C",
    "recommendations": [
      "Reject sample",
      "Investigate supplier"
    ]
  },
  "completedAt": "2026-02-15T10:00:28Z"
}


#### Analytics API

GET /v1/analytics/trends
Query Parameters:
  - startDate: 2026-01-01
  - endDate: 2026-02-15
  - groupBy: day|week|month
  - region: optional
  - supplier: optional

Response:
{
  "trends": [
    {
      "date": "2026-02-01",
      "totalTests": 1250,
      "adulteratedTests": 87,
      "adulterationRate": 6.96,
      "topAdulterants": ["water", "urea", "detergent"]
    }
  ]
}


#### Device Management API

POST /v1/devices/register
Request:
{
  "deviceId": "DEV_001",
  "deviceType": "multi-sensor",
  "firmwareVersion": "2.1.0",
  "publicKey": "-----BEGIN PUBLIC KEY-----..."
}

Response:
{
  "deviceId": "DEV_001",
  "status": "registered",
  "certificate": "-----BEGIN CERTIFICATE-----...",
  "mqttEndpoint": "mqtt.aiwiz-milkguard.com:8883",
  "topics": {
    "telemetry": "devices/DEV_001/telemetry",
    "commands": "devices/DEV_001/commands"
  }
}


### 5.3 GraphQL API

Endpoint: https://api.aiwiz-milkguard.com/graphql

Example Query:
graphql
query GetSupplierQuality($supplierId: ID!, $period: DateRange!) {
  supplier(id: $supplierId) {
    id
    name
    qualityMetrics(period: $period) {
      averageQualityScore
      adulterationRate
      totalTests
      testsByAdulterant {
        adulterant
        count
        percentage
      }
      trendData {
        date
        qualityScore
        testCount
      }
    }
    riskScore
    complianceStatus
  }
}


### 5.4 WebSocket API

Endpoint: wss://api.aiwiz-milkguard.com/ws

Real-Time Events:
javascript
// Subscribe to test updates
{
  "action": "subscribe",
  "channel": "tests",
  "filters": { "userId": "user_123" }
}

// Receive updates
{
  "event": "test.completed",
  "data": {
    "testId": "test_xyz789",
    "status": "completed",
    "result": { ... }
  },
  "timestamp": "2026-02-15T10:00:28Z"
}


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## 6. Deployment Architecture

### 6.1 Cloud Infrastructure (AWS)

┌─────────────────────────────────────────────────────────────┐
│                         Route 53 (DNS)                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                    CloudFront (CDN)                          │
│  - Static assets caching                                     │
│  - DDoS protection                                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│              Application Load Balancer (ALB)                 │
│  - SSL/TLS termination                                       │
│  - Path-based routing                                        │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                    EKS Cluster (Kubernetes)                  │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     
│
│  │  Namespace:  │  │  Namespace:  │  │  Namespace:  │     │
│  │  Production  │  │   Staging    │  │  Development │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     
│
│                                                              │
│  Node Groups:                                                │
│  - General Purpose (t3.xlarge) - API services               │
│  - Compute Optimized (c5.2xlarge) - ML inference           │
│  - Memory Optimized (r5.xlarge) - Databases                │
│  - GPU Instances (p3.2xlarge) - Model training             │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Data Layer:
├── RDS PostgreSQL (Multi-AZ, read replicas)
├── DocumentDB (MongoDB-compatible)
├── ElastiCache Redis (Cluster mode)
├── S3 (Standard, Intelligent-Tiering, Glacier)
├── OpenSearch (Elasticsearch)
└── Timestream (Time-series data)

Additional Services:
├── SQS/SNS (Message queuing)
├── Lambda (Serverless functions)
├── Step Functions (Workflow orchestration)
├── SageMaker (ML model training)
├── IoT Core (Device management)
├── Secrets Manager (Credentials)
├── CloudWatch (Monitoring)
└── WAF (Web application firewall)


### 6.2 Multi-Region Deployment

Primary Region: ap-south-1 (Mumbai)  
Secondary Region: ap-southeast-1 (Singapore)

Replication Strategy:
- Active-Active for read operations
- Active-Passive for write operations
- Cross-region database replication (< 1 second lag)
- S3 cross-region replication
- Route 53 latency-based routing

Disaster Recovery:
- RTO: 1 hour
- RPO: 5 minutes
- Automated failover with health checks
- Regular DR drills (quarterly)

### 6.3 Kubernetes Deployment

Namespace Structure:
- production
- staging
- development
- monitoring
- logging
- security


Resource Allocation (Production):
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inference-service
  namespace: production
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      containers:
      - name: inference
        image: aiwiz/inference:v1.2.3
        resources:
          requests:
            cpu: 2000m
            memory: 4Gi
          limits:
            cpu: 4000m
            memory: 8Gi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5


Auto-Scaling Configuration:
yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: inference-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: inference-service
  minReplicas: 5
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80


### 6.4 CI/CD Pipeline

Pipeline Stages:

1. Code Commit (GitHub)
   ↓
2. Automated Tests
   - Unit tests
   - Integration tests
   - Security scans (Snyk)
   - Code quality (SonarQube)
   ↓
3. Build
   - Docker image build
   - Image scanning (Trivy)
   - Push to ECR
   ↓
4. Deploy to Development
   - ArgoCD sync
   - Smoke tests
   ↓
5. Deploy to Staging
   - E2E tests
   - Performance tests
   - Security tests
   ↓
6. Manual Approval
   ↓
7. Deploy to Production
   - Blue-Green deployment
   - Canary release (10% → 50% → 100


