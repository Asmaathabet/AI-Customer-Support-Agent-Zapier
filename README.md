# AI Customer Support Agent with Zapier

An AI-powered customer support automation agent built using Zapier AI Agents, Gmail, WhatsApp Notifications, and a custom knowledge base.

The agent automatically analyzes customer emails, searches a company knowledge base, drafts accurate responses, and escalates uncertain inquiries for manual review.

---

## Features

### Intelligent Email Understanding

- Detects whether an incoming email contains a learner/customer question.
- Identifies intent automatically.

### Knowledge Base Search

- Searches company documentation:
  - DS_AI_Bootcamp_Brochure.pdf

### AI Response Generation

- Creates professional replies using company communication guidelines.
- Maintains consistent tone and branding.

### Confidence-Based Decision Making

#### Confidence >= 7

- Creates Gmail draft reply automatically.

#### Confidence < 7

- Sends WhatsApp notification for human review.

---

## Tech Stack

- Zapier AI Agents
- Gmail Integration
- WhatsApp Notifications
- Google Drive Knowledge Sources
- Prompt Engineering
- Retrieval-Augmented Generation (RAG)

---

## Workflow

1. Customer sends email.
2. AI determines intent.
3. AI searches company documentation.
4. AI generates response.
5. AI assigns confidence score.
6. Decision Engine:
   - Score >= 7:
     - Create Gmail Draft

   - Score < 7:
     - Send WhatsApp Alert

---

## Knowledge Source

Google Drive:

- DS_AI_Bootcamp_Brochure.pdf

The agent only answers using information directly found in the knowledge source.

No hallucinations or guessing allowed.

---

## Example

### User Question

"Can I get a refund after enrolling?"

### Agent Action

- Searches brochure
- Finds refund policy
- Generates answer
- Confidence Score: 9

### Result

Gmail Draft created automatically.

---

## Escalation Example

### User Question

"Are there holidays during the bootcamp?"

### Agent Action

- No information found in brochure
- Confidence Score: 4

### Result

WhatsApp notification sent to support team.

---

## Screenshots

See `/assets` folder.

---
