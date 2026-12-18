# Decisions

*Written on 2026-12-17, about two months after the code (October 2026): the decisions are reconstructed from the code, the README and the evaluation results, not recorded at the time.*

**Prompts as data, versioned.** `v1` and `v2` live side by side in `extractor.py` and the evaluation runs both on the same cases, so a change of prompt is a measured comparison.

**Three levels of correctness.** Valid JSON is not enough: the schema is checked, then the sums (line items add up to the net total, net plus VAT equals the total) and the currency code. A well-formed answer with wrong arithmetic is reported as an error.

**API errors and model errors kept apart.** A network or quota failure says nothing about the model, so it is excluded from the denominator. A validation failure counts against the model.

**Synthetic documents with fixed seeds.** The expected answer is known by construction and the test sets can be regenerated. The cost is that real invoices are messier: the results are likely optimistic, and the README says so.

**Wilson interval and exact sign test.** With 40 cases and a result at the ceiling (40/40), the bootstrap collapses to [1.00, 1.00]; Wilson does not. The comparison between prompts is paired, so the sign test on discordant cases is the right one.

**An ablation on the schema descriptions.** I removed them to see if they mattered. They did not, in this setup.