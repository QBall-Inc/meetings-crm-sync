# Tool map: connector roles

Skills refer to **roles**, never to vendor tool names. At setup (and on every run, to catch drift) each visible tool is matched to a role by its **name and description**, with a confidence level. This file lists the roles, how to recognise each one, and the tool names known for each vendor.

**Vendor names below are unverified** unless marked otherwise: the research behind them couldn't be re-checked when this plugin was built, and vendors rename tools. Always trust what the connector actually shows over this list, and record what you matched in the firm map.

## Classifying a tool as read or write

- A tool is a **write** if its name or description says it creates, adds, posts, logs, sends, updates, edits, sets, changes, syncs, upserts, overwrites, merges, moves, archives or deletes anything. Decide by name and description, never by a read-only hint: vendors aren't known to set hints reliably.
- A tool whose effect is unclear is treated as a write. **Never call it to find out.** Leave its role unmapped and say so in the operations section.
- During mapping, call only tools you've classified as reads, and only with arguments that read (list, describe, search, get).

## Roles

| Role | Recognise by | Notetaker / CRM | Known names (unverified) |
|---|---|---|---|
| list_meetings | lists recorded meetings by date or attendee | notetaker | Zocks: list meetings; Jump: list meetings; Wealthbox notetaker: GetMeeting (single) |
| get_summary | AI summary, recommendations, decisions | notetaker | Zocks: AI results |
| get_action_items | action items / tasks extracted from the meeting | notetaker | Zocks: AI results |
| get_transcript | raw transcript with speakers and times | notetaker | Zocks: transcript (expires after retention); Zoom and Microsoft 365 transcripts |
| search_contacts | find a contact by name or email | CRM | Wealthbox: contact search; Redtail via Orion: contact search; Salesforce: query Contact |
| get_contact / contact_profile | one contact with profile fields (risk, objectives, horizon, income, marital status, dependents, trusted contact, authorized parties, state, date of birth) | CRM | Wealthbox: get contact plus custom fields; Salesforce FSC: Contact with FinServ fields |
| get_household / household_rollup | household or family and its members | CRM | Wealthbox: household; Redtail: family; Salesforce FSC: Household Account |
| note_search | search or list notes by contact and date | CRM | Wealthbox: not confirmed (listed tools show GetNote and CreateNote, and search only for contacts, tasks, events and opportunities); Salesforce: query InteractionSummary, Note, Task or Event; Redtail via Orion: reading notes may not be possible |
| get_note / meeting_record | read one note or meeting record | CRM | Wealthbox: GetNote; Salesforce: InteractionSummary (MeetingNotes, NextSteps) |
| activity_stream | a contact's recent notes, tasks, events, documents | CRM | Wealthbox: activity stream (fallback for note search) |
| search_followups | tasks or activities linked to a contact | CRM | Wealthbox: task search; Redtail: activities; Salesforce: Task (unverified for FSC meeting follow-ups) |
| list_users | the firm's team members | CRM | most CRMs |
| field_history | a field's change history | CRM | none confirmed at any vendor |
| describe_structure | list objects and their fields | CRM | Salesforce: getObjectSchema (listed for SObject All; unverified under SObject Reads); Redtail via Orion: activity reference data (categories and types); Wealthbox: reads one custom field or object type at a time (listing unverified) |
| review_record | where a human review sign-off is recorded | CRM | firm-specific custom field; found by mapping, confirmed by operations |
| accounts / discretion | accounts with discretionary status | CRM or portfolio | Orion accounts; Salesforce FSC FinancialAccount |
| orders | orders and trades | CRM or portfolio | Orion trades; firm-specific objects |
| disclosure_deliveries | Form CRS, ADV or prospectus deliveries | CRM | firm-specific; sometimes a document-sent activity |
| create_note | add a new note | CRM (write) | Wealthbox: CreateNote; Redtail: add note; Salesforce: create record |
| create_followup | add a task or activity | CRM (write) | Wealthbox: create task; Redtail: add_activity; Salesforce: create Task |

## Not available (known gaps)

- No notetaker reports whether a meeting was synced; A1 infers it by matching.
- Jump allows one CRM per user.
- Microsoft Copilot recaps can't be read through the Microsoft 365 connector.
- Advyzon, Hazel, FinMate, Pulse360 and Altitude have no MCP server or public API: use file mode.

## Generic CRMs

Many firms customise their CRM (custom objects with renamed fields). When the connector offers a describe or list-objects tool, use it: an object with a date, a client lookup and a long text field is a likely meeting record (medium confidence until operations confirms it); a field named like "sign off", "reviewed by" or "approved by" on that object is a likely review record.
