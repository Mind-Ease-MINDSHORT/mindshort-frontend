# MindEase – System Design Document

## 1. Design Overview

MindEase is a multi-role, AI-assisted campus mental health support platform designed to:

- Provide 24/7 AI-first support for students
- Enable structured peer involvement
- Escalate critical cases to counselors
- Provide anonymized institutional analytics

The system follows an API-first architecture, where:

- **FastAPI** handles all authentication, workflows, routing, and storage
- **AI** is used selectively for conversation, risk labeling, and structured summaries
- **Analytics** are deterministic and aggregated

---

## 2. High-Level Architecture

### 2.1 Architectural Style

- Client–Server Architecture
- Role-Based Access Control (RBAC)
- Selective AI Microservice Integration
- Deterministic backend workflows

### 2.2 System Layers

#### 1️⃣ Client Layer

- Student Web Interface
- Peer Dashboard
- Admin / Counselor Dashboard

**All communication:**
- HTTPS encrypted
- JWT authenticated

#### 2️⃣ Backend Layer (FastAPI – Core Brain)

Responsible for:
- Authentication (JWT)
- Role-Based Access Control
- Chat routing
- Questionnaire storage
- Peer assignment
- Escalation handling
- Alert triggering
- Analytics aggregation

This layer controls all business logic.

#### 3️⃣ AI Service Layer

**Used only for:**
- Chat response generation
- Distress severity labeling
- Structured summary creation

**AI does NOT:**
- Control routing
- Trigger alerts directly
- Perform assignment decisions
- Manage dashboards

#### 4️⃣ Data Layer

Stores:
- Users
- Chats
- Questionnaire scores
- Peer notes
- AI structured notes
- Escalation records
- Bookings
- Aggregated analytics data

Analytics store contains only anonymized data.

---

## 3. User Role Design

### 3.1 Student Design

**Access:**
- AI Chat
- Mood/Questionnaire
- Journal
- Resource Hub
- Book Session
- Request Peer Support

**Data Visibility:**
- Own chat history
- Own journal
- Own questionnaire history
- Peer chat (if assigned)

**Cannot access:**
- Peer notes
- AI structured notes
- Other users' data

### 3.2 Peer Mentor Design

**Access:**
- Assigned student chats
- Raw questionnaire scores
- AI severity label
- Peer notes panel
- Escalation button
- Training hub

**Cannot access:**
- Journal entries
- AI structured notes
- Other peers' assignments

**Peer writes:**
- Peer notes (visible to admin only)

### 3.3 Admin / Counselor Design

**Access:**
- Assignment panel
- Critical alerts
- Case view per student
- Analytics dashboard

**Case view includes:**
- Chat history
- Questionnaire scores
- Peer notes
- AI structured notes

**Cannot access:**
- Raw journal text

---

## 4. Core Workflow Design

### 4.1 AI Support Flow

```
Student → AI Chat
AI assigns severity label:
  • Mild → AI continues support
  • Moderate → Peer assignment possible
  • Severe → Alert triggered
```

### 4.2 Peer Support Flow

```
Student requests peer
→ Admin assigns peer
→ Peer chat opens
→ Peer may escalate if required
```

Escalation triggers:
- Admin notification
- Alert system

### 4.3 Counselor Booking Flow

```
Student books counselor
→ Case created
→ Counselor opens case
```

Counselor sees:
- AI structured summary
- Questionnaire scores
- Peer notes
- Chat history (if needed)

Purpose: Provide context unavailable in traditional systems.

---

## 5. Privacy & Access Control Design

### 5.1 Access Mapping (Enforced via RBAC)

| Data              | Access                          |
|-------------------|---------------------------------|
| Journal           | Student + AI only               |
| AI Notes          | Admin/Counselor only            |
| Peer Notes        | Peer + Admin                    |
| Scores            | Peer + Admin                    |
| Chats             | Participants only               |
| Analytics         | Aggregated only                 |

### 5.2 Authentication

- JWT-based authentication
- Role stored in token
- Middleware validates access per request

### 5.3 Data Protection

- HTTPS (encryption in transit)
- Encrypted database storage
- PII redaction in logs
- No external scraping
- No training on student data

---

## 6. Analytics Design

Analytics are:

- **Aggregated**
- **Non-identifiable**
- **Filterable** by year, department, hostel status, time

**Includes:**
- Usage metrics
- Severity distribution
- Escalation count
- Stress trends
- Peer workload
- Counselor workload

No raw personal content is exposed.

---

## 7. Design Principles

1. **AI as bridge, not replacement**
2. **Human-in-the-loop** for critical cases
3. **Deterministic control** for safety
4. **Privacy by default**
5. **Minimal data exposure**
6. **Clear role separation**

---

## 8. Scalability Considerations

- Backend scalable independently
- AI calls limited to chat + summaries
- Peer layer reduces counselor overload
- Modular role-based deployment per institution

---

## 9. System Constraints

- AI decisions are assistive, not authoritative
- Escalation logic controlled by backend rules
- Journal content restricted from human access
- Analytics strictly anonymized

---

## 10. Summary

MindEase is designed as a structured, secure, multi-role campus mental health system where:

- Students feel safe initiating support
- Peers provide structured moderate-level intervention
- Counselors receive contextual insight
- Institutions gain anonymized awareness

All powered by a controlled, privacy-first GenAI integration.
