# LinkedIn Job Monitor with n8n

Automated workflow built with n8n that monitors LinkedIn job postings, extracts job data, filters recent listings and sends alerts to Discord.

## Features

- Automated scheduled execution
- LinkedIn job search scraping
- HTML content extraction
- JavaScript data parsing and filtering
- Recent job detection
- Discord webhook notifications
- Date normalization (Spanish/English months)

## Tech Stack

- n8n
- JavaScript
- HTTP Requests
- HTML Extraction
- Discord Webhooks

## Workflow Overview

1. Schedule Trigger starts the workflow
2. HTTP Request fetches LinkedIn job search page
3. HTML node extracts:
   - Job titles
   - Companies
   - Links
   - Posting dates
4. JavaScript node filters jobs from the last 20 days
5. Results are sent to Discord

## Files

- `linkedin.json` → Exported n8n workflow

## Future Improvements

- Multi-keyword job searches
- API integrations
- Database storage
- Email notifications
- AI-based job relevance scoring

## Author

Michael Sevilla
