# Shopify AI Automation Pack - Setup Guide

Thank you for purchasing the Shopify AI Automation Pack. This guide walks you through importing and configuring each of the 5 templates in your n8n instance.

**Estimated setup time:** 15-30 minutes per template.

---

## Table of Contents

1. [Quick Start: Importing Templates](#1-quick-start-importing-templates)
2. [Prerequisites](#2-prerequisites)
3. [Template 1: Daily AI Sales Intelligence](#3-template-1-daily-ai-sales-intelligence)
4. [Template 2: AI Customer Email Auto-Responder](#4-template-2-ai-customer-email-auto-responder)
5. [Template 3: Competitor Price Monitor](#5-template-3-competitor-price-monitor)
6. [Template 4: AI Social Media Content Generator](#6-template-4-ai-social-media-content-generator)
7. [Template 5: Abandoned Cart Recovery with AI](#7-template-5-abandoned-cart-recovery-with-ai)
8. [Troubleshooting](#8-troubleshooting)
9. [Support](#9-support)

---

## 1. Quick Start: Importing Templates

These steps apply to all 3 templates.

### n8n Cloud

1. Log in to your n8n instance.
2. Click **Workflows** in the left sidebar, then **Add Workflow** (top right).
3. In the new blank workflow, click the **three-dot menu (...)** in the top right corner.
4. Select **Import from File...**
5. Choose the `.json` file for the template you want to import.
6. The workflow canvas loads with all nodes pre-wired. You will see red warning icons on nodes that need credentials -- this is expected.
7. Configure credentials (see per-template sections below).
8. Click **Save**, then toggle the workflow **Active** when ready.

### n8n Self-Hosted

Same steps as above. If you prefer the CLI:

```bash
# Copy the JSON file to your n8n data directory and import via API
curl -X POST http://localhost:5678/api/v1/workflows \
  -H "Content-Type: application/json" \
  -H "X-N8N-API-KEY: YOUR_API_KEY" \
  -d @01-shopify-ai-order-analyzer.json
```

---

## 2. Prerequisites

### Required for All Templates

| Requirement | Details |
|---|---|
| **n8n** | Self-hosted (v1.20+) or n8n Cloud. Both work. |
| **OpenAI API key** | Used for AI analysis. Get one at [platform.openai.com/api-keys](https://platform.openai.com/api-keys). The templates use `gpt-4o-mini`, which costs roughly $0.01 per execution. |

### Per-Template Requirements

| Template | Shopify API | Slack | Email (SMTP/IMAP) | Google Sheets |
|---|:---:|:---:|:---:|:---:|
| 1 - Sales Intelligence | Yes | Optional | Optional | -- |
| 2 - Email Auto-Responder | -- | Optional | Yes | -- |
| 3 - Price Monitor | -- | Optional | -- | Optional |
| 4 - Social Media Generator | Yes | Optional | -- | Yes |
| 5 - Cart Recovery | Yes | -- | Yes (SMTP) | Optional |

### Shopify API Access (Templates 1, 3, 4, and 5)

You need a Shopify custom app with Admin API access:

1. In your Shopify admin, go to **Settings > Apps and sales channels > Develop apps**.
2. Click **Create an app**. Name it (e.g., "n8n Automation").
3. Under **Configuration > Admin API scopes**, enable:
   - `read_orders` (Template 1)
   - `read_products` (Templates 1, 4)
   - `read_checkouts` (Template 5)
4. Click **Install app** and copy the **Admin API access token**. Store it securely -- Shopify only shows it once.

### OpenAI API Key

1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys).
2. Click **Create new secret key**.
3. Copy the key. You will use this in n8n as an "Header Auth" credential with:
   - **Header Name:** `Authorization`
   - **Header Value:** `Bearer sk-your-key-here`

### Slack (Optional, for all templates)

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and create a new app.
2. Under **OAuth & Permissions**, add scopes: `chat:write`, `channels:read`.
3. Install to your workspace and copy the **Bot User OAuth Token**.
4. Create the Slack channels the templates post to:
   - Template 1: `#sales`
   - Template 2: `#support-urgent` and `#support-log`
   - Template 3: `#pricing`
   - Template 4: `#social-media`
5. Invite the bot to each channel: type `/invite @YourBotName` in the channel.

---

## 3. Template 1: Daily AI Sales Intelligence

**File:** `01-shopify-ai-order-analyzer.json`

**What it does:** Every day at 9 AM, this workflow fetches yesterday's Shopify orders, calculates revenue/top products/geographic data, sends it to GPT-4o-mini for analysis, and delivers a formatted report to Slack and/or email.

### Workflow Overview

```
Daily 9AM Trigger
  -> Fetch Yesterday Orders (Shopify API)
    -> Aggregate Order Data (Code node)
      -> AI Sales Analysis (OpenAI)
        -> Format Report (Code node)
          -> Send to Slack
          -> Send Email Report
```

### Configuration Steps

**Step 1: Set up the Shopify HTTP credential**

1. Double-click the **"Fetch Yesterday Orders"** node.
2. Under **Authentication**, select **Generic Credential Type > Header Auth**.
3. Click **Create New Credential** and enter:
   - **Name:** `Shopify Admin API`
   - **Header Name:** `X-Shopify-Access-Token`
   - **Header Value:** Your Shopify Admin API access token
4. Save the credential.

**Step 2: Set your shop domain**

In the same node, look at the URL field. It uses `{{$json.shopDomain}}`. You need to replace this with your actual Shopify domain. Click the URL field and change it to:

```
https://YOUR-STORE.myshopify.com/admin/api/2024-01/orders.json?status=any&created_at_min={{$today.minus({days: 1}).toISO()}}&limit=250
```

Replace `YOUR-STORE` with your actual Shopify subdomain.

**Step 3: Set up OpenAI credential**

1. Double-click the **"AI Sales Analysis"** node.
2. Under **Authentication**, select **Generic Credential Type > Header Auth**.
3. Create a new credential:
   - **Name:** `OpenAI API`
   - **Header Name:** `Authorization`
   - **Header Value:** `Bearer sk-your-openai-key`

**Step 4: Configure Slack (optional)**

1. Double-click the **"Send to Slack"** node.
2. Add your Slack credential (OAuth2 with your bot token).
3. Set the channel to your preferred channel (default: `#sales`).

If you do not use Slack, you can delete this node or deactivate it.

**Step 5: Configure Email (optional)**

1. Double-click the **"Send Email Report"** node.
2. Add your SMTP credential (Gmail, Outlook, or any SMTP server).
3. Set the "To" address to where you want reports delivered.

If you do not use email, delete or deactivate this node.

**Step 6: Test**

1. Click **Test Workflow** (play button) to run it manually.
2. Check that data flows through each node. Click any node to inspect its output.
3. Once working, toggle the workflow **Active** to enable the daily schedule.

### Customization Tips

- **Change schedule:** Double-click "Daily 9AM Trigger" to adjust the time or frequency.
- **Change AI model:** In the "AI Sales Analysis" node, change `gpt-4o-mini` to `gpt-4o` for deeper analysis (higher cost).
- **Modify the report format:** Edit the "Format Report" code node to change the Slack/email message structure.

---

## 4. Template 2: AI Customer Email Auto-Responder

**File:** `02-ai-customer-email-responder.json`

**What it does:** Polls your support inbox every 5 minutes, classifies each email by category (order status, return/refund, product question, complaint, general) and urgency using AI, generates a professional reply, sends it automatically, and alerts Slack on urgent issues.

### Workflow Overview

```
Check New Emails (IMAP)
  -> AI Classify Email (OpenAI)
    -> Parse Classification (Code node)
      -> Order Status? / Return/Refund? / Urgent? (routing)
      -> AI Generate Reply (OpenAI)
        -> Format Reply (Code node)
          -> Send Reply (SMTP)
          -> Log to Slack
      -> Alert Slack (Urgent) [if high urgency]
```

### Configuration Steps

**Step 1: Set up IMAP email credential (incoming)**

1. Double-click the **"Check New Emails"** node.
2. Create a new IMAP credential:
   - **User:** your support email address
   - **Password:** your email password or app-specific password
   - **Host:** your IMAP server (e.g., `imap.gmail.com`)
   - **Port:** `993`
   - **SSL:** enabled

**Gmail users:** You must use an App Password, not your regular password. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) to generate one. You also need IMAP enabled in Gmail Settings.

**Step 2: Set up SMTP email credential (outgoing)**

1. Double-click the **"Send Reply"** node.
2. Create a new SMTP credential:
   - **User:** your support email address
   - **Password:** same app password as above
   - **Host:** your SMTP server (e.g., `smtp.gmail.com`)
   - **Port:** `465` (SSL) or `587` (TLS)
   - **SSL:** enabled

**Step 3: Set up OpenAI credential**

1. Double-click **"AI Classify Email"** and **"AI Generate Reply"** nodes.
2. Add the same OpenAI Header Auth credential you created earlier (see Template 1, Step 3).

**Step 4: Configure Slack (optional)**

1. Set up credentials on **"Alert Slack (Urgent)"** and **"Log to Slack"** nodes.
2. Default channels: `#support-urgent` (for high-urgency emails) and `#support-log` (all auto-replies).
3. Create these channels in Slack and invite your bot.

If you do not use Slack, delete or deactivate both Slack nodes.

**Step 5: Test**

1. Send a test email to your support inbox (e.g., "Where is my order #1234?").
2. Click **Test Workflow** to trigger manually, or wait for the 5-minute poll.
3. Verify: email is classified correctly, reply is generated and sent, Slack gets notified.

### Customization Tips

- **Add/change email categories:** Edit the system prompt in the "AI Classify Email" node. The current categories are ORDER_STATUS, RETURN_REFUND, PRODUCT_QUESTION, COMPLAINT, and GENERAL.
- **Change the reply tone:** Edit the system prompt in the "AI Generate Reply" node. You can make it more formal, casual, or brand-specific.
- **Poll frequency:** Double-click "Check New Emails" and adjust the polling interval. Default is every 5 minutes.
- **Disable auto-send for review:** Remove the connection to "Send Reply" and instead route replies to Slack or a Google Sheet for human review before sending.

### Important Note on Auto-Replies

This template sends replies automatically. If you prefer to review AI-generated replies before they go out, disconnect the "Send Reply" node and route the formatted reply to Slack or email yourself for manual review. You can always re-enable auto-send once you are confident in the quality.

---

## 5. Template 3: Competitor Price Monitor

**File:** `03-competitor-price-monitor.json`

**What it does:** Every 6 hours, fetches product data from competitor Shopify stores, matches products to yours by name, calculates price differences, asks AI for pricing strategy recommendations, and sends alerts to Slack. Optionally logs all data to Google Sheets for historical tracking.

### Workflow Overview

```
Every 6 Hours (Schedule)
  -> Configure Competitors (Code node - edit this)
    -> Fetch Competitor Prices (HTTP)
      -> Parse & Match Prices (Code node)
        -> AI Price Strategy (OpenAI)
          -> Format Alert (Code node)
            -> Send to Slack
            -> Log to Google Sheets
```

### Configuration Steps

**Step 1: Configure your competitors and products**

This is the most important step. Double-click the **"Configure Competitors"** node and edit the code:

```javascript
const competitors = [
  {
    name: 'Competitor A',                          // Display name
    url: 'https://their-store.myshopify.com/products.json',  // Their products.json URL
    type: 'shopify'
  },
  {
    name: 'Competitor B',
    url: 'https://another-store.com/products.json',
    type: 'shopify'
  }
];

const myProducts = [
  { sku: 'SKU-001', name: 'Product A', myPrice: 29.99 },
  { sku: 'SKU-002', name: 'Product B', myPrice: 49.99 },
  { sku: 'SKU-003', name: 'Product C', myPrice: 79.99 }
];
```

**How to find competitor product URLs:** Most Shopify stores expose their product catalog at `https://store-domain.com/products.json`. Try appending `/products.json` to any Shopify competitor's URL.

Replace the placeholder data with:
- Your actual competitor store URLs
- Your own product names, SKUs, and current prices

The matching algorithm uses word overlap -- make sure your product names share key words with the competitor's listing titles.

**Step 2: Set up OpenAI credential**

1. Double-click the **"AI Price Strategy"** node.
2. Add the same OpenAI Header Auth credential (see Template 1, Step 3).

**Step 3: Configure Slack (optional)**

1. Double-click **"Send to Slack"** and add your Slack credential.
2. Default channel: `#pricing`. Create this channel and invite your bot.

**Step 4: Configure Google Sheets (optional)**

1. Double-click the **"Log to Google Sheets"** node.
2. Add a Google Sheets credential (OAuth2 -- n8n will walk you through Google Cloud Console setup).
3. Create a Google Sheet with columns matching the output: competitor, product, your price, their price, difference, timestamp.
4. Select the spreadsheet and sheet in the node configuration.

If you do not need historical logging, delete or deactivate this node.

**Step 5: Test**

1. Make sure at least one competitor URL is valid and returns JSON.
2. Click **Test Workflow** to run manually.
3. Verify that prices are fetched, products are matched, and the AI provides strategy recommendations.

### Customization Tips

- **Monitoring frequency:** Edit "Every 6 Hours" to check more or less frequently.
- **Alert threshold:** In the "Format Alert" code node, the current threshold for "significant" price changes is 10%. Change `Math.abs(parseFloat(m.priceDiffPercent)) > 10` to your preferred percentage.
- **Add non-Shopify competitors:** Modify the "Parse & Match Prices" code node to handle different JSON structures from non-Shopify stores.
- **Improve product matching:** The default matching uses simple word overlap (50% threshold). Edit the matching logic in "Parse & Match Prices" for stricter or looser matching.

---

## 6. Template 4: AI Social Media Content Generator

**File:** `04-ai-social-media-content-generator.json`

**What it does:** Every day at 9 AM, fetches your latest or recently updated Shopify products, sends them to GPT-4o-mini to generate platform-specific social media posts (Instagram caption, Twitter/X tweet, Facebook post), saves all content to a Google Sheets content calendar, and sends a Slack notification with the generated posts for your team to review before publishing.

### Workflow Overview

```
Daily 9AM Trigger
  -> Fetch Recent Products (Shopify API)
    -> Prepare Product Data (Code node)
      -> Has Products? (IF node)
        -> [Yes] AI Generate Social Posts (OpenAI)
          -> Format Content Calendar (Code node)
            -> Save to Google Sheets
            -> Notify Slack for Review
        -> [No] Notify No Products (Slack)
```

### Configuration Steps

**Step 1: Set your Shopify shop domain**

1. Double-click the **"Fetch Recent Products"** node.
2. In the URL field, replace `YOUR-STORE` with your actual Shopify subdomain (e.g., `my-awesome-shop.myshopify.com`).
3. Under **Authentication**, select **Generic Credential Type > Header Auth**.
4. Create or select your Shopify Admin API credential (same as Template 1, Step 1).

**Step 2: Update the product URL in the code node**

1. Double-click the **"Prepare Product Data"** node.
2. Find the line with `https://YOUR-STORE.myshopify.com/products/` and replace `YOUR-STORE` with your actual Shopify subdomain. This is used to generate product links in the social posts.

**Step 3: Set up OpenAI credential**

1. Double-click the **"AI Generate Social Posts"** node.
2. Add the same OpenAI Header Auth credential (see Template 1, Step 3).

**Step 4: Configure Google Sheets**

1. Create a new Google Sheet with a sheet named **"Content Calendar"**.
2. Add these column headers in row 1: `date`, `product`, `platform`, `content`, `imageUrl`, `productUrl`, `status`.
3. Double-click the **"Save to Google Sheets"** node.
4. Add a Google Sheets credential (OAuth2 -- n8n will walk you through Google Cloud Console setup).
5. Select your spreadsheet and the "Content Calendar" sheet.

**Step 5: Configure Slack (optional)**

1. Double-click **"Notify Slack for Review"** and **"Notify No Products"** nodes.
2. Add your Slack credential.
3. Default channel: `#social-media`. Create this channel and invite your bot.

If you do not use Slack, delete or deactivate both Slack nodes.

**Step 6: Test**

1. Click **Test Workflow** to run manually. If you have no recently updated products, temporarily adjust the date filter in the Shopify URL (e.g., change `days: 1` to `days: 30`).
2. Verify that products are fetched, AI generates posts for all 3 platforms, Google Sheets is populated, and Slack receives the notification.
3. Once working, toggle the workflow **Active** to enable the daily schedule.

### Customization Tips

- **Change schedule:** Double-click "Daily 9AM Trigger" to adjust the time or frequency.
- **Number of products per batch:** In the "Prepare Product Data" code node, change `.slice(0, 3)` to process more or fewer products per run.
- **Platform-specific tone:** Edit the system prompt in the "AI Generate Social Posts" node to match your brand voice, add specific hashtags, or adjust character limits.
- **Add more platforms:** Extend the AI prompt to include LinkedIn, Pinterest, or TikTok captions, and update the "Format Content Calendar" code node to add rows for the new platforms.
- **Auto-publish:** Instead of saving to Sheets for review, you could connect directly to social media APIs (e.g., Buffer, Hootsuite, or native platform APIs) for automatic posting.

---

## 7. Template 5: Abandoned Cart Recovery with AI

**File:** `05-abandoned-cart-recovery-ai.json`

**What it does:** Receives Shopify abandoned checkout webhooks in real time, waits 1 hour to avoid annoying customers who return quickly, checks if the cart was already completed, and if still abandoned, uses AI to generate a personalized recovery email referencing the specific products left behind. Sends the email via SMTP, logs the attempt to Google Sheets, then rechecks after 24 hours to track whether the cart was recovered.

### Workflow Overview

```
Shopify Abandoned Cart Webhook
  -> Parse Checkout Data (Code node)
    -> Wait 1 Hour (Delay)
      -> Check Checkout Status (Shopify API)
        -> Evaluate Cart Status (Code node)
          -> Cart Completed? (IF node)
            -> [Yes] Log Already Completed (Google Sheets)
            -> [No] AI Generate Recovery Email (OpenAI)
              -> Format Recovery Email (Code node)
                -> Send Recovery Email (SMTP)
                -> Log Recovery Attempt (Google Sheets)
                  -> Wait 24 Hours (Delay)
                    -> Recheck Checkout Status (Shopify API)
                      -> Evaluate Recovery (Code node)
                        -> Update Recovery Status (Google Sheets)
```

### Configuration Steps

**Step 1: Set up the Shopify webhook**

This template uses a webhook trigger instead of a schedule. You need to register a webhook in Shopify:

1. After importing the template, activate the workflow. n8n will display the webhook URL (e.g., `https://your-n8n-instance.com/webhook/shopify-abandoned-cart`).
2. In your Shopify admin, go to **Settings > Notifications > Webhooks**.
3. Click **Create webhook**.
4. Set:
   - **Event:** `Checkout abandonment`
   - **Format:** `JSON`
   - **URL:** Paste the webhook URL from n8n
5. Save the webhook.

**Step 2: Set your Shopify shop domain**

Three nodes need your shop domain updated:

1. Double-click **"Check Checkout Status"** -- replace `YOUR-STORE` in the URL with your Shopify subdomain.
2. Double-click **"Recheck Checkout Status"** -- same replacement.
3. Both nodes need the Shopify Admin API Header Auth credential (same as Template 1, Step 1).

**Step 3: Set up OpenAI credential**

1. Double-click the **"AI Generate Recovery Email"** node.
2. Add the same OpenAI Header Auth credential (see Template 1, Step 3).

**Step 4: Configure SMTP email**

1. Double-click the **"Send Recovery Email"** node.
2. Add your SMTP credential:
   - **User:** your store email address
   - **Password:** your email password or app-specific password
   - **Host:** your SMTP server (e.g., `smtp.gmail.com`)
   - **Port:** `465` (SSL) or `587` (TLS)
   - **SSL:** enabled

Alternatively, if you use SendGrid, replace this node with an HTTP Request node calling the SendGrid API.

**Step 5: Configure Google Sheets**

1. Create a new Google Sheet with a sheet named **"Recovery Log"**.
2. Add these column headers in row 1: `date`, `checkoutId`, `customerEmail`, `customerName`, `cartTotal`, `products`, `emailSubject`, `status`, `recovered`.
3. Double-click the three Google Sheets nodes (**"Log Recovery Attempt"**, **"Log Already Completed"**, **"Update Recovery Status"**).
4. Add a Google Sheets credential (OAuth2) on each node.
5. Select your spreadsheet and the "Recovery Log" sheet on each node.
6. Replace `YOUR_SPREADSHEET_ID` with your actual spreadsheet ID (found in the Google Sheets URL).

If you do not need logging, delete or deactivate the Google Sheets nodes. The recovery email flow will still work without them.

**Step 6: Test**

1. The easiest way to test is to use n8n's **Test Webhook** feature. Click "Listen for Test Event" on the webhook node.
2. In Shopify, create a test checkout, add items to cart, begin checkout but do not complete it. (Or use Shopify's webhook test feature in Settings > Notifications > Webhooks to send a test payload.)
3. The workflow will wait 1 hour before continuing. For testing, temporarily change the "Wait 1 Hour" node to 1 minute.
4. Verify the full flow: checkout status is checked, AI email is generated, email is sent, and the Google Sheet is updated.
5. Restore the 1-hour wait before activating for production.

### Customization Tips

- **Wait time before sending:** Double-click "Wait 1 Hour" to change the delay. Some stores use 30 minutes, others use 2-4 hours. Test what works best for your audience.
- **Email tone and style:** Edit the system prompt in the "AI Generate Recovery Email" node. You can make it more playful, add a discount offer, or match your brand personality.
- **Add a discount code:** Modify the AI prompt to include a discount (e.g., "Include a 10% discount code COMEBACK10 in the email"). Make sure you create this discount in Shopify first.
- **Multiple follow-ups:** Duplicate the wait + email sequence to send a second follow-up after 48 hours if the cart is still abandoned.
- **Recovery tracking window:** Change the "Wait 24 Hours" node to a longer or shorter period to adjust how long you wait before marking a cart as recovered or not.
- **Use SendGrid instead of SMTP:** Replace the "Send Recovery Email" node with an HTTP Request node calling `https://api.sendgrid.com/v3/mail/send` with your SendGrid API key for better deliverability and tracking.

### Important Notes

- This workflow requires your n8n instance to be publicly accessible (or tunneled) so Shopify can send webhooks to it. If you are running n8n locally, use a tool like ngrok or Cloudflare Tunnel.
- The Wait nodes keep the workflow execution paused. On n8n Cloud this works seamlessly. On self-hosted, make sure your n8n instance stays running and has `EXECUTIONS_PROCESS=main` or proper queue mode configured.
- Be mindful of email sending limits with your SMTP provider. For high-volume stores, consider using a transactional email service like SendGrid or Mailgun.

---

## 8. Troubleshooting

### "No data" or empty output on first node

**Cause:** Credential is not configured or is invalid.
**Fix:** Double-click the node, check that a credential is selected, and test it. For Shopify, verify the access token has the required scopes.

### Shopify returns 401 Unauthorized

**Cause:** Invalid API access token or missing scopes.
**Fix:**
1. Regenerate the token in Shopify Admin > Settings > Apps > Develop apps.
2. Ensure the required scopes are enabled (`read_orders`, `read_products`).
3. Update the token in your n8n credential.

### OpenAI returns 401 or 429

**Cause:** Invalid API key (401) or rate limit / insufficient credits (429).
**Fix:**
- 401: Regenerate your API key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys) and update the credential.
- 429: Check your OpenAI billing at [platform.openai.com/account/billing](https://platform.openai.com/account/billing). Add credits if your balance is zero.

### IMAP connection fails (Template 2)

**Cause:** Wrong credentials, IMAP not enabled, or app password required.
**Fix (Gmail):**
1. Enable IMAP: Gmail Settings > See all settings > Forwarding and POP/IMAP > Enable IMAP.
2. Generate an App Password: [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). Use this instead of your regular password.
3. If you have 2FA disabled, you may need to enable "Less secure app access" (not recommended -- use App Passwords instead).

### Slack node says "channel_not_found"

**Cause:** The channel does not exist or the bot is not a member.
**Fix:**
1. Create the channel in Slack.
2. Invite the bot: `/invite @YourBotName` in the channel.
3. Verify the channel name matches exactly (no typos, include `#`).

### Competitor products.json returns 403 or empty

**Cause:** The store has disabled public product JSON access.
**Fix:** Not all Shopify stores expose `/products.json`. Try the URL in a browser first. If it is blocked, you will need to find an alternative data source or remove that competitor from your list.

### Workflow runs but sends no Slack message or email

**Cause:** Output nodes are not connected or credentials are missing.
**Fix:** Check the connection lines in the canvas. Ensure there is a line from the format node to the output node. Verify credentials on all output nodes.

### Code node throws "Cannot read property of undefined"

**Cause:** The previous node returned unexpected or empty data.
**Fix:** Click the previous node and inspect its output. Common causes:
- Shopify returned zero orders (new store or no sales yesterday)
- OpenAI response format changed
- Competitor URL returned non-JSON data

Add error handling by wrapping code in try/catch blocks if needed.

---

### Google Sheets returns "Permission denied" or "Spreadsheet not found"

**Cause:** OAuth2 credential is not configured, or the spreadsheet ID is wrong.
**Fix:**
1. Re-authenticate the Google Sheets credential in n8n. Follow the OAuth2 flow to grant access.
2. Verify the spreadsheet ID matches -- copy it from the URL: `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID_HERE/edit`.
3. Make sure the sheet name matches exactly (case-sensitive).

### Webhook not receiving data (Template 5)

**Cause:** n8n instance is not publicly accessible, or webhook URL is incorrect.
**Fix:**
1. Ensure your n8n instance is accessible from the internet. Shopify cannot send webhooks to `localhost`.
2. Use ngrok or Cloudflare Tunnel for local development: `ngrok http 5678`.
3. Verify the webhook URL in Shopify matches exactly what n8n shows.
4. Check Shopify's webhook logs in Settings > Notifications > Webhooks for delivery failures.

### Wait node causes execution timeout (Template 5)

**Cause:** Self-hosted n8n may not persist waiting executions across restarts.
**Fix:**
1. Ensure you are using n8n v1.0+ with proper execution persistence.
2. Set `EXECUTIONS_PROCESS=main` in your environment variables, or use n8n's queue mode with Redis.
3. On n8n Cloud, Wait nodes work without additional configuration.

---

## 9. Support

If you run into issues not covered above:

- **Email:** ying@superTask.io
- **Response time:** Within 48 hours on business days.

When contacting support, please include:
1. Which template you are setting up (1, 2, 3, 4, or 5)
2. Which node is failing (name from the canvas)
3. The error message (screenshot or copy-paste)
4. Your n8n version (found in Settings > About)

---

*Thank you for your purchase. These templates are designed to save you hours of manual work every week. If they provide value for your store, a review on Gumroad would be greatly appreciated.*
