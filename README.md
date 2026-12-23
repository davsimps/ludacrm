# LudaCRM with Power Dialer

A CRM built for our own sales team, made for cold calling small businesses. It housed all our leads, a power dialer in the browser, call recording, and an AI sales coach that reviews our calls.

I built it in 2026 for Luda, the company I co-founded, and we used it every day. I taught myself to build it using Claude Code and Cursor.

At Luda I made 2,000+ cold calls and booked 50+ discovery calls. LudaCRM held 5,000+ leads.

The code is private. This repo is a walkthrough of what it does and how it's built. Happy to demo it live.

![The power dialer: call a lead, take notes, log the outcome, and the next lead dials automatically](media/dialer.gif)

Screens show demo data. Every business, person, phone number, email, call stat and coaching result is made up.

## What it does

- **Pipeline:** leads, follow-ups, prospects and won clients in one place, with bulk edits and a CSV import that catches duplicates by phone number
- **Power dialer:** call down a filtered queue straight from the browser, with auto-advance to the next lead, a keypad, one-click outcomes and notes from earlier calls on screen
- **Recording:** every outbound call is recorded on two channels, so the rep and the lead are kept apart
- **Sales Coach:** send any recorded call to be transcribed with speakers separated, then Claude rates it Weak, Solid or Strong on opening, discovery, objection handling, value framing and the close, with the reasoning, one specific fix for each, and advice for the next call
- **Follow-up emails:** Claude drafts the post-call email and it's sent from our own Gmail
- **Dashboard:** dials, connects and demos per rep, by day and by week

## A closer look

**Dashboard.** Daily and weekly activity per rep, so we always knew where the week stood.

![Dashboard with weekly dials, connects and demos per rep](media/dashboard.png)

**Dialer.** Pick a queue (new, called, or due follow-ups), call, write notes, and log one of nine outcomes. Some outcomes open a follow-up scheduler, and with auto-dial on, the next lead rings after a three-second countdown.

![Dialer during a call](media/dialer.png)

**Sales Coach.** The scorecard ties every rating to something that was actually said on the call, and each "try this instead" is a line you could say word for word next time.

![Sales Coach scorecard for a call](media/sales-coach.png)

![Sales Coach value framing, close and summary](media/sales-coach-summary.png)

<details>
<summary>More screens: leads, follow-ups, email outreach</summary>

![Leads list with status tabs and filters](media/leads.png)

![Follow-up queue](media/follow-ups.png)

![Email outreach with drafted follow-up emails](media/email-outreach.png)

</details>

## How it works

```mermaid
flowchart LR
  A[Browser dialer] -- voice token --> B[Edge Function]
  A -- Twilio Voice SDK --> C[Twilio]
  C -- dial + dual-channel recording --> D[Lead's phone]
  C -- recording ready --> E[Webhook: link recording to call]
  E --> F[(Postgres)]
  A -- Send to Sales Coach --> G[AssemblyAI]
  G -- transcript webhook --> F
  A -- Get scorecard --> H[Claude]
  H --> F
```

- **Calling.** The browser gets a short-lived Twilio token from a Supabase Edge Function, then places the call with the Twilio Voice SDK. Twilio asks another function how to route the call, which dials the lead with the rep's number and records both sides on separate channels. When the recording is ready, Twilio calls a webhook that attaches it to the call log.
- **Coaching.** Transcription and scoring run when a rep asks for them, not on every call, which kept costs down. AssemblyAI transcribes the recording with speakers separated, sentiment, people and topics, and posts the result back to a webhook. A scheduled job picks up any transcript that got stuck. Claude then scores the call against a fixed five-part rubric and returns structured JSON that the page renders.
- **Inbound calls.** When a lead calls back, the call rings the rep's cell, sends us a Telegram alert with who's calling, and goes to a recorded voicemail if nobody picks up.
- **Security.** Every public webhook checks a signature or a shared secret before it does anything. Row-level security limits every table to the two team accounts, and a GitHub Action backs up the database every night.

## Stack

TypeScript · React · Vite · Tailwind · Supabase (Postgres, Auth, Edge Functions, pg_cron) · Twilio Voice · AssemblyAI · Claude API · Gmail API · Vercel

Built with Cursor and Claude Code: about 18,000 lines across 16 pages, 10 Edge Functions and 39 database migrations.

## Why I built it

We were cold calling every day, and off-the-shelf CRMs were either too heavy or too expensive for a two-person team. Building our own let us shape it around exactly what we needed out of it.

## What I learned

- Reviewing your own calls is the fastest way to get better at sales. The scoring and transcript features made it a daily habit.
- Build exactly what you need and nothing more. Everything in it came from a real problem we hit while calling.

## Status

In use until Luda wound down in December 2026.

[davsimps.com](https://davsimps.com) · [LinkedIn](https://linkedin.com/in/davsimps)
