# Software Requirements Specification
## SkillBridge AI — Agentic GenAI System for Resume-to-Job Readiness

**Version:** 1.0  
**Date:** February 15, 2026  
**Project Type:** GenAI Hackathon Submission

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional and non-functional requirements for SkillBridge AI, an agentic career guidance platform that bridges the gap between job seekers' current skills and job market requirements through intelligent skill gap analysis and personalized learning plan generation.

### 1.2 Scope

SkillBridge AI provides two distinct user portals:

- **Job Seeker Portal**: Enables candidates to upload resumes, discover skill gaps against job descriptions, and receive AI-generated learning plans with prerequisite-aware content recommendations.
- **Job Provider Portal**: Allows employers to post job descriptions and view ranked applicants based on knowledge graph-computed skill similarity scores.

The system leverages:
- **Auth0** for authentication and role-based access control
- **Gemini (GenAI)** for unstructured text parsing and learning plan generation
- **Neo4j (Knowledge Graph)** as the primary reasoning engine for skill relationships and similarity computation
- **Chroma (Vector DB)** for skill-based learning content retrieval
- **MongoDB** for application persistence and dashboard state management

### 1.3 Definitions, Acronyms, and Abbreviations

- **Agentic System**: An AI system capable of autonomous decision-making, planning, and task execution with minimal human intervention.
- **Knowledge Graph (KG)**: A graph-structured knowledge base where nodes represent entities (skills) and edges represent relationships (prerequisites, dependencies).
- **RAG (Retrieval-Augmented Generation)**: A pattern combining information retrieval with generative AI to produce contextually grounded responses.
- **Subgraph Similarity**: Graph-based similarity computation comparing structural overlap between resume skill subgraphs and job skill subgraphs.
- **Skill Gap**: The difference between skills possessed by a job seeker and skills required by a target job.

---

## 2. Overall Description

### 2.1 User Roles

**Job Seeker**
- Uploads resume documents (PDF/DOC format)
- Views extracted skills from their resume
- Explores job descriptions and compatibility scores
- Receives personalized learning plans for skill gaps
- Applies to jobs through the platform

**Job Provider**
- Submits job descriptions with required skills
- Views ranked list of applicants based on skill similarity
- Accesses applicant details including known skills, missing skills, and similarity scores
- Manages job postings and application pipeline

### 2.2 Operating Environment

- **Frontend**: Web-based responsive interface accessible via modern browsers
- **Backend**: Cloud-hosted microservices architecture
- **Authentication**: Auth0 identity platform with OAuth 2.0
- **AI/ML**: Gemini API for natural language processing
- **Graph Database**: Neo4j for knowledge graph operations
- **Vector Database**: Chroma for embedding-based content retrieval
- **Document Database**: MongoDB for application data persistence

### 2.3 Design and Implementation Constraints

- Resume and job descriptions are unstructured text inputs requiring NLP processing
- Skill extraction and planning must be performed using Gemini GenAI model
- Neo4j is the ONLY component performing reasoning and similarity computation
- Chroma is used EXCLUSIVELY for learning content retrieval, NOT job matching
- MongoDB is used ONLY for persistence and dashboard support, NOT reasoning or similarity computation
- All user data must be isolated per job provider for privacy and compliance
- System must provide explainable AI outputs for transparency

---

## 3. Functional Requirements

### 3.1 Authentication & Authorization

**FR-AUTH-001**: The system shall integrate with Auth0 for user authentication using OAuth 2.0 protocol.

**FR-AUTH-002**: The system shall support two distinct user roles: Job Seeker and Job Provider.

**FR-AUTH-003**: The system shall enforce role-based access control (RBAC) to restrict portal access based on authenticated user role.

**FR-AUTH-004**: The system shall maintain session security with token-based authentication and automatic session expiration.

### 3.2 Resume Upload & Parsing

**FR-RESUME-001**: The system shall accept resume uploads in PDF and DOC formats from authenticated Job Seekers.

**FR-RESUME-002**: The system shall parse uploaded resumes using Gemini to extract structured information including skills, experience, and qualifications.

**FR-RESUME-003**: The system shall store resume references (file location and structured ID) in MongoDB for retrieval purposes.

**FR-RESUME-004**: The system shall display extracted skills to the Job Seeker for verification.

### 3.3 Job Description Ingestion

**FR-JOB-001**: The system shall accept job descriptions as unstructured text input from authenticated Job Providers.

**FR-JOB-002**: The system shall parse job descriptions using Gemini to extract required skills, qualifications, and job metadata.

**FR-JOB-003**: The system shall validate extracted job information before storage.

### 3.4 Skill Extraction

**FR-SKILL-001**: The system shall use Gemini to extract skills from both resumes and job descriptions.

**FR-SKILL-002**: The system shall normalize extracted skills to canonical forms to ensure consistency across the knowledge graph.

**FR-SKILL-003**: The system shall identify skill categories and domains during extraction.

### 3.5 Knowledge Graph Management

**FR-KG-001**: The system shall store extracted skills as nodes in Neo4j knowledge graph.

**FR-KG-002**: The system shall create prerequisite relationships between skill nodes as directed edges.

**FR-KG-003**: The system shall construct resume skill subgraphs representing each Job Seeker's skill profile.

**FR-KG-004**: The system shall construct job skill subgraphs representing each job's required skills.

**FR-KG-005**: The system shall maintain skill dependency chains for prerequisite-aware learning path generation.

### 3.6 Resume–Job Similarity Computation

**FR-SIM-001**: The system shall compute resume–job similarity using graph-based subgraph similarity algorithms in Neo4j.

**FR-SIM-002**: The system shall NOT use vector similarity or embedding-based methods for job matching.

**FR-SIM-003**: The system shall generate a numerical similarity score (0-100) representing skill alignment.

**FR-SIM-004**: The system shall identify overlapping skills between resume and job subgraphs.

**FR-SIM-005**: The system shall identify missing skills (skill gaps) required by the job but absent from the resume.

### 3.7 Skill Gap Identification

**FR-GAP-001**: The system shall analyze the difference between resume skill subgraph and job skill subgraph to identify skill gaps.

**FR-GAP-002**: The system shall categorize missing skills by priority based on job requirements.

**FR-GAP-003**: The system shall identify prerequisite skills required before learning target skills.

**FR-GAP-004**: The system shall present skill gaps to Job Seekers with clear explanations.

### 3.8 Learning Plan Generation

**FR-LEARN-001**: The system shall query Chroma vector database for learning resources related to identified skill gaps.

**FR-LEARN-002**: The system shall ingest learning content from YouTube, Wikipedia, and GitHub when resources are not available in Chroma.

**FR-LEARN-003**: The system shall use Gemini to generate prerequisite-aware learning plans that respect skill dependency chains.

**FR-LEARN-004**: The system shall include learning resources (videos, articles, repositories) in generated learning plans.

**FR-LEARN-005**: The system shall order learning plan steps based on prerequisite relationships from the knowledge graph.

**FR-LEARN-006**: The system shall store generated learning plans in MongoDB for Job Seeker access.

### 3.9 Job Application Handling

**FR-APP-001**: The system shall allow Job Seekers to apply to jobs through the platform.

**FR-APP-002**: The system shall store application records in MongoDB ONLY when a Job Seeker explicitly applies to a job.

**FR-APP-003**: The system shall associate each application with the corresponding Job Provider for data isolation.

**FR-APP-004**: The system shall store similarity scores, known skills, missing skills, and learning plans with each application record.

**FR-APP-005**: The system shall NOT store application data for Job Seekers who view jobs but do not apply.

### 3.10 Job Provider Ranking & Dashboard

**FR-RANK-001**: The system shall display ranked applicants to Job Providers based on similarity scores computed by Neo4j.

**FR-RANK-002**: The system shall retrieve applicant data from MongoDB filtered by Job Provider ID for data isolation.

**FR-RANK-003**: The system shall display applicant details including known skills, missing skills, similarity score, and learning plan status.

**FR-RANK-004**: The system shall provide filtering and sorting capabilities on the applicant dashboard.

**FR-RANK-005**: The system shall allow Job Providers to view applicant resumes and detailed skill breakdowns.

---

## 4. Non-Functional Requirements

### 4.1 Scalability

**NFR-SCALE-001**: The system shall support concurrent access by at least 1,000 Job Seekers and 100 Job Providers.

**NFR-SCALE-002**: The system shall handle resume parsing and skill extraction within 30 seconds for documents up to 10 pages.

**NFR-SCALE-003**: The system shall compute resume–job similarity within 5 seconds for typical skill graphs (50-100 nodes).

**NFR-SCALE-004**: The system shall support horizontal scaling of backend services to accommodate growth.

### 4.2 Explainability

**NFR-EXPLAIN-001**: The system shall provide transparent explanations for similarity scores showing matched and missing skills.

**NFR-EXPLAIN-002**: The system shall visualize skill gaps and prerequisite relationships for Job Seeker understanding.

**NFR-EXPLAIN-003**: The system shall explain learning plan sequencing based on prerequisite dependencies.

**NFR-EXPLAIN-004**: The system shall provide Job Providers with detailed reasoning for applicant rankings.

### 4.3 Security

**NFR-SEC-001**: The system shall encrypt all data in transit using TLS 1.3 or higher.

**NFR-SEC-002**: The system shall encrypt sensitive data at rest including resumes and personal information.

**NFR-SEC-003**: The system shall implement rate limiting to prevent API abuse.

**NFR-SEC-004**: The system shall validate and sanitize all user inputs to prevent injection attacks.

**NFR-SEC-005**: The system shall comply with GDPR and data privacy regulations for user data handling.

### 4.4 Performance

**NFR-PERF-001**: The system shall maintain 99.5% uptime during business hours.

**NFR-PERF-002**: The system shall respond to user interactions within 2 seconds for 95% of requests.

**NFR-PERF-003**: The system shall optimize Neo4j queries to prevent graph traversal timeouts.

**NFR-PERF-004**: The system shall cache frequently accessed data to reduce database load.

### 4.5 Data Isolation per Job Provider

**NFR-ISO-001**: The system shall enforce strict data isolation ensuring Job Providers can only access applications submitted to their job postings.

**NFR-ISO-002**: The system shall partition MongoDB collections by Job Provider ID to prevent cross-tenant data leakage.

**NFR-ISO-003**: The system shall implement database-level access controls to enforce data isolation.

### 4.6 Auditability

**NFR-AUDIT-001**: The system shall log all authentication attempts and access control decisions.

**NFR-AUDIT-002**: The system shall maintain audit trails for resume uploads, job applications, and similarity computations.

**NFR-AUDIT-003**: The system shall retain audit logs for a minimum of 12 months for compliance purposes.

**NFR-AUDIT-004**: The system shall provide administrators with audit log query and export capabilities.

---

## 5. System Interfaces

### 5.1 External System Interfaces

- **Auth0 API**: OAuth 2.0 authentication and user management
- **Gemini API**: Natural language processing for skill extraction and learning plan generation
- **YouTube Data API**: Learning content retrieval
- **Wikipedia API**: Educational content retrieval
- **GitHub API**: Code repository and tutorial retrieval

### 5.2 Database Interfaces

- **Neo4j Cypher API**: Knowledge graph queries and graph algorithms
- **Chroma REST API**: Vector similarity search for learning content
- **MongoDB Driver**: Document persistence and retrieval

---

## 6. Appendix

### 6.1 Architectural Boundaries

**Reasoning Layer (Neo4j)**
- Skill nodes and prerequisite relationships
- Resume skill subgraphs
- Job skill subgraphs
- Subgraph similarity computation
- Skill gap identification

**Retrieval Layer (Chroma)**
- Learning resource embeddings
- Skill-based content search
- Educational material recommendations

**Persistence Layer (MongoDB)**
- Job application records (only when seeker applies)
- Similarity scores and skill breakdowns
- Generated learning plans
- Resume references
- Dashboard state and user preferences

### 6.2 Critical Design Principles

1. Neo4j performs ALL reasoning and similarity computation
2. Chroma is used ONLY for learning content retrieval
3. MongoDB is used ONLY for persistence, NOT reasoning
4. Vector similarity is NOT used for job matching
5. Application data is stored ONLY upon explicit job application
