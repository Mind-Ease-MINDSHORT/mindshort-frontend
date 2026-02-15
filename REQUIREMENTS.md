# MindEase – System Requirements Document

## 1. Overview

MindEase is an AI-assisted campus mental health support platform designed to:

- Provide 24/7 confidential AI-first support
- Enable early detection of distress
- Route students to peer mentors or counselors
- Generate structured context for counselors
- Provide anonymized institutional analytics

The system follows an API-first architecture with deterministic backend workflows and selective GenAI integration.

---

## 2. User Roles

### 2.1 Student
Primary user of the system.

### 2.2 Peer Mentor
Assigned volunteer handling moderate cases.

### 2.3 Admin / Counselor
Oversees assignments, critical alerts, case reviews, and analytics.

---

## 3. Functional Requirements

### 3.1 Student Features (Must Ship)

#### 3.1.1 Authentication
- Login required for all access
- JWT-based session management
- Role: Student

#### 3.1.2 AI Chat
- Primary entry point
- Real-time conversational support
- AI generates responses
- AI assigns severity label (Mild / Moderate / Severe)
- Feeds into:
  - Peer support
  - Admin alerts
  - Booking
  - Analytics

#### 3.1.3 Quick Mood / Questionnaire
- PHQ/GAD-style assessments
- Shown on login + periodic check-ins
- Scores stored securely
- Feeds into:
  - Peer side panel
  - Admin case view
  - AI context injection

#### 3.1.4 Journal
- Private writing space
- Readable by AI only
- Not accessible to peers or admin
- Used only for AI contextual support

#### 3.1.5 Resource Hub
- Static self-help materials
- Accessible manually
- AI may suggest resources
- No data output dependency

#### 3.1.6 Book Session
- Student can request counselor session
- Availability fetched from admin
- Creates case entry for admin

#### 3.1.7 Request Peer Support
- Manual button to connect to peer
- Creates assignment entry for admin

---

## 4. Peer Features (Must Ship)

### 4.1 Peer Chat Panel
- Displays assigned student list
- Open chat interface
- Viewable only for assigned cases

### 4.2 Side Info Panel
Displays:
- Raw questionnaire scores
- AI severity label
- Peer's own rating field

Cannot view:
- Journal
- AI structured notes
- Other peers' cases

### 4.3 Peer Notes
- Private to peer + admin only
- Written per case
- Not visible to student
- Not visible to other peers

### 4.4 Escalate Button
- Used for severe/suicide risk
- Triggers admin alert system
- Sends urgency notification

### 4.5 Training Hub
- Static guidelines and examples
- No dependencies

---

## 5. Admin / Counselor Features (Must Ship)

### 5.1 Volunteer Assignment Panel
- Assign peers to student requests
- View booking queue

### 5.2 Critical Alert System
Triggered by:
- AI severe detection
- Peer escalation

Sends alerts to:
- Main counselor/admin
- Teacher in charge
- Hostel authorities
- Parents (if configured)

Includes:
- Student name
- Contact
- Urgency message

### 5.3 Case View (Per Student)
Displays:
- Questionnaire scores
- Peer notes
- AI structured notes
- Chat history (if needed)

Cannot access:
- Raw journal text

### 5.4 Analytics Dashboard (Aggregated Only)

#### Usage Metrics
- Daily/weekly active students
- Total sessions (AI / Peer)
- Bookings
- Peak hours/days

#### Severity Metrics
- Number of severe/critical cases
- Escalation counts

#### Stress Trends
Filter by:
- Age
- Year
- Course/Department
- Hostel vs Day Scholar
- Time period (week/month/semester/exam)

#### Patterns
- Busiest weeks
- Exam spikes
- Repeat users
- Drop-off rates

#### Support Load
- Peer active chats
- Peer workload
- Counselor workload

**All analytics must be anonymized and aggregated.**

---

## 6. AI Functional Requirements

AI is used ONLY for:
- Chat responses
- Distress severity labeling
- Structured notes generation

AI is NOT used for:
- Assignment routing
- Alert triggering logic
- Dashboard calculations
- Authentication
- Escalation control

### 6.1 Structured Notes (Admin View)
Generated when:
- Student books counselor
- Case is marked critical

Includes:
- Key concerns
- Emotional trend summary
- Questionnaire context
- Risk overview

Purpose: Provide contextual insight unavailable in traditional walk-in systems.

---

## 7. Privacy & Access Control Requirements

### 7.1 Access Mapping

| Data              | Access                          |
|-------------------|---------------------------------|
| Journal           | Student + AI only               |
| AI Notes          | Admin/Counselor only            |
| Peer Notes        | Peer + Admin                    |
| Scores            | Peer + Admin                    |
| Chats             | Participants only               |
| Analytics         | Aggregated only                 |

### 7.2 Security Requirements

- HTTPS encryption (in transit)
- Encrypted database storage
- JWT authentication
- Role-Based Access Control (RBAC)
- PII redaction in logs
- No external data scraping
- No model training on student data

---

## 8. Non-Functional Requirements

### 8.1 Performance
- Chat response latency < acceptable real-time threshold
- Alert delivery must be immediate for critical cases
- Dashboard loads within acceptable UI time

### 8.2 Reliability
- High system uptime
- Escalation logic must not fail silently
- Alert system must have redundancy

### 8.3 Scalability
- Support multiple institutions
- Peer layer reduces counselor overload
- Backend scalable independently of AI calls

### 8.4 Compliance
- Consent-based data collection
- Minimal data storage
- Strict role-based visibility
- No exposure of raw personal content in analytics

---

## 9. Success Criteria

MindEase is considered successful if:

- Students seek help earlier
- Moderate cases handled by peers effectively
- Critical cases escalated immediately
- Counselors receive contextual insights
- Institutions gain meaningful anonymized analytics
