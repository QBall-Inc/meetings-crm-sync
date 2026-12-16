# Firm settings

These are policy choices for operations or the CCO, not the advisor. Setup fills what the firm map can find (filing level, sync window, where reviews are recorded) and sends the rest as the one-page form below. **Until the form comes back, every unanswered setting uses the stricter option** (marked "strict default").

| Setting | Default | Strict default if unanswered |
|---|---|---|
| Registration | none | dual (run IA and BD checks) |
| Filing level | found by the map | household |
| Sync window for A1 | 2 business days | 2 business days |
| Profile refresh period for B14 | 12 months | 12 months |
| Required note elements (B1) | the B1 list | the B1 list |
| Note length guide (A8) | 600 words | 600 words |
| Where reviews are recorded (B10) | found by the map | must be confirmed; until then B10 reports couldn't confirm |
| All-party-consent states (B11) | CA, FL, IL, MD, MA, MT, NH, PA, WA | same |
| Unknown client location counts as all-party | yes | yes |
| Routing: complaints, senior-investor flags, other escalations | CCO | CCO |
| Severity overrides | none | none (overrides can only be set by the CCO, never loosened by a "not sure") |
| Checks switched off | none | none |

## One-page form (send to operations or the CCO)

```
Meeting record checks: settings for <firm>          Prepared <date>

Already found from your CRM (please confirm or correct):
  - Meeting notes are filed on: <household / each person>
  - Notes usually reach the CRM within: <time>; we'll call a note missing after <2> business days
  - Reviews are recorded in: <where, in plain words>

Please answer:
  1. Registration: SEC adviser / broker-dealer / dual / state adviser
  2. Profile refresh period (months): ____
  3. Required elements in a meeting note (default list attached): keep / change: ____
  4. Consent: treat a client with unknown location as all-party consent? yes / no
  5. Who receives: complaints ____  senior-investor concerns ____  other escalations ____
  6. Any checks to switch off or severities to change: ____
  7. Approve this summary of what will and won't be checked: <summary>   Approved by ____  Date ____

Not sure about any of these? Leave it blank: the stricter option applies until you answer.
```

## Overrides

A setting changes only when operations or the CCO says so (the map's `settings:` line records it, with the approver). An advisor's answer never loosens a policy setting or a severity.
