# Software Knowledge Collection, Summarization, and Browsing System — Requirements Definition

---

## 1. Background & Purpose

### 1.1 Background

- Software-related information is vast, fragmented, and not organized for decision-making
- Assuming humans will read everything is reaching its limit
- A “knowledge transformation pipeline” built around AI (LLM) is needed

### 1.2 Purpose

- **Automatically collect** software-related information
- Convert it into **structured knowledge suitable for decision-making**
- Make it **browsable and reusable as a website**

---

## 2. System Overview

### 2.1 Logical Architecture

```
Information Sources
	↓
Automated Collection (Collector)
	↓
Summarization & Normalization (LLM)
	↓
Knowledge Store (DB)
	↓
Web Browsing UI
```

---

## 3. Scope Definition

### 3.1 In Scope

- Collecting information from RSS / APIs / Web
- Summarization and structuring via LLM
- Web-based list and detail views
- Organization by categories and tags

### 3.2 Out of Scope

- Comment functionality
- User-generated content
- SNS integration and sharing
- Billing and authentication (initial phase)

---

## 4. User Definition

### 4.1 Target Users

- Software engineers
- People making technical selection and design decisions

### 4.2 Usage Goals

- Grasp new technologies and design philosophies
- Quickly understand why they matter
- Re-search and reuse later

---

## 5. Functional Requirements

### 5.1 Information Collection

#### Sources

- RSS (official blogs, Zenn, Qiita, etc.)
- GitHub API (Releases / Discussions)
- Hacker News API
- Manually registered URLs

#### Requirements

- Periodic execution (cron)
- Incremental (delta) retrieval
- De-duplication
- Retry on fetch failure

---

### 5.2 Summarization & Normalization

#### Requirements

- Use LLM for summarization
- Convert all data into a **fixed format**
- Noise removal (ads and unrelated sections)
- Automatic category classification

#### Required Output Format

```json
{
  "title": "",
  "source": "",
  "categories": [],
  "summary": "",
  "keyInsights": [],
  "whyItMatters": "",
  "originalUrl": ""
}
```

---

### 5.3 Knowledge Management

- Store in DB
- Manage by category
- Public/private flag (future extension)

---

### 5.4 Web Browsing

#### List View

- Newest first
- By category
- By importance (future)

#### Detail View

- Summary
- Key Insights
- Why it matters
- Link to original

---

## 6. Non-Functional Requirements

### 6.1 Performance

- List display: within 2 seconds
- Summarization: asynchronous (non-blocking UI)

### 6.2 Availability

- Web remains available even if batch jobs fail
- Exclude only the affected articles when data is missing

### 6.3 Maintainability

- Loose coupling across layers
- Separate Collector / Summarizer / Viewer

---

## 7. Technical Assumptions

### 7.1 Backend

- Node.js or Python
- LLM API (OpenAI, etc.)

### 7.2 Database

- PostgreSQL (assume Supabase)

### 7.3 Web

- Next.js
- ISR support

---

## 8. Data Requirements (Logical)

### 8.1 Article

- id
- title
- summary
- key_insights
- why_it_matters
- source
- original_url
- published_at
- created_at

### 8.2 Category

- id
- name

---

## 9. Operations

- Collection frequency: 1–4 times per day
- Summarize only after filtering
- Prioritize minimizing LLM cost

---

## 10. Risks & Issues

| Risk                         | Mitigation                 |
| ---------------------------- | -------------------------- |
| Variation in summary quality | Fixed and iterated prompts |
| Information overload         | Pre-filtering              |
| Rising LLM costs             | Limit summarization scope  |

---

## 11. Success Metrics (KPI)

- Reduced time to understand each article
- Re-search rate
- Number of saved articles

---

## 12. Future Extensions

- AI search (RAG)
- Importance scoring
- Personalized feeds
- GitHub Wiki integration
