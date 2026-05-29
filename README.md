# Website Change Tracker — AI Monitoring System

## 🚀 Overview
This project is an automated website monitoring system built using n8n. It tracks changes on a target website (Hacker News) daily and alerts the user via email whenever new content is detected.

It helps users stay updated with real-time changes without manually checking websites.

---

## 🎯 Problem Statement
Websites like news platforms update frequently, making it difficult for users to track new content manually.

Challenges:
- Constant manual checking is inefficient
- Important updates can be missed
- No centralized tracking system
- No change detection mechanism

---

## ⚙️ Solution
This workflow automatically:

- Runs on a scheduled trigger every day at 7 AM
- Scrapes latest content from Hacker News
- Extracts article titles using HTML parsing
- Compares new data with previously stored data in Google Sheets
- Detects changes in website content
- Sends email alert if changes are found
- Updates Google Sheets with latest data

---

## 🧠 Workflow Architecture

Scheduled Trigger (7 AM) → HTTP Request → HTML Extract Node → Data Formatting (Set Node) → Google Sheets Lookup → IF Condition Check → Gmail Alert + Sheet Update

---

## 🔧 Tech Stack
- n8n (Automation Engine)
- Hacker News (https://news.ycombinator.com)
- HTTP Request Node
- HTML Extract Node
- JavaScript expressions
- Google Sheets API
- Gmail API
- Cron Scheduler

---

## 📦 Features
- Automated daily website monitoring
- HTML scraping and data extraction
- Change detection system
- Google Sheets-based state storage
- Email alert notifications
- Fully hands-free monitoring system

---

## 🧠 How It Works

### 1. Scheduled Trigger
The workflow runs every day at 7 AM using a cron-based trigger.

---

### 2. Data Fetching
An HTTP Request node performs a GET request to:

https://news.ycombinator.com

---

### 3. HTML Parsing
HTML Extract Node extracts article titles using:

- CSS Selector: `.titleline > a`
- Output: Text format titles only

---

### 4. Data Structuring
A Set node formats extracted data into structured fields for comparison.

---

### 5. Previous Data Retrieval
Google Sheets node fetches previously stored website data.

---

### 6. Change Detection (IF Node)

Condition:

- If current scraped data ≠ stored Google Sheets data
- Then trigger alert workflow

Logic:

```txt id="if01"
Current Data !== Previous Data

7. Alert System

If a change is detected:

Gmail node sends notification:
Subject: Website Updated
Message: New content detected on Hacker News
8. Data Update

Google Sheets is updated with:

Latest website data
Latest extracted content

📸 Demo
Example Scenario
Previous title: “New AI model released”
New title: “Startup raises $10M in funding”
Output

Email sent instantly:

“Website Updated — New content detected on Hacker News”

📈 Real-World Impact
Eliminates manual website monitoring
Detects updates instantly
Useful for news tracking, job boards, competitor monitoring
Can be extended to any website

🚀 How to Use
Import workflow JSON into n8n
Configure scheduled trigger (7 AM)
Set HTTP request to Hacker News URL
Configure HTML Extract selectors
Connect Google Sheets for data storage
Add Gmail credentials
Activate workflow


🔥 Possible Enhancements
Multi-site monitoring
AI summarization of changes
Slack/Telegram alerts
Keyword-based filtering
