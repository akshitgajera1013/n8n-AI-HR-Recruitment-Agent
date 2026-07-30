# 🤖 n8n AI HR Recruitment Agent

> An end-to-end AI-powered recruitment automation workflow built with **n8n**, **OpenAI GPT-4o**, **Google Sheets**, and **Gmail**. This system automatically screens resumes, shortlists qualified candidates, schedules interviews, updates the recruitment database, and sends interview invitations without any manual intervention.

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  <img src="https://img.shields.io/badge/AI-HR%20Automation-blue?style=for-the-badge"/>
</p>

---


#UI
![Output](images/1.png)

![Output](images/2.png)

![Output](images/3.png)



# 📌 Overview

Hiring teams spend a significant amount of time manually reviewing resumes, verifying candidate eligibility, scheduling interviews, maintaining recruitment databases, and sending emails.

This project automates the entire workflow using AI.

The workflow intelligently analyzes resumes using GPT-4o, evaluates candidates against predefined hiring criteria, automatically books the next available interview slot, updates Google Sheets, and sends interview invitations via Gmail.

The complete process is fully automated using n8n.

---

# 🚀 Features

✅ Resume Upload Form

✅ PDF Resume Parsing

✅ AI Candidate Screening

✅ Automated Candidate Shortlisting

✅ Interview Slot Allocation

✅ Google Sheets Integration

✅ Automatic Database Update

✅ Slot Availability Management

✅ Gmail Interview Invitation

✅ No Manual HR Work Required

---

# 🏗 Workflow Architecture

```text
Candidate
    │
    ▼
Application Form
    │
    ▼
Upload Resume (PDF)
    │
    ▼
Extract Resume Text
    │
    ▼
GPT-4o Resume Analysis
    │
    ▼
Qualified?
   ├──────────────┐
   │              │
  No             Yes
   │              │
 Reject        AI HR Agent
                  │
                  ▼
         Read Available Slots
                  │
                  ▼
      Select First Available Slot
                  │
                  ▼
     Update Candidate Database
                  │
                  ▼
       Mark Slot as Booked
                  │
                  ▼
     Send Interview Invitation
```

---

# ⚙️ Tech Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow Automation |
| OpenAI GPT-4o | Resume Analysis |
| Google Sheets | Candidate Database |
| Gmail | Email Notifications |
| PDF Extractor | Resume Parsing |
| AI Agent | Interview Scheduling |

---

# 🧠 AI Screening Logic

The AI evaluates each resume against company hiring requirements.

Current hiring conditions:

- Position: Meta Ads Expert
- Minimum 3 Years Experience
- Experience with Sales Ads
- Experience with Lead Ads
- Managed more than ₹1 Crore Lifetime Ad Spend

If every condition is satisfied:

```
YES
```

Otherwise:

```
NO
```

---

# 📂 Google Sheets

## Candidate Database

Stores:

- Name
- Contact Number
- Email
- Experience
- Interview Date
- Interview Slot

---

## Interview Slot Sheet

Maintains available interview slots.

Example:

| Date | 10:00 AM | 11:00 AM | 12:00 PM | 1:00 PM |
|-------|-----------|-----------|-----------|----------|
| 1 August | Booked | Empty | Empty | Empty |
| 2 August | Empty | Empty | Empty | Empty |

The AI automatically selects the first available empty slot.

---

# 📧 Automatic Email

Once an interview slot is booked, the candidate automatically receives an email containing:

- Interview Date
- Interview Time
- Google Meet Link
- Position Name
- Candidate Name

No HR intervention required.

---

# 🤖 AI Agent Responsibilities

The AI Agent performs the following tasks:

- Read resume
- Analyze candidate profile
- Check eligibility
- Search interview availability
- Book interview slot
- Update HR database
- Mark slot as booked
- Send interview invitation

---

# 📸 Workflow

```
Application Form

↓

Resume Upload

↓

PDF Extraction

↓

GPT-4o Analysis

↓

Candidate Screening

↓

AI Agent

↓

Read Slots

↓

Book Slot

↓

Update Database

↓

Update Availability

↓

Send Email
```

---

# 📁 Project Structure

```
n8n-AI-HR-Recruitment-Agent

│
├── workflow/
│     HR Management.json
│
├── assets/
│     workflow.png
│     candidate-sheet.png
│     slot-sheet.png
│
├── README.md
│
└── LICENSE
```

---

# 🔧 Setup

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/n8n-AI-HR-Recruitment-Agent.git
```

---

## 2. Import Workflow

Open n8n

Import

```
HR Management.json
```

---

## 3. Configure Credentials

Connect:

- OpenAI API
- Google Sheets
- Gmail

---

## 4. Update Spreadsheet IDs

Replace:

- Candidate Database Sheet
- Interview Slot Sheet

with your own Google Sheet IDs.

---

## 5. Activate Workflow

Click

```
Active
```

The workflow is now ready.

---

# 💡 Example

Candidate uploads:

```
Resume.pdf
```

↓

AI detects

```
Experience: 5 Years

Meta Ads

Sales Ads

Lead Ads

₹3 Crore Ad Spend
```

↓

AI Decision

```
Qualified
```

↓

Interview Slot

```
1 August

10:00 AM
```

↓

Database Updated

↓

Email Sent

Entire process completed automatically.

---

# 🎯 Future Improvements

- Multi-position hiring
- ATS Integration
- Resume Ranking
- Candidate Scoring
- AI Interview Questions
- Calendar Integration
- Slack Notifications
- WhatsApp Notifications
- Dashboard Analytics
- Recruiter Portal
- Candidate Portal

---

# 📈 Use Cases

- HR Teams
- Recruitment Agencies
- Startups
- Enterprises
- Recruitment Consultants
- AI Automation Services

---

# ⭐ Why This Project?

This project demonstrates production-ready AI workflow automation by integrating Large Language Models with real-world HR operations.

It showcases:

- AI Agents
- Workflow Automation
- Prompt Engineering
- Resume Parsing
- LLM Decision Making
- Google Workspace Integration
- Business Process Automation
- AI-powered Recruitment

---

# 👨‍💻 Author

**Akshit Gajera**

Computer Engineering Student

AI • Data Science • Machine Learning • Generative AI • AI Automation

GitHub:
https://github.com/akshitgajera1013

LinkedIn:
(Add your LinkedIn URL)

---

# 📜 License

This project is licensed under the MIT License.

---

## ⭐ If you found this project useful, don't forget to star the repository!
