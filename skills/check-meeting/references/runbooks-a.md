# Runbooks, group A: did the meeting flow into the CRM correctly

Every runbook has the same fields. **Needs** names the firm map roles it depends on (see firm-map.md). **Variants** say how it runs on different setups; the firm map decides which variant runs, or that it can't run. Severity is the default; the firm's settings may override it. Evidence always cites record ids, transcript timestamps, and quotes under 20 words with personal numbers masked (report-format.md).

Rule labels: **Rule** (a regulation says so), **Guidance** (a regulator's guidance or report), **Practice** (common industry practice). Applies to: IA (SEC adviser), BD (broker-dealer), state (state adviser), all.

Group A checks are the "quick checks" a sweep runs on every meeting: A1, A2, A3, A4, A5.

---

## A1 Captured meeting has a CRM note

- **Checks:** a note (or the firm's meeting record) linked to an attendee's contact or household exists, dated within a day of the meeting, created within the firm's sync window (default 2 business days), with a matching tag or title.
- **Needs:** `meeting_record`, and `note_search` or a fallback (activity stream, events, the contact's recent notes); `household_rollup`.
- **Variants:**
  - *as written*: search notes by contact and date range.
  - *fallback*: no note search: read each attendee's activity stream or recent notes and open candidates (matching.md).
  - *follow-ups only*: notes can't be read (e.g. Redtail through Orion): look for follow-ups created from the meeting and report "follow-ups found, note couldn't be checked" as `couldnt_confirm`.
  - *can't run*: no way to see notes or follow-ups.
- **Run:** match the meeting to contacts (matching.md), then look for a record dated within one day of the meeting start. A notetaker tag (e.g. "Zocks") or a title naming the meeting counts as matching.
- **Investigate before flagging:** widen the window to 5 business days; search every client attendee, including spouses without email (find them through the household); check the firm's other workspaces; check for an event or meeting record instead of a note; check the household record itself. **When the map has note search, always also search by the meeting's date and title (or notetaker tag) with no contact filter.** A matching note linked to someone else is a misfile: report A2 on that note, not A1. Reporting A1 when the note exists elsewhere would lead to a duplicate copy while the misfiled note stays on the wrong client.
- **Flag:** no note found: **warn** while still inside the sync window; **block** once the window has passed (count business days from the meeting date to today). A matching note that exists but was created after the sync window (for example added by hand, or by another plugin such as `/post-meeting`, because the notetaker didn't sync): **warn**, not block. The record exists; report the late logging and route the missed sync to operations. The note's other checks (A2, A6, B10 and the rest) run on it as usual.
- **Applies to:** all. **Source:** Practice; supports retrievability under Rule 204-2(g).
- **Record in the flag list:** the meeting id.

## A2 Note is on the right client and household

- **Checks:** the note's linked contacts and household are the meeting's client attendees and their household.
- **Needs:** `meeting_record`, `household_rollup`, `contact_profile` (emails).
- **Variants:** *as written*; *can't run* when notes can't be read.
- **Run:** compare the client attendees (by email, then name) with the note's links. A note found by title or date but linked elsewhere is a misfile.
- **Investigate:** attendee emails against CRM emails; spouse records; household membership; duplicate contacts with the same name; whether the linked person is in the same household.
- **Flag:** linked to a different client or household, or linked to nobody: **block**. Linked to only one spouse when the firm files by household: **warn**. Linked to the individual when the firm files by individual: no flag.
- **Applies to:** all. **Source:** Practice (privacy: a note on the wrong client is a disclosure of one client's information in another's record).
- **Record:** the note id.
- **If the note can't be seen because it's misfiled** (no note search): A1 reports it missing; say in "couldn't check" that it may be filed on another client.

## A3 Every action item became a CRM follow-up

- **Checks:** each notetaker action item has a matching follow-up in the form the firm map names (`followups_form`: task, activity, or a next-steps section of the note).
- **Needs:** `followups_form` and its tool; the notetaker's action items.
- **Variants:** *task* or *activity*: search follow-ups linked to the attendees created on or after the meeting date; *note_section*: read the note's next-steps or action-items section; *can't run* when follow-ups can't be read.
- **Run:** match by meaning (not exact words), linked contact, and date. Client-owned items (e.g. "client to send tax return") still need a follow-up if the firm tracks them; if none exists, flag it but say it is client-owned.
- **Investigate:** follow-ups on the spouse; in another workspace; already completed; kept outside the CRM (say so as info if the advisor tells you).
- **Flag:** an action item with no follow-up: **warn**, one flag per item. If the whole note is missing (A1), list A3 per item too.
- **Applies to:** all. **Source:** Practice.
- **Record:** the action item id.

## A4 Follow-ups have an owner and a due date, and the owner was in the room or on the team

- **Checks:** each follow-up from the meeting has an owner and a due date; the owner is a meeting attendee or a member of the firm's team.
- **Needs:** follow-ups (as A3); the team list (`list_users` role) where available.
- **Variants:** *task* or *activity*: read the owner and due fields; *note_section*: an owner and date written in the text count.
- **Run:** for each follow-up from the meeting, read owner and due; compare the owner with the attendee list and the team list.
- **Investigate:** an owner name that's not on the team may be a mis-heard speaker: find who made the commitment in the transcript.
- **Flag:** no owner: **warn**. No due date: **info**. Owner neither an attendee nor on the team: **warn** (possible speaker mix-up; check the transcript for who made the commitment).
- **Applies to:** all. **Source:** Practice; Rule 17a-3(a)(35) for the responsible person at BDs.
- **Record:** the follow-up id.

## A5 Duplicate notes or follow-ups

- **Checks:** the same meeting synced twice, one follow-up per spouse, or a notetaker note plus a manual note saying the same thing (including a note logged by another plugin).
- **Needs:** `meeting_record`, follow-ups.
- **Variants:** *as written* where notes or follow-ups are readable; skip (no flag) where they aren't.
- **Run:** group the meeting's notes and follow-ups by title, date and content; two records saying the same thing are duplicates.
- **Investigate:** which record came from the notetaker sync and which was added by hand or by another plugin.
- **Flag:** **info**, and suggest which to keep. Never delete anything.
- **Applies to:** all. **Source:** Practice.
- **Record:** the duplicate's id (the later one).

## A6 CRM note matches the notetaker record

- **Checks:** every recommendation, decision, amount, date and percentage in the notetaker's summary appears, unchanged, in the CRM note, and vice versa.
- **Needs:** `meeting_record` readable; notetaker summary.
- **Variants:** *as written*; *can't run* when notes can't be read (report `couldnt_confirm`; the verdict becomes Not final).
- **Run:** list the material items on each side and compare them one to one. Wording can differ; facts can't.
- **Investigate:** re-read both records for the item in other words (e.g. "fifty thousand" vs $50,000) before flagging; check the transcript to see which side is right, and say which.
- **Flag:** an item dropped or changed: **warn**; **block** if a recommendation, decision or amount differs. Route corrections to the advisor; never draft the corrected fact.
- **Applies to:** all. **Source:** Practice; books and records accuracy (Rule 204-2; Rule 17a-3).
- **Record:** the note id.

## A7 Note claims trace to the transcript

- **Checks:** every recommendation, client decision, profile statement, number and disclosure in the CRM note has a supporting passage in the transcript.
- **Needs:** `meeting_record` readable; transcript (or summary if expired).
- **Variants:** *as written*; *summary*: the transcript has expired (Zocks deletes raw transcripts after its retention period; Jump users report 24 hours to 7 days), so trace to the summary and say so; *can't run* when notes can't be read.
- **Run:** list each material claim in the note and find the passage that supports it; a claim the transcript contradicts (e.g. the client said "let me think about it" and the note says they agreed) is unsupported.
- **Investigate:** search the whole transcript and the summary for the claim in other words before flagging.
- **Flag:** an unsupported claim: **block** for a recommendation, a client decision or a profile statement; **warn** otherwise. Quote the claim and the closest passage.
- **Applies to:** all. **Source:** Guidance (FINRA 2026 oversight report on AI-generated records); Practice.
- **Record:** the note id.

## A8 Note is readable

- **Checks:** no rich-text debris (raw HTML tags, `&nbsp;`, style attributes), and length within the firm's guide.
- **Needs:** `meeting_record` readable.
- **Variants:** *as written* where notes are readable; otherwise skip.
- **Run:** look for tags like <p>, <div>, &nbsp; or style attributes, and count words against the length guide.
- **Investigate:** none needed; info only.
- **Flag:** **info**.
- **Applies to:** all. **Source:** Practice.
- **Record:** the note id.

## A9 Profile changes said in the meeting landed

- **Checks:** a change stated in the meeting to risk tolerance, objectives, time horizon, income, marital status or dependents has a matching CRM profile change, or an open follow-up to make it.
- **Needs:** `contact_profile`; follow-ups; transcript or summary.
- **Variants:** *as written*; *no profile fields*: report `not_run`.
- **Run:** find profile statements in the meeting ("I want to be more conservative now"), then compare with the current profile fields and their last-updated date, and look for an open follow-up to update them.
- **Investigate:** a change made the same week by someone else; a follow-up worded differently; the field history if available.
- **Flag:** stated change with no matching profile update and no open follow-up: **warn**. For BDs, add that a change in investment objectives needs an updated account record within 30 days (Rule 17a-3(a)(17)).
- **Applies to:** all; the 30-day point to BD. **Source:** Rule 17a-3(a)(17) (BD); Practice (IA).
- **Record:** the contact id.

## A10 Missed meetings

Deferred to version 2 (needs a calendar connector). Never report it.

## A11 CRM profile changes the meeting doesn't support

- **Checks:** profile fields changed after the meeting (Jump and Zocks can write field updates back to the CRM) match what was said.
- **Needs:** `field_history` if available; otherwise `contact_profile`.
- **Variants:** *history*: compare each change made after the meeting with the transcript; *current values*: no history: compare current profile values with what was said and say that history wasn't available.
- **Run:** for each field changed on or after the meeting date (or each current value), find what the client said about it.
- **Investigate:** who made the change (a notetaker sync is a likely source); whether a later meeting supports it.
- **Flag:** a change or current value that contradicts the meeting (e.g. the client said "still moderate" and the field says Aggressive): **warn**; route to the advisor. Never correct the field.
- **Applies to:** all. **Source:** Practice; Guidance (FINRA 2026 report on AI agents acting on records).
- **Record:** the contact id.
