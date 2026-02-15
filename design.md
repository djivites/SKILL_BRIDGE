# System Design Document
## SkillBridge AI — Agentic GenAI System for Resume-to-Job Readiness

**Version:** 1.0  
**Date:** February 15, 2026  
**Project Type:** GenAI Hackathon Submission

---

## 1. High-Level Architecture Overview

SkillBridge AI implements a multi-tier architecture with clear separation between reasoning, retrieval, and persistence layers:

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                       │
│  ┌──────────────────────┐    ┌──────────────────────┐      │
│  │  Job Seeker Portal   │    │  Job Provider Portal │      │
│  └──────────────────────┘    └──────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Authentication Layer                       │
│                        Auth0 (RBAC)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Services                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Resume   │  │   Job    │  │ Matching │  │ Learning │   │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
           │              │              │              │
           ▼              ▼              ▼              ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    Gemini    │  │    Neo4j     │  │    Chroma    │
│  (GenAI/NLP) │  │ (Reasoning)  │  │ (Retrieval)  │
└──────────────┘  └──────────────┘  └──────────────┘
                         │                    │
                         ▼                    ▼
                  ┌──────────────────────────────┐
                  │         MongoDB              │
                  │      (Persistence)           │
                  └──────────────────────────────┘
```

### Architectural Principles

1. **Reasoning in Neo4j**: All skill relationships, similarity computation, and gap analysis
2. **Retrieval in Chroma**: Learning content discovery via vector embeddings
3. **Persistence in MongoDB**: Application records, dashboard state, and user data
4. **Intelligence in Gemini**: Unstructured text parsing and learning plan generation
5. **Security in Auth0**: Authentication, authorization, and role management

---

## 2. Authentication & Role Separation

### 2.1 Auth0 Integration

**Authentication Flow**:
1. User accesses SkillBridge AI portal
2. Redirected to Auth0 login page
3. User authenticates with credentials
4. Auth0 issues JWT token with role claims
5. Application validates token and grants role-based access

**Role Configuration**:
- **Job Seeker Role**: Access to resume upload, job browsing, learning plans
- **Job Provider Role**: Access to job posting, applicant ranking, dashboard

### 2.2 Access Control Matrix

| Resource                  | Job Seeker | Job Provider |
|---------------------------|------------|--------------|
| Upload Resume             | ✓          | ✗            |
| View Own Skills           | ✓          | ✗            |
| Browse Jobs               | ✓          | ✗            |
| Apply to Jobs             | ✓          | ✗            |
| View Learning Plans       | ✓          | ✗            |
| Post Job Descriptions     | ✗          | ✓            |
| View Applicant Rankings   | ✗          | ✓            |
| Access Applicant Details  | ✗          | ✓            |

---

## 3. Component Responsibilities

### 3.1 Auth0
- User authentication and session management
- Role-based access control (RBAC)
- JWT token issuance and validation
- User profile management

### 3.2 Gemini (GenAI)
- Parse unstructured resume documents
- Extract skills from job descriptions
- Generate prerequisite-aware learning plans
- Normalize skill names to canonical forms
- Content summarization for learning resources

### 3.3 Neo4j (Knowledge Graph - Reasoning Engine)
- Store skill nodes with properties (name, category, domain)
- Maintain prerequisite edges between skills
- Construct resume skill subgraphs per Job Seeker
- Construct job skill subgraphs per job posting
- **PRIMARY RESPONSIBILITY**: Compute resume–job similarity using graph algorithms
- Identify skill overlaps and gaps through subgraph comparison
- Traverse prerequisite chains for learning path planning
- Execute Cypher queries for complex skill relationship analysis

### 3.4 Chroma (Vector Database - Retrieval Engine)
- Store embeddings of learning resources (YouTube, Wikipedia, GitHub)
- Perform vector similarity search for skill-related content
- Retrieve relevant learning materials based on skill gaps
- **NOT USED FOR**: Job matching or resume similarity

### 3.5 MongoDB (Document Database - Persistence Layer)
- Store job application records (ONLY when seeker applies)
- Persist similarity scores and skill breakdowns
- Save generated learning plans
- Store resume references (PDF location + structured ID)
- Maintain job provider-specific applicant data
- Support dashboard queries and analytics
- **NOT USED FOR**: Reasoning, similarity computation, or skill graph operations

---

## 4. Knowledge Graph Design

### 4.1 Graph Schema

**Skill Node**:
```
(:Skill {
  id: "uuid",
  name: "Python Programming",
  category: "Programming Language",
  domain: "Software Development",
  proficiency_levels: ["Beginner", "Intermediate", "Advanced"],
  estimated_hours: 25,
  complexity: "Intermediate"
})
```

**Prerequisite Relationship**:
```
(:Skill {name: "Python Basics"})-[:PREREQUISITE_FOR]->(:Skill {name: "Django Framework"})
```

**Resume Subgraph**:
```
(:Resume {
  id: "resume_uuid", 
  seeker_id: "user_123",
  available_hours: 60
})
  -[:HAS_SKILL {proficiency: "Intermediate"}]->(:Skill {name: "Python"})
  -[:HAS_SKILL {proficiency: "Beginner"}]->(:Skill {name: "SQL"})
```

**Job Subgraph**:
```
(:Job {id: "job_uuid", provider_id: "company_456"})
  -[:REQUIRES_SKILL {importance: "Critical"}]->(:Skill {name: "Python"})
  -[:REQUIRES_SKILL {importance: "Preferred"}]->(:Skill {name: "Django"})
```

### 4.2 Graph Operations

**Skill Extraction and Insertion**:
1. Gemini extracts skills from resume/job description
2. System checks if skill nodes exist in Neo4j
3. Creates new skill nodes if not present
4. Establishes prerequisite relationships based on domain knowledge
5. Links resume/job nodes to skill nodes with relationship properties

**Subgraph Construction**:
- Resume subgraph: All skills connected to a specific resume node
- Job subgraph: All skills connected to a specific job node
- Prerequisite chains: Directed acyclic graph (DAG) of skill dependencies

---

## 5. Resume–Job Similarity Strategy

### 5.1 Graph-Based Similarity Algorithm

**Step 1: Subgraph Extraction**
- Extract resume skill subgraph R = {skills possessed by candidate}
- Extract job skill subgraph J = {skills required by job}

**Step 2: Skill Overlap Computation**
```
Overlap = R ∩ J (skills present in both subgraphs)
```

**Step 3: Skill Gap Identification**
```
Gap = J \ R (skills required but not possessed)
Skill_Gap_Percentage = (|Gap| / |J|) × 100
```

**Step 4: Similarity Score Calculation**
```
Similarity = (|Overlap| / |J|) × 100
```

With weighted importance:
```
Similarity = (Σ weight(skill) for skill in Overlap) / (Σ weight(skill) for skill in J) × 100
```

**Step 5: Prerequisite Analysis**
- For each missing skill in Gap, traverse prerequisite edges
- Identify foundational skills that must be learned first
- Calculate learning distance (number of prerequisite hops)

**Step 6: Learning Time Estimation**
- For each skill in Gap (including prerequisites), estimate learning hours
- Sum total learning time: Total_Hours = Σ learning_time(skill) for all skills in learning path
- Retrieve Job Seeker's available timeframe from profile

**Step 7: Job Eligibility Filtering**
- Job is displayed to seeker if and only if:
  - Skill_Gap_Percentage ≤ 50% AND
  - Total_Hours ≤ Seeker_Available_Timeframe

### 5.2 Cypher Query Example

```cypher
// Match resume and job subgraphs
MATCH (r:Resume {id: $resume_id})-[:HAS_SKILL]->(rs:Skill)
MATCH (j:Job {id: $job_id})-[req:REQUIRES_SKILL]->(js:Skill)

// Calculate overlap and gaps
WITH r, j, 
     COLLECT(DISTINCT rs) AS resume_skills,
     COLLECT(DISTINCT js) AS job_skills
WITH r, j, resume_skills, job_skills,
     [skill IN resume_skills WHERE skill IN job_skills] AS overlap,
     [skill IN job_skills WHERE NOT skill IN resume_skills] AS gaps

// For each gap, find prerequisites and estimate learning time
UNWIND gaps AS gap_skill
OPTIONAL MATCH path = (prereq:Skill)-[:PREREQUISITE_FOR*]->(gap_skill)
WITH r, j, overlap, gaps, 
     gap_skill, 
     COLLECT(DISTINCT prereq) AS prerequisites,
     gap_skill.estimated_hours AS skill_hours

// Calculate total learning time including prerequisites
WITH r, j, overlap, gaps,
     SUM(skill_hours) + SUM([p IN prerequisites | p.estimated_hours]) AS total_learning_hours

// Compute similarity and gap percentage
WITH r, j, overlap, gaps, total_learning_hours,
     size(overlap) AS matched_count,
     size(gaps) AS missing_count,
     size(overlap) + size(gaps) AS total_required,
     (size(overlap) * 100.0 / (size(overlap) + size(gaps))) AS similarity_score,
     (size(gaps) * 100.0 / (size(overlap) + size(gaps))) AS gap_percentage

// Filter: Show job only if gap ≤ 50% AND learning time fits timeframe
WHERE gap_percentage <= 50 
  AND total_learning_hours <= $seeker_available_hours

RETURN 
  matched_count,
  missing_count,
  similarity_score,
  gap_percentage,
  total_learning_hours,
  overlap, 
  gaps
```

---

## 6. Skill Gap & Learning Plan Flow

### 6.1 Skill Gap Analysis Workflow

```
1. Retrieve Job Seeker's available timeframe from profile
2. Compute similarity (Neo4j) → Identify gaps and gap percentage
3. Calculate total learning time including prerequisites
4. Apply eligibility filter:
   - IF gap_percentage > 50% → Job NOT displayed
   - IF total_learning_hours > available_timeframe → Job NOT displayed
   - ELSE → Job displayed to seeker
5. For displayed jobs with gaps:
   a. Query Neo4j for prerequisite chain per missing skill
   b. Determine learning order (topological sort)
   c. Estimate time per skill based on complexity
6. Query Chroma for learning resources per skill
7. If resources missing:
   a. Ingest from YouTube (videos)
   b. Ingest from Wikipedia (articles)
   c. Ingest from GitHub (tutorials/repos)
   d. Generate embeddings and store in Chroma
8. Use Gemini to generate structured learning plan within timeframe
9. Store plan in MongoDB linked to seeker and job
```

### 6.2 Learning Plan Structure

```json
{
  "plan_id": "uuid",
  "seeker_id": "user_123",
  "job_id": "job_456",
  "created_at": "2026-02-15T10:30:00Z",
  "seeker_available_hours": 60,
  "skill_gap_percentage": 35.7,
  "skill_gaps": ["Django", "PostgreSQL", "Docker"],
  "learning_path": [
    {
      "step": 1,
      "skill": "SQL Basics",
      "reason": "Prerequisite for PostgreSQL",
      "resources": [
        {"type": "video", "title": "SQL Tutorial", "url": "youtube.com/..."},
        {"type": "article", "title": "SQL Guide", "url": "wikipedia.org/..."}
      ],
      "estimated_hours": 10
    },
    {
      "step": 2,
      "skill": "PostgreSQL",
      "reason": "Required by job",
      "resources": [...],
      "estimated_hours": 15
    }
  ],
  "total_estimated_hours": 45,
  "fits_timeframe": true,
  "timeframe_buffer_hours": 15
}
```

### 6.3 Content Ingestion Pipeline

**Trigger**: Missing learning resource in Chroma

**Process**:
1. Search YouTube API for skill-related videos
2. Search Wikipedia API for skill articles
3. Search GitHub API for skill-related repositories
4. Extract content metadata and descriptions
5. Generate embeddings using Gemini
6. Store in Chroma with skill tags
7. Return resources for learning plan

---

## 7. Job Application Persistence Model

### 7.1 Application Storage Rules

**CRITICAL**: Application data is stored in MongoDB ONLY when:
- Job Seeker explicitly clicks "Apply" button
- Application submission is confirmed

**NOT STORED** when:
- Job Seeker browses jobs without applying
- Similarity is computed for exploration purposes
- Job Seeker views learning plans without applying

### 7.2 MongoDB Application Schema

```json
{
  "_id": "application_uuid",
  "seeker_id": "user_123",
  "job_id": "job_456",
  "provider_id": "company_789",
  "applied_at": "2026-02-15T14:20:00Z",
  "resume_reference": {
    "file_path": "s3://bucket/resumes/user_123.pdf",
    "structured_id": "resume_uuid"
  },
  "similarity_score": 78.5,
  "matched_skills": ["Python", "SQL", "Git"],
  "missing_skills": ["Django", "Docker", "PostgreSQL"],
  "learning_plan_id": "plan_uuid",
  "status": "pending",
  "provider_notes": null
}
```

### 7.3 Data Isolation

- Applications are partitioned by `provider_id`
- Job Providers can ONLY query applications where `provider_id` matches their authenticated ID
- Database-level access controls enforce isolation
- Indexes on `provider_id` and `job_id` for efficient queries

---

## 8. Job Provider Ranking Logic

### 8.1 Applicant Ranking Algorithm

**Data Source**: MongoDB applications filtered by `provider_id`

**Ranking Criteria** (in order):
1. Similarity score (primary)
2. Number of matched critical skills
3. Learning plan completion status (if tracked)
4. Application timestamp (tie-breaker)

**Query Example**:
```javascript
db.applications.find({
  provider_id: "company_789",
  job_id: "job_456"
}).sort({
  similarity_score: -1,
  applied_at: 1
})
```

### 8.2 Dashboard Data Flow

```
1. Job Provider logs in (Auth0)
2. Frontend requests applicant list for job
3. Backend validates provider_id from JWT
4. Query MongoDB for applications:
   - Filter: provider_id = authenticated_user
   - Filter: job_id = selected_job
   - Sort: similarity_score DESC
5. Retrieve additional details:
   - Resume reference from MongoDB
   - Learning plan from MongoDB
   - Skill breakdown from application record
6. Return ranked list to frontend
7. Display in dashboard with sorting/filtering UI
```

---

## 9. Explainability & Dashboard Data Flow

### 9.1 Explainability Requirements

**For Job Seekers**:
- Show matched skills with checkmarks
- Show missing skills with learning recommendations
- Visualize prerequisite chains for skill gaps
- Explain similarity score calculation
- Display learning path with step-by-step reasoning

**For Job Providers**:
- Show why applicants are ranked in specific order
- Display skill overlap vs. gaps for each applicant
- Highlight critical skill matches
- Provide skill proficiency levels when available

### 9.2 Explanation Generation

**Similarity Explanation**:
```
"Your resume matches 78.5% of required skills for this position.
Skill Gap: 21.5% (within 50% threshold ✓)

Matched Skills (11/14):
✓ Python Programming
✓ SQL Databases
✓ Git Version Control
...

Missing Skills (3/14):
✗ Django Framework (Critical)
✗ Docker Containerization (Preferred)
✗ PostgreSQL (Preferred)

Learning Path (fits your 60-hour timeframe ✓):
1. Complete SQL Basics (prerequisite for PostgreSQL) - 10 hours
2. Learn PostgreSQL - 15 hours
3. Study Django Framework - 20 hours
4. Practice Docker - 10 hours

Total estimated time: 55 hours (5 hours buffer remaining)
You can become job-ready within your specified timeframe!"
```

**Job Filtering Logic**:
```
Job is displayed if:
✓ Skill gap ≤ 50% (this job: 21.5%)
✓ Learning time ≤ available timeframe (55 hours ≤ 60 hours)

Job would be hidden if:
✗ Skill gap > 50% (e.g., only 40% skills matched)
✗ Learning time > available timeframe (e.g., 80 hours needed but only 60 available)
```

### 9.3 Dashboard Components

**Job Seeker Dashboard**:
- Uploaded resume status
- Extracted skills visualization
- Available timeframe setting (editable)
- Job compatibility scores (only jobs meeting eligibility criteria)
- Active learning plans
- Application history
- Filtered job count (e.g., "Showing 12 jobs you can become ready for within 60 hours")

**Job Provider Dashboard**:
- Posted jobs list
- Applicant rankings per job
- Skill distribution analytics
- Application pipeline status
- Applicant detail views

---

## 10. Scalability & Future Enhancements

### 10.1 Scalability Strategies

**Horizontal Scaling**:
- Stateless application services behind load balancer
- Neo4j clustering for read replicas
- MongoDB sharding by provider_id
- Chroma distributed deployment

**Caching Layer**:
- Redis cache for frequently accessed skill graphs
- Cache similarity scores for repeated queries
- Cache learning resources to reduce Chroma load

**Async Processing**:
- Queue-based resume parsing (RabbitMQ/Kafka)
- Background learning plan generation
- Batch content ingestion from external APIs

**Database Optimization**:
- Neo4j indexes on skill names and IDs
- MongoDB compound indexes on (provider_id, job_id, similarity_score)
- Chroma collection partitioning by skill domain

### 10.2 Future Enhancements

**Phase 2 Features**:
- Real-time skill trend analysis from job market data
- Collaborative filtering for learning resource recommendations
- Skill certification tracking and verification
- Interview preparation based on skill gaps
- Salary prediction based on skill profiles

**Advanced AI Capabilities**:
- Multi-modal resume parsing (images, portfolios)
- Conversational AI for career guidance
- Automated skill assessment quizzes
- Personalized learning pace recommendations

**Enterprise Features**:
- White-label deployment for recruitment agencies
- API access for third-party integrations
- Advanced analytics and reporting
- Bulk resume processing
- ATS (Applicant Tracking System) integration

### 10.3 Monitoring & Observability

**Key Metrics**:
- Resume parsing success rate and latency
- Similarity computation time (p50, p95, p99)
- Learning plan generation time
- Application submission rate
- User engagement metrics

**Logging & Tracing**:
- Distributed tracing across microservices
- Structured logging for debugging
- Audit logs for compliance
- Error tracking and alerting

---

## 11. Technology Stack Summary

| Layer                  | Technology      | Purpose                                    |
|------------------------|-----------------|--------------------------------------------|
| Authentication         | Auth0           | User identity and RBAC                     |
| AI/NLP                 | Gemini          | Text parsing and plan generation           |
| Reasoning Engine       | Neo4j           | Knowledge graph and similarity computation |
| Retrieval Engine       | Chroma          | Learning content vector search             |
| Persistence            | MongoDB         | Application data and dashboard state       |
| Backend Services       | Node.js/Python  | Business logic and API endpoints           |
| Frontend               | React/Vue       | User interface                             |
| Message Queue          | RabbitMQ        | Async job processing                       |
| Cache                  | Redis           | Performance optimization                   |
| Cloud Infrastructure   | AWS/GCP/Azure   | Hosting and managed services               |

---

## 12. Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer (HTTPS)                   │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  App Server  │      │  App Server  │      │  App Server  │
│   Instance 1 │      │   Instance 2 │      │   Instance 3 │
└──────────────┘      └──────────────┘      └──────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│    Neo4j     │      │    Chroma    │      │   MongoDB    │
│   Cluster    │      │   Cluster    │      │   Cluster    │
└──────────────┘      └──────────────┘      └──────────────┘
```

---

## Conclusion

SkillBridge AI's architecture maintains strict separation of concerns:
- **Neo4j** handles all reasoning and similarity computation through graph algorithms
- **Chroma** provides learning content retrieval via vector embeddings
- **MongoDB** persists application data and supports dashboard queries
- **Gemini** powers intelligent text parsing and learning plan generation
- **Auth0** ensures secure, role-based access control

This design ensures scalability, explainability, and maintainability while delivering an intelligent, agentic career guidance experience.
