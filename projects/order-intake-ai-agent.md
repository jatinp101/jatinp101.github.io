---
layout: project
type: project
title: "Order Intake AI Agent"
permalink: projects/order-intake-ai-agent
# All dates must be YYYY-MM-DD format!
date: 2026-12-29
labels:
  - Python
  - LLM
  - Evaluation
thumb: /images/thumbs/order-intake.jpg
summary: Turns messy purchase orders from emails and PDFs into sales orders, and holds anything doubtful for a person. In progress.
---

*This project is in progress. The results below are from 29 December 2026.*

Trade customers don't order in product codes. They write "3 boxes of M10 BZP nuts", and someone has to know that means 300 of `NUT-M10-ZP`. I'm building a pipeline that reads purchase orders from emails and PDFs, works out what was ordered, and prepares a sales order. When it isn't sure, it holds the order for a person.

<ol class="flow" style="--stops: 4">
  <li>Email or PDF</li>
  <li>Extract the lines</li>
  <li>Match to catalogue</li>
  <li>Sales order, or review</li>
</ol>

## What makes an order messy

I generated 60 test orders against a catalogue of 74 plumbing, fixings and electrical products, along with an answer key. The orders mix several kinds of line:

- **Product codes and clean descriptions**, which should be easy.
- **Trade shorthand**, such as "M12x50 SS bolts" for a stainless steel hex bolt.
- **Typos**, such as "Copper end feed eblow 28mm 90 degere".
- **Boxes**, where the quantity depends on the pack size.
- **Late corrections**, such as "Sorry, one change: make the 22mm 90 elbows 55 instead of 50."
- **Lines nobody could resolve**, because a detail is missing or the product isn't in the catalogue. The right answer is to ask a person.

## Starting without AI

The first extractor uses only regular expressions, to show what an LLM would need to improve on. It handled 34% of lines correctly on the development orders.

Its most worrying mistake was the late correction. In one of the separate orders I keep for final scoring, it read line by line, saw 50 elbows, missed the change to 55, and passed the order with full confidence. A held order costs someone a few minutes, but a wrong order that looks right can go all the way to the customer.

## Adding the LLM

The LLM has one job: read the document and return the order lines in a fixed structure. It doesn't choose the product. Ordinary code does that by comparing each line with the catalogue, so every match can be traced and tested.

The code also checks the LLM's work. An order goes to review if:

- a line or product code isn't in the original document
- a product code contradicts its description
- two products match almost equally well
- the LLM fails to give a usable answer after one retry

These checks also help if a document contains hidden instructions, because a line the LLM was tricked into adding won't match the text.

## Results so far

| Development set: 40 orders, 149 lines | Regex | LLM |
|---|---|---|
| Lines handled correctly | 50 (34%) | 96 (64%) |
| Lines missed or given the wrong quantity | 50 | 0 |
| Lines sent to review needlessly | 49 | 53 |
| Orders passed with no human | 3 | 2 |
| Passed orders that were wrong | 1 | 0 |

A line counts as correct if the product and quantity are right, or if it couldn't be resolved and went to review.

The LLM caught seven of the eight late corrections and sent the eighth to review. Every line it didn't handle correctly was held for a person, so none of its mistakes would have reached a customer.

It still passes only 2 orders out of 40. One doubtful line holds the whole order, because a part-created order is harder to fix than one that hasn't started. Better reading alone doesn't get many more orders through.

## The bottleneck moved

Of the 53 lines held needlessly, 47 were written in trade shorthand. The matcher compares spelling, and "M12x50 SS bolts" doesn't look much like "Hex bolt M12 x 50mm stainless steel A2". In 32 of the 53, its best guess was already the right product, but it wasn't confident enough to say so.

Lowering the confidence threshold would let more orders through, but it would also let through the wrong guesses. The matcher needs to understand sizes, finishes and trade terms instead.

## Creating the order safely

The orders are meant for an ERP, the system a supplier runs its sales and stock on. I built a small mock one with FastAPI and SQLite:

- Sending the same purchase order twice returns the original order instead of creating a second.
- Sending the same order number with different lines is refused.
- Every product code is checked again, so an invented one can't get in.

## What's next

- Teach the matcher trade shorthand.
- Connect the pipeline to the mock ERP. Both work, but orders aren't submitted automatically yet.
- Score the LLM on the 20 orders I've kept aside, which I'm not using for tuning.

The test orders are generated from templates, and the PDFs contain real text instead of scans. Real orders will be messier, so I expect these scores to be flattering.

Source: [jatinp101/Order-Intake-AI-Agent](https://github.com/jatinp101/Order-Intake-AI-Agent)
