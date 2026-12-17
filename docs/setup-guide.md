# Harrow Vale Homes lead engine: free n8n workflow guide

## What this is

This free n8n workflow takes a new home enquiry from any source, saves it, gives it an owner and drafts a reply for a person to send. It passed 82 checks on a local n8n 2.50.11. Airtable, Gemini and email were stand ins in those tests.

**Harrow Vale Homes is an invented sample business.** It sells new homes in Leicestershire at £240,000 to £420,000, with three sales people. In the brief it gets about 180 leads a month: portals 70, website 60, Meta forms 35 and phone 15. The first reply takes 9 hours on average, and about 40% of enquiries arrive on evenings or weekends.

![The enquiry journey before and after](diagram-before-after.png)

The two measures are time to first reply and enquiry to viewing rate, both by source. This helps test the belief that portal leads are poor, rather than guess.

## Set it up

Allow about an hour. You need n8n, an Airtable account, a Gemini API key and an email account that can send by SMTP.

### 1. Build the Airtable tables

Create one base with these four tables. Spell the names exactly, capitals included. The first field in each row is the primary field.

| Table | Fields and types |
| --- | --- |
| Contacts | Contact key (text), Name (text), Email (email), Phone (phone), Marketing consent (checkbox), Consent source (text), Consent updated at (date and time), Possible duplicate (checkbox) |
| Sales team | Name (text), Email (email), Active (checkbox), Works weekends (checkbox), Last assigned at (date and time) |
| Enquiries | Enquiry key (text), Contact (link to Contacts), Contact key (text), Name (text), Source (single select), Sources seen (text), Development (text), Message (long text), Latest message (long text), Message hashes (long text), Status (single select), Owner (link to Sales team), Owner name (text), Received at, Last touch at, Reply due at, First reply at (all date and time), Minutes to first reply (number, whole), Had viewing (checkbox), Overdue alert sent (checkbox), AI summary (long text), Draft reply (long text), AI status (text), Touches (number, whole), Reply token (text) |
| Activities | Activity (text), Enquiry (link to Enquiries), Type (single select), Detail (long text), At (date and time) |

The choices for each single select field:

- Source: Rightmove, Zoopla, OnTheMarket, Website, Meta form, Phone, Other
- Status: New, Replied, Viewing booked, Reserved, Exchanged, Closed lost
- Type: New enquiry, Repeat contact, Alert failed

Add your sales people to Sales team, tick Active, and tick Works weekends where true. Then create an Airtable personal access token with `data.records:read` and `data.records:write` for this base only.

### 2. Import the workflow

In n8n, create a workflow, choose Import from File and pick `harrow-vale-lead-engine.json`.

### 3. Create five credentials

| Name | n8n type | What goes in it | Used by |
| --- | --- | --- | --- |
| Lead webhook key | Header Auth | Header name `X-Lead-Key`, value a long random key you make up | Lead webhook |
| Phone form login | Basic Auth | A user name and strong password for sales | Phone lead form |
| Airtable token | Header Auth | Header name `Authorization`, value `Bearer` then a space then your token | Every Airtable step |
| Gemini API key | Header Auth | Header name `x-goog-api-key`, value your key | Ask Gemini |
| Email (SMTP) | SMTP | Your mail server, port, user and password | Every email step |

Open any step with a red warning and pick the matching credential. The workflow file holds no keys.

### 4. Change the settings and publish

Open the **Settings** step, edit the block at the top (next section), save and publish. On older n8n versions this is the Active switch.

### 5. Send a test lead

```
curl -X POST https://YOUR-N8N-ADDRESS/webhook/harrow-lead \
  -H "X-Lead-Key: YOUR-KEY" -H "Content-Type: application/json" \
  -d '{"source":"website","name":"Sam Sample","email":"sam@example.com","phone":"07700 900123","development":"Example Meadow","message":"Can I view this weekend?","marketing_consent":"no"}'
```

You should get a `saved` answer, a row in Contacts and Enquiries, and an alert email to the assigned sales person.

## Settings and parameters

Everything you are likely to change sits in one block in the Settings step.

| Setting | Default | What it does and how to change it |
| --- | --- | --- |
| companyName | Harrow Vale Homes | Signs off the draft reply |
| airtableBaseId | appXXXXXXXXXXXXXX | Replace with your base ID, found in the base web address |
| publicWebhookUrl | https://YOUR-N8N-ADDRESS/webhook | Used to build the "I have replied" link |
| fromEmail | leads@example.com | Sender of every alert |
| managerName, managerEmail | Dan, manager@example.com | Gets overdue lists, reports, errors and unowned leads |
| timeZone | Europe/London | Any standard time zone name. Also change it in the workflow settings |
| replyTargetMinutes | 60 | Working minutes allowed before a lead is overdue |
| openingHours | Weekdays 09:00 to 17:30, weekends 10:00 to 16:00 | 1 is Monday, 7 is Sunday. Delete a day to mark it closed |
| closedDates | 25, 26, 28 December 2026 and 1 January 2027 | Add your holidays each year, in the same format as the dates already there |
| developments | Example Meadow, Example Fields | Your site names. Other names are kept in the message |
| repeatWindowDays | 30 | A second enquiry inside this time joins the open one |
| retryWindowMinutes | 60 | The same message again inside this time is ignored |
| closedStatuses | Exchanged, Closed lost | Statuses that end an enquiry |
| geminiModel | gemini-3.5-flash-lite | Change if Google retires the model |
| airtableApi, geminiApi | The official addresses | Leave alone unless you use a proxy or a test server |

The timers live in their own steps. The overdue check runs every 30 minutes from 08:00 to 18:30, and the report runs Mondays at 08:00.

### What the lead address accepts

Send a POST to `/webhook/harrow-lead` with JSON. An email or a phone number is required.

| Field | Notes |
| --- | --- |
| source | rightmove, zoopla, onthemarket, website, meta, facebook, instagram or phone. Anything else becomes Other |
| name, email, phone | UK numbers starting 0 are stored as +44. Other countries need the + and country code |
| development | Must match your list to fill the field |
| message | Kept up to 2,000 characters, plus any details that could not be read |
| marketing\_consent | yes or no. Leave it out if you did not ask, and the saved answer stays |
| raw\_text | A whole portal email. Lines such as `Name:`, `Email:`, `Phone:` and `Message:` are read from it |
| website\_url | A hidden spam trap. Leave it empty on real forms |

Answers: 200 with `saved`, `repeat`, `already_received` or `received` (spam trap), 422 `rejected` when there is no usable contact detail, 403 for a wrong key, and 500 when something failed and the sender should try again.

Sales can also add phone leads at `/form/harrow-phone-lead` after signing in.

## Assumptions and choices

These are guesses until a real client confirms them.

| Assumed | Why it matters | Ask the client |
| --- | --- | --- |
| Sales cover weekends, and only people ticked for weekends get weekend leads | Sets who is assigned and when a reply is due | Who covers weekends? |
| A one hour working time target is right | Drives the overdue list | What reply time do you want to promise? |
| Leads are shared in turn | A repeat buyer stays with their owner | Should sales be split by development instead? |
| Email is the best way to alert sales | A busy person may miss it | Would a text or Teams message be better? |
| Same phone but different email means two people | Avoids merging partners or family | Who checks flagged contacts? |
| The team will press "I have replied" | Without it there is no reply time | Who makes sure it happens? |
| Someone ticks Had viewing in Airtable | The viewing rate depends on it | Who owns that tick? |

### What we built and what we left out

| Choice | Reason |
| --- | --- |
| Save the lead first, ask the AI second | An AI outage never loses a lead |
| AI writes a short summary and picks topics only | The draft uses approved sentences, so it cannot quote a price or promise a home |
| A person sends every reply | Buyers never receive automatic messages from this workflow |
| A button records the reply | Email scanners open links, so opening alone records nothing |
| No automatic reassignment | As asked in the brief. The manager decides |
| Contact details are removed from the message before the AI sees it | Less personal data leaves your systems. It is a pattern match, so it is not perfect |

Left out: live portal and Meta connectors, a dashboard, text messages and automatic replies.

## Tests and results

All 82 counted checks passed on 14 December 2026 with n8n 2.50.11 on our own machine. Airtable, Gemini and email were local stand ins that we wrote. Field names and value types were also written to a real Airtable base and accepted. The full workflow has not run against real Airtable, Gemini or a real mail server.

| Scenario | What happened | Result |
| --- | --- | --- |
| Missing or wrong key | Refused, nothing saved | Passed |
| Normal lead | Saved, assigned, sales alerted, draft stored, nothing sent to the buyer | Passed |
| Same form sent twice | Answered as already received | Passed |
| Same buyer from a second portal | Joined the open enquiry, same owner told | Passed |
| Phone only contact later gives an email | Matched and updated | Passed |
| Same phone, different email | Kept separate and flagged | Passed |
| Empty, broken or wrong type input | Refused with 422 or an error, nothing saved | Passed |
| Spam trap filled in | Answered politely, nothing saved | Passed |
| Attempts to inject formulas, email headers or AI instructions | Rejected or ignored | Passed |
| AI invents a price | Summary thrown away | Passed |
| AI down or unreadable | Lead saved with a standard draft | Passed |
| Airtable down | Sender gets an error, manager emailed, retry saves once | Passed |
| Email down | Lead saved and the failure logged | Passed |
| Reply link: wrong token, unknown ID, second press | Refused or not overwritten | Passed |
| Six leads in a row | Shared evenly in turn | Passed |
| 123 overdue leads | One list, flagged in tens, not repeated | Passed |
| 121 leads in the weekly report | All pages counted | Passed |
| Mistyped phone, email or site name | Kept in the message for sales | Passed |
| Friday night, Christmas, both clock changes, nobody on duty | Correct due time, or left for the manager | Passed |
| Phone form and reply button in a real Chrome browser | Worked, and a bad number was not reported as saved | Passed |

The count is 70 workflow checks, 9 date and time checks and 3 browser checks. The test kit is not included here.

### One test that fails without a setting

We sent the same new buyer twice at the same instant, using a stand in that does not protect against this. With no limit, all 3 runs made two contacts, two enquiries and two alerts. With `N8N_CONCURRENCY_PRODUCTION_LIMIT=1`, all 3 runs made one of each. Set this on self hosted n8n. It is not a setting you can change on n8n Cloud.

## Troubleshooting

Start in the n8n Executions tab. Open the failed run and look for the red step.

| What you see | Likely cause | Fix |
| --- | --- | --- |
| 403 from the lead address | Wrong or missing `X-Lead-Key` | Match the header name and value to the credential |
| 404 from the lead address | Workflow not published, or a test address in use | Publish and use the address starting `/webhook/` |
| 422 rejected | No usable email or phone | Check what the form is sending |
| Airtable step says 401 or 403 | Token missing `Bearer`, or no access to the base | Recreate the credential |
| Airtable step says 404 or 422 | Wrong base ID, or a table or field name differs | Compare with the setup tables |
| Airtable step says 429 | Too many calls, or the plan limit is used up | Slow the sender, or move to a paid plan |
| AI status starts with fallback | Gemini key, billing, model name or an unreadable answer | The lead is safe. Check the Ask Gemini step |
| No alert emails, Activities shows Alert failed | SMTP details or sign in blocked | Test the email credential |
| Everyone is Unassigned | No one ticked Active, or no weekend cover | Update Sales team |
| Reply link says not valid | Old link, wrong base ID or wrong public address | Use the newest email and check Settings |
| Times look an hour out | Time zone differs in Settings and workflow settings | Set both the same |

### What broke while building it

- The phone form showed raw code after saving. It now shows a plain sentence.
- A mistyped phone number was silently dropped when the email was good. It is now kept in the message.
- A contact typed into Airtable by hand could be duplicated. Matching now handles it.
- A failed activity log could stop the sales alert. Logging no longer blocks it.
- Two identical new leads at the same instant could create duplicates. See the setting in the tests section.

### Where it stops and needs your own work

- A buyer who writes again after you replied does not restart the reply timer. The owner gets an email.
- Reply time is clock time, including nights, and only counts when the button is pressed.
- Each overdue lead is listed once. If flagging fails, it may be listed again.
- A long outage can send many error emails, and none can arrive if email itself is down.
- A number typed by hand into Airtable matches only in the +44 form.

## Make it yours and go live

### Adapting it

| If you | Change |
| --- | --- |
| Use portal emails | Add an email trigger that posts the text as `raw_text` with the source |
| Use Meta lead forms | Add n8n's Facebook Lead Ads trigger and map its fields to the list above. Not built or tested here |
| Have a website form | Send it from your server. Never put the key in browser code |
| Use Outlook on Microsoft 365 | Swap the email steps for n8n's Microsoft Outlook step (untested). [Microsoft turns off password SMTP by default at the end of December 2026](https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835) |
| Use another CRM | Replace the Airtable steps and keep the logic |
| Sell something else | Change the approved sentences and topics in Build safe draft, and the instruction in Prepare AI request |

### Size and cost limits

The Airtable free plan will not hold the sample volume. [It allows 1,000 API calls a month and 1,000 records a base](https://support.airtable.com/docs/airtable-plans.md). A new lead used 8 calls in testing. At 180 leads plus the overdue checks, we estimate about 2,100 calls a month. We also estimate about 560 records a month, so a base fills in under two months. Plan for a paid plan and an archive.

n8n and Gemini have their own charges. Check current prices before quoting anyone.

### Data and consent

- The workflow stores names, emails, phone numbers, messages and consent in Airtable. n8n run history and alert emails hold copies.
- Decide how long to keep them and set a deletion routine. None is built.
- In the UK, [Google's terms allow only paid Gemini services for apps offered to users](https://ai.google.dev/gemini-api/terms-archive/terms_10_07_25). Turn on billing for real use.
- A message can still contain personal details after the automatic removal.
- An enquiry is not marketing consent. This is not legal advice, so have your privacy notice checked.

### Before going live

- [ ] Name an owner who reads the error emails
- [ ] Set real sales people, hours, holidays and site names
- [ ] Replace the sample records and addresses
- [ ] Send test leads through the real Airtable, Gemini and email accounts
- [ ] Send the same lead twice at once and check for duplicates
- [ ] Train sales to check drafts and press the reply button
- [ ] Agree the fallback: the old shared inbox stays in use for two weeks

### What the numbers can and cannot show

The test results show the logic behaves as described. They do not show faster replies, more viewings or more sales. Measure your current reply time first, then compare after a few weeks.
