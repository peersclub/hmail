---
tags: [design, stitch, log]
---

# Design decisions — Stitch log

One row per Stitch generation that was reviewed. Record rejections as carefully
as acceptances: a rejected design with a recorded reason stops the same drift
being re-litigated three sessions later.

Prompts live in [[Design PRD]] §11. Acceptance checklist is [[Design PRD]] §12.

| Date | Screen | Variant | Verdict | Reason | Export |
|---|---|---|---|---|---|
| | | | | | |

## Recurring drift to watch for

Every one of these has a standing answer in [[Design PRD]] §10.2 — restate it in
the follow-up prompt rather than editing the output by hand.

- Coloured category chips or coloured icon fills → monochrome ink only; colour is
  urgency *text*.
- Illustrations in empty states → badge, title, caption, action.
- Proportional digits in an amount column → tabular figures.
- Paraphrased copy → the strings in the prompt are the product's real strings.
- Light-only output → dark is a separate generation with §3.2 values.

## Folder layout

```
NoMail/Design/
  decisions.md       this file
  stitch/            exported HTML/CSS per screen, <screen>-<light|dark>-v<n>
  figma/             annotated frames, one page per screen
  reference/         simulator screenshots fed to Stitch as references
```
