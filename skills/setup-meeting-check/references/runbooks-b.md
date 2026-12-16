# Runbooks, group B: does the record hold what compliance needs

Same fields as runbooks-a.md. These checks read the meeting (transcript, or summary if expired), the CRM note and the client record. They flag gaps for a human; they never decide that a rule was broken. Registration-specific checks follow the firm's `registration` setting (sec_ia, bd, state_ia; dual runs both).

---

## B1 Required elements

- **Checks:** the CRM note (or meeting record) has each required element: date and time, channel, attendees and roles, client and household link, responsible advisor, what was discussed, what was recommended and why, the client's decision, action items with owners, next steps. The firm's `required_elements` setting can change the list.
- **Needs:** `meeting_record` readable.
- **Variants:** *as written*; *note_section* firms: follow-ups in the note count as action items; *can't run* when notes can't be read.
- **Run:** read the note and tick off each element; take the date, channel and attendees from the note itself, not the notetaker.
- **Investigate:** an element written under another heading counts; check the whole note before calling it missing.
- **Flag:** each missing element: **block** for no date or no client link; **warn** otherwise (list the missing elements in one flag). "None" written for decision or next steps counts as present only when the meeting really had none.
- **Applies to:** all. **Source:** Practice; Rule 17a-3(a)(35) for the responsible person at BDs.
- **Record:** the note id.

## B2 Recommendations are explicit, with a reason tied to the client's profile

- **Checks:** recommendation language in the meeting ("I recommend", "you should", "let's move") appears in the note as a recommendation with a reason tied to the client's profile (objectives, risk tolerance, horizon, needs). A hypothetical ("one option is…") isn't written up as a recommendation.
- **Needs:** `meeting_record` readable; transcript or summary; `contact_profile`.
- **Variants:** *as written*; *can't run* when notes can't be read (`couldnt_confirm`; Not final).
- **Run:** find recommendation language in the meeting; check the note has the recommendation and a reason tied to the client's profile; check the product type.
- **Investigate:** the client profile, to see whether the reason given matches it.
- **Flag:** recommendation in the meeting but none in the note, a recommendation with no reason, or a hypothetical written up as a recommendation: **warn**; **block** when the product is complex or illiquid (leveraged or inverse funds, options, private placements, non-traded REITs, structured products, annuities).
- **Applies to:** all. **Source:** Guidance: SEC staff bulletin on the care obligation (2023); IA fiduciary interpretation (2019). Rule for state advisers (NASAA model rule 203(a)-2 as adopted).
- **Record:** the note id.

## B3 Rollover or account-type recommendation has documented reasons

- **Checks:** a recommendation to roll over a retirement plan or change account type (e.g. commission to fee-based) documents the reasons, including the option of leaving money in the employer plan and a comparison of costs and services.
- **Needs:** `meeting_record` readable; transcript or summary.
- **Variants:** *as written*; *can't run* when notes can't be read (`couldnt_confirm`; Not final).
- **Run:** spot a rollover or account-type change in the meeting; check the note documents reasons, the leave-in-plan option and a cost and services comparison.
- **Investigate:** the transcript, to see whether the reasons were discussed but left out of the note (then say so: the fix is to the note).
- **Flag:** missing reasons, missing the leave-in-plan option, or missing the cost and services comparison: **block** in all cases.
- **Applies to:** all. **Source:** Rule where the firm relies on DOL exemption PTE 2020-02; Guidance (SEC staff bulletin on account recommendations, 2022) otherwise.
- **Record:** the note id.

## B4 Form CRS delivered when the meeting triggers it

- **Checks:** when the meeting triggers delivery to an existing client, a Form CRS delivery is on record on or before the meeting date. The triggers: opening a new account, recommending a rollover, or recommending a new service or an investment that won't be held in an existing account (for example a first direct-sold fund or an insurance product). Buying a different security in an existing account is not a trigger, however unsuitable; that belongs to B12 and B14.
- **Needs:** `disclosure_deliveries`.
- **Variants:** *as written*; *can't run*: no delivery records reachable (report `couldnt_confirm` and Not final when a trigger is present).
- **Run:** decide whether the meeting triggers delivery (the triggers above, nothing broader); if so, look for a Form CRS delivery dated on or before the meeting.
- **Investigate:** deliveries recorded on the spouse or the household; deliveries a few days earlier.
- **Flag:** trigger with no delivery on or before the meeting: **block**.
- **Applies to:** IA and BD (dual: both). **Source:** Rule 204-5 (advisers); Rule 17a-14 (BDs; page not checked yet).
- **Record:** the client's contact id.

## B5 Orders or instructions have an order record

- **Checks:** a client instruction to buy, sell or transfer has an order record or a pending status.
- **Needs:** `orders`.
- **Variants:** *as written*; *can't run*: order records not reachable (report `couldnt_confirm`; Not final).
- **Run:** find instructions in the meeting ("please sell…", "buy…", "transfer…"); look for an order on the client's accounts on or after the meeting date.
- **Investigate:** orders on another account of the household; a pending or cancelled status.
- **Flag:** instruction with no order: **block**.
- **Applies to:** all. **Source:** Rule 204-2(a)(3) (advisers); Rule 17a-3(a)(6) (BDs).
- **Record:** the meeting id.

## B6 Discretion language on a non-discretionary account

- **Checks:** the advisor says they'll act without the client's approval ("I'll go ahead and rebalance", "however I think is best") on an account the CRM shows as non-discretionary.
- **Needs:** `discretion`.
- **Variants:** *as written*; *can't run* when discretion status isn't reachable (`not_run`).
- **Run:** find discretion language in the meeting and read the account's discretionary status.
- **Investigate:** whether the client gave approval in the same meeting for the specific action.
- **Flag:** **warn**.
- **Applies to:** all. **Source:** Practice; Rule 204-2 and Form ADV disclosures about discretion.
- **Record:** the meeting id.

## B7 Third party giving instructions without authority on file

- **Checks:** someone other than the client (adult child, caregiver, attorney, friend) gives instructions, and the CRM shows no authority on file for them.
- **Needs:** `contact_profile` (authorized parties).
- **Variants:** *as written*; *can't run* when authorized parties aren't readable (`couldnt_confirm`; Not final when the instruction is a transaction).
- **Run:** find instructions given by a non-client attendee or a person speaking for the client; read the client's authorized parties.
- **Investigate:** whether the person is on file under another name or as a joint owner.
- **Flag:** **warn**; **block** for a transaction or transfer instruction.
- **Applies to:** all. **Source:** Rule for BDs (FINRA Rule 2090, know your customer); Practice for advisers.
- **Record:** the meeting id.

## B8 Trusted contact (BDs)

- **Checks:** a trusted contact is on file; a change mentioned in the meeting was updated.
- **Needs:** `contact_profile`.
- **Variants:** *as written* for BD firms; skipped for IA and state advisers.
- **Run:** read the trusted contact field; work out Specified Adult status from date of birth (65 or older at today's date) or the impairment field.
- **Investigate:** a trusted contact recorded on the household or in a note.
- **Flag:** none on file, or a mentioned change not updated: **info**; **warn** for a Specified Adult (65 or older, or 18 or older with a mental or physical impairment; use date of birth against today, and the impairment field).
- **Applies to:** BD (dual: yes). Skip for IA and state advisers. **Source:** FINRA Rule 4512.
- **Record:** the contact id.

## B9 AI provenance

- **Checks:** the note says it was AI-generated and names the tool (and model or version where known), and says the transcript or first draft is kept or linked.
- **Needs:** `meeting_record` readable.
- **Variants:** *as written* where notes are readable; otherwise skip.
- **Run:** look in the note (and its fields) for an AI-generated label naming the tool, and a reference to the kept transcript or draft.
- **Investigate:** a provenance field on the record (some setups keep it outside the note body).
- **Flag:** **warn**.
- **Applies to:** all. **Source:** Guidance (FINRA 2026 annual regulatory oversight report, AI section).
- **Record:** the note id.

## B10 Human review

- **Checks:** a named reviewer and a review time are recorded where the firm records reviews (`review_location`).
- **Needs:** `review_location` (high or medium confidence).
- **Variants:** *as written*; *low confidence*: the review field couldn't be confirmed (report `couldnt_confirm`, Not final); *can't run*: no place reviews are recorded can be read (`couldnt_confirm`, Not final).
- **Run:** read the review fields on this meeting's note.
- **Investigate:** whether the firm records reviews somewhere else (ask operations through a handoff if the map is unsure).
- **Flag:** no reviewer or no time: **block** (the note can't be final without it).
- **Applies to:** all. **Source:** Guidance (FINRA 2026 report); Rule 3110.07 by analogy for BDs ("merely opening" a record isn't review).
- **Record:** the note id.

## B11 Recording consent

- **Checks:** consent to record appears in the transcript (or the meeting record says consent was given).
- **Needs:** transcript or summary; the client's state (`contact_profile`); the firm's consent policy.
- **Variants:** *as written* on the transcript; *summary* when the transcript has expired (say so); runs on every setup with the notetaker connected.
- **Run:** look for a consent question and answer near the start of the transcript, or a consent statement in the meeting record; read the client's state.
- **Investigate:** consent given in the summary or the note when the transcript has expired.
- **Flag:** no consent found: **block** where the client is in an all-party-consent state, or the location is unknown and the firm treats unknown as all-party; **warn** otherwise.
- **Applies to:** all. **Source:** Rule (state wiretap laws; all-party states include CA, FL, IL, MD, MA, MT, NH, PA, WA); the firm's policy sets the list.
- **Record:** the meeting id.

## B12 Alternatives considered

- **Checks:** for a significant recommendation, or one that looks inconsistent with the client's stated objectives or risk tolerance, the note shows alternatives were considered.
- **Needs:** `contact_profile`; transcript or summary; note.
- **Variants:** *as written*.
- **Run:** compare the recommendation with the client's stated objectives and risk tolerance; look for alternatives discussed.
- **Investigate:** the transcript, for alternatives mentioned but not written up.
- **Flag:** inconsistent and no alternatives: **warn**; significant but consistent, no alternatives: **info**.
- **Applies to:** all. **Source:** Guidance (SEC staff bulletin on the care obligation, 2023).
- **Record:** the meeting id.

## B13 Disclosures for fee changes, new conflicts or new products

- **Checks:** a fee change, a new conflict or a new product mentioned in the meeting has a matching disclosure (ADV update, fee schedule, prospectus) noted or on record.
- **Needs:** transcript or summary; note; `disclosure_deliveries` if available.
- **Variants:** *as written*.
- **Run:** find fee changes, conflicts or new products in the meeting; look for a disclosure noted or delivered.
- **Investigate:** disclosure deliveries on record, where reachable.
- **Flag:** **warn**.
- **Applies to:** IA and BD. **Source:** Rule 204-2(a)(14); Reg BI disclosure obligation.
- **Record:** the meeting id.

## B14 Profile current enough for the recommendation

- **Checks:** when a recommendation is made, key profile fields are filled and were reviewed within the firm's refresh period (`profile_refresh_months`, default 12).
- **Needs:** `contact_profile` with a last-reviewed date.
- **Variants:** *as written*; `not_run` when profile dates aren't readable.
- **Run:** when a recommendation is made, read key profile fields and the last-reviewed date against today.
- **Investigate:** a profile update recorded elsewhere (a note or a field history).
- **Flag:** empty key fields or older than the refresh period: **warn**.
- **Applies to:** all. **Source:** Practice; Reg BI care obligation.
- **Record:** the contact id.

## B15 Who started the trade idea

- **Checks:** for a trade discussed in the meeting, it's clear whether the client asked for it (unsolicited) or the advisor recommended it; the order's solicitation field, if any, agrees.
- **Needs:** transcript or summary; `orders` if available.
- **Variants:** *as written*; uses order solicitation fields where reachable.
- **Run:** find who first raised the trade in the meeting or summary; compare with the order's solicitation field.
- **Investigate:** the summary when the transcript has expired; an expired transcript plus a blank solicitation field means unclear.
- **Flag:** unclear: **warn**.
- **Applies to:** all. **Source:** Practice.
- **Record:** the meeting id.

## B16 Follow-up email to the client

- **Checks:** a recap email saved as a CRM note (Zocks can save it) is correspondence. Look for projections, guarantees or performance claims, and missing firm review where required.
- **Needs:** `meeting_record` readable (recap emails are notes).
- **Variants:** *as written* where notes are readable; otherwise skip.
- **Run:** find recap-email notes for the meeting; read them for projections, guarantees, performance claims, and for a review record.
- **Investigate:** whether the email was sent from an archived channel.
- **Flag:** **warn**. If the advisor's app also has the Claude for Financial Advisors `/compliance` skill, mention that it can review the email's wording in detail.
- **Applies to:** all. **Source:** Rule 17a-4(b)(4) and FINRA Rule 3110(b)(4) (BDs); Rule 204-2(a)(7) (advisers).
- **Record:** the recap email note id.
