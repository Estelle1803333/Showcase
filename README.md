# AI Recruitment Agent · Workflow Showcase (Lark Base Edition)

English | [简体中文](./README.zh-CN.md)

> **Workflow Showcase & Peer Exchange**: This public repository documents the end-to-end HR workflow design, engineering guardrails, and sample outputs behind **AI Recruitment Agent** built from real-world recruiting operations. Core source code remains private; this repo is meant for sharing design ideas and exchanging notes with fellow recruiters and HR builders.

---

## Why Build This Workflow?

Commercial multi-channel ATS platforms are widely available today, yet they usually require recurring per-seat annual subscriptions. This workflow is built specifically for **SMBs and lean teams that do not subscribe to a commercial ATS** and instead run hiring on **Lark / Feishu Bitable**, paying **only for actual AI token usage (pay-as-you-go)** while solving three everyday bottlenecks:

- **JD vs. screening drift**: Raw hiring briefs are fragmented, generic AI-written JDs sound robotic, and external Job Posts often drift away from the screening criteria shared with interviewing colleagues.
- **Inbox & portal sprawl**: Inbound CVs arrive across multiple mailboxes and portals with duplicates, making manual PDF triage slow.
- **Low-signal talent pools**: Once resumes land in a spreadsheet, recruiters still have to open files one by one instead of spotting high-potential candidates at a glance.

---

## Designed Around the Real 3-Stage HR Recruiting Flow

Real hiring follows a clear three-stage loop: **drafting sharp JDs & hiring bars → wiring inbound CV channels into a clean ATS → spotting high-potential profiles inside your Talent Pool for targeted outreach and interviews**.

```text
  [Stage 1: Define Role & Write JD]
  Hiring brief + benchmark market JDs
  ├── Apply company Word template to generate clean, zero-dash bilingual JP (.docx)
  └── Produce 4-part Screening Rules synced to Lark Index tables
              │
              ▼
  [Stage 2: Connect CV Channels & Auto-Screen into ATS]
  HKSTP / Microsoft 365 / Generic IMAP / Local Folder  (+ GitHub Actions Cron)
  ├── Pass   → Deduplicate & write to Lark department table + CV + structured summary
  └── Reject → Keep Lark tables clean; local audit log only + mark source Read
              │
              ▼
  [Stage 3: Scan Talent Pool & Prioritize High-Potential Outreach]
  Browse structured candidate profiles, Fast-Track tags, and strengths in Lark Bitable
  → Pinpoint top talent fast, personalize outreach with verified highlights,
    and hand risk checkpoints directly to interviewers
```

---

## Stage 1: Craft Sharp Bilingual JDs & Screening Rules

Before opening a role, align the **external Job Post** with the **`Screening Rules` shared with colleagues involved in recruiting and interviews**, so your published JD and actual screening bar never conflict.

1. **De-AI-ified Bilingual Job Post Drafting & Hard Lint**
   - Applies your company's custom Word style template (`fonts`, margins, headers/footers) across 6 core sections: *Company / Team Introduction*, *Position Overview*, *Responsibilities*, *Qualifications*, *Compensation*, and *Application Track*.
   - Code-enforced `draft-jd` pipeline: accepts 1 to 3 comparable market benchmark JDs to borrow authentic industry phrasing and elevate JD professionalism; enforces a **strict zero-dash lint** (`—`, `——`, `--`) at render time; writes natural, professional Chinese while avoiding literal English translationese and phrasing unnatural to native Chinese readers.
   - Automatically adapts Full-time JDs into Intern-ready JPs (scoped responsibilities, student qualifications, attendance & mentorship terms).
2. **Unified 4-Part `Screening Rules`**
   - Generates structured `[Hard Gates]`, `[Fast-Track]`, `[Strong Plus]`, and `[Red Flags]` rules alongside every JD.
   - Per-role rules override generic defaults, keeping recruiters and interviewers aligned on one shared screening bar.

---

## Stage 2: Connect CV Channels & Automate Screening

1. **Multi-Channel Inbound Sync + Pay-As-You-Go Cloud Scheduling**
   - Integrates **HKSTP Talent Pool** (with session keepalive), **Microsoft 365 Graph**, **generic IMAP mailboxes**, and local CV folders, without needing a paid commercial ATS subscription.
   - Runs automatically via **GitHub Actions** even when your laptop is off, paying only for LLM token consumption and publishing a clean Markdown summary per batch.
2. **Production Safety Guardrails**
   - **Preview-only by default (Dry-Run)**: Provides preview output only without modifying Lark tables or mailbox read status; database updates run only when write mode is explicitly enabled.
   - **Pass-Only ATS writes**: Keeps department tables high-signal and clutter-free.
   - **No overwrite of interview history**: Reads existing notes first and prepends new screening remarks while preserving all prior interviewer feedback.
   - **No auto-rejection emails** and **cross-table email/name deduplication**.

---

## Stage 3: Spot High-Potential Talent in Your Talent Pool for Outreach

Instead of opening dozens of PDFs one by one, recruiters work from structured profiles already organized by department:

- **At-a-Glance Candidate Briefs**: Every Pass record opens with a standardized summary (headline score & verdict plus a one-line match summary, education & core track record, strengths, risks to verify, and location/availability).
- **Fast High-Potential Discovery**: Filter directly in Lark Bitable by department, score, Fast-Track tags, or natural-language lookup (e.g., recent JD matches, candidate status lookup, weekly screening digest) to surface top profiles immediately.
- **Targeted Outreach & Sharper Interviews**: Turn verified strengths into personalized outreach hooks and turn flagged risks into ready-to-use first-round interview questions.

### Sample Candidate Brief (100% Fictional Profile)

```text
[2026-12-30 | AI Screening | Score 82 | Pass · Recommended]
One-Line Verdict: MSc CS candidate at HKU (BEng Software Engineering, Tsinghua University) with high-concurrency Python/Go backend internship and Kubernetes delivery experience; meets HK/SZ onsite attendance requirements.

[Profile Snapshot]
- Education: MSc in Computer Science, The University of Hong Kong (in progress) / BEng in Software Engineering, Tsinghua University
- Track Record: Backend Engineering Intern at Example Cloud Tech; built FastAPI/Go async scheduling services and Redis/Kafka caching optimizations, reducing API P95 latency by 35%.

[Key Highlights]
- Strong Stack Fit: Production hands-on experience with Python, Go, MySQL, Redis, Kafka, Docker, and Kubernetes.
- Availability & Location: Based in Hong Kong, available immediately, 4 days/week onsite for 6 months.

[Verification / Risk Checkpoints]
- Probe actual concurrency scale and individual ownership in the distributed inference gateway project during the first technical round.

[Next Step]
- Recommend scheduling a first-round interview for Backend Engineer Intern; resume attached automatically to the CV column.
```

---

## Roadmap & Screenshots

- **Upcoming ATS Adapter**: Currently built for **Lark / Feishu Bitable**, with configuration reserved for a future **Notion Database** backend.
- **Screenshots**: Reserved in [`assets/`](./assets/) for sanitized screenshots of Lark Talent Pool views, GitHub Actions run summaries, and bilingual `.docx` Job Posts.

---

## Connect & Exchange Notes

Always happy to connect with fellow recruiters, hiring managers, and builders exploring **AI + Recruiting** workflows and lean Lark-based hiring setups:

- **Email**: [q1371928568@gmail.com](mailto:q1371928568@gmail.com)
- **LinkedIn**: [Siwei Zheng](https://www.linkedin.com/in/siwei-zheng-5049101ab/)
- **WeChat**: `estelleeq`

---

## Copyright

[All Rights Reserved](./LICENSE). This repository is shared for workflow showcase and peer exchange purposes only.
