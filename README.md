# Private Ledger

A small spending ledger made with [Najova](https://najova.com): recurring costs, what is due next, payments and
one-off purchases, with totals a month and a year. It runs on your own computer as a webNaja site; the data is one
NAIL file beside the pages, and nothing goes online.

## Run it

It needs a Workbench build of Najova (`njim channel wb`): its look uses `$style` and `$theme`, which Release Candidate builds keep back for now.

```
naja run tools/example.naja     # optional: a ledger.nail with made-up costs to try it with
naja serve . --port=8790
```

Then open http://localhost:8790/.

## What it keeps

`ledger.nail` (made on the first save, and kept out of git):

- **groups**: the names costs are grouped under, each with its own subtotal
- **costs**: recurring costs: name, group, amount, currency, paid every month or year, the next payment date
- **spent**: money that went out: date, what, group, the AU$ the bank took, and the cost it paid (0 for a one-off)

Recording a payment moves the cost's next date on by a month or a year, keeping its billing day (31 Jan, 28 Feb,
31 Mar). A cost in another currency is counted in the totals at the AU$ its last payment took; until its first
payment it is listed as not counted yet.

To change a cost or fix a wrong entry, edit `ledger.nail` in a text editor and refresh the page.

## Files

- `index.wnaj`: the ledger page (on wide screens: due soon and recurring costs on the left, spent and the entry forms on the right)
- `modules/look.naja`: the look (theme and styles)
- `pay.wnaj`, `spend.wnaj`, `cost.wnaj`: record a payment, add a one-off purchase, add a recurring cost
- `modules/ledger.naja`: loading, saving, dates and totals
- `tools/example.naja`: an example ledger

## AI Disclosure

This project *"Private-Ledger"* was programmed using the assistance of AI, this was done to assist in programming & training. All creative decisions are planned & decided by a human developer.

## Licence

Apache License 2.0: see [LICENSE](LICENSE).
