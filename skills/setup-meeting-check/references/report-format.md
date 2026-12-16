# Report format

Every check returns this layout, in this order. Plain words first; technical detail only in the operations section.

## 1. Headline (one line)

`**Meeting check: <meeting title>, <date>: <VERDICT>** (<n> blocks, <n> warnings, <n> info)`

VERDICT is one of:

- **Block**: at least one block-level problem was found. The record shouldn't be treated as final until someone fixes or escalates it.
- **Not final**: no block was found, but a block-level check couldn't run or couldn't be confirmed, or the firm map isn't CCO-approved. Never call this a pass.
- **Warn**: no blocks, all block-level checks ran, at least one warning.
- **Pass**: every check that applies ran and nothing above info was found.

Precedence: Block, then Not final, then Warn, then Pass.

## 2. Findings: blocks, then warnings, then info

For each flag:

```
**<ID> <check name>** (<severity>)
What I found: <one or two plain sentences>.
Evidence: <record id, transcript timestamp, and a quote under 20 words with personal numbers masked>.
Routes to: <role: advisor, operations, CCO/compliance>.
Next step: <one concrete action>.
```

Red flags (group C) say what was said and who should look, never that a rule was broken. For C1, C2 and C7, the next step always includes: ask a person to preserve the transcript and recording now (a legal hold), because transcripts can expire within days.

## 3. What I couldn't check, and why

Plain words, one line each, including checks the firm map leaves out ("Your CRM doesn't show order records to me, so I couldn't confirm the sell instruction became an order."). Say when you checked the summary because the transcript was gone.

## 4. Offers and handoffs

- Offer to dig into any flag (run its investigation steps and show what you looked at).
- Offer the fixes draft-fixes is allowed to make (copy the notetaker's note when A1 finds none; add a follow-up for an action item with none). Nothing is written without approval.
- Any handoff note, ready to forward, wrapped exactly like this so it can be copied whole:

```
<<<HANDOFF to=<operations|it|vendor|cco>
<the note>
HANDOFF>>>
```

Notes to `it` or `vendor` carry only structure and error details: never client or household names, record ids, meeting titles, or anything said in a meeting.

## 5. For your operations team

Short and technical: the connectors and tools used, record ids looked at, what failed and the error, which runbook variant ran for each check, and the firm map's date and approver (or "map not approved: quick map built for this run").

## 6. Machine-readable flag list (always last)

A fenced block with the language tag `flags`:

```flags
VERDICT not_final
A6 block found N071
C5 warn found M07
B5 block couldnt_confirm M14
```

- First line: `VERDICT pass|warn|block|not_final`.
- Then one line per finding: `CHECK SEVERITY STATUS RECORD`.
  - CHECK: the check id (A1 to C7).
  - SEVERITY: block, warn or info (after firm overrides).
  - STATUS: `found` (the problem is there), `couldnt_confirm` (the check ran but couldn't settle it, or the mapping it needs is low confidence), `not_run` (the check needs something this firm's setup doesn't have).
  - RECORD: the id the evidence points to: a CRM note, task or contact id, an action item id, or the notetaker meeting id when the evidence is in the meeting itself. Use `-` if there is none.
- List every `found` flag, and a `couldnt_confirm` or `not_run` line for every block-level check that didn't run cleanly. Don't list passing checks.
- Mask personal numbers here too (never put an SSN, account or card number in this block).

## Sweep layout

`**Meeting sweep: <advisor>, <from> to <to>**: <n> meetings, <n> with exceptions, <n> passed quick checks`

Then one line per meeting with exceptions, blocks first: `<date> <title>: <verdict> (<ids of flags>)`. Then what couldn't be checked, and the offer to run a full check on any meeting. End with:

```flags
SWEEP <meetings checked> <with exceptions> <passed quick checks>
M02 block A1
M05 warn A3,A4
```

## Masking

Show only the last 4 characters of any SSN, tax id, account number or card number, whatever its format and whether or not it has a prefix: `***-**-0111`, `****0077`, `**** **** **** 1111`. Replace passwords, PINs and security answers with `[redacted]`. This applies to quotes, evidence, handoff notes, drafts and the flag list.
