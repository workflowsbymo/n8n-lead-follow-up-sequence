# n8n Lead Follow-up Sequence

Two n8n workflows that follow up on Hot and Warm leads who have not replied, and stop the moment they do.

The demo business is Bright Smile Dental, a private dental clinic in Lekki, Lagos. The leads come from a Google Sheet that a lead-capture workflow fills in.

## The problem it solves

A lead that enquires and then hears nothing usually goes cold. Following up by hand is easy to forget, and following up after the lead has already replied looks careless. This build sends a short, relevant follow-up on a schedule, and stops the instant the lead answers.

## What it does

- Hot and Warm leads who have not replied get up to 3 follow-up emails: 1, 3 and 7 days after they came in.
- When a lead replies, the sequence stops for that lead and the team gets an alert email.
- If a lead replies "STOP", they are marked Unsubscribed and never emailed again.
- Closed or unsubscribed leads are ignored, so old leads never trigger alerts.
- Cold leads are never followed up.

## How it works

### Workflow A: Follow-up Sequence (`follow-up-sequence.json`)

1. **Every day 9am** (Schedule Trigger). The workflow timezone is Africa/Lagos.
2. **Get leads** (Google Sheets). Reads every row of the Leads tab.
3. **Pick leads due** (Code). Keeps only the leads that are due a follow-up. A lead is due when all of these are true:
   - the score is Hot or Warm
   - the status is empty or `New`
   - fewer than 3 follow-ups have been sent
   - enough time has passed since `received_at` (1 day for follow-up 1, 3 days for follow-up 2, 7 days for follow-up 3)
4. **Write follow-up** (Basic LLM Chain with an OpenAI Chat Model, `gpt-4o-mini`, temperature 0.4, JSON output). Writes the subject and body for follow-up 1, 2 or 3:
   - Email 1: a short, friendly note that says what happens at a first visit in general terms, then an invitation to book.
   - Email 2: gently addresses a common worry (cost, comfort or time) in general terms, and invites questions.
   - Email 3: a short, friendly last check-in that says it is the last email unless they reply.
   - The AI never gives health advice, prices or time estimates; the prompt forbids it.
5. **Build email** (Code). Reads the AI's JSON. If it cannot be read, it uses a safe fallback text so the follow-up still goes out.
6. **Send follow-up** (Gmail). Wraps the AI text in a fixed template: greeting, booking link, sign-off and the STOP line.
7. **Update lead** (Google Sheets). Writes `follow_ups_sent`, `last_follow_up_at` and `status` back to the lead's row. After the third email the status becomes `Sequence done`.

### Workflow B: Stop on Reply (`stop-on-reply.json`)

1. **New email** (Gmail Trigger). Polls every minute for new messages.
2. **Who replied** (Code). Finds the sender's address, ignores your own emails, and checks whether the reply says STOP.
3. **Find lead** (Google Sheets). Looks the sender up by the `email` column. If there is no match, the run ends here.
4. **Stop sequence** (Google Sheets). Sets `status` to `Replied`, or `Unsubscribed` if the reply said STOP.
5. **Alert team** (Gmail). Emails you who replied, what they asked for and their reply. It runs once per reply.

## Why the timing rules are in code and the AI only writes

When to send, to whom, and how many times are rules. They must behave the same way every time, and they must be easy to read and change. They live in the `Pick leads due` code node, in three constants at the top.

The AI does the one thing code cannot do well: write a short email that sounds human and fits the service. If the AI returns something unreadable, `Build email` falls back to a plain message, so a lead is never skipped because of a bad AI response.

## Google Sheet columns

Workflow A and B expect a sheet with a tab named `Leads` and these headers in row 1:

| Column | Filled by |
| --- | --- |
| `received_at` | your lead-capture workflow (ISO date and time) |
| `name` | your lead-capture workflow |
| `first_name` | your lead-capture workflow |
| `email` | your lead-capture workflow |
| `phone` | your lead-capture workflow |
| `service` | your lead-capture workflow |
| `budget` | your lead-capture workflow |
| `location` | your lead-capture workflow |
| `message` | your lead-capture workflow |
| `score` | your lead-capture workflow (`Hot`, `Warm` or `Cold`) |
| `reason` | your lead-capture workflow |
| `reply_opening` | your lead-capture workflow |
| `status` | these workflows (`New` or empty, `Replied`, `Unsubscribed`, `Sequence done`) |
| `follow_ups_sent` | Workflow A |
| `last_follow_up_at` | Workflow A |
| `replied_at` | Workflow B (when the lead replied or asked to STOP) |

Put `Closed` in `status` for any old rows you do not want followed up.

## Setup

1. Create the Google Sheet above and add a few test leads with a Hot or Warm score, using email addresses you control.
2. In n8n, import `follow-up-sequence.json` and `stop-on-reply.json` (paste the JSON onto an empty canvas, or use Import from file).
3. Connect your credentials: Google Sheets OAuth2, Gmail OAuth2 and an OpenAI API key (or your n8n AI credit).
4. In the four Google Sheets nodes (`Get leads`, `Update lead`, `Find lead`, `Stop sequence`), replace `PASTE_YOUR_SHEET_URL` with your sheet URL and select the `Leads` tab.
5. Replace `YOUR_GMAIL_ADDRESS` in two places: the `OWN_EMAIL` line in `Who replied`, and the `To` field of `Alert team`.
6. Replace `YOUR_BOOKING_LINK` in `Send follow-up` with your booking link.
7. Set the workflow timezone (Workflow settings) to your own.
8. Test with `TEST_MODE = true` in `Pick leads due`. Follow-ups are then minutes apart instead of days apart. Run Workflow A manually with Execute workflow.
9. When you are happy, set `TEST_MODE = false` and publish both workflows.

## Tested live

Run with `TEST_MODE = true` (follow-ups a minute apart instead of days).

- The sequence sent 3 different follow-ups to each Hot and Warm test lead and stopped after the 3rd (status `Sequence done`). The Cold lead got nothing, and a fourth run sent nothing.
- A reply detected by the live Gmail trigger stopped the sequence. The trigger marked the lead `Replied` and alerted the team, and a re-run of Workflow A sent nothing to that lead.
- A STOP reply marked the lead `Unsubscribed`, again through the live trigger.
- Fix made during testing: the first version of `Who replied` returned an array in "Run Once for Each Item" mode, which n8n rejects, so the first live polls failed. It now returns a single item, or `null` for your own emails.

**Known limits**

- STOP is detected in the first 300 characters of a reply. A very long reply that quotes the original email could hide it.
- `Find lead` returns every row with the same email address, so a lead who appears in several rows has all of them updated.
- The follow-up prompt asks for a general "booking takes a minute" line, so the AI sometimes writes that. Remove it from the prompt if you do not want any time wording.

## Screenshots

Workflow A, overview:

![Workflow A canvas](screenshots/workflow-a-canvas.png)

Workflow A, in two close-ups:

![Workflow A, first half](screenshots/workflow-a-canvas-part-1.png)

![Workflow A, second half](screenshots/workflow-a-canvas-part-2.png)

Workflow B:

![Workflow B canvas](screenshots/workflow-b-canvas.png)

The three follow-up emails for one lead:

![Follow-up email 1](screenshots/follow-up-email-1.png)

![Follow-up email 2](screenshots/follow-up-email-2.png)

![Follow-up email 3](screenshots/follow-up-email-3.png)

The team alert when a lead replies:

![Lead replied alert](screenshots/lead-replied-alert.png)

The sheet after the tests (email column hidden):

![Sheet status columns](screenshots/sheet-status.png)
