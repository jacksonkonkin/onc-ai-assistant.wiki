# Sprint 1 Tasks

**Setup**
* Set up local LLaMA 3 model for inference
* Install MongoDB for vector search functionality
* Create basic project structure and environment

**NLP Pipeline**

* Implement basic query understanding for temperature data questions
* Extract "temperature" as data type from user queries
* Extract "Cambridge Bay" as location from user queries
* Convert natural language queries to structured format

**RAG Implementation**

* Collect documentation about Cambridge Bay temperature sensors
* Create text chunks from documentation
* Generate embeddings for text chunks
* Store embeddings in MongoDB vector database
* Implement vector similarity search

**Response Generation**

* Create prompt templates for "data available" responses
* Create prompt templates for "no data available" responses
* Build response generation pipeline using LLaMA 3
* Format responses to include basic metadata

**Integration**

* Connect AI pipeline to backend API
* Test end-to-end functionality
* Document the AI system implementation
* Contribute to project SRS documentation

## Sprint 1 Documentation
# ONC AI Assistant RAG Architecture Documentation

## 1. Executive Summary

The ONC AI Assistant employs a Retrieval-Augmented Generation (RAG) architecture to provide natural language access to Ocean Networks Canada's Oceans 3.0 data archive. The system combines real-time data retrieval, semantic search, and large language models to answer user queries about ocean data with accurate, contextual, and cited responses.

## 2. High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ONC AI Assistant System                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │   Frontend  │    │   Backend   │    │   NLP/AI    │          │
│  │   & UX      │◄──►│ Integration │◄──►│   Engine    │          │
│  │             │    │             │    │             │          │
│  └─────────────┘    └─────────────┘    └─────────────┘          │
│         │                   │                   │               │
│         │                   │                   │               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │    User     │    │    RAG      │    │    Data     │          │
│  │ Management  │    │   System    │    │ Engineering │          │
│  │             │    │             │    │             │          │
│  └─────────────┘    └─────────────┘    └─────────────┘          │
│                             │                                   │
│                             ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              External Services & APIs                   │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │    │
│  │  │  ONC API    │  │ OpenAI/LLM  │  │ Other RAG   │      │    │
│  │  │ (Oceans 3.0)│  │  Services   │  │  Services   │      │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘      │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

## 3. RAG System Core Components

### 3.1 Data Ingestion Pipeline

```
ONC Oceans 3.0 API
         │
         ▼
┌─────────────────┐
│  Data Fetcher   │ ← API Authentication (User Tokens)
│                 │ ← Rate Limiting & Caching
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Data Processor  │ ← Schema Normalization
│                 │ ← Metadata Extraction
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Document Creator│ ← Text Chunking (400 tokens)
│                 │ ← Overlap Strategy (50 tokens)
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Vector Database │ ← Embeddings Generation
│  (ChromaDB/     │ ← Semantic Indexing
│   FAISS)        │
└─────────────────┘
```

#### 3.1.1 Data Sources
- **Primary**: ONC Oceans 3.0 API
  - Real-time sensor data
  - Historical datasets
  - Device/instrument metadata
  - Location information
- **Secondary**: Static knowledge base
  - ONC documentation
  - Scientific definitions
  - Educational resources

#### 3.1.2 Data Processing
```python
# Document Structure
{
    "content": "Processed text content",
    "metadata": {
        "source": "onc_api",
        "location_code": "CAMBAY",
        "device_code": "DEVICE_ID",
        "data_type": "temperature",
        "timestamp": "2025-05-19T10:00:00Z",
        "units": "°C",
        "coordinates": {"lat": 69.1079, "lon": -105.0581},
        "chunk_id": "unique_identifier"
    }
}
```

### 3.2 Query Processing Engine

```
User Query
    │
    ▼
┌─────────────────┐
│ Query Analysis  │ ← Intent Recognition
│                 │ ← Entity Extraction
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Query Enhancement│ ← Context Expansion
│                 │ ← Ambiguity Resolution
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Retrieval Engine│ ← Semantic Search
│                 │ ← Hybrid Search (Dense + Sparse)
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Context Ranking │ ← Relevance Scoring
│                 │ ← Source Diversification
└─────────────────┘
```

#### 3.2.1 Natural Language Understanding
- **Entity Recognition**:
  - Locations: "Cambridge Bay", "Saanich Inlet"
  - Data Types: "temperature", "salinity", "pressure"
  - Time References: "today", "last week", "historical"
  - Instruments: "CTD", "hydrophone", "current meter"

- **Intent Classification**:
  - Data Discovery: "Do you have X data?"
  - Current Values: "What is the current temperature?"
  - Historical Analysis: "Temperature trends over time"
  - Comparison: "Compare salinity between locations"

#### 3.2.2 Query Enhancement
```python
# Example Query Transformation
Original: "water temperature in Cambridge Bay"
Enhanced: {
    "location": ["CAMBAY", "Cambridge Bay Coastal Observatory"],
    "parameter": ["temperature", "seawater temperature"],
    "context": "real-time ocean monitoring",
    "related_terms": ["thermal", "heat", "degrees"]
}
```

### 3.3 Retrieval System

#### 3.3.1 Hybrid Search Architecture
```
Query Vector (Dense)  ←→  BM25 Score (Sparse)
       │                         │
       ▼                         ▼
┌─────────────────┐    ┌─────────────────┐
│ Semantic Search │    │ Keyword Search  │
│ (Embeddings)    │    │ (Term Matching) │
└─────────────────┘    └─────────────────┘
       │                         │
       └─────────┬─────────────┘
                 ▼
       ┌─────────────────┐
       │ Score Fusion    │ ← Weighted Combination
       │ & Re-ranking    │ ← Context Relevance
       └─────────────────┘
                 │
                 ▼
       ┌─────────────────┐
       │ Top-K Results   │ ← Source Diversification
       │ (K=6 default)   │ ← Metadata Filtering
       └─────────────────┘
```

#### 3.3.2 Embedding Strategy
- **Model**: text-embedding-ada-002 (OpenAI)
- **Alternatives**: all-MiniLM-L6-v2, multilingual models
- **Chunk Size**: 400 tokens with 50-token overlap
- **Embedding Dimensions**: 1536 (OpenAI) / 384 (Sentence-BERT)

### 3.4 Generation Engine

```
Retrieved Context + User Query
            │
            ▼
┌─────────────────────────────┐
│      Prompt Engineering     │ ← Dynamic Template Selection
│                             │ ← Context Integration
└─────────────────────────────┘
            │
            ▼
┌─────────────────────────────┐
│    Language Model (LLM)     │ ← Local Deployment (LLaMA)
│                             │ ← Inter-Company APIs
└─────────────────────────────┘
            │
            ▼
┌─────────────────────────────┐
│     Response Processing     │ ← Fact Verification
│                             │ ← Source Citation
└─────────────────────────────┘
            │
            ▼
┌─────────────────────────────┐
│     Final Response          │ ← Formatted Output
│                             │ ← Metadata Attachment
└─────────────────────────────┘
```

#### 3.4.1 Prompt Template Structure
```python
SYSTEM_PROMPT = """
You are an AI assistant for Ocean Networks Canada (ONC), specializing in ocean data analysis.

Guidelines:
- Provide accurate, scientific information about ocean data
- Focus on Cambridge Bay when relevant
- Cite specific sources, locations, and timestamps
- Explain data availability and limitations
- Suggest related queries when appropriate
"""

USER_PROMPT = """
Question: {user_question}

Relevant ONC Data:
{retrieved_context}

Please provide a comprehensive answer including:
1. Direct response to the question
2. Specific data sources and citations
3. Data availability and time ranges
4. Relevant context and explanations

Answer:
"""
```

## 4. System Integration Architecture

### 4.1 Microservices Design

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway                              │
│                    (Rate Limiting, Auth)                        │
└─────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│    User Service │  │  Query Service  │  │  Data Service   │
│                 │  │                 │  │                 │
│ - Authentication│  │ - NLP Processing│  │ - ONC API Client│
│ - Session Mgmt  │  │ - Intent Recognition│ - Data Caching │
│ - User Profiles │  │ - Query Enhancement│ - Preprocessing │
└─────────────────┘  └─────────────────┘  └─────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
┌─────────────────┐  ┌───────────────── ┐  ┌──────────────────┐
│ Vector Service  │  │   LLM Service    │  │ Citation Service │
│                 │  │                  │  │                  │
│ - Embeddings    │  │ - Text Generation│  │ - Source Tracking│
│ - Similarity    │  │ - Response Format│  │ - Metadata Links │
│ - Retrieval     │  │ - Inter-Company  │  │ - Fact Checking  │
└─────────────────┘  └───────────────── ┘  └──────────────────┘
```

### 4.2 Data Flow Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Frontend  │    │  Backend    │    │    RAG      │
│             │    │   API       │    │   Engine    │
│ - Chat UI   │◄──►│             │◄──►│             │
│ - Feedback  │    │ - Routing   │    │ - Process   │
│ - History   │    │ - Validation│    │ - Retrieve  │
└─────────────┘    └─────────────┘    └─────────────┘
                          │                   │
                          ▼                   ▼
┌─────────────────────────────────────────────────────┐
│              External Services                      │
│                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │   ONC API   │  │  Vector DB  │  │  LLM Service│  │
│  │             │  │             │  │             │  │
│  │ - Real Data │  │ - Embeddings│  │ - Generation│  │
│  │ - Metadata  │  │ - Search    │  │ - Reasoning │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────┘
```

## 5. Technical Implementation Details

### 5.1 Technology Stack

#### Backend Services
- **Framework**: FastAPI (Python) / Express.js (Node.js)
- **Database**: PostgreSQL (user data), Redis (caching)
- **Vector Store**: ChromaDB, Pinecone, or FAISS
- **Message Queue**: Celery with Redis/RabbitMQ

#### AI/ML Components
- **Embeddings**: OpenAI text-embedding-ada-002
- **LLM**: Local LLaMA 3.1 / Remote OpenAI GPT-4
- **NLP**: spaCy, transformers, sentence-transformers
- **Vector Search**: FAISS, Annoy, or managed solutions

#### Frontend & UX
- **Framework**: Next.js/React.js
- **UI Components**: Tailwind CSS, Headless UI
- **State Management**: Redux Toolkit / Zustand
- **Real-time**: WebSockets for live data

### 5.2 Performance Specifications

- **Response Time**: <2s for simple queries, <5s for complex
- **Throughput**: 100 concurrent users
- **Accuracy**: >85% relevance for domain-specific queries
- **Availability**: 99.5% uptime
- **Cache Hit Rate**: >70% for common queries

### 5.3 Security & Privacy

```
Security Layers:
┌─────────────────────────────────────────┐
│            User Interface               │ ← Input Validation, XSS Protection
├─────────────────────────────────────────┤
│           API Gateway                   │ ← Rate Limiting, Authentication
├─────────────────────────────────────────┤
│         Application Layer               │ ← Authorization, Data Validation
├─────────────────────────────────────────┤
│           Data Layer                    │ ← Encryption, Token Management
├─────────────────────────────────────────┤
│        External APIs                    │ ← Secure Communication, Token Rotation
└─────────────────────────────────────────┘
```

#### Security Features
- **Authentication**: ONC token integration, JWT sessions
- **Data Protection**: Encrypted ONC tokens, anonymized logs
- **Privacy**: No PII collection, optional usage analytics
- **Compliance**: GDPR considerations, Canadian privacy laws

## 6. Deployment Architecture

### 6.1 Development Environment
```
Local Development:
- Docker Compose for services
- Local vector database
- Mock ONC API for testing
- Hot reload for development
```

### 6.2 Production Environment
```
Cloud Deployment (AWS/GCP/Azure):
- Container orchestration (Kubernetes)
- Load balancers and auto-scaling
- Managed databases and caching
- CDN for frontend assets
- Monitoring and logging
```

### 6.3 Inter-Company Integration
```
Company A RAG ←→ Company B RAG ←→ Company C RAG
     │                 │                 │
     └─────────────────┼─────────────────┘
                       │
              ┌─────────────────┐
              │  Federated      │ ← API Discovery
              │  RAG Network    │ ← Load Balancing
              │                 │ ← Response Aggregation
              └─────────────────┘
```

## 7. Monitoring & Analytics

### 7.1 System Metrics
- Query processing time
- Retrieval accuracy
- LLM response quality
- API response times
- Error rates and patterns

### 7.2 User Analytics
- Query patterns and intent distribution
- User satisfaction scores
- Feature usage statistics
- Common failure points

### 7.3 Data Quality Metrics
- Source coverage and freshness
- Embedding quality scores
- Response relevance ratings
- Citation accuracy

## 8. Future Enhancements

### 8.1 Advanced Features
- **Multimodal Support**: Images, charts, time series
- **Advanced Analytics**: Trend analysis, predictions
- **Personalization**: User-specific recommendations
- **Real-time Alerts**: Data threshold notifications

### 8.2 Scalability Improvements
- **Federated Learning**: Continuous model improvement
- **Edge Computing**: Reduced latency for mobile users
- **Advanced RAG**: Graph RAG, multi-hop reasoning
- **Domain Expansion**: Additional observatory locations

## 9. Success Metrics

### 9.1 Technical KPIs
- Query response accuracy: >85%
- System availability: >99.5%
- Average response time: <3 seconds
- User query success rate: >90%

### 9.2 User Experience KPIs  
- User satisfaction rating: >4.0/5.0
- Query refinement rate: <30%
- Session engagement time: >5 minutes
- Feature adoption rate: >60%

### 9.3 Business Impact KPIs
- Increased data accessibility
- Reduced support queries
- Educational usage growth
- Research collaboration increase

## 10. Risk Mitigation

### 10.1 Technical Risks
- **API Dependencies**: Implement caching and fallbacks
- **Model Hallucinations**: Fact-checking and source verification
- **Performance Bottlenecks**: Load balancing and optimization
- **Data Inconsistency**: Validation and monitoring

### 10.2 Security Risks
- **Token Exposure**: Secure storage and rotation
- **Data Breaches**: Encryption and access controls
- **Service Attacks**: Rate limiting and monitoring
- **Privacy Violations**: Data minimization and anonymization

---

*This architecture document serves as the foundation for Sprint 1 development and will be iteratively updated throughout the project lifecycle.*