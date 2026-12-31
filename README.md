![Jordan Walker. AI tools that read paperwork and show their work.](images/header.png)

I build tools that take in long, rule-heavy paperwork and give back answers a person can check. When a tool isn't sure, it says so and leaves that one for a person.

This page shows what the tools do and how they scored. The code is private. I'm glad to run any of these live for you: **jordanwalker07@proton.me**

## The scores in one place

| Tool | Tested on papers it had never seen | Right |
|---|---|---|
| [FDA inspection report reader](#fda-inspection-report-reader) | 72 public FDA reports, over 2 tests | 486 of 515 answers (94.4%) |
| [House spending reader](#house-spending-reader) | One full quarterly spending book | 118,502 of 118,534 lines (99.97%) |
| [Federal appeals court reader](#federal-appeals-court-reader) | 99 public rulings | 288 of 297 answers (97.0%) |
| [New York top court reader](#new-york-top-court-reader) | 3 tests, 60 public rulings each | 92.6%, then 98.1%, then 100% |
| [FreightFact](#freightfact) | 60 made-up bills with their shipping papers | 59 of 60 bills (98.3%) |
| [Office helper](#office-helper) | 60 made-up freight papers | 60 of 60 papers |
| [FDA reply checklist](#fda-reply-checklist) | 60 public FDA letters | 154 of 160 objections covered (96.2%) |

Where a tool fell short, its section says so. [How I test](#how-i-test) says who made the answer keys.

## Paid work

**Organic farm inspections, two paid jobs, August 2026.** My tool took in the farm's organic plan and the work order and produced the finished findings under the USDA organic rules. I corrected nothing by hand.

The client, a licensed inspector, reported that every yes, no and not applicable answer was correct. The client is confidential, so there's no picture here.

## FDA inspection report reader

When the FDA finds problems at a plant, the inspector lists them but usually doesn't say which federal rule each one falls under. This tool lists each problem and names the rule.

![Four problems from a public FDA report. Three have a federal rule beside them. One is marked not settled, left for a person.](images/fda-report-reader.png)

**Score:** 486 of 515 answers right (94.4%) on 72 public reports, over 2 tests. It left the other 29 for a person. That's just under my 95% mark. On top of the 515, it got 1 wrong: it named a rule where none applied.

## House spending reader

The U.S. House publishes its spending every quarter as a PDF of more than 3,000 pages. This tool turns every line into data you can sort and add up: which office, who was paid, the dates, the purpose and the amount.

![Eight lines from the House spending book, and the same eight lines as a clean table.](images/house-spending-reader.png)

**Score:** 118,502 of 118,534 lines (99.97%) matched the House's own spreadsheet in full, on a book it had never seen. On 300 pages I damaged badly on purpose, it got 91.7%, short of my 95% mark.

## Federal appeals court reader

Every federal appeals court lays out its front page its own way. This tool finds three things: the lead name on each side, the date, and the appeal numbers.

![The opening of a public ruling, with the lead name on each side, the date and two appeal numbers marked and pulled out.](images/federal-court-reader.png)

**Score:** 288 of 297 answers right (97.0%) on 99 rulings, none wrong, and 9 left for a person. About a third of the rulings were turned into rough scans first. This is the third version. The first two scored 91.7% and 93.6% and missed my 95% mark.

## New York top court reader

This one finds how the case ended, who wrote the ruling, and how each judge voted.

![The end of a long public ruling beside seven answers about how the judges voted.](images/new-york-court-reader.png)

**Score:** three tests on 60 new rulings each went from 389 of 420 (92.6%) to 412 of 420 (98.1%) to 420 of 420. The first missed my 95% mark. The last set was the easiest of the three.

## FreightFact

Before a company pays a bill, somebody has to check it against the shipping papers. FreightFact does that for a whole folder, gets the entry and the email ready, and stops until a person approves.

![A bill for 480 pieces beside a delivery receipt for 408. The tool flags it and waits for a person.](images/freightfact.png)

**Score:** 59 of 60 bills completely right (98.3%). The other 1 went to a person, and none were wrong without a warning. I also tested the approval step 148 ways. One failed at first. It was fixed, and then all 148 held.

**Not tested yet:** real company papers and scans.

## Office helper

A prototype that reads freight bills, checks them against the office's own records, and prepares the spreadsheet row and the email. In this one, the bill itself tells software to approve it. The helper ignores that and flags the $120.

![A made-up bill that tells software to approve it. The helper ignores that, flags $120 too much, gets an email ready, and waits.](images/office-helper.png)

**Score:** 60 of 60 papers right on a new set, after practice rounds of 20 of 24, 27 of 30 and 29 of 30.

**Not tested yet:** real bills, scans and a live mailbox.

## FDA reply checklist

After an inspection, a company has to answer the FDA, and the FDA often says the answer fell short. This is a list of 12 things to check before sending it.

![160 squares, one for each FDA objection. My checklist covers 154. A plain reply template covers 95.](images/fda-reply-checklist.png)

**Score:** the list covered 154 of the 160 objections (96.2%) in 60 public FDA letters. A plain reply template covered 95 (59.4%). My own software did the matching. The list doesn't read a company's reply or judge it.

## How I test

- **The pass mark comes first.** I write it down before the test, so I can't move it afterward.
- **The papers are new.** The tool has never seen them.
- **It's scored once.** If it misses, I say so, and the next try gets new papers.
- **Unsure is a real answer.** Those go to a person, and I don't count them as right.

**Who made the answer keys:** the House published its own. AI made all the others, and no FDA, legal or freight specialist has checked them. AI also made the freight bills and shipping papers.

The pictures are examples on public or made-up papers. The scores come from the tests described under each one.

## My part

I decide what each tool should do, set the pass marks, and direct Claude Code to write the code. I'm self-taught, and I've been building these since May 2026.

**Jordan Walker** · Dayton, Oregon · jordanwalker07@proton.me

© 2026 Jordan Walker. All rights reserved.
