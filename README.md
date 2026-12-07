# n8n AI Automation Agents

Automated n8n AI workflows designed for intelligent reminder & follow-up drafting, inbox management, and scheduling automation using **Google Sheets**, **Google Gemini**, **Gmail**, and **Calendly**.

---

## Featured Workflow: Reminder & Follow-Up Automation Agent

### Overview
This workflow automatically reads scheduled reminders and follow-up tasks from a Google Sheet, filters active records, generates context-aware email drafts via a **Google Gemini AI Agent**, and saves them directly in **Gmail Drafts** for review.

### Workflow Architecture
1. **Schedule Trigger** – Runs automatically on a predefined schedule.
2. **Set Host Context** – Injects host timezone (`Asia/Dhaka`), working hours (`09:00 AM – 06:00 PM`), and booking link details.
3. **Google Sheets (`Get Row(s)`)** – Fetches recipient records and follow-up metadata.
4. **Filter Active Rows** – Processes only rows where `status` is set to `Active`.
5. **Reminder & Follow-Up Agent (Google Gemini Chat Model)** – Converts recipient timezones to `Asia/Dhaka` working hours, adapts tone based on `followupType` (`Reminder`, `No-Reply Follow-Up`, `Post-Meeting Follow-Up`), and embeds a Calendly scheduling option.
6. **Gmail (`Create a draft`)** – Creates ready-to-send personalized drafts in Gmail.

### Repository Files
* `Reminder & Follow-Up Automation Agent.json` – Exported n8n workflow file ready to import.
* `sample_reminders_followups.csv` – Sample tracking sheet structure with dummy data.

### Quick Setup
1. Import `Reminder & Follow-Up Automation Agent.json` into your **n8n** instance.
2. Create a Google Sheet using `sample_reminders_followups.csv` as the template.
3. Connect your **Google Sheets**, **Google Gemini (PaLM/Vertex)**, and **Gmail** credentials in n8n.
4. Update the host context (timezone, working hours, Calendly link) and **Publish** the workflow.
---

## Workflow 2: Recurring Meetings Agent

### Overview
Automates recurring meeting reminders and scheduling follow-ups by reading meeting schedules from Google Sheets, applying host context (`Asia/Dhaka`, `09:00 AM – 06:00 PM`), generating tailored emails via **Google Gemini**, and saving drafts in **Gmail**.

### Workflow Architecture
1. **Schedule Trigger** – Runs automatically on a recurring schedule.
2. **Set Host Context** – Sets host timezone (`Asia/Dhaka`), working hours (`09:00 AM – 06:00 PM`), and scheduling context.
3. **Google Sheets (`Get row(s) in sheet`)** – Reads recurring meeting records and status.
4. **Recurring Meetings Agent (Google Gemini Chat Model)** – Handles timezone conversion, recurrence context, and personalized email generation.
5. **Gmail (`Create a draft`)** – Creates draft emails ready for review and sending.

### Files
* `Recurring Meetings Agent.json` – Exported n8n workflow file.
* `sample_recurring_meetings.csv` – Sample recurring meeting schedule template with dummy data.
---

## Workflow 3: Admin VA – Calendly Scheduling Agent

### Overview
Automatically monitors incoming emails via **Gmail Trigger**, applies Admin VA and host context (`Asia/Dhaka`, `09:00 AM – 06:00 PM`), coordinates meeting scheduling and Calendly booking responses through a **Google Gemini** AI agent, and saves reply drafts directly in **Gmail**.

### Workflow Architecture
1. **Gmail Trigger** – Listens for incoming emails requiring scheduling or meeting coordination.
2. **Set Admin Context** – Injects Admin VA rules, host timezone (`Asia/Dhaka`), working hours (`09:00 AM – 06:00 PM`), and Calendly scheduling details.
3. **Calendly Scheduling AI Agent (Google Gemini Chat Model)** – Analyzes the email context, handles timezone conversion and availability logic, and drafts an appropriate scheduling response.
4. **Gmail (`Create a draft`)** – Saves the generated scheduling reply as a draft in Gmail for review before sending.

### Files
* `Admin VA – Calendly Scheduling Agent.json` – Exported n8n workflow file ready to import.
---

## Workflow 4: AI Calendar Conflict Resolution Agent

### Overview
Automatically monitors incoming emails via **Gmail Trigger**, checks existing schedule availability through a **Google Calendar** tool (`Check_Calendar_Events`), identifies meeting conflicts using a **Google Gemini** AI agent, filters out non-meeting messages, and creates draft replies in **Gmail**.

### Workflow Architecture
1. **Gmail Trigger** – Listens for incoming emails with potential meeting or scheduling requests.
2. **Calendar Conflict AI Agent (Google Gemini Chat Model + Google Calendar Tool)** – Evaluates email details against existing calendar events (`Check_Calendar_Events`) to detect overlaps or scheduling conflicts and formulates a resolution response.
3. **Filter Non-Meetings** – Routes meeting-related items (`true`) forward while filtering out non-meeting messages (`false`).
4. **Gmail (`Create Reply Draft`)** – Creates a ready-to-review reply draft in Gmail for meeting scheduling or conflict resolution.

### Files
* `AI Calendar Conflict Resolution Agent.json` – Exported n8n workflow file ready to import.
---

## Workflow 5: Meeting Scheduling & Booking Agent

### Overview
Automatically monitors incoming emails via **Gmail Trigger**, applies host timezone and working-hour context (`Asia/Dhaka`, `09:00 AM – 06:00 PM`), converts timezones (`convert_timezone`), checks calendar availability (`get_calendar_events`), books meetings directly into Google Calendar (`book_calendar_event`), and creates reply drafts in **Gmail** (`create_gmail_draft`) using a **Google Gemini** AI agent.

### Workflow Architecture
1. **Gmail Trigger** – Listens for incoming emails with meeting booking or scheduling requests.
2. **Set Dhaka Time Context** – Sets host timezone (`Asia/Dhaka`) and working hours (`09:00 AM – 06:00 PM`).
3. **Time Zone AI Agent (Google Gemini Chat Model + Tools)** – Extracts meeting details, converts timezones via `convert_timezone`, checks schedule conflicts via `get_calendar_events`, books free slots via `book_calendar_event`, and prepares reply content via `create_gmail_draft`.
4. **Gmail (`create_gmail_draft`)** – Saves the scheduling confirmation or alternative time-slot proposal as a draft in Gmail.

### Files
* `Meeting Scheduling & Booking Agent.json` – Exported n8n workflow file ready to import.
