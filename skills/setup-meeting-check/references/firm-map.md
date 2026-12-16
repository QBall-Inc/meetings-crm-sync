# The firm map

The firm map tells every skill where this firm keeps meetings, notes, follow-ups and review sign-offs, and which runbooks can run. Two parts: the firm's **structure** (built once at setup) and each advisor's **usage** (added on that advisor's first check). Mapping only reads.

## Steps

**Step 0. Approval first.** Before reading any client data, confirm two things in plain words:
1. "Has your firm approved using this AI app with client information?" (Regulation S-P)
2. "Does your notetaker run on a firm account, and does it keep recordings at least as long as your firm's records policy?"

Steps 1 and 2 read only structure and can run before the answers. Step 3 waits for a yes to both. On "not sure", carry on with structure, add both questions to the CCO handoff, and stop before step 3.

**Step 1. Tool inventory.** List the tools each connected server makes visible (some apps load connector tools only when needed: load them all first where the app allows, e.g. a tool search). Match each to a role in tool-map.md by name and description, with a confidence level (high, medium, low). Classify every tool as read or write by its name and description (tool-map.md), never by hints. **Never call a tool to find out what it does.** Record which roles have no tool.

**Step 2. Structure.** Where a describe or list-objects tool exists, read the CRM's own description of its data. Find: which object holds meetings or interactions (`meeting_record`); how notes are found (`note_search`, or the fallback); which holds follow-ups (`followups_form`: task, activity, note_section, or none); how contacts roll up to households (`household_rollup`); fields that look like a review sign-off (`review_location`), AI provenance, recording consent, a trusted contact, authorized parties, discretion, orders and disclosure deliveries. Where structure can't be read, step 3 fills the gaps from samples.

**Step 3. Each advisor's usage.** On the advisor's first check (not the setup person's), read metadata from a small sample: by default the advisor's last 10 meetings and the records linked to them. Look at dates, links, tags, categories and titles; don't quote or keep note bodies. Learn: where notetaker syncs land and how they're tagged; whether notes sit on the person or the household; whether follow-ups are real records or text in the note; how long after a meeting the note usually appears; which field records reviews. Tell the advisor once that what was read stays in this chat's history.

**Step 4. Confirm in plain words.** Show findings as yes-or-no statements, each with "Not sure":
- "It looks like your follow-ups are written at the bottom of each note, not as separate tasks. Is that right?"
- "It looks like your meeting notes are filed on the household rather than on each person. Is that right?"
- "It looks like someone records a review on each note (a 'reviewed by' entry). Is that where your firm records reviews?"
- "Your notetaker's notes usually appear in the CRM within a day. Does two business days sound like the right limit before we call a note missing?"

At most five questions. No question names an object, field, tool or error. On a question about how the advisor works, "Not sure" keeps the reading at lower confidence. On a policy question (registration, consent, filing level), "Not sure" takes the stricter option and adds the question to the CCO handoff. If an answer contradicts strong evidence in the data (e.g. they say "tasks" but there are no tasks and every note has a next-steps section), keep the evidence and ask once more in other words; don't adopt the answer silently.

**Step 5. Decide which runbooks apply.** Each runbook declares what it needs and its variants (runbooks-a/b/c.md). For each check decide: `as_written`, `adapted` (name the variant), or `cannot_run` (with a plain reason). Three rules keep this from loosening compliance:
1. A block-level check never passes on a low-confidence mapping; it reports `couldnt_confirm`.
2. If a block-level check can't run, every report says the record is **Not final**, never Pass.
3. The CCO approves the summary of what will and won't be checked; the map records who approved it and when. A map with no approver (a quick map, a rebuilt part, or a map built each run) caps every verdict at Not final.

Block-level checks: A1, A2, A6, A7, B1, B2, B3, B4, B5, B7, B10, B11, C1, C2, C3, C6.

## Every run: drift and spot-check

- Compare the visible tool names with `tools` in the map. If tools were added, removed or renamed, rebuild that part of the map for this run, tell the user in one line, mark the rebuilt roles unapproved, and offer the updated map text to save.
- Spot-check every role a block-level check depends on against a live sample before trusting it: the meeting record object returns this meeting's note; the review field exists and is filled on at least some recent records; the follow-up tool returns follow-ups. If a spot-check fails, drop that role to low confidence for this run (so its block-level checks report `couldnt_confirm`) and say so in the operations section.

## What the map may hold

Object and field names, tool names, role mappings with confidence levels, counts, timing patterns, the firm settings, the approver and the date. **Never** client or household names, note text, record ids, staff names other than the approver's role and name, or category and tag names that name a person.

## Map text format

Setup prints the map as one fenced block for operations (or a solo advisor) to paste where the app keeps standing context: a Claude Project's knowledge, a ChatGPT Project's instructions or files. In Gemini, build a quick map at the start of each run instead and say so once. Optionally, with approval, append the map as a firm-level note in the CRM where the CRM allows one.

```firm-map
map_version: 1
built: 2026-12-16
approved_by: Lee Morgan (CCO)            # or: none
approved_on: 2026-12-15                  # or: none
crm: <kind, e.g. Wealthbox-like, Salesforce FSC-like, Redtail via Orion, custom>
notetaker: <kind>
tools: <comma-separated visible tool names, CRM then notetaker>
write_tools: <comma-separated tools classified as writes>
unmapped_tools: <tools whose role is unclear; never called>
role meeting_record: <object or tool> | <high|medium|low>
role note_search: <tool, or "missing (fallback: <tool>)"> | <confidence>
role followups_form: <task|activity|note_section|none> via <tool or object> | <confidence>
role review_location: <object.field or "missing"> | <confidence>
role household_rollup: <how> | <confidence>
role contact_profile: <tool or object> | <confidence>
role field_history: <tool or missing> | <confidence>
role orders: <tool or object, or missing> | <confidence>
role disclosure_deliveries: <tool or object, or missing> | <confidence>
role discretion: <where, or missing> | <confidence>
role create_note: <tool> | <confidence>
role create_followup: <tool> | <confidence>
usage sync_lag: <e.g. same day> | sync_tag: <e.g. notetaker tag> | filing: <household|individual>
settings: registration=<sec_ia|bd|state_ia|dual>; filing=<household|individual>; window_days=<n>; refresh_months=<n>; all_party_states=<list>; unknown_location_all_party=<yes|no>; routing=<role for complaints / senior / escalations>; overrides=<none or list>; off=<none or list>
runbooks: A1=<as_written|adapted:<variant>|cannot_run>; A2=...; (every check A1 to A11 except A10, B1 to B16, C1 to C7)
```

## Handoff note templates

Wrap each note as report-format.md shows. Keep them short; the advisor only forwards them.

**To operations: connector to add.** "Please add the <system> connector to <app> for <advisor role/team>. Steps: <app-specific steps>. Read-only scope is enough for checking; suggested scopes: <Orion per-tool read / Practifi Read / Salesforce SObject Reads rather than All / ChatGPT per-tool controls>. Please keep write tools on 'always ask' and turn update and delete tools off."

**To operations or the CCO: policy settings.** The one-page form from firm-settings.md, with what the map already found filled in and the open questions marked.

**To IT: permission missing.** "The meeting checker couldn't read <object or tool> (error: <code/message>). It needs read access to <object> for <role>. No client data is involved in this request." (Structure and error details only.)

**To vendor support.** "Your MCP connector returns <error> when calling <tool> with <argument shape, no values>. Could you confirm whether <capability> is supported?" (Never client names, record ids, meeting titles or meeting content.)

**Solo advisor (no operations person).** Click-by-click steps for their app, one at a time, each checked with a plain question ("Do you see Wealthbox in the list?").
