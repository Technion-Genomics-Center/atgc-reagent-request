# ATGC reagent request

The request form the bench uses to ask the lab manager to order something.
One self-contained page, no server, no build step for the reader.

**Live:** https://technion-genomics-center.github.io/atgc-reagent-request/

## Where the source is

`build.py` and `template.html` live in the platform repository, under
`ReagentRequest/`. They are **not** copied here, so there is no second version
to drift out of step with the catalogue.

The page is built on a machine that has the lab share, because the builder
reads `data/reference/reagents.csv` from it — the catalogue of what the lab
actually buys. A GitHub runner has no share and cannot rebuild it, which is
why this repository serves a committed build rather than making one.

## What is on the page

Item names, catalogue numbers and vendor names, so the bench can pick a real
product instead of describing one. A request is sent by email to the lab
manager; nothing is stored and nothing is sent anywhere else.

**No prices.** The builder greps the finished page for price-like text and
refuses to write it if any is found — checked over the output, not the input,
because the inputs are not what gets published.
