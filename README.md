# AI Lead Qualifier for Dubai Real Estate (n8n)

An AI automation built with **n8n** that reads property enquiries in English or Arabic, extracts the key details with an **LLM (Groq)**, scores each lead with **fixed rules**, logs it in **Google Sheets** and sends an **instant email alert** for hot leads.

**AI reads, rules decide:** the AI only extracts details. The score comes from simple rules, so results stay consistent and easy to explain.

![Workflow](workflow.png)

## The problem
Real estate agents receive many enquiries every day. Serious buyers and tenants can get lost among "just checking prices" messages, and replying late can lose a deal.

## How it works
1. **Property Enquiry Form** – a buyer or tenant submits their name, phone and message.
2. **AI: Extract Lead Details** – an LLM (Groq, `openai/gpt-oss-20b`) returns JSON with intent, property type, bedrooms, areas, budget, timeline, payment type, language, missing information and a suggested follow-up question.
3. **Score Lead (Rules)** – a JavaScript node scores the lead:

   | Rule | Points |
   |---|---|
   | Budget given | 30 |
   | Moving within 3 months | 30 |
   | Area given | 20 |
   | Cash or mortgage mentioned | 10 |
   | Phone number given | 10 |

   **80+ = Hot · 40–79 = Warm · below 40 = Cold**
4. **Save to Lead Log** – every lead is added to a Google Sheet.
5. **Is Hot Lead?** – hot leads send an email alert to the agent. Warm and cold leads are only logged.

The automation never replies to customers by itself. The agent stays in control.

## Tech used
- n8n (self-hosted in Docker)
- Groq LLM via n8n's Basic LLM Chain
- Google Sheets and Gmail (Google Cloud OAuth 2.0)
- JavaScript (Code node) for parsing and scoring

## Test result
Tested with 10 made-up enquiries (`sample_property_enquiries.csv`), including an Arabic message, unclear questions and a spam-like message:

- Result: _fill in after testing_

## What I learned
- **AI reads, rules decide.** Fixed rules keep the score consistent and easy to explain.
- **LLM output isn't always clean JSON.** The Code node takes only the part between `{` and `}` before parsing it.
- **Free AI limits matter.** One AI call per lead extracts everything, including the follow-up question.
- **Google OAuth in "Testing" mode expires after 7 days**, so the credential needs reconnecting or the app needs publishing.

## Run it yourself
1. Run n8n: `docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`
2. Open http://localhost:5678 and import `lead-qualifier.json` (menu ⋯ → Import from file).
3. Add your own credentials: a Groq API key, and a Google OAuth client with the Sheets, Drive and Gmail APIs enabled.
4. Create a Google Sheet named **Lead Log** with these headings in row 1:
   `Received, Name, Phone, Intent, Areas, Budget AED, Timeline, Payment, Language, Score, Status, Missing Info, Suggested Follow-up`
5. Select your sheet in **Save to Lead Log** and set your own email in **Alert Agent by Email**.

No credentials or API keys are stored in this repository. All data in this project is made up.

## Next steps
- Take enquiries from WhatsApp or email
- Send the agent a weekly summary of leads
- Store leads in a database instead of Google Sheets

---
Built by **Amina Nihala K** – [Portfolio](https://nihala32.github.io/) · [LinkedIn](https://www.linkedin.com/in/amina-nihala-670538222/)
