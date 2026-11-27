# FOCUS Houston: Replacing Paper Tallies With a System That Checks Its Own Math

*Christopher Zarco, Software Developer (Volunteer) · November 2026*

A Houston nonprofit's distribution tracking ran on paper, retyped spreadsheets and a
five-hour monthly report. I replaced it with a web application that records each
distribution, calculates every total itself, and produces the monthly report automatically.
Before launch, its numbers were reconciled to the cent against nine months of historical
records.

## At a Glance

| | |
|---|---|
| **Client** | FOCUS Houston, a nonprofit supporting single low-income mothers and their children |
| **My role** | Sole developer: discovery, design, build, deployment, training and ongoing support |
| **Timeline** | First meeting September 3, 2026 · prototype by September 29 · in production since November 6 |
| **Stack** | Python, Flask, PostgreSQL, Google Sheets API, Google sign-in, Render |
| **Results** | $7,763.39 in non-food goods recorded across 27 diaper distributions (November 6–23) · monthly report generated automatically · nine months of history reconciled to the cent |

## The Problem

Every item FOCUS Houston distributes must be accounted for: funders expect a monthly
report of what went out and what it was worth. Before this project, that accountability ran
on paper, and each record was handled three times.

| Step | Old process | Time it took |
|---|---|---|
| Record each visit | Item, quantity and price handwritten for every person | 2–5 minutes per person, longer for unusual items |
| Re-enter the data | Paper copied into a Google Sheet: service type, items, prices, attendance | About 30 minutes on a quiet day; on busy days, a backlog lasting days |
| Build the report | Monthly funder report assembled by hand | 5 hours every month |

The Center Director's frustration was not any single step but their sum: the same
information written, retyped and reassembled. Each retyping was a chance for error, and
errors had crept in.

## The Approach

I began by asking the Center Director about her problems and goals, not by proposing a
product. When she described how much of her time distribution tracking consumed, the
solution came into focus: a distribution management app built around the workflow she
already had. After an on-site visit to observe that workflow, I built a prototype over four
weeks (September 3–29, about 20–22 hours a week), then hardened it for production.

Three design decisions shaped the system:

1. **Totals are calculated, never typed.** Staff record what went out; the app computes
   every value, total and report figure. A number no one types is a number no one can
   mistype.
2. **Build around the tools FOCUS already uses.** Reports fill into FOCUS's own Google
   Sheet in the format its funder already knows. The core changed; the edges stayed
   familiar.
3. **Role-based access.** The Center Director and I manage users and settings; staff see
   only daily operations, intake and counting. Each person gets exactly the access their
   job requires.

## The Hardest Part: Making the Numbers Agree to the Cent

A new system earns trust only if it reproduces the old numbers exactly, or proves why
they differ. I imported FOCUS's January–September 2026 tracking sheets and reconciled
every total against the app's calculations. The old records held inconsistencies no one had
noticed:

- **The filed Non-Food total did not add up in 4 of 9 months.**
- **April was $1,781.70 short:** three rows carried a value but a blank Non-Food cell, so they
  never reached the total.
- **On August 11, 120 diapers were valued at $25.80 instead of $52.80,** a $27 gap from a
  single cell.

The Center Director and I worked through each discrepancy before launch. Because the
app now calculates these totals itself, blank cells and arithmetic slips can no longer reach
a filed report.

## Results

In its first weeks of production (November 6–23, 2026):

- **$7,763.39** in non-food goods-in-kind recorded across **27 diaper distributions**
- At least **11 individuals and 16 children** served and **4 new members** enrolled, all
  recorded in the app
- The **monthly report is generated automatically**; it previously took 5 hours a month to
  assemble by hand, and now only takes a few seconds.
- Each distribution is **recorded once, as items go out**, replacing the paper-then-spreadsheet
  double entry
- The Center Director and a staff member were **trained in person**, supported by a
  recorded walkthrough of everyday workflows
- It now takes a few seconds to record a visit, compared to the old 2–5 minutes it would
  take to record.

## Lesson Learned

Getting the old numbers to match to the cent first is what earned the client's trust in the
new system. Features persuade no one if the totals look wrong; reconciliation turned a
new tool into a trusted record.

## What's Next

I continue to maintain and extend the app as FOCUS Houston's volunteer developer. Next
milestones: the first full-month report and staff running intake on their own.

## Links

- **Source code:** [github.com/Zarco-ai/focus-houston-internal-tool](https://github.com/Zarco-ai/focus-houston-internal-tool)
- **Demo video:** [youtu.be/ZvqXCG6-1IA](https://youtu.be/ZvqXCG6-1IA)
