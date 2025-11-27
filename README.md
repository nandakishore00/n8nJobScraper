# n8n Job Scraper – Automated Job Tracker (Apify + Google Sheets)

This project is a **job-scraping automation** built with **n8n**, running in **Docker**, and integrated with:

- **Apify LinkedIn Jobs Scraper** – to fetch fresh job postings  
- **Google Sheets** – to store and update a Job Tracker sheet  
- **Custom n8n code** – to clean, deduplicate, and format data (with clickable job links)

The whole thing is packaged so that you can:

1. Clone this repo  
2. Set a few environment variables  
3. Run `docker-compose up -d`  
4. Open n8n, import the workflow JSON, and start scraping jobs into your Google Sheet

> ⚠️ **Security-first design**  
> – No API keys or tokens are committed to Git.  
> – Secrets live in `.env` or n8n credentials.  
> – The `n8n_data` folder (database, OAuth tokens, logs) is git-ignored.

---
<img width="1512" height="549" alt="image" src="https://github.com/user-attachments/assets/b6a1c008-50ba-4c4d-8b02-e0bf2bc131ee" />

# 1. Tech Stack

- **n8n** (workflow automation engine)
- **Docker + Docker Compose**
- **Apify** (LinkedIn Jobs Scraper actor)
- **Google Sheets API** (via n8n Google Sheets node)
- **JavaScript** (Code node inside n8n)
- **Git / GitHub** for version control

---

# 2. Repository Structure

```text
n8nJobScraper/
├── docker-compose.yml        # Docker setup for n8n
├── .env                      # Local environment variables (NOT committed)
├── .gitignore                # Ignores n8n_data, .env, sqlite, etc.
└── WORKFLOWS/
    └── AI Automated job Scraper.json   # Exported n8n workflow
```
The actual runtime data (workflows DB, credentials, logs, OAuth tokens) lives in n8n_data/, which is ignored by Git and never pushed to GitHub.

# 3. Prerequisites
## 3.1. Software
Docker Desktop

Download and install: https://www.docker.com/products/docker-desktop

During installation, enable WSL2 backend (recommended).

Git for Windows

Download: https://git-scm.com/download/win

Ensure git is available in Command Prompt / PowerShell.

(Optional) GitHub CLI (gh) if you want to create repos from the terminal

https://github.com/cli/cli

## 3.3. Accounts & APIs
GitHub account – to host this repo

Google account – for Google Sheets

Apify account – to use the LinkedIn Jobs Scraper actor
# 4. Cloning the Repository
From Command Prompt or PowerShell:
```
cd "C:\Users\<YOUR_WINDOWS_USERNAME>\Downloads"
git clone https://github.com/<your-username>/n8nJobScraper.git
cd n8nJobScraper
(Replace <your-username> with your GitHub username.)
```
# 5. Environment Variables & Secrets
All sensitive values go into a local .env file, which is ignored by Git.

At the root of the project (n8nJobScraper/), create .env:

## Basic auth for n8n UI
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin              # change to your username
N8N_BASIC_AUTH_PASSWORD=strongpassword # change to a strong password

## (Optional) Host / port overrides
N8N_HOST=localhost
N8N_PORT=5678

## (Optional) Apify token for use inside n8n via env
APIFY_API_TOKEN=apify_api_xxxxxxxxxxxxxxxxxxxxxxxxx
⚠️ Never commit .env or paste real tokens into code / JSON. That’s exactly what GitHub secret scanning protects against.



# 6. Apify Setup (LinkedIn Job Scraper)
## 6.1. Select your Apify Actor 
Go to https://console.apify.com

Select apify actor accordingly  → API Endpoints → Choose the run async+ datasets

Copy the API token

Put it in your local .env (optional) or keep it ready for n8n credentials.

Example in .env:

APIFY_API_TOKEN=apify_api_xxxxxxxxxxxxxxxxxxxxx
If you ever accidentally commit a token, revoke it immediately in Apify and generate a new one. 

# 7. Google Sheets Setup
## 7.1. Create the Job Tracker Sheet
Go to https://sheets.google.com

Create a new sheet, for example: Job_Tracker

In the first row, create these columns:

Title	Company	Location	ScrapedAt	Experience

(The workflow will fill these.)

Copy the Spreadsheet ID from the URL:

https://docs.google.com/spreadsheets/d/<SPREADSHEET_ID>/edit#gid=0

## 7.2. Create Google Sheets Credentials in n8n
In n8n UI, go to Credentials.

Add new → Google Sheets OAuth2 API.

Follow the OAuth flow to authorize n8n with your Google account.

Name the credential something like “Google Sheets account”.

In the Google Sheets node in the workflow, select this credential.

n8n handles the OAuth token refresh and securely stores the tokens in n8n_data/database.sqlite.

# 8. Importing the Workflow into n8n
## 8.1. Import JSON
In n8n UI, click Workflows → Import from file.

Select: WORKFLOWS/AI Automated job Scraper.json

n8n will create a workflow with the same name.

## 8.2. Workflow Overview
The workflow contains these main nodes:

Manual Trigger

Node: When clicking 'Execute workflow'

Purpose: Allow you to manually run the workflow from n8n.

LinkedinJobScraper (HTTP Request)

Calls the Apify LinkedIn Jobs Scraper actor endpoint:
https://api.apify.com/v2/acts/valig~linkedin-jobs-scraper/run-sync-get-dataset-items?...

Method: POST

JSON body (example):

json
Copy code
{
  "datePosted": "r86400",
  "experienceLevel": ["2", "3"],
  "limit": 25,
  "location": "United states",
  "title": "software developer"
}
You will replace the token in the URL with a placeholder (no real token in Git) and set the actual token via credentials or env when running locally.

Filters & Clean Jobs (Code Node)

JavaScript that:

Cleans strings (trim)

Deduplicates jobs by title

Builds a Google Sheets HYPERLINK formula so the title becomes a clickable link in the sheet.

Core logic (simplified):
```
const clean = (v) => (v ? String(v).trim() : "");

const cleanedJobs = [];
const seen = new Set();

for (const item of $input.all()) {
  const j = item.json;
  const originalTitle = clean(j.title);

  if (seen.has(originalTitle)) continue;
  seen.add(originalTitle);

  const clickableTitle = `=HYPERLINK("${j.url}","${originalTitle}")`;

  cleanedJobs.push({
    json: {
      title: clickableTitle,
      company: clean(j.companyName),
      location: clean(j.location),
      scrapedAt: j.dateScraped || new Date().toISOString(),
      experience: clean(j.experienceLevel),
    },
  });
}

return cleanedJobs;
```
Append or update row in sheet1 (Google Sheets Node)

Operation: appendOrUpdate

Uses your Google Sheets OAuth2 credentials.

Targets your Job Tracker spreadsheet.

Writes each job as a row:

Title → clickable HYPERLINK formula

Company

Location

ScrapedAt

Experience

Uses Title as the matching column for appendOrUpdate, so:

If a job with same title already exists → it updates the row

Otherwise → appends as a new row

# 9. Connecting Credentials in the Imported Workflow
After importing, some nodes will show red because credentials need to be linked.

## 9.1. Google Sheets Credential
Open Append or update row in sheet1.

Under Credentials, pick your Google Sheets OAuth2 credential.

If the document / sheet selection is broken after import:

Re-select the Spreadsheet (Job_Tracker).

Re-select the Sheet (e.g., Sheet1).

Ensure the column mappings match:

Title

Company

Location

ScrapedAt

Experience

# 10. Running the Workflow
## 10.1. Manual Run
Open the workflow in n8n.

Click Execute Workflow.

The nodes will run in sequence:

Manual Trigger → LinkedinJobScraper → Filters & Clean Jobs → Google Sheets

Check your Google Sheet – you should see rows like:

Title (clickable)	Company	Location	ScrapedAt	Experience
HYPERLINK("job-url","Job Name")	XYZ Inc	Remote (US)	2025-11-26T16:30:00.000Z	Mid-Senior

## 10.2. Add a Schedule (Optional)
You can make this run automatically, e.g. every morning:

Add a Cron node instead of Manual Trigger (or alongside).

Configure it for e.g. every day at 8:00 AM.

Connect Cron → ApifyHeaderToken.

Activate the workflow (toggle Active on the top right).

# 11. Security & Git Hygiene
You already hit a few GitHub secret-scanning protections, so here’s a recap of best practices (and what this repo now follows):

✅ Never commit:

API tokens (Apify, Google, etc.)

.env files

n8n_data/ folder

database.sqlite or any .sqlite files

Use .gitignore (already included):
```
gitignore
Copy code
n8n_data/
data/
binaryData/
files/
nodes/
config/
ssh/
tmp/

*.sqlite
*.db
*.sqlite-wal
*.sqlite-shm

.env
.env.*
*.log
*.journal
```
docker-data/
If a secret is ever committed:

Revoke/rotate it at the provider (Apify, Google, etc.)

Remove it from files

If needed, delete .git and re-init the repo before pushing again

# 12. Customization
You can easily tweak the workflow to match your job search:

Change search filters in LinkedinJobScraper:

location → e.g., "United States", "Remote", "New York"

title → "software engineer", "backend developer", etc.

experienceLevel → filter for junior / mid / senior

limit → number of jobs per run

Modify columns / sheet structure:

Add salary, job type, etc.

Update the Code node to output extra fields

Update the Google Sheets node to map new columns

Add notifications:

After Google Sheets node, add:

Email node (SMTP)

Telegram node

Slack node
to notify you when new jobs are added.

Happy automating ✨
This project gives you a solid base for a production-style, secret-safe n8n automation that scrapes jobs via Apify and stores them in Google Sheets.

Note: Will add future updates and readme accordingly. 



