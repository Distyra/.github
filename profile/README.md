# Distyra

### European bank data, done correctly.

Raw European bank data, distilled into signal you can use. Distyra takes bank data in, reads it the way Europe actually pays, and hands you something you can build on: a clean transaction feed, enriched transactions, or credit-ready cash flow features. Use one layer or the whole stack.

| Ingest | Enrich | Score |
|---|---|---|
| **Connect:** live PSD2 bank feeds through a hosted link, one schema across banks. **Statements:** European statement formats into the same pipeline. | **Enrichment:** every raw line resolved to merchant, logo, category, country and transaction type, with European context. | **Underwriting:** scorecard-ready cash flow features, including DSCR and recurring commitments, from statements or Connect data. |

### Why "correctly" matters

Generic engines get Europe wrong, quietly. A Bpifrance loan repayment becomes a vendor payment, so the borrower looks less indebted than they are. Knab resolves to a Latvian state bureau. URSSAF and the Finanzamt land in discretionary spending, and every ratio built on them drifts. Nothing throws an error: the number just comes out wrong, and you find out later.

Distyra reads the local counterparty right, because in Europe that's usually the one that decides the case. That's what makes the feed trustworthy for a banking app, the vendor names right for an accounting tool, and the DSCR sound for a lender.

### Built for developers

REST and OpenAPI, with typed SDKs for TypeScript (`npm i @distyra/sdk`) and Python. Enrichment is self-service and free up to 10,000 transactions a month, no card. Try it with no key at all: paste your messiest transaction lines into the [live demo](https://www.distyra.eu/eu-correctness.html).

### Made in the EU

EU-resident end to end, zero US sub-processors. Live bank data flows to you; we don't warehouse it.

- API reference: https://www.distyra.eu/reference.html
- For AI-assisted coding (llms.txt): https://www.distyra.eu/llms.txt
- Website: https://www.distyra.eu

<sub>Developed by Brightfield Software (KvK 99530368), Netherlands.</sub>
