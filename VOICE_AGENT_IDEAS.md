# Voice Agent Ideas

Ideas for voice-enabled data agents and voice add-ons for business websites.
Each idea lists who it's for, what it does, the data it needs, and what makes it hard.

---

## A. Voice-enabled data agents (internal / analytics)

### 1. "Ask the Dashboard"
- **For:** Managers who won't open a BI tool.
- **What:** Ask "How did sales in Poland do last week vs the week before?" and get a spoken answer plus a chart on screen.
- **Data:** Warehouse (BigQuery, Postgres, Snowflake) or Google Sheets; text-to-SQL over a curated semantic layer.
- **Hard part:** Wrong answers sound confident. Read back the metric definition and date range used ("Net revenue, Dec 1–7, excluding refunds").

### 2. Morning Voice Briefing
- **For:** Founders, sales leads, traders.
- **What:** A 90-second spoken summary of KPIs, anomalies, and calendar, played on a phone or smart speaker. Follow-up questions allowed ("Why is churn up?").
- **Data:** KPIs + anomaly detection, calendar, inbox highlights, or market data (watchlist moves, sentiment, economic calendar).
- **Hard part:** Choosing what *not* to say. Rank by deviation from normal.

### 3. Hands-Free Data Entry
- **For:** Warehouse staff, field technicians, inspectors, drivers.
- **What:** "Pallet 14, received 32 boxes, two damaged" becomes a structured row in a sheet or ERP, with read-back confirmation.
- **Data:** Write access to a sheet / inventory system; fixed schema.
- **Hard part:** Noisy environments and numbers. Always confirm before writing.

### 4. Voice SQL / Spreadsheet Copilot
- **For:** Analysts multitasking.
- **What:** "Filter to Q3, group by region, add a margin column" applied live to a spreadsheet or notebook.
- **Hard part:** Undo must be trivial; show a diff of every change.

### 5. Meeting-to-Metrics Agent
- **For:** Teams that make decisions in calls.
- **What:** Listens to a meeting, and when someone asks "what was our CAC last month?" it answers in real time, then logs action items with owners.
- **Hard part:** Knowing when to speak up vs. stay silent; consent and recording rules.

### 6. Voice Trading / Portfolio Assistant
- **For:** Retail traders, personal use.
- **What:** "What's moving in my watchlist?", "Set an alert if NVDA drops below 120", "What's the sentiment on TSLA today?"
- **Data:** Market data, watchlists, alerts, social sentiment.
- **Hard part:** Never execute trades by voice without an explicit second confirmation; disclaim that it's not advice.

---

## B. Voice supplements for a business website (customer-facing)

### 7. Voice Concierge / Product Finder
- **What:** A "Talk to us" button. Visitor says "I need running shoes for flat feet under $150" and the agent filters the catalog and shows results.
- **Data:** Product catalog with good attributes; site search API.
- **Value:** Higher conversion for people who don't know the right filters.

### 8. Voice Booking & Scheduling
- **For:** Clinics, salons, restaurants, consultants, repair shops.
- **What:** Books, reschedules, cancels by voice on the website *and* the phone line, using the same backend.
- **Data:** Calendar / booking system, services list, opening hours.
- **Value:** Captures after-hours calls that currently go to voicemail.

### 9. AI Phone Receptionist
- **What:** Answers the business phone number: FAQs, opening hours, order status, takes messages, routes urgent calls to a human with a summary.
- **Data:** FAQ / knowledge base, order system lookup, escalation rules.
- **Hard part:** Clean handoff to humans; never trap the caller.

### 10. Order Status & Support Line
- **What:** "Where's my order?" → verifies identity (order number + email/zip), reads tracking status, handles returns.
- **Data:** Order DB, shipping APIs, returns policy.
- **Hard part:** Identity verification without collecting sensitive data by voice.

### 11. Lead Qualification Agent
- **For:** B2B, real estate, agencies.
- **What:** Talks to inbound visitors, asks qualifying questions (budget, timeline, size), books a sales call, pushes a summary to the CRM.
- **Value:** Sales team only talks to qualified leads.

### 12. Voice Page Guide / Accessibility Layer
- **What:** Visitors can say "read me the pricing", "go to contact", "fill in my name". Helps visually impaired users and older customers.
- **Hard part:** Must work with existing page structure; good ARIA markup helps a lot.

### 13. Multilingual Voice Front Desk
- **What:** Same concierge, but detects the visitor's language and responds in it (e.g., Polish / English / German / Ukrainian).
- **Value:** Opens a business to customers it currently can't serve.

### 14. Voice Onboarding for SaaS
- **What:** New users talk through setup ("Connect my Shopify, import last 90 days") instead of reading docs.
- **Value:** Lower time-to-value, fewer support tickets.

### 15. Voice Feedback & Surveys
- **What:** After a purchase or visit, a short spoken conversation replaces a 10-question form; agent extracts ratings, themes, and quotes.
- **Value:** Higher response rates and richer answers than forms.

---

## C. Niche / vertical ideas

| Idea | Who | One-liner |
|---|---|---|
| Restaurant phone ordering | Restaurants | Takes takeout orders by phone, sends to POS |
| Real-estate listing agent | Agencies | "Show me 2-bed flats near the center under 600k" + books viewings |
| Clinic intake | Healthcare | Pre-visit symptom and history intake (needs compliance review) |
| Hotel room assistant | Hospitality | Room service, checkout, local recommendations |
| Car dealership service line | Auto | Books service, quotes common repairs, status updates |
| Property management line | Landlords | Logs maintenance requests with photos via follow-up SMS |
| E-commerce returns agent | Retail | Handles returns end-to-end with label generation |
| Internal HR / policy bot | Companies | "How many vacation days do I have left?" |

---

## Suggested starting point

If building one first, the best tradeoff of value vs. difficulty is usually:

1. **AI Phone Receptionist (#9) + Booking (#8)** for a local service business — clear ROI (missed calls → bookings), narrow scope, easy to measure.
2. **Ask the Dashboard (#1)** for an internal tool — reuses existing data, impressive demo, but needs a curated metrics layer to be trustworthy.

### Common building blocks
- **Speech:** streaming STT + TTS (or a realtime speech-to-speech model) for low latency.
- **Brain:** an LLM with tool calling; each idea above is mostly a set of 3–8 tools.
- **Channels:** web widget (WebRTC), phone (SIP/Twilio-style telephony), smart speaker.
- **Must-haves:** read-back confirmation before any write, human handoff, call/transcript logging, latency under ~800 ms per turn.
