# Networking Vault

A personal networking CRM that syncs with Notion. The script (`notion_sync.py`) reads and writes contact pages in a Notion database — letting Claude draft messages, log meetings, and prep for conversations grounded in real shared history.

## What this project does

- `get <Name>` — reads a contact's Notion page into context
- `update <Name> <section> <file>` — writes a section (Context, Messages, Meeting, Learning) to their page
- `create <Name> <file>` — creates a new contact page with properties

## Setup (do this once)

If the user is setting this up for the first time, walk them through these steps in order:

### 1. Notion integration
Ask the user to go to notion.so/my-integrations and create a new integration with Read + Update + Insert capabilities. Ask them to paste the Internal Integration Secret — that's their `NOTION_API_KEY`.

### 2. Notion database
Ask if they've already duplicated the Notion template. If not, send them to:
https://orchid-joggers-75f.notion.site/4315a6006928804cb769c43b2460b485

After duplicating, they need to:
- Open the database as a full page in Notion
- Click ⋯ → Connections → connect their integration
- Copy the database ID from the URL (32-char hex string between the last `-` and the `?`)

### 3. Environment variables
Add to their shell config (~/.zshrc or ~/.bashrc):
```
export NOTION_API_KEY=<their key>
export NOTION_DATABASE_ID=<their database ID>
```
Then `source ~/.zshrc`.

### 4. Install dependency
```bash
pip install requests
```

### 5. Test
```bash
python3 notion_sync.py get "<any contact name>"
```

If it returns their page, setup is complete.

## Important — exact property names

The script reads and writes these Notion properties by exact name. Do not rename them:
`Name`, `LinkedIn`, `Company`, `Role`, `How We Met`, `Domain Relevance`, `Last contact`, `LinkedIn Source`

Checkboxes (Reached out?, They Responded?, etc.) are never touched by the script — rename or delete them freely.

## Daily use

The script is meant to be used through Claude Code conversationally — not by running commands manually. Typical flows:

- "Pull up [Name]'s page and draft a follow-up message"
- "Log today's meeting with [Name]"
- "Create a new contact for [Name] at [Company]"
- "Prep me for my call with [Name] tomorrow"

Claude reads the Notion page, uses it as context, drafts or logs, and writes back — all from a single conversation.

## File format for updates

When writing to a section, the file should contain only the body text — no `##` section header. The script adds the header automatically.

## Commands directory

The `commands/` folder contains Claude Code slash commands:
- `/draft-message` — draft outreach grounded in Notion context
- `/log-meeting` — log meeting notes to a contact's page
- `/prep-meeting` — prepare for an upcoming meeting
- `/add-job` — add a job opportunity to a contact's page
