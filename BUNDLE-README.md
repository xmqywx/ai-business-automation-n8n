# AI Business Automation Pack — 25 Production Templates

> Import. Configure. Automate. Each template works with any OpenAI-compatible API.

## Quick Start (5 Minutes)

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select any `.json` file from this pack
4. Configure credentials:
   - **AI API**: Create HTTP Header Auth credential with your API key
   - **Slack** (optional): Add Slack bot token for notifications
   - **Google Sheets** (optional): Connect OAuth for logging
5. Activate the workflow

### AI API Setup
Every template uses the DeepSeek API by default ($0.001/request — 10x cheaper than GPT-4):

```
URL: https://api.deepseek.com/v1/chat/completions
Header Name: Authorization
Header Value: Bearer sk-your-api-key
```

You can swap to any OpenAI-compatible API (OpenAI, Claude via proxy, local models) by changing the URL.

---

## Template Catalog

### E-Commerce (5 Templates)
| # | Template | Nodes | Trigger | What It Does |
|---|----------|-------|---------|-------------|
| 01 | AI Order Analyzer | 8 | Webhook | Analyzes orders for fraud, VIP status, fulfillment priority |
| 02 | AI Email Auto-Responder | 7 | Webhook | Classifies emails and drafts contextual responses |
| 03 | AI Price Monitor | 9 | Schedule | Tracks competitor prices, alerts on changes |
| 04 | AI Social Media Content | 8 | Webhook | Generates platform-specific posts from product data |
| 05 | Abandoned Cart Recovery | 8 | Webhook | AI-powered follow-up sequences for cart abandoners |

### Content & Marketing (5 Templates)
| # | Template | Nodes | Trigger | What It Does |
|---|----------|-------|---------|-------------|
| 06 | Real-Time Order Alerts | 7 | Webhook | Smart notifications with AI-powered order summaries |
| 07 | Daily AI Business Report | 9 | Schedule | Generates daily business intelligence report |
| 08 | AI Lead Scorer | 8 | Webhook | Scores leads 1-100 with recommended actions |
| 09 | AI Content Repurposer | 8 | Webhook | Turns 1 article into 5+ social posts, newsletter, video script |
| 10 | Customer Feedback Analyzer | 8 | Webhook | Sentiment analysis with trend detection |

### Business Operations (5 Templates)
| # | Template | Nodes | Trigger | What It Does |
|---|----------|-------|---------|-------------|
| 11 | AI Social Media Scheduler | 9 | Webhook | Multi-platform content scheduling with AI optimization |
| 12 | AI Video Content Pipeline | 9 | Webhook | Script generation, storyboard, SEO metadata |
| 13 | AI Customer Support Bot | 8 | Webhook | Classifies tickets, routes, suggests responses |
| 14 | AI Invoice Processor | 8 | Webhook | Extracts line items, validates, categorizes expenses |
| 15 | AI Voice Agent Pipeline | 9 | Webhook | Voice call processing with intent detection |

### Advanced AI (5 Templates)
| # | Template | Nodes | Trigger | What It Does |
|---|----------|-------|---------|-------------|
| 16 | Multi-Agent Research | 10 | Webhook | 3 AI agents research in parallel, synthesize report |
| 17 | AI Resume Screener | 9 | Webhook | Scores candidates, generates interview questions |
| 18 | AI Appointment Booker | 8 | Webhook | Natural language scheduling with conflict detection |
| 19 | AI Meeting Summarizer | 8 | Webhook | Extracts decisions, action items, efficiency score |
| 20 | AI Upwork Job Hunter | 12 | Schedule | Auto-searches jobs, AI scores match quality |

### Vertical Industry (5 Templates)
| # | Template | Nodes | Trigger | What It Does |
|---|----------|-------|---------|-------------|
| 21 | Healthcare: Patient Intake | 9 | Webhook | Processes intake forms, assigns urgency, routes to department |
| 22 | Legal: Contract Reviewer | 9 | Webhook | Analyzes contracts, flags risks, suggests changes |
| 23 | Finance: Invoice Categorizer | 9 | Webhook | Auto-categorizes expenses, flags anomalies |
| 24 | Support: Email Classifier | 10 | Webhook | Classifies emails, drafts responses, routes urgent |
| 25 | Voice: Call Handler | 10 | Webhook | Analyzes call transcripts, qualifies leads, routes |

---

## Architecture Pattern

Every template follows the same proven 7-step pattern:

```
1. Trigger (Webhook/Schedule)
   ↓
2. Validate Input (IF node)
   ↓
3. AI Process (HTTP Request → DeepSeek/GPT/Claude)
   ↓
4. Parse JSON Response (Code node)
   ↓
5. Route (IF node — priority/score/category)
   ↓
6. Actions (Slack alert, email, CRM update)
   ↓
7. Log (Google Sheets / database)
```

## Customization Guide

### Change AI Provider
Replace the HTTP Request URL:
- **OpenAI**: `https://api.openai.com/v1/chat/completions`
- **Claude (via proxy)**: Your proxy URL
- **Local (Ollama)**: `http://localhost:11434/v1/chat/completions`

### Adjust AI Behavior
- **Temperature**: Lower (0.1-0.3) for structured tasks, higher (0.7-0.9) for creative
- **Model**: Change `model` field in HTTP Request body
- **System prompt**: Edit the system prompt in the HTTP Request node to match your use case

### Add Integrations
Each template is designed to be extended:
- Replace Google Sheets with your database (Supabase, PostgreSQL, Airtable)
- Replace Slack with Teams, Discord, or email
- Add additional routing branches for your specific workflows

## Support

- **Issues**: Open a GitHub issue or email support
- **Customization requests**: Available for hire on Upwork (search "Kris Flintstone")
- **Updates**: Buyers get free updates to all templates

## License

Personal and commercial use. You may use these templates in client projects. You may not resell the templates themselves.

---

Built by Kris — AI Automation Engineer | 30 MCP Tools on npm | 17 Claude Code Skills
