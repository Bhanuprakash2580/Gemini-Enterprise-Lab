# 🤖 Google Gemini Enterprise — Hands-On Lab

> **Platform:** Google Cloud | **Lab:** Introduction to Gemini Enterprise  
> **Completed:** March 20, 2026

---

## 📌 Overview

This project documents my completion of the **Introduction to Gemini Enterprise** hands-on lab on Google Cloud. In this lab, I deployed a production-style AI-powered enterprise application for **Cymbal Foods**, a simulated food manufacturing and distribution company, connecting it to multiple real data sources and exploring AI agents for enterprise knowledge management.

---

## 🎯 What I Built

| Component | Description |
|-----------|-------------|
| **Gemini Enterprise App** | Deployed and configured `Cymbal Foods - Gemini Enterprise` on Google Cloud |
| **Google Drive Data Store** | Connected Drive with CSV files, images, and marketing data |
| **Cloud Storage Data Store** | Indexed 10+ enterprise documents (inventory, CRM, supplier, logistics, etc.) |
| **Google Calendar Data Store** | Integrated calendar to enable meeting-aware AI queries |
| **Multi-Agent Ideation** | Generated Gen-Z marketing campaign ideas using a team of AI agents |
| **Deep Research Agent** | Produced a multi-page marketing strategy research report |
| **NotebookLM Analysis** | Performed focused document analysis with grounded AI responses + audio overview |

---

## 🏗️ Architecture

```
Cymbal Foods - Gemini Enterprise App
│
├── Connected Data Stores
│   ├── Google Drive        (CSV files, PNG charts)
│   ├── Cloud Storage       (10 enterprise .txt documents)
│   └── Google Calendar     (Meeting schedules)
│
├── AI Agents
│   ├── General Assistant   (Search, summarize, multimodal queries)
│   ├── Deep Research       (Web-grounded multi-page reports)
│   ├── Idea Generation     (Multi-agent ideation sessions)
│   └── NotebookLM          (Document-grounded focused analysis)
```

---

## 📸 Screenshots

### 1. Gemini Enterprise Welcome Page
The main dashboard after deploying the Cymbal Foods Gemini Enterprise application.

<img width="2560" height="1528" alt="Welcome page Google Enterprise" src="https://github.com/user-attachments/assets/29469453-8f8f-4543-983b-4bbc989f94cc" />

---

### 2. Gemini Enterprise Home (Chat Interface)
The live app interface with chat, agents, and data search capabilities.

<img width="2560" height="1528" alt="Goolge Enterprise Home Page" src="https://github.com/user-attachments/assets/f9751a41-c89f-499b-93e2-6672e2373b4d" />

---

### 3. Creating Data Stores — Source Selection
Selecting from Workspace and Cloud sources (Drive, Calendar, Cloud Storage, BigQuery, etc.).

<img width="2560" height="1528" alt="Adding Data Store" src="https://github.com/user-attachments/assets/5ca71351-b3d4-42c3-bda1-5b984d43553e" />![Uploading Adding Data Store.png…]()

---

### 4. Connected Data Stores — Active
All three data stores (Cloud Storage, Google Calendar, Google Drive) connected and active.

<img width="2560" height="1528" alt="Added Data store img" src="https://github.com/user-attachments/assets/98b139d2-5924-40dc-8213-833b99f433e9" />

---

### 5. Cloud Storage Data Indexing
10 enterprise documents successfully indexed from Cloud Storage (inventory, CRM, supplier, logistics, ERP, and more).

<img width="2560" height="1528" alt="Data Indexing img" src="https://github.com/user-attachments/assets/f06a4ae5-313e-4e1c-9da4-2b4cc5f39861" />

---

### 6. Google Drive — Uploaded Files
Marketing data, sales data, customer feedback CSV, and pie chart image uploaded to Drive as data sources.

<img width="2560" height="1528" alt="Goolge Drive Uplaoded Files page" src="https://github.com/user-attachments/assets/0ff00226-6431-46b7-936f-2fac218913b7" />

---

### 7. Google Calendar Integration
Calendar connected showing Cymbal Foods Marketing Strategy Meeting events fed into the AI assistant.

<img width="2560" height="1528" alt="Goolge Calendar Create page" src="https://github.com/user-attachments/assets/c826e90e-1a00-4b43-bdf7-e2eb328ffa2b" />

---

### 8. AI Agent — Marketing Data Query
Gemini Enterprise querying the MARKETING_data.csv from Google Drive and returning structured campaign data.

<img width="2560" height="1528" alt="Marketing data Analyse image" src="https://github.com/user-attachments/assets/824bf060-8660-4c61-8a69-440978f65f42" />

---

### 9. AI Agent — Customer Sentiment Pie Chart Analysis
Multimodal analysis of the customer sentiment pie chart image — Gemini reads and summarizes visual data.

<img width="2560" height="1528" alt="Pie Chat Customer sentiment png data Analyse image" src="https://github.com/user-attachments/assets/503d81e5-2335-49e1-88da-3bb1e4729309" />

---

### 10. AI Agent — Meeting Prep from Calendar
The assistant retrieved today's calendar events and suggested prep materials for the Cymbal Foods Marketing Strategy Meeting.

<img width="2560" height="1528" alt="Market Strategy meeting Image" src="https://github.com/user-attachments/assets/8e8cfe47-cba4-4d7e-a797-c5cab895e816" />

---

### 11. Available Agents Gallery
Three Google-built agents available: Deep Research, Idea Generation, and NotebookLM.

<img width="2560" height="1528" alt="Google Enterprise Agents img" src="https://github.com/user-attachments/assets/8b643382-f6a1-442c-a609-a5b6b6d5cc95" />

---

### 12. Idea Generation — Multi-Agent Session
Creating a multi-agent ideation session for a Gen-Z marketing campaign with structured planning, idea generation, and evaluation phases.

<img width="2560" height="1528" alt="Idea Generation" src="https://github.com/user-attachments/assets/bbda529e-c826-4e52-93fb-8b4512d6701d" />


---

### 13. Idea Generation — Final Output
AI agents produced detailed marketing campaign concepts including "AuraFlow: Echoes of Self & Sound" — a comprehensive Gen-Z campaign strategy.

<img width="2560" height="1528" alt="Final Generator Idea" src="https://github.com/user-attachments/assets/cb42f746-a4fd-4181-bc3d-34c1376f3ffd" />

---

### 14. Deep Research — Final Report (Part 1)
The Deep Research agent generated a multi-page "Modern Food Marketer's Playbook" with research details and actionable strategies.

<img width="2560" height="1528" alt="Deep Research Done first img" src="https://github.com/user-attachments/assets/d16aa1b9-602a-4c29-a70e-9e467c5aa883" />

---

### 15. Deep Research — Report with Audio Summary (Part 2)
Completed report with an audio summary player — the agent browsed multiple web sources and synthesized findings.

<img width="2560" height="1528" alt="Deep Research Done 2 Img" src="https://github.com/user-attachments/assets/b297710f-45ec-46ef-81b8-2e744b198af7" />

---

### 16. NotebookLM — Add Sources Interface
NotebookLM notebook creation interface for uploading focused document sources for grounded AI analysis.

<img width="2560" height="1528" alt="Notebook LLM Img" src="https://github.com/user-attachments/assets/1a20e579-92ea-49fd-8b71-6b075e369bf8" />

---

### 17. NotebookLM — Grounded Document Analysis
NotebookLM analyzing customer feedback, sales data, and marketing data — identifying top positive aspects with citations from source documents.

<img width="2560" height="1528" alt="Notebook LLM Search Agent working img" src="https://github.com/user-attachments/assets/0d3854b3-d9e4-415c-8752-4a64023fe48d" />

---

## 🧠 Key Skills Demonstrated

- **Google Cloud Console** — Configuring enterprise AI applications
- **Data Store Integration** — Connecting Drive, Cloud Storage, and Calendar as AI data sources
- **Multimodal AI Queries** — Prompting AI with both text and image data
- **AI Agent Orchestration** — Using Deep Research, Idea Generation, and NotebookLM agents
- **Enterprise Knowledge Management** — Surfacing insights from fragmented data sources
- **NotebookLM** — Focused, citation-grounded document analysis and audio overview generation

---

## 🔧 Technologies Used

`Google Cloud` `Gemini Enterprise` `NotebookLM` `Google Drive API` `Cloud Storage` `Google Calendar API` `Vertex AI` `Google Workspace`

---

## 📄 Lab Details

- **Lab Name:** Introduction to Gemini Enterprise (GSP1320)
- **Platform:** Google Cloud Skills Boost (Qwiklabs)
- **Duration:** 1 hour 5 minutes
- **Level:** Intermediate

---

*Part of my Google Cloud AI learning journey.*
