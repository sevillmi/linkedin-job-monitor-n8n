# LinkedIn Job Monitor with n8n

Automated workflow built with n8n that monitors LinkedIn job postings, extracts job information, filters recent opportunities, and sends real-time notifications to Discord.

## Features

* Automated scheduled execution
* LinkedIn job search monitoring
* HTML content extraction
* JavaScript-based data parsing
* Recent job filtering
* Discord webhook notifications
* Date normalization for Spanish and English formats
* Workflow automation using n8n

## Tech Stack

* n8n
* JavaScript
* HTTP Requests
* HTML Extraction
* Discord Webhooks

## Workflow Architecture

Schedule Trigger → HTTP Request → HTML Extraction → Data Processing → Job Filtering → Discord Notification

### Process

1. Schedule Trigger starts the workflow automatically.
2. HTTP Request retrieves LinkedIn job search results.
3. HTML node extracts:

   * Job titles
   * Company names
   * Job links
   * Posting dates
4. JavaScript node processes and normalizes extracted data.
5. Jobs posted within the last 20 days are filtered.
6. Matching opportunities are delivered to Discord through a webhook.

## Files

* `linkedin.json` → Exported n8n workflow

## Future Improvements

* Multiple keyword searches
* Database integration
* Email notifications
* AI-powered job relevance scoring
* Advanced filtering rules
* Dashboard for tracking opportunities

## Author

Michael Sevilla
