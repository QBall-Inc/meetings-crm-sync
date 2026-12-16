# meetings-crm-sync

Checks that client meetings recorded by an AI notetaker (Zocks, Jump and others) landed correctly in the CRM (Wealthbox, Salesforce Financial Services Cloud, Redtail through Orion, and custom setups), that the record holds what compliance needs, and routes red flags to a person.

This is a checking tool, not legal or compliance advice. A firm's CCO decides which checks apply and how strict they are.

## Skills

- **setup-meeting-check**: run once per firm (usually by operations). Maps how the firm's CRM is set up and used, asks a few plain questions, prints the firm map to save, and sends the policy settings to operations or the CCO.
- **check-meeting**: "Check my meeting with the Patels from this morning." Returns a pass, warn, block or not-final report with evidence and next steps.
- **sweep-meetings**: "Check my meetings from last week." Runs quick checks on up to 25 meetings and lists only the exceptions.
- **draft-fixes**: drafts the few fixes allowed (copying a missing notetaker note, adding a missing follow-up, logging the check report) and adds each one only after you approve it.

## What it needs

- Your notetaker and CRM connected to your AI app (this plugin bundles no connectors; your firm adds the ones it uses). Without connectors, upload a CRM export (CSV) and the notetaker summary (text) instead.
- Code execution turned on, where the app asks for it for skills.

## What it will and won't do

- Reads and reports. Its only writes are copies of what the notetaker already said, follow-ups for missed action items, and the check report itself, each shown first and added only after approval. It never edits or deletes a record.
- Never writes a compliance fact it didn't observe, and never drafts anything about a red flag.
- Masks personal numbers in everything it shows or writes.
- Holds no client data between sessions.

## Firm map

After setup, paste the printed `firm-map` block where your app keeps standing context (a Claude Project's knowledge, a ChatGPT Project's instructions). Once your CCO approves the summary, fill in the approver and date. Checks are "not final" until the map is approved.
