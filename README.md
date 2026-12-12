# UK coin mintages

How many of each British coin were struck, with where every figure came from.
1,446 coins from 1825 to 2027: 1,377 counts struck and 69 edition limits.
Snapshot of 2026-12-12. The live file, updated as figures change, is at <https://collectorists.com/data/uk-coin-mintages>.

## Cite it

Collectorists, "UK coin mintages" (dataset), https://collectorists.com/data/uk-coin-mintages, retrieved 2026-12-12. Licensed CC BY-SA 4.0.
DOI: [10.5281/zenodo.25127063](https://doi.org/10.5281/zenodo.25127063) (all versions). Also on Kaggle: <https://www.kaggle.com/datasets/chrisdorey/uk-coin-mintages>.

## What is in it, and what is not

A coin is included only when we can name the source of its figure: a Wikipedia revision
(whose tables cite the Royal Mint), the Royal Mint itself, or a citation recorded with the
figure. Figures we hold without a nameable source are left out, and so is any figure dated
before 1816 that does not carry a citation of its own: the Royal Mint kept no annual count
of most coins before the Great Recoinage.

An **edition limit** (`figure_kind` = `edition_limit`) is the most that may be struck of a
limited strike, such as a proof. It is not a count of coins made. For a circulating coin
the figure is the circulation mintage.

No prices, values or marketplace figures are included.

## Columns

| Column | What it holds |
|---|---|
| `id` | Our stable identifier for the coin (the last part of its page address). |
| `title` | The coin as we name it. |
| `issuer` | The issuing authority: Kingdom of England, Kingdom of Great Britain, United Kingdom, Commonwealth of England. |
| `monarch` | The head of state the obverse names, where there is one. |
| `denomination` | The denomination as collectors write it (50p, £2, Shilling). |
| `year` | The date on the coin. For an undated coin, the first year of its period. |
| `year_to` | The last year of an undated coin's period; blank for a dated coin. |
| `mint` | The mint, where recorded. |
| `mint_mark` | The mint mark, where there is one. |
| `strike` | How it was struck: circulating, bu, proof, silver-proof, gold-proof and so on. |
| `metal` | The metal, where recorded. |
| `collection` | The set or programme we file it in, where there is one. |
| `figure` | The number: a count struck, or an edition limit (see figure_kind). |
| `figure_kind` | "mintage" for a count struck (for a circulating coin, the circulation mintage), "edition_limit" for the most that may be struck of a limited strike, which is not a count of coins made. |
| `source` | Where the figure came from. |
| `source_url` | A page where it can be checked, where we may link one (a Wikipedia revision, an ECB page). Royal Mint figures are named without a link. |
| `changed_on` | The date we last added or corrected this figure, where that was recorded (from 14 November 2026). See /mintage-changes. |
| `page_url` | The coin's page on collectorists.com. |

## What changed

Every mintage we add, correct or remove is listed, dated, with its source, at
<https://collectorists.com/mintage-changes> (RSS: <https://collectorists.com/mintage-changes/rss.xml>).
Spotted a wrong figure? Use "Spotted a mistake?" on the coin's page (`page_url`).

## Licence

Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). Credit
Collectorists with a link to https://collectorists.com/data/uk-coin-mintages. Most rows were read from Wikipedia, whose licence
is also CC BY-SA 4.0; those rows name the revision in `source_url`.
