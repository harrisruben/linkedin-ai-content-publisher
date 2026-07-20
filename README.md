# 🚀 LinkedIn AI Content Publisher for n8n

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-green?style=for-the-badge)
![LinkedIn](https://img.shields.io/badge/LinkedIn-API-0A66C2?style=for-the-badge&logo=linkedin)
![Google
Sheets](https://img.shields.io/badge/Google%20Sheets-CMS-34A853?style=for-the-badge&logo=googlesheets)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> An AI-powered **n8n workflow** that generates, reviews, enriches with
> images, and publishes high-quality LinkedIn posts using **Google
> Sheets**, **OpenAI GPT‑4.1**, **Gmail approval**, and **LinkedIn**.

------------------------------------------------------------------------

# ✨ Features

-   🤖 AI-generated LinkedIn content
-   📝 Google Sheets as a content CMS
-   📧 Email approval before publishing
-   🖼 AI-generated or user-provided images
-   🔗 Automatic image URL processing
-   ✅ Quality validation
-   🏢 Publish to LinkedIn organization pages
-   📊 Automatic status tracking
-   📅 Scheduled posting
-   ♻ Retry workflow for rejected posts
-   📈 Supports text-only and image posts

------------------------------------------------------------------------

# 🏗 Workflow Overview

``` text
Schedule Trigger
      │
      ▼
Google Sheets (Ready Posts)
      │
      ▼
Generate LinkedIn Post (GPT-4.1)
      │
      ▼
Quality Validation
      │
      ▼
HTML Email Formatting
      │
      ▼
Email Approval
 ┌────┴────┐
 │         │
 ▼         ▼
Reject   Approved
 │         │
 ▼         ▼
Update   Image Processing
Status       │
             ▼
      Generate / Download Image
             │
             ▼
     Publish to LinkedIn
             │
             ▼
 Update Google Sheet Status
```

------------------------------------------------------------------------

# ⚙ Tech Stack

  Component          Technology
  ------------------ ---------------------
  Automation         n8n
  AI                 OpenAI GPT-4.1 Mini
  Image Generation   GPT Image
  Spreadsheet        Google Sheets
  Email              Gmail
  Social             LinkedIn API
  HTTP               n8n HTTP Request
  JavaScript         n8n Code Nodes

------------------------------------------------------------------------

# 📂 Google Sheet Columns

  Column
  ------------------
  Topic/Subject
  Content Type
  Tone
  Target Audience
  Additional Notes
  Image Link
  Include Image?
  Status

Workflow states:

Ready → In Progress → Posted

Ready → In Progress → Rejected

------------------------------------------------------------------------

# 🔄 Workflow Stages

## 1. Schedule Trigger

Runs automatically on a schedule and checks for new content.

## 2. Content Retrieval

Fetches the first row marked **Ready** from Google Sheets.

## 3. AI Content Generation

Creates a professional LinkedIn post using GPT‑4.1 Mini with: - Hook -
Body - CTA - 10--12 hashtags - Structured output

## 4. Quality Validation

Checks: - Character limit - Hashtag count - Formatting

## 5. HTML Formatting

Converts the generated post into a clean email preview.

## 6. Human Approval

Nothing is published without approval.

## 7. Image Handling

Supports: - User image URLs - Direct download conversion - AI image
generation - Multiple image handling

## 8. LinkedIn Publishing

Publishes:

-   Text only posts
-   Image posts
-   Organization posts

## 9. Status Tracking

Automatically updates Google Sheets after every outcome.

------------------------------------------------------------------------

# 🔑 Required Credentials

-   OpenAI API
-   Google Sheets OAuth2
-   Gmail OAuth2
-   LinkedIn OAuth2

------------------------------------------------------------------------

# 📥 Installation

1.  Clone this repository.
2.  Import the JSON workflow into n8n.
3.  Configure all credentials.
4.  Create the Google Sheet.
5.  Update LinkedIn Organization IDs.
6.  Activate the workflow.

------------------------------------------------------------------------

# 📸 Workflow Screenshot

Add your exported workflow screenshot inside:

``` text
assets/workflow-overview.png
```

Then reference it:

``` markdown
![Workflow](assets/workflow-overview.png)
```

------------------------------------------------------------------------

# 📁 Suggested Repository Structure

``` text
linkedin-ai-content-publisher/
│
├── README.md
├── LICENSE
├── workflow/
│   └── Linkedin multiple Auto-post.json
├── assets/
│   └── workflow-overview.png
└── screenshots/
```

------------------------------------------------------------------------

# 🚀 Future Roadmap

-   Multi-language content
-   Analytics dashboard
-   Slack approvals
-   Notion CMS
-   Buffer integration
-   X (Twitter) publishing
-   Facebook publishing
-   Instagram publishing
-   Web dashboard

------------------------------------------------------------------------

# 🤝 Contributing

Contributions, bug reports and feature requests are welcome.

1.  Fork
2.  Create a branch
3.  Commit
4.  Push
5.  Open a Pull Request

------------------------------------------------------------------------

# 📜 License

MIT License.

------------------------------------------------------------------------

# 👨‍💻 Author

**Harris Ruben**

If this project helped you, consider giving it a ⭐ on GitHub.
