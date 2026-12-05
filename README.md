# Glycolic acid pH disclosure audit

Dated snapshots (September 2026, and a December 2026 update) of whether glycolic acid skincare brands publish the pH of their formulas on their own product pages. Compiled by Rodger, editor, [glycolicacidcleanser.com](https://glycolicacidcleanser.com/glycolic-acid-statistics/#disclosure-gap).

The percentage on a glycolic acid label tells you how much glycolic acid is in the formula. How much of it is in the free, un-ionised form depends on the formula's pH, so a percentage without a pH is half the information.

**Read the September audit as a page:** [glycolicacidcleanser-com.github.io/glycolic-acid-ph-disclosure-audit](https://glycolicacidcleanser-com.github.io/glycolic-acid-ph-disclosure-audit/) (the table, the figures and the method, generated from the September CSV).

## What is in this repository

| File | What it is |
|---|---|
| `data/ph-disclosure-audit-2026-12.csv` | December 2026 update: one row per product listed on glycolicacidcleanser.com on 1 December 2026 (31 products, 18 brands), plus one withdrawn product (32 rows) |
| `data/ph-disclosure-audit-2026-09.csv` | One row per brand and product audited on 5 September 2026 (31 rows) |
| `README.md` | This file: method, columns, status codes and caveats |
| `docs/index.html` | The September data as a web page, built by `tools/build_page.py`; do not edit by hand |

## Headline figures (September 2026)

- 31 brands were tracked on 5 September 2026, each with one glycolic acid product sold on Amazon US.
- 26 of them had a product page that could be read. Of those 26, **8 publish a numeric pH (31%)**.
- 13 raise pH at all. **5 of those give no number**: they use wording such as "pH-balanced" or "pH optimized", or call the pH proprietary.
- Of the 8 that publish a number, 6 give a range rather than a single value.

The five rows that are not in the 26 are excluded from the denominator: three products that are not on the brand's own site, one tracked name that is only a storefront wrapper, and one shop that had closed.

## December 2026 update

- **19 of the 31 products we list publish a numeric pH on the brand's own page.** Brand pages read 1 December 2026, with a browser that runs the page's JavaScript (one pH, Good Molecules 3.8, is only visible that way). TOUCH's site refused the re-check, so its four rows keep the 30 September 2026 reading, and each note says so.
- ⚠️ **This is not a rise from 8 of 26.** The two files count different sets: September has one tracked product per brand; December has one row per product we list, and since 30 September 2026 our selection ranks a product whose brand publishes a pH above one that does not, so the December list leans towards disclosers by design. Compare rows for the same product, not the totals.
- One row is a product we no longer list (`catalogue_status` = `withdrawn`): Advanced Clinicals' 10% glycolic and lactic acid serum, kept because the brand answered our pH question. It is outside the 31-product counts.
- Extra columns in the December file: `asin` (the Amazon US listing we link), `product_type`, `catalogue_status` (`active` or `withdrawn`), `glycolic_label` (strength as the brand states it; blends are recorded as blends) and `last_read` (DD/MM/YYYY). The other columns and status codes are as below.

## Columns (both files)

| Column | Meaning |
|---|---|
| `brand` | Brand name as it appears on the product page |
| `product` | The product audited |
| `status` | Disclosure category, defined below |
| `ph_value` | The pH exactly as the brand states it, including any range; empty when none is stated |
| `source_url` | The brand's own page that was checked |
| `note` | What was found, in a few words, and any re-verification date |

## Status codes

| Code | Meaning |
|---|---|
| `PH_PUBLISHED` | The brand's page states a numeric pH |
| `CLAIM_NO_NUMBER` | The page makes a pH claim ("pH-balanced") but gives no number |
| `NO_PH_ON_PAGE` | The page was read and says nothing about pH |
| `PH_PROVIDED_ON_REQUEST` | The page says nothing about pH, but the brand gave a figure when we asked by email. Added after the 5 September audit (two rows: YEOUTH, 15 November 2026; Advanced Clinicals, 27 November 2026); not counted among the 8 published pH values |
| `PRODUCT_NOT_ON_BRAND_SITE` | The product could not be found on the brand's own site; excluded from the 26 |
| `NO_BRAND_SITE` | There is no brand site, only a storefront wrapper; excluded from the 26 |
| `NOT_TRADING` | The shop had closed; excluded from the 26 |

## Method

1. For each tracked product, the brand's own website was read on 5 September 2026.
2. A pH counts as published only when the brand's own page states it as a number. Marketing language alone is recorded as `CLAIM_NO_NUMBER`.
3. Where a value was re-checked or added on a later date, the note says so. Two rows were updated after 5 September from customer-service replies: YEOUTH (15 November 2026) and Advanced Clinicals (27 November 2026). One brand's site blocks automated reading, so its value was read by hand from a browser session; the note says that too.

### Free acid, for readers who want to compute it

The share of glycolic acid left un-ionised at a given pH comes from the Henderson-Hasselbalch equation at glycolic acid's pKa of 3.83:

```
free acid (%) = label percentage ÷ (1 + 10^(pH − 3.83))
```

This is theoretical arithmetic from a stated pH, not a lab measurement. Heavily buffered or time-release formulas can deviate. The method for estimating free acid at a given pH was published by cosmetic chemist Michelle Wong at [Lab Muffin Beauty Science](https://labmuffin.com/free-acid-calculator-for-exfoliants-at-specific-ph-levels/); what this audit adds is each brand's own published pH.

## Caveats

- The September file is a snapshot from 5 September 2026 and has not been re-scored. Brands change their pages; re-check a row before relying on it.
- **Voibella Beauty was not "not trading".** The September row records the shop as closed; a re-read on 1 December 2026 found its Glycolic Acid Peel on sale. It stays out of the September denominator as read; the product is no longer in our list, so it has no December row.
- The September file was amended in place after 5 September 2026: a person's first name removed from three notes (30 October 2026), and the two emailed figures above added (20 and 28 November 2026). The headline (8 of 26) did not change. The repository history shows each change.
- The September file covers one product per brand, not each brand's whole range.
- The set is brands selling glycolic acid products on Amazon US, not the whole market.
- Publishing a pH range is not the same as publishing the strength: a range of pH 3.4 to 4.0 on an 8% product spans roughly 3.2% to 5.8% free acid.

## Licence and credit

The compilation is licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse it with credit to glycolicacidcleanser.com and a link to the [statistics page](https://glycolicacidcleanser.com/glycolic-acid-statistics/). The licence covers the compilation only, not the brands' own text.

## Corrections

If a brand's pH is wrong or out of date, open an issue on this repository with the page that shows it. A verified correction is fixed and dated.
