# n8n Template Bundle - Gumroad Listing

## Bundle: AI Business Automation Pack (25 Templates)
**Price**: $149 (bundle) or $29 each

### Listing Title
AI Business Automation Pack - 25 n8n Templates | E-Commerce + Content + Business Ops + Healthcare + Legal + Finance + Voice Agent + Multi-Agent AI

### Description (for Gumroad)

Stop doing repetitive business tasks manually. This pack includes **25 battle-tested n8n workflow templates** that use AI to automate your business operations — from e-commerce to content to healthcare, legal, finance, and voice agents.

**NEW: MCP Compatible!** With n8n's March 2026 MCP support, these workflows can be exposed as MCP servers — letting Claude, Cursor, or any AI agent trigger your automations directly.

**What's included:**

**Template 1: Daily AI Sales Intelligence ($29 value)**
Automatically fetches yesterday's Shopify orders, aggregates data (revenue, top products, geographic breakdown, discount usage), runs it through AI for strategic analysis, and sends a beautiful report to Slack + email every morning at 9 AM.

- Daily automated sales reports
- AI-powered trend analysis and actionable recommendations
- Top products, revenue, and fulfillment tracking
- Slack + email delivery

**Template 2: AI Customer Email Auto-Responder ($29 value)**
Monitors your support inbox, uses AI to classify emails (order status, returns, product questions, complaints), generates professional replies, and alerts your team on urgent issues.

- Smart email classification (5 categories)
- AI-generated professional responses
- Urgent issue escalation to Slack
- Activity logging for accountability

**Template 3: Competitor Price Monitor ($29 value)**
Scrapes competitor Shopify stores every 6 hours, matches products to yours, calculates price differences, and uses AI to suggest pricing strategy adjustments.

- Automated competitor price scraping
- Product matching and price comparison
- AI strategic pricing recommendations
- Google Sheets price history logging
- Slack alerts for significant price changes

**Template 4: AI Social Media Content Generator ($29 value)**
Fetches your latest or recently updated Shopify products daily, sends them to AI to generate platform-specific social media posts (Instagram caption, Twitter/X tweet, Facebook post), saves everything to a Google Sheets content calendar, and notifies your team on Slack for review.

- Daily automated content generation for 3 platforms
- AI-crafted posts with hashtags, CTAs, and platform-appropriate tone
- Google Sheets content calendar for scheduling
- Slack notifications for team review before publishing

**Template 5: Abandoned Cart Recovery with AI ($29 value)**
Receives Shopify abandoned checkout webhooks, waits 1 hour, checks if the cart was completed, and if still abandoned, uses AI to generate a personalized recovery email referencing the exact products left behind. Sends the email, logs the attempt to Google Sheets, and rechecks after 24 hours to track recovery success.

- Webhook-triggered real-time cart monitoring
- Smart 1-hour delay to avoid annoying quick returners
- AI-personalized recovery emails with product details
- Automated recovery tracking (24h follow-up)
- Google Sheets logging with recovery rate metrics

**Requirements:**
- n8n (self-hosted or cloud)
- OpenAI API key (works with GPT-4o-mini, costs ~$0.01/run)
- Shopify store with API access
- Optional: Slack workspace, Gmail/SMTP, Google Sheets

**Setup time:** 15-30 minutes per template

**Template 6: Real-Time Order Alerts to Slack (BONUS)**
Receives Shopify order webhooks in real-time, formats order data, detects high-value orders ($100+), and sends differentiated Slack notifications — detailed alerts for big orders, concise notifications for regular ones.

- Real-time webhook processing (no polling delay)
- High-value order detection and priority alerts
- Formatted Slack messages with customer, items, and shipping info
- Zero AI cost (no API calls needed)

**Template 7: Daily AI Business Report ($29 value)** NEW
Runs daily at 9 AM, fetches data from your configured API endpoints, generates an AI-powered executive summary with trends and action items, and sends a formatted report to Slack.

- Scheduled daily execution
- AI-generated insights and recommendations
- Formatted Slack reports with key metrics
- Error handling with alert notifications

**Template 8: Lead Scoring Webhook ($29 value)** NEW
Receives leads from any form/landing page via webhook, automatically scores them based on configurable rules (company, email domain, message quality, source), and routes them to the right channel.

- Webhook endpoint for any form integration
- Intelligent scoring (hot/warm/cold tiers)
- Hot leads: instant Slack + CRM notification
- Warm leads: email notification
- Cold leads: logged to Google Sheets for nurture

**Template 9: AI Content Repurposer ($29 value)** NEW
Feed it a blog post URL, and it generates platform-specific content: a Twitter thread, a LinkedIn post, and a newsletter intro — all from a single piece of content.

- One-click content multiplication
- AI adapts tone and format per platform
- Twitter threads, LinkedIn posts, newsletter intros
- Manual trigger for on-demand use

**Template 10: Customer Feedback Analyzer ($29 value)** NEW
Runs weekly, collects feedback from your configured sources, uses AI to perform sentiment analysis, extracts themes and action items, logs summaries to Google Sheets, and sends a weekly digest to your team.

- Weekly automated feedback collection
- AI sentiment analysis (positive/negative/neutral)
- Theme extraction and trend tracking
- Google Sheets history + Slack weekly digest

**Template 11: AI Social Media Scheduler ($29 value)** NEW
Send a content brief via webhook, and AI generates an entire week's worth of social media posts — optimized for Twitter, LinkedIn, and Instagram. Posts are automatically scheduled, logged to Google Sheets, and your team is notified on Slack.

- Webhook-triggered: integrate with any frontend or CRM
- AI generates platform-specific posts (tone, length, hashtags)
- Automatic scheduling with configurable time slots
- Google Sheets content calendar logging
- Slack notifications with post previews
- Supports image prompt generation for visual content

**Template 12: AI Video Content Pipeline ($29 value)** NEW
Turn one video topic into a complete YouTube production package plus 11 pieces of repurposed content. AI generates the script, SEO metadata, thumbnail concept, timestamps, and then repurposes into Twitter threads, LinkedIn posts, Instagram Reels, TikTok scripts, blog outlines, and email newsletters.

- Complete YouTube script with hook, sections, and CTA
- SEO package: title variants, tags, description, chapters
- Thumbnail concept with text, colors, and layout
- Multi-platform repurpose: Twitter, LinkedIn, Instagram, TikTok, blog, email
- 11+ content pieces from one video topic

**Template 13: AI Customer Support Bot ($29 value)** NEW
Automatically classify incoming support tickets by category, priority, and sentiment. AI drafts professional responses, escalates angry/complex issues to Slack, and logs everything to Google Sheets for analytics.

- Auto-classify: billing, shipping, product_issue, returns, technical, account
- Priority + sentiment detection (urgent/angry tickets get human attention)
- AI-drafted responses with empathy and specific next steps
- Escalation workflow with Slack alerts for human review
- Full ticket logging to Google Sheets

**Template 14: AI Invoice & Receipt Processor ($29 value)** NEW
Extract structured data from invoices and receipts using AI. Auto-categorize expenses, calculate fiscal quarters, flag low-confidence extractions for review, and log everything to a Google Sheets expense tracker.

- Extract: vendor, amount, tax, line items, payment method, dates
- Auto-categorize: office supplies, software, travel, meals, subscriptions, etc.
- Confidence scoring with automatic flagging for human review
- Fiscal quarter calculation for accounting
- Google Sheets expense log with Slack alerts

**What you get:**
- 20 JSON workflow files (import directly into n8n)
- Setup guide with step-by-step instructions
- Credential configuration walkthrough

### Tags
n8n, shopify, automation, AI, e-commerce, sales report, customer support, price monitoring, social media, abandoned cart, cart recovery, workflow

### Thumbnail Ideas
- Screenshot of n8n workflow canvas
- Before/after: manual work vs automated
- Sample Slack report output

---

## Individual Listings

### Template 1: Shopify AI Daily Sales Intelligence
**Price**: $29
**File**: 01-shopify-ai-order-analyzer.json
**One-liner**: Get AI-powered sales reports in Slack every morning. Zero manual work.

### Template 2: AI Customer Email Auto-Responder
**Price**: $29
**File**: 02-ai-customer-email-responder.json
**One-liner**: AI reads, classifies, and replies to customer emails. You just review.

### Template 3: Competitor Price Monitor with AI
**Price**: $29
**File**: 03-competitor-price-monitor.json
**One-liner**: Track competitor prices 24/7. AI tells you when and how to adjust.

### Template 4: AI Social Media Content Generator
**Price**: $29
**File**: 04-ai-social-media-content-generator.json
**One-liner**: AI writes daily Instagram, Twitter, and Facebook posts from your Shopify products. Just review and publish.

### Template 5: Abandoned Cart Recovery with AI
**Price**: $29
**File**: 05-abandoned-cart-recovery-ai.json
**One-liner**: AI-personalized recovery emails sent automatically. Track recovery rates in Google Sheets.

### Template 6: Real-Time Order Alerts to Slack (BONUS)
**Price**: Included free in bundle
**File**: 06-shopify-webhook-to-slack-alerts.json
**One-liner**: Instant Slack notifications for every order. High-value orders get priority alerts.

### Template 7: Daily AI Business Report
**Price**: $29
**File**: 07-daily-ai-business-report.json
**One-liner**: AI-powered daily business report delivered to Slack at 9 AM. Trends, insights, action items.

### Template 8: Lead Scoring Webhook
**Price**: $29
**File**: 08-lead-scoring-webhook.json
**One-liner**: Automatically score and route leads from any form. Hot leads hit Slack instantly.

### Template 9: AI Content Repurposer
**Price**: $29
**File**: 09-ai-content-repurposer.json
**One-liner**: One blog post in, Twitter thread + LinkedIn post + newsletter out. AI does the work.

### Template 10: Customer Feedback Analyzer
**Price**: $29
**File**: 10-customer-feedback-analyzer.json
**One-liner**: Weekly AI sentiment analysis of customer feedback. Themes, action items, trends.

### Template 11: AI Social Media Scheduler
**Price**: $29
**File**: 11-ai-social-media-scheduler.json
**One-liner**: Send a brief, get a week of scheduled posts for Twitter, LinkedIn, and Instagram. AI does the writing.

### Template 12: AI Video Content Pipeline
**Price**: $29
**File**: 12-ai-video-content-pipeline.json
**One-liner**: One topic in, full YouTube package + 11 repurposed posts out. Script, SEO, thumbnail, Twitter, LinkedIn, Instagram, TikTok, blog, email.

### Template 13: AI Customer Support Bot
**Price**: $29
**File**: 13-ai-customer-support-bot.json
**One-liner**: Auto-classify tickets by category/priority/sentiment, draft AI responses, escalate angry customers to Slack, log everything to Sheets.

### Template 14: AI Invoice & Receipt Processor
**Price**: $29
**File**: 14-ai-invoice-processor.json
**One-liner**: Extract vendor, amount, tax, line items from invoices. Auto-categorize expenses, calculate fiscal quarters, flag for review.

### Template 15: AI Voice Agent Pipeline
**Price**: $29
**File**: 15-ai-voice-agent-pipeline.json
**One-liner**: Process Vapi/Retell call events. AI analyzes transcripts for intent, sentiment, lead score. Hot leads to Slack, all calls to CRM sheet.

### Template 16: Multi-Agent Research Pipeline
**Price**: $29
**File**: 16-multi-agent-research-pipeline.json
**One-liner**: 3 AI agents working in parallel: Market Analyst + Competitor Analyst → Strategy Synthesizer. Complete competitive intelligence report from one query.

### Template 17: AI Resume Screener
**Price**: $29
**File**: 17-ai-resume-screener.json
**One-liner**: Paste resume + job requirements → AI scores technical fit, experience, education. Generates interview questions. Routes qualified candidates to Slack.

### Template 18: AI Appointment Booking Agent
**Price**: $29
**File**: 18-ai-appointment-booker.json
**One-liner**: Natural language scheduling. AI detects conflicts, generates confirmations, routes urgent requests. Google Sheets appointment log.

### Template 19: AI Meeting Notes Summarizer
**Price**: $29
**File**: 19-ai-meeting-summarizer.json
**One-liner**: Paste transcript → AI extracts decisions, action items, discussion topics, open questions. Scores meeting efficiency 1-10.

### Template 20: AI Upwork Job Hunter
**Price**: $29
**File**: 20-upwork-job-hunter.json
**One-liner**: Auto-searches Upwork every 4 hours. AI scores job matches 1-100 against your skills. Alerts for high-scoring matches. 12 nodes — most complex template.

### Template 21: Healthcare — AI Patient Intake Processor
**Price**: $29
**File**: 21-ai-patient-intake-processor.json
**One-liner**: Process patient intake forms with AI. Extracts medical history, assigns urgency level, routes to department, generates pre-visit instructions.

### Template 22: Legal — AI Contract Reviewer
**Price**: $29
**File**: 22-ai-contract-reviewer.json
**One-liner**: Upload contract text → AI flags risky clauses, missing provisions, scores overall risk 1-100. High-risk alerts to Slack.

### Template 23: Finance — AI Invoice Categorizer
**Price**: $29
**File**: 23-ai-invoice-categorizer.json
**One-liner**: Auto-categorize invoices into 10 expense categories. Suggests GL codes, flags unusual amounts. Tax deductibility detection.

### Template 24: Support — AI Email Classifier & Auto-Responder
**Price**: $29
**File**: 24-ai-email-classifier.json
**One-liner**: Classifies emails (8 categories), detects sentiment, generates draft responses. Routes urgent/human-needed to Slack. Spam filtering.

### Template 25: Voice — AI Call Handler
**Price**: $29
**File**: 25-ai-voice-call-handler.json
**One-liner**: Analyzes call transcripts. Detects intent, qualifies leads 1-100, suggests next action. Appointment requests auto-flagged.

---

## Ying's Action Items

1. Go to gumroad.com (product already created, needs payment setup)
2. Upload all 25 JSON files as downloadable product
3. Update product title to "AI Business Automation Pack — 25 Templates"
4. Set price: $149 for bundle
5. Add updated description above
6. Include BUNDLE-README.md in the download
7. Also list on Polar.sh (lower fees: 4% vs 10%)
8. Share link on:
   - Reddit r/shopify, r/n8n, r/ecommerce, r/automation
   - Dev.to article (ready at n8n-templates/marketing/dev-to-article.md)
   - Twitter/X with #n8n #automation hashtags
   - Etsy (listing ready at n8n-templates/etsy-listing.md)
   - Neura Market (90% share!)
   - ComeUp ($1 commission!)
