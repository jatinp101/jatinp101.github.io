---
layout: project
type: project
title: "AI Order-Intake Workflow"
permalink: projects/order-intake-ai-agent
# All dates must be YYYY-MM-DD format!
date: 2026-12-29
labels:
  - Python
  - LLM
  - Evaluation
thumb: /images/thumbs/order-intake.jpg
summary: Turns messy purchase orders from emails and PDFs into draft sales orders in ERPNext, and holds anything doubtful for a person. In progress.
---

*This project is in progress. Last updated 30 December 2026.*

Trade customers don't order in product codes. They write "3 boxes of M10 BZP nuts", and someone has to know that means 300 of `NUT-M10-ZP`. I'm building a pipeline that reads purchase orders from emails and PDFs, works out what was ordered, and creates a draft sales order in [ERPNext](https://github.com/frappe/erpnext), an open-source business system. When it isn't sure, it holds the order for a person.

<ol class="flow" style="--stops: 4">
  <li>Email or PDF</li>
  <li>Extract the lines</li>
  <li>Match to catalogue</li>
  <li>Draft order, or review</li>
</ol>

## What makes an order messy

I generated 60 test orders against a catalogue of 74 plumbing, fixings and electrical products, along with an answer key. I use 40 for development and keep 20 aside for final scoring. The orders mix several kinds of line:

- **Product codes and clean descriptions**, which should be easy.
- **Trade shorthand**, such as "M12x50 SS bolts" for a stainless steel hex bolt.
- **Typos**, such as "Copper end feed eblow 28mm 90 degere".
- **Boxes**, where the quantity depends on the pack size.
- **Late corrections**, such as "Sorry, one change: make the 28mm 90 elbows 25 instead of 20."
- **Lines nobody could resolve**, because a detail is missing or the product isn't in the catalogue. The right answer is to ask a person.

## Reading the order

I built two ways to read an order. The first uses only regular expressions, to show what an LLM would need to improve on. The second gives the document to an LLM, which returns the order lines in a fixed structure.

The LLM doesn't choose the product. Ordinary code does that, so every match can be traced and tested. The code also checks that each line and product code the LLM returns is really in the document. That helps if a document contains hidden instructions, because a line the LLM was tricked into adding won't match the text.

## Matching the product

My first matcher picked the product with the most similar spelling. With the LLM reading the orders, only 2 of 40 went through without a person. Most of the lines held needlessly were trade shorthand, because "M12x50 SS bolts" doesn't look much like "Hex bolt M12 x 50mm stainless steel A2".

Accepting weaker matches would have let wrong products through, since M16 and M12 bolts look almost the same as text. So I replaced similarity with a stricter rule: **a product matches only if it has every size and word the customer wrote, and no other product does.** Shorthand is translated first, and small spelling slips are corrected, but never in sizes. If several products fit, or none, a person decides.

## Results so far

I tuned the pipeline on the 40 development orders, then scored it on the 20 I'd kept aside:

| Held-out set: 20 orders, 74 lines | Regex | LLM |
|---|---|---|
| Lines handled correctly | 59 (80%) | 69–73 (93–99%) |
| Orders passed with no human | 13 | 13–14 |
| Passed orders that were wrong | 5 | 0 |

| Development set: 40 orders, 149 lines | Regex | LLM |
|---|---|---|
| Lines handled correctly | 98 (66%) | 149 (100%) |
| Orders passed with no human | 23 | 24 |
| Passed orders that were wrong | 7 | 0 |

A line counts as correct if the product and quantity are right, or if it couldn't be resolved and went to review. I ran the LLM three times on each set. The held-out figures are the range, and the development figures were the same each time.

Both versions use the new matcher and pass about the same number of orders. The difference is that the regex version passed 12 wrong orders across the two sets, and the LLM passed none. In one, the regex version read "twenty" elbows, missed the later change to 25, and passed the order anyway. A held order costs someone a few minutes, but a wrong order that looks right can go all the way to the customer.

The LLM still made mistakes on the held-out orders, mostly with shorthand such as "B32 breakers SP", but every one was held for a person. I've since fixed a matching problem behind that kind of mistake, so the development scores include the fix and the held-out scores don't. I've now seen where the held-out orders went wrong, so a fair new score needs new orders.

The most that should go through is 15 held-out orders and 24 development orders. The rest each contain a line that nobody could resolve without asking the customer.

**I expect lower scores on real orders.** The test orders are generated from templates, and I wrote the shorthand table knowing those templates, so neither set tests shorthand it hasn't seen. The PDFs also contain real text instead of scans.

## When a person needs to step in

One doubtful line holds the whole order, because a part-created order is harder to fix than one that hasn't started. A reviewer works from the command line, where they can see why each line was held and the closest products.

They can't simply accept a guess. Each held line needs a product code and quantity, or has to be dropped, before the order can be approved. Every decision is recorded with who made it.

## Creating the order in a real ERP

Clear and approved orders go to an ERP, the system a supplier runs its sales and stock on. I started with a small mock one, then connected the pipeline to a test installation of ERPNext.

I ran the development orders through it twice. That created 23 draft orders in all, every product, quantity and price was right, and the second run created no duplicates.

- **Orders arrive as drafts.** A person submits them, and the account the pipeline uses has limited access.
- **Repeats are safe.** ERPNext accepts the same order number twice, so the pipeline looks for an existing order first. If the lines are different, it goes to a person.
- **The customer must match exactly one ERPNext customer.** "Acme Limited" and "ACME Ltd." count as the same company, but "Acme North" doesn't.
- **Unclear delivery dates are flagged.** "By the 14th" becomes a real date. "ASAP" gets a placeholder and a note asking someone to check it.
- **Outages don't lose orders.** If the ERP or the LLM service is down, the order is kept and retried on the next run.

## What's next

It works from start to finish on test data, but it isn't ready for real customer orders:

- Read email attachments. They're ignored today, so if an email lists items in both its text and an attachment, the attached ones are missed without warning. This comes first.
- Read scanned PDFs and HTML-only emails, which go to a person for now.
- Take orders from an inbox instead of a folder, and give reviewers something easier than a command line.
- Score it on new orders, with trade shorthand it hasn't seen.

Source: [jatinp101/Order-Intake-AI-Agent](https://github.com/jatinp101/Order-Intake-AI-Agent/tree/dev)
