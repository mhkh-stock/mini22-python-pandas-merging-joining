# Mini #22 — Python pandas Merging, Joining & Lookup Pack — Full Documentation

I am Muhammad Hashir. I built this project to show how I merge, join, and look up data in pandas without losing rows or doubling totals. It takes one small shop dataset, plants the usual join mess in it on purpose, and then works through ten techniques that catch that mess.

All data in this project is SAMPLE / DEMO data. The store is fictional. I named it "Noor Electronics". The customers, products, orders, employees, and returns are fictional too. I do not claim any of it as real client data or real business data.

## 1. Overview

This is my pandas merging and joining pack. It sits next to Mini #19, my groupby pack, and Mini #21, my time-series pack. The shop is the same fictional Noor Electronics shop as my Mini #1 and Mini #3 SQL projects. The clean base is the same too: 32 clean orders, 52 clean order lines, and PKR 346,800 of revenue, from January to June 2026.

On top of that clean base, I planted the mess a joins pack needs:

- Product 2 is listed twice in the catalogue, at two prices.
- Customer 7 is listed twice, in two cities.
- Order 33 has a string customer key, `CUST-05`, that does not match customer 5.
- Order line 54 points at product 99, which does not exist.
- Order line 55 points at product `P-03`, a wrong-format key that does not match product 3.
- One monthly extract repeats a line that another month already sent.
- One return points at order 99, which does not exist.
- One employee reports to manager E99, who does not exist.

Nothing here is an accident. Every planted row is listed in `data/README.md`. That is what makes the checks exact. I know what should match, what should not match, and what each join should do to the totals.

The ten techniques are:

1. Inner merge, with the duplicate product key left live.
2. Left merge, keeping the unmatched lines visible.
3. Outer merge, finding the product that never sold.
4. Multi-key merge, matching returns on order and product together.
5. Indicator merge, labelling every row both, left-only, or right-only.
6. Concat of six monthly files, with duplicate handling.
7. Lookup with `map()`, for a one-column category lookup.
8. `merge_asof`, for the price in effect on the order date.
9. Self-join, for the manager lookup.
10. Cross-join guard plus a row-count validation summary.

One question runs through the whole pack. We joined the tables — can we still trust the totals? The short answer is: only if you check. The inner merge in technique 1 turns PKR 349,300 of matched line revenue into a naive sum of PKR 400,300. The extra PKR 51,000 is six keyboard lines counted twice. No error is raised. No warning is printed. The only defence is to check the key before you merge, and to reconcile row counts and totals after you merge. This pack shows both habits, ten times.

The check script has 520 checks. All 520 pass. It recomputes every number from the raw CSV files using only the Python standard library, with no pandas.

## 2. Business problem

Real business data does not arrive in one clean table. Orders sit in one file. Products sit in another. Customers sit in a third. Prices change over time in a fourth. Monthly extracts arrive month by month. To answer a simple question like "what did we sell, by category?", an analyst has to join those tables together.

Joins fail in quiet ways. The failures this pack is built around are:

- A duplicate key on the right side of a join multiplies rows. Totals inflate. Nobody notices, because the code runs fine.
- An inner join deletes the rows that do not match. The report looks clean. The evidence of bad data is gone.
- A bad key looks like a missing row. `CUST-05` is not absent data. It is a misspelled key. A join that drops it reports a smaller business than the real one.
- A re-sent monthly file duplicates rows when the files are stacked. The stacked total is wrong until someone dedupes.
- A lookup that misses returns a blank, not an error. If nobody counts the blanks, the lookup lies by omission.
- A price lookup that uses today's catalogue price answers the wrong question for old orders. The right question is what the price was on the order date.
- A cross join of two medium tables can explode into millions of rows. It should be stopped before it is built, not after.

The questions this pack answers are the ones a working analyst asks every week:

- What matched? What did not match? What got duplicated?
- What did the join do to my totals?
- Which product never sold? Which customers never ordered?
- Which returns land on a real order line, and what are they worth?
- Did the monthly files double-count anything?
- What was the price in effect when each order was placed?
- Who manages whom, and whose manager is missing?

So the problem I set myself was this. Build ten small, clear pandas techniques. Each one answers one of those questions. Each one writes one output file. Then prove every number again with an independent check script, and reconcile every technique's inputs against its outputs in one validation table.

## 3. What it delivers

The project delivers ten technique CSV files, one chart, one summary file, and one findings write-up. It also delivers the scripts that make all of them, and a check script that verifies them.

The headline numbers, all verified from the code and the data, are:

| Measure | Value |
|---|---|
| Clean orders / clean lines | 32 / 52 (Jan–Jun 2026) |
| Clean revenue | PKR 346,800 |
| Raw order-lines file | 55 lines, PKR 366,800 |
| Planted bad-key lines | 3 lines, PKR 20,000 |
| Inner merge (T1) | 59 rows from 53 matched lines |
| Inner merge naive sum | PKR 400,300 |
| Fan-out overstatement (T1) | PKR 51,000 |
| Left merge (T2) | 55 rows, 53 matched, 2 unmatched |
| Matched / unmatched value (T2) | PKR 349,300 / PKR 17,500 |
| Outer merge (T3) | 56 rows, 1 orphan product |
| Orphan product | Bluetooth Speaker, never sold |
| Multi-key merge (T4) | 4 of 5 returns matched |
| Returned value | PKR 43,500 |
| Net revenue after returns | PKR 303,300 |
| Indicator merge (T5) | 35 rows: 32 both, 1 left-only, 2 right-only |
| Concat (T6) | 53 rows stacked, 52 after dedupe |
| `map()` lookup (T7) | 53 of 55 lines mapped |
| Mapped revenue (T7) | PKR 349,300 |
| `merge_asof` (T8) | 41 exact, 11 differ, total diff PKR −100 |
| As-of revenue (T8) | PKR 346,700 |
| Self-join (T9) | 4 of 6 employees have a manager |
| Cross-join guard (T10) | 55 × 9 = 495 > 200 cap, blocked |
| Checks | 520 passing |

The ten output files are:

| File | Rows | What it holds |
|---|---|---|
| `technique_01_inner_merge.csv` | 59 | Lines joined to the raw catalogue, duplicate key live |
| `technique_02_left_merge.csv` | 55 | All lines, matched flag, orphans kept |
| `technique_03_outer_merge.csv` | 56 | All lines plus the never-sold product |
| `technique_04_multikey_merge.csv` | 5 | Returns matched on order and product |
| `technique_05_indicator_merge.csv` | 35 | Orders and customers with match status |
| `technique_06_concat_monthly.csv` | 52 | Six monthly files stacked and deduped |
| `technique_07_map_lookup.csv` | 55 | Category looked up with `map()` |
| `technique_08_merge_asof.csv` | 52 | Price in effect on each order date |
| `technique_09_self_join.csv` | 6 | Employees with manager names |
| `technique_10_validation_summary.csv` | 10 | Row-count reconciliation for all techniques |

Row counts here count data rows. They do not count the header row.

`outputs/summary.json` holds the headline numbers in machine-readable form. It has 55 keys, counting the nested category revenue object as one key. `outputs/findings.md` is the teaching write-up. It explains what each technique shows, in plain words. `outputs/revenue_by_category.png` is a two-panel chart. The left panel shows revenue by category after the join. The right panel shows matched against unmatched order lines.

## 4. Data

All data is SAMPLE / DEMO data. I generated it with `src/generate_data.py`. The generator has no randomness at all. The clean base data and the planted mess are written out as fixed lists in the script. Running it again produces the identical files, byte for byte. I verified this in a clean copy of the project, and the check script verifies it on every run.

There are seven raw files in `data/raw/`, plus six monthly extract files in `data/raw/monthly/`. Thirteen CSV files in total.

### orders_SAMPLE.csv — 33 rows

One row per order. Columns: `order_id`, `customer_id`, `order_date`. Orders 1 to 32 are clean. They run from 2026-01-08 to 2026-06-28. Order 33 is planted. Its customer key is the string `CUST-05` and its date is 2026-06-30. The other 32 customer ids are plain numbers from 1 to 10.

### order_items_SAMPLE.csv — 55 rows

One row per order line. Columns: `line_id`, `order_id`, `product_id`, `quantity`, `unit_price_pkr`. Lines 1 to 52 are clean and total PKR 346,800. Lines 53 to 55 are planted and total PKR 20,000. The whole file totals PKR 366,800.

- Line 53 belongs to order 33 and product 1. The product is good. The customer key on its order is bad. Its value is PKR 2,500.
- Line 54 belongs to order 5 and product 99. Product 99 does not exist. Quantity 2 at PKR 6,500 is PKR 13,000.
- Line 55 belongs to order 12 and product `P-03`. That is a wrong-format key for product 3. Its value is PKR 4,500.

Line revenue is always quantity times unit price. The check script tests the clean total, the planted total, and the file total separately.

### products_SAMPLE.csv — 10 rows

One row per catalogue listing. Columns: `product_id`, `product_name`, `category`, `price_pkr`. There are nine products, but ten rows. Product 2, the Mechanical Keyboard, is listed twice. The first listing is "Mechanical Keyboard" at PKR 8,500. The second is "Mechanical Keyboard - old listing" at PKR 8,000. That duplicate key is the fan-out trap in technique 1.

| ID | Product | Category | Catalogue price (PKR) |
|---|---|---|---|
| 1 | Wireless Mouse | Electronics | 2,500 |
| 2 | Mechanical Keyboard | Electronics | 8,500 |
| 3 | Laptop Stand | Electronics | 4,500 |
| 4 | Office Chair | Furniture | 18,000 |
| 5 | Desk Lamp | Furniture | 4,200 |
| 6 | Notebook Set | Stationery | 1,200 |
| 7 | Ceramic Mug Set | Kitchen | 3,200 |
| 8 | Dinner Set 24pc | Kitchen | 14,500 |
| 9 | Bluetooth Speaker | Electronics | 6,500 |
| 2 | Mechanical Keyboard - old listing | Electronics | 8,000 |

Product 9, the Bluetooth Speaker, never sold. It is the orphan the outer merge finds. Eight products sold. Four categories appear: Electronics, Furniture, Stationery, and Kitchen.

### customers_SAMPLE.csv — 13 rows

One row per customer listing. Columns: `customer_id`, `customer_name`, `city`, `signup_date`. There are twelve customers, but thirteen rows. Customer 7, Maryam Iqbal, is listed twice with the same signup date, 2026-03-01. One row says Islamabad. The other says Rawalpindi. That duplicate key is why the indicator merge dedupes customers first.

Ten customers placed the 32 clean orders. Customers 11, Hira Shah, and 12, Danish Iqbal, never ordered. They are the right-only rows in technique 5. Cities in the file are Lahore, Karachi, Islamabad, Faisalabad, Multan, Peshawar, Quetta, and Rawalpindi. Signup dates run from 2025-11-02 to 2026-05-19.

### employees_SAMPLE.csv — 6 rows

One row per employee. Columns: `employee_id`, `employee_name`, `role`, `manager_id`. Employee codes run E01 to E06. E01 is the Owner and has an empty manager. E02, the Sales Lead, and E03, the Sales Assistant, report to E01. E04, the Warehouse Lead, and E05, the Support Agent, report to E02. E06, the Delivery Rider, reports to E99. E99 does not exist. That is the planted orphan manager.

### returns_SAMPLE.csv — 5 rows

One row per return. Columns: `return_id`, `order_id`, `product_id`, `qty_returned`, `reason`. Four returns match a real order line. Return 5 is for order 99, which does not exist. It is the orphan return. Every return has quantity 1.

### price_history_SAMPLE.csv — 12 rows

One row per price change. Columns: `product_id`, `effective_from`, `price_pkr`. Nine products have a starting price from 2026-01-01. Three products changed price mid-year:

- Wireless Mouse: PKR 2,500 to PKR 2,300 on 2026-04-01.
- Mechanical Keyboard: PKR 8,500 to PKR 9,000 on 2026-03-01.
- Dinner Set 24pc: PKR 14,500 to PKR 13,900 on 2026-05-01.

The other six products held one price all year. Twelve rows in total: nine starting prices plus three changes.

### monthly/orders_2026-0X_SAMPLE.csv — 6 files, 53 rows

One file per month, January to June 2026. Each file holds that month's clean order lines. Columns: `line_id`, `order_id`, `product_id`, `quantity`, `unit_price_pkr`, `order_date`. In these files `order_date` holds only the month, like `2026-01`. It is not a full date.

Row counts per file are 8, 10, 5, 8, 11, and 11. They stack to 53 rows. Line 22 appears twice. It is in the March file, and the April file carries it again with its March month value. That is the re-sent extract. After dedupe there are 52 rows and PKR 346,800. The stacked revenue before dedupe is PKR 351,600. The difference is line 22, worth PKR 4,800. The three planted bad-key lines are not in the monthly files. They arrived outside the monthly extracts.

### How the demo data was designed

The clean base comes first. It is the same shop data as Mini #1 and Mini #3, so the clean totals reconcile across my portfolio: 32 orders, 52 lines, PKR 346,800. Then the generator adds the planted rows, each one labelled in the code and in `data/README.md`.

I designed it this way so every technique has something real to catch, and so the expected answer is known exactly. A duplicate key must double six lines. An outer merge must find exactly one orphan product. An indicator merge must read 32, 1, 2. If any of those numbers move, something broke.

The honest limit is the mirror image. The mess is planted, not discovered. Real messy data has unknown unknowns. Here the orphans are listed so the checks can be exact.

## 5. Architecture / pipeline

The pipeline has four Python scripts in `src/`. Each one does one job. Data flows in one direction.

```text
src/generate_data.py
    writes 7 CSVs in data/raw/ and 6 CSVs in data/raw/monthly/
        |
src/run_techniques.py
    reads the raw CSVs
    writes 10 technique CSVs in outputs/
    writes outputs/summary.json
    writes outputs/findings.md
        |
src/build_chart.py
    reads technique_07 and technique_02 CSVs
    writes outputs/revenue_by_category.png
        |
src/checks.py
    reads the raw CSVs and every output
    recomputes every number with the standard library only
    prints one PASS / FAIL summary, exits 0 only if all pass
```

The generator is deterministic, so the sample data never drifts. `run_techniques.py` is the analysis. It uses pandas. `build_chart.py` uses matplotlib and reads the technique outputs, not the raw files. So the chart can only show what the joins already produced. It also asserts that both technique files it reads have 55 rows. If they do not, it stops instead of drawing a wrong chart.

`checks.py` is the independent proof. It uses only the Python standard library. It does not import pandas. That matters. If the analysis and the check shared the same library and the same code path, a shared mistake could pass both. Here the check rebuilds the joins a second way, with plain dictionaries and sets.

Two design rules run through `run_techniques.py`.

First, join keys are read as strings on both sides. The orders file is read with `customer_id` as text. The items, products, and returns files are read with `product_id` as text. That is why `CUST-05`, `P-03`, and `99` fail to match exactly as they would in a real messy feed. Nothing is silently converted into a match.

Second, duplicate dimension keys are deduped explicitly, never silently. The script builds a deduped products table and a deduped customers table, keeping the first listing of each key. Most techniques use the deduped tables. Technique 1 deliberately uses the raw catalogue, duplicate and all, to show what happens when you forget that step.

The dependencies are in `requirements.txt`:

```text
pandas>=2.0,<3
matplotlib>=3.7,<4
```

Money handling is simple and strict. Quantities and prices are integers. Line revenue is quantity times unit price, an integer. There are no percentages in this pack, so there is no rounding question. The `money()` helper rounds a value to the nearest whole rupee and returns an integer.

## 6. Database design

There is no database in this project. There is no SQL, no SQLite file, and no server. The data design is a flat-file design, and I keep it that way on purpose. The skill being shown here is pandas merging, not database work. Other minis in my portfolio cover SQL joins and star schemas. Mini #3 covers the same shop with SQL joins.

The flat-file design still has a clear structure. It mirrors how a small shop's tables would look in a database:

- `orders` is the order header table. One row per order. Key: `order_id`. It points at `customers` through `customer_id`.
- `order_items` is the order line table. One row per line. Key: `line_id`. It points at `orders` through `order_id` and at `products` through `product_id`.
- `products` is the product dimension. Intended key: `product_id`. The duplicate listing breaks that key on purpose.
- `customers` is the customer dimension. Intended key: `customer_id`. The duplicate listing breaks that key on purpose.
- `employees` is a self-referencing table. `manager_id` points back at `employee_id` in the same table.
- `returns` points at an order line through the pair (`order_id`, `product_id`). Neither key alone is enough. Together they identify the line.
- `price_history` is a slowly changing price table. One row per product per price change. The price in effect on a date is the latest row on or before that date.
- The six monthly files are monthly extracts of order lines. Stacked together, they should equal the 52 clean lines. The duplicate line breaks that on purpose.

The relationships are the usual ones. One order has many lines. One customer has many orders. One product appears on many lines. One manager has many reports. Every technique in the pack is one of those relationships, joined in pandas, with the match quality measured.

If this were real shop data, I would land these files in database tables with primary keys and foreign keys. The duplicate product and customer keys would fail to load, which is the right outcome. The orphan keys would fail their foreign key checks. But for a teaching pack, CSV files keep every step visible. A reader can open any file and see the whole table.

## 7. Transformation & analysis logic

This section explains each technique. It gives the pandas pattern, the exact definition, and the result.

### Technique 1 — Inner merge, duplicate key live

Pattern: `items.merge(products, on="product_id", how="inner")`, using the raw products file with the duplicate still in it.

An inner merge keeps only rows that match on both sides. Fifty-three of the 55 lines match a product. Lines 54 and 55 do not match, so they vanish. That is the first lesson. The inner join deletes the evidence.

The second lesson is bigger. Six lines are for product 2, the Mechanical Keyboard. Product 2 appears twice in the catalogue. So each of those six lines matches twice, and becomes two output rows. The output has 59 rows from 53 distinct lines.

A naive revenue sum over the output reads PKR 400,300. The matched lines are really worth PKR 349,300. The fan-out excess is PKR 51,000. That is the six keyboard lines, each worth PKR 8,500, counted one extra time each.

No error is raised. Pandas did exactly what it was asked to do. The fix is to dedupe the key before merging, or to merge with `validate="many_to_one"` so pandas raises an error when the right side has duplicate keys. This pack recommends that guard in the findings. It does not use it in technique 1, because technique 1 exists to show the failure.

### Technique 2 — Left merge, orphans kept

Pattern: `items.merge(products_dedup, on="product_id", how="left")`, using the deduped catalogue.

A left merge keeps every row from the left table. Misses get blank product fields. The output has 55 rows, one per line. Fifty-three lines match. Two lines do not: line 54, product 99, and line 55, product `P-03`.

The script adds an `is_matched` flag from whether the product name is present. Matched revenue is PKR 349,300. Unmatched value is PKR 17,500. That is line 54 at PKR 13,000 plus line 55 at PKR 4,500.

This is how you count orphans instead of losing them. The two bad lines stay visible, with their value attached, so someone can fix the keys.

Note what matched means here. Line 53 matches, because product 1 exists. Its order has the bad customer key, but this join is about products, not customers. So matched revenue, PKR 349,300, is the clean PKR 346,800 plus line 53 at PKR 2,500.

### Technique 3 — Outer merge, both sides' orphans

Pattern: `items.merge(products_dedup, on="product_id", how="outer", indicator=True)`.

An outer merge keeps orphans from both sides. The output has 56 rows. Fifty-three rows are `both`, a line with its product. Two rows are `left_only`, lines 54 and 55 with no product. One row is `right_only`, a product with no line.

That one right-only product is the Bluetooth Speaker, product 9, at PKR 6,500. It never sold. The outer merge is the only join that answers "what never sold?" in one step.

### Technique 4 — Multi-key merge, returns

Pattern: `returns.merge(items, on=["order_id", "product_id"], how="left")`.

A return matches an order line only when both keys agree. The order must match and the product must match. Four of the five returns match. Return 5, for order 99, matches nothing.

Returned value is quantity returned times the unit price on the matched line:

| Return | Order | Product | Line | Value (PKR) |
|---|---|---|---|---|
| 1 | 6 | 2 | 9 | 8,500 |
| 2 | 15 | 1 | 23 | 2,500 |
| 3 | 22 | 8 | 32 | 14,500 |
| 4 | 3 | 4 | 5 | 18,000 |
| 5 | 99 | 1 | — | 0, orphan |

Total returned value is PKR 43,500. Net revenue after returns is the clean PKR 346,800 minus PKR 43,500, which is PKR 303,300.

One honest note on that net figure. It is clean revenue minus matched returns. It does not include the planted lines. That is the right definition for a clean headline, and the findings say so. But a reader should know which revenue the returns were subtracted from.

### Technique 5 — Indicator merge, orders and customers

Pattern: `orders.merge(customers_dedup, on="customer_id", how="outer", indicator=True)`.

The indicator labels every output row. The output has 35 rows. Thirty-two rows are `both`: the 32 clean orders with their customers. One row is `left_only`: order 33, whose customer key `CUST-05` matches nobody. Two rows are `right_only`: customers 11 and 12, who never ordered.

The customers table is deduped first. Without that step, customer 7's three orders would each match twice, and the indicator counts would be wrong. The dedupe keeps the first listing, the Islamabad row. Section 12 notes that choice.

The indicator is the join's audit trail. One column tells you what matched where. My habit from this pack is simple. Run every production join with the indicator on, at least once, and read the counts before you trust the output.

### Technique 6 — Concat monthly files, then dedupe

Pattern: read every file matching `monthly/orders_*_SAMPLE.csv` in sorted order, add a `source_file` column with the month, then `pd.concat(...)`, then `drop_duplicates(subset=["line_id"], keep="first")`.

Concat is a union, not a join. It stacks rows. The six files stack to 53 rows. Line 22 appears twice, once from March and once from April. Dropping duplicates on `line_id` keeps the first copy, the March one. The output has 52 rows. Revenue is PKR 346,800, the clean total exactly.

The `source_file` column is what makes the duplicate traceable. Without it, I would know a line was duplicated but not which files sent it. The check script verifies that line 22 was kept from the March file, and that every monthly file on disk is represented in the output. A new month's file is picked up by the glob pattern instead of being silently ignored.

Never trust a stacked total before the dedupe. The stacked revenue here is PKR 351,600. The true revenue is PKR 346,800. The PKR 4,800 gap is one re-sent line.

### Technique 7 — Lookup with map()

Pattern: build a dictionary-like series from the deduped catalogue, `products_dedup.set_index("product_id")["category"]`, then `items["product_id"].map(cat_map)`.

`map()` is a join for one column. It is fast and readable. It is also silent about misses. Unknown keys become blank, not errors. Fifty-three lines map to a category. Lines 54 and 55 map to nothing. The script adds an `is_mapped` flag and counts the misses. A lookup that never checks its misses lies by omission.

Mapped revenue by category is:

| Category | Mapped revenue (PKR) |
|---|---|
| Electronics | 106,500 |
| Kitchen | 106,000 |
| Furniture | 105,600 |
| Stationery | 31,200 |
| Total mapped | 349,300 |

Electronics edges Kitchen by PKR 500. The gap is real but tiny. No category dominates this shop.

One careful distinction. Mapped Electronics revenue is PKR 106,500 because it includes line 53, the planted Wireless Mouse line worth PKR 2,500. Clean-lines Electronics revenue is PKR 104,000. The other three categories are the same either way. `data/README.md` states the clean split. The findings state the mapped split. The check script pins both, so the two numbers cannot be confused silently.

### Technique 8 — merge_asof, price in effect

Pattern: join the 52 clean lines to their order dates, sort by date, then `pd.merge_asof(left, prices, left_on="order_date", right_on="effective_from", by="product_id")`.

`merge_asof` is a nearest-backwards join. For each line, it finds the latest price row for that product on or before the order date. That is the price in effect when the order was placed.

Only the 52 clean lines are used. The planted lines have no trustworthy product or order, so they are left out. Every clean line finds an effective price. Forty-one lines were sold at exactly the price in effect. Eleven lines differ.

The eleven differing lines are all after a price change, sold at the old price:

- Five Mechanical Keyboard lines sold at PKR 8,500 after the price rose to PKR 9,000 on 2026-03-01. Each differs by −PKR 500 per unit.
- Three Wireless Mouse lines sold at PKR 2,500 after the price fell to PKR 2,300 on 2026-04-01. Each differs by +PKR 200 per unit. One of those lines has quantity 2.
- Three Dinner Set lines sold at PKR 14,500 after the price fell to PKR 13,900 on 2026-05-01. Each differs by +PKR 600 per unit.

The summary reports a total price difference of PKR −100. That is the sum of the per-unit differences, one per line, not weighted by quantity. The as-of revenue, which is quantity times effective price summed over all 52 lines, is PKR 346,700. That is PKR 100 less than the PKR 346,800 actually charged. The two PKR 100 figures look like the same number. They are computed differently, and section 12 explains why they must not be confused.

The plain reading is this. The shop kept charging old prices after price changes. On keyboards it undercharged. On mice and dinner sets it overcharged. The effects almost cancel in this sample. That near-cancellation is a coincidence of the sample, not a law.

### Technique 9 — Self-join, manager lookup

Pattern: copy the employees table, rename `employee_id` to `manager_id` and `employee_name` to `manager_name`, then left-merge the employees table to that copy on `manager_id`.

A table joined to itself answers hierarchy questions. The output has six rows, one per employee. Four employees match a manager. E02 and E03 report to Ayesha Khan, E01. E04 and E05 report to Bilal Ahmed, E02.

Two employees do not match, for opposite reasons. E01 is the Owner. The manager field is empty because there is no manager. E06 reports to E99, who does not exist. Both show a blank manager name. Only one of them is a data problem. The `is_matched` flag counts both as unmatched, so the reader has to look at why. That distinction is the lesson of this technique.

### Technique 10 — Cross-join guard and validation summary

A cross join pairs every row on the left with every row on the right. Fifty-five lines crossed with nine deduped products would be 495 rows. The guard cap is 200 rows. Since 495 is greater than 200, the cross join is blocked. It is never materialised. The script computes the size first and refuses to build it.

495 rows is small. On real tables, a cross join of two medium tables is catastrophic. The habit is what matters. Compute the Cartesian size before you build it. Refuse when it passes a cap you chose on purpose.

The rest of technique 10 is the validation summary. One row per technique. Each row gives the left input rows, the right input rows, the output rows, the matched rows, the unmatched rows, and a plain note. For example, technique 1 reads 55 left, 10 right, 59 output, 59 matched, 2 unmatched. Technique 5 reads 33 left, 12 right, 35 output, 32 matched, 3 unmatched. Technique 10 itself reads 55 left, 9 right, 0 output, because the guard blocked it.

The validation table is the reconciliation. No technique gains or loses a row silently. Every output count is explained by its inputs and its match counts.

## 8. Outputs

All outputs live in `outputs/`. There are thirteen files there: ten technique CSV files, `summary.json`, `findings.md`, and `revenue_by_category.png`.

The chart has two panels. The left panel is a horizontal bar chart of revenue by category from technique 7, matched lines only. Each bar is labelled with its PKR value. The right panel is a bar chart of matched against unmatched lines from technique 2: 53 against 2. The title says the data is SAMPLE data. The chart is 12 by 5 inches at 150 dpi.

The chart script reads the technique 7 and technique 2 CSV files. It asserts both have 55 rows. If they do not, it stops instead of drawing a wrong chart.

`findings.md` is the deliverable a person reads first. It gives the headline numbers, then revenue by category, then one short paragraph per technique, then the two traps, then the limits. The numbers in it are written by `run_techniques.py` from the computed summary. Most are not typed by hand. A few fixed phrases carry sample-specific numbers, and section 12 lists them. The check script searches the findings file and the README for the key figures: PKR 346,800, PKR 400,300, PKR 51,000, PKR 349,300, PKR 43,500, PKR 303,300, PKR 346,700, 495, PKR 366,800, the Bluetooth Speaker, and the SAMPLE banner. If a headline number changes and the text does not, the check fails.

`summary.json` is the same headline set for a machine. It includes the clean totals, the raw file totals, the planted line count and value, the duplicate key counts, the cross-join guard result, and per-technique rows, matched counts, unmatched counts, orphan lists, and revenues.

## 9. Data-quality checks

`src/checks.py` is the quality gate. It has 520 checks. All 520 pass. It exits with code 0 only when every check passes. Any failure prints the failed check names and exits with code 1. If an input file is missing or unreadable, it reports a clean failure instead of crashing with a traceback.

The checks fall into these groups:

- Raw orders. Thirty-three rows. Ids 1 to 33 unique. Exactly one mismatched customer key, `CUST-05` on order 33. The other 32 customer ids are plain numbers.
- Raw items. Fifty-five rows. Line ids 1 to 55 unique. Clean lines total PKR 346,800. Planted lines total PKR 20,000. File total PKR 366,800. Line 54 is product 99. Line 55 is product `P-03`.
- Raw products. Ten rows, nine unique ids. Product 2 listed twice, at PKR 8,500 and PKR 8,000. Product 9, the Bluetooth Speaker, never sold.
- Raw customers. Thirteen rows, twelve unique ids. Customer 7 listed twice, with different cities. Customers 11 and 12 never ordered.
- Raw employees and returns. Six employees. Manager E99 does not exist. E01 has no manager. Five returns, four matching an order and product pair, one orphan. Matched return value PKR 43,500. Net revenue PKR 303,300.
- Price history. Twelve rows. Three products changed price, with the exact old price, new price, and effective date checked for each.
- Monthly files. Each file's row count checked. Fifty-three rows stacked. Line 22 appears twice and no other line is duplicated. The union of line ids is the 52 clean lines. Stacked revenue is PKR 351,600.
- Summary values. Every headline value in `summary.json` is compared with a recomputed value, including the category revenues, the unmatched line ids, the orphan product name, the duplicate line id, and the as-of exact and changed counts summing to 52.
- Technique files. Headers checked exactly. Technique 1 row count, row multiset against a rebuilt inner join, naive sum, six keyboard lines appearing twice, lines 54 and 55 dropped. Technique 2 row count, unmatched lines, matched and unmatched revenue, product name per line. Technique 3 row count and match-status counts. Technique 4 matched and orphan returns and returned value. Technique 5 row count, status counts, left-only and right-only identities. Technique 6 row count, line ids, revenue, line 22 kept from March, revenue per line. Technique 7 mapped and unmapped counts, category revenues for both mapped and clean lines, category per mapped line. Technique 8 effective price and difference for all 52 lines, 41 exact and 11 differing, total diff, as-of revenue. Technique 9 manager name for all six employees. Technique 10 row count, output rows against the summary, the guard row, and reconciliation for the first nine techniques.
- Text checks. The findings file and the README must carry the key figures and the SAMPLE banner.
- Chart checks. The PNG must exist, have a real PNG signature, and be larger than 10,000 bytes. Its source category totals must reconcile with technique 7.
- Generator determinism. The check script re-runs the generator into a temporary directory and byte-compares all thirteen raw CSV files.
- Repo furniture. Requirements must name pandas and matplotlib. The `.gitignore` must exist and exclude `*.db`. The data README must exist. The concat output must cover every monthly file present. The suite must run at least 500 checks, so it cannot silently shrink.

One honest note about this document. There is no inventory or file-count check that counts every file in the repo. Adding this `DOCUMENTATION.md` file does not break the suite. I ran the suite after adding it, and all 520 checks still pass.

I also rebuilt the project from a clean copy. I deleted all thirteen raw CSV files and every output, then ran the generator, the techniques, the chart script, and the checks, in that order. The regenerated raw files, all ten technique CSVs, `summary.json`, and `findings.md` are byte-identical to the shipped files. The chart PNG is not byte-identical, because PNG bytes depend on the matplotlib version. The chart data is the same. The clean rebuild used pandas 2.2.3 and matplotlib 3.8.4, which meet `requirements.txt`.

## 10. How to run / reproduce

From a fresh clone, five steps:

1. Install the dependencies: `pip install -r requirements.txt`. This gives pandas 2.0 or newer and matplotlib 3.7 or newer.
2. Read `outputs/findings.md`. That is the deliverable. The outputs are already in the repo.
3. To regenerate everything, run `python3 src/generate_data.py`, then `python3 src/run_techniques.py`, then `python3 src/build_chart.py`.
4. To verify everything, run `python3 src/checks.py`. It must print `520 checks passed, 0 failed`.
5. To use your own data, replace the raw CSV files with files that have the same columns. Then run step 3 without the generator, and run step 4. Do not run the generator on your own data. It would overwrite your files with the sample data.

One warning on step 5. The scripts are written for this sample shape. The clean totals, 32 orders, 52 lines, and PKR 346,800, are fixed values in `run_techniques.py`. The chart script asserts 55 rows. Your own data needs small edits in those places. Section 12 lists them.

## 11. Results

The clean shop is small and balanced. Thirty-two orders and 52 lines make PKR 346,800 over six months. Revenue by category on the clean lines is Electronics PKR 104,000, Kitchen PKR 106,000, Furniture PKR 105,600, and Stationery PKR 31,200. Three categories sit within PKR 2,000 of each other. Stationery is the small one. No category dominates.

The joins are where the story is. The raw files hold PKR 366,800 of order lines. Only PKR 346,800 of that is clean. The other PKR 20,000 is three planted lines. An analyst who sums the raw file without asking questions overstates revenue by PKR 20,000. An analyst who inner-joins to the raw catalogue overstates it by far more. The naive inner-merge sum is PKR 400,300. That is PKR 51,000 of fan-out on top of PKR 349,300 of matched lines, and it silently drops PKR 17,500 of unmatched lines at the same time. One careless join is wrong in both directions at once.

The careful joins tell the true story. The left merge keeps all 55 lines and flags the two orphans, worth PKR 17,500. The outer merge adds the one product that never sold, the Bluetooth Speaker. The indicator merge shows one order with a broken customer key and two customers who never ordered. The concat dedupe removes one re-sent line worth PKR 4,800 and restores the clean total exactly. The `map()` lookup maps 53 lines and honestly reports two misses.

Returns are worth PKR 43,500 on four matched returns. Net revenue after returns is PKR 303,300. The fifth return, for a non-existent order, is worth nothing and matches nothing. A multi-key merge is what separates the real returns from the orphan. Matching on order alone or product alone would be weaker. Both keys together identify the line.

Prices drifted. Eleven of 52 clean lines were charged at a price that had already changed. Keyboards were undercharged after a price rise. Mice and dinner sets were overcharged after price falls. The as-of revenue is PKR 346,700 against PKR 346,800 charged. The shop charged PKR 100 more than the prices in effect would give. In this sample the errors almost cancel. In a real shop they might not, and `merge_asof` is how you would find out.

The hierarchy has one real hole. Four of six employees have a manager in the table. The Owner correctly has none. The Delivery Rider reports to a manager who does not exist. A self-join finds both blanks. A human has to decide which blank is fine and which is a problem.

What I take from this pack as an analyst is simple. Check key uniqueness before you merge. Count matched and unmatched after you merge. Use the indicator at least once. Dedupe stacked files before you trust their total. Count lookup misses. And reconcile every join's inputs against its outputs, in writing, the way technique 10 does.

## 12. Limitations & honest notes

- SAMPLE data only. The store, the sales, and the findings are invented to teach the techniques. The pandas patterns are real. No finding here is evidence about any real store.
- The mess is planted, not discovered. Real messy data has unknown unknowns. This pack's orphans are listed in `data/README.md` so the checks can be exact. Real data will have mess nobody listed.
- One shop, six months, 55 lines. The patterns scale. The row counts do not. On a million-row feed the same checks run, but the guard cap, the dedupe keys, and the memory cost matter far more.
- Dedupe keeps the first listing, and that is a choice. For products, the first listing is the current keyboard at PKR 8,500, so the old PKR 8,000 listing is dropped. For customers, the first listing puts Maryam Iqbal in Islamabad, so the Rawalpindi row is dropped. The data does not say which row is correct. I keep the first and say so. A real fix needs the source system to say which row wins.
- The duplicate customer key is deduped away before technique 5. So the pack shows the duplicate product key causing fan-out, but it does not show the duplicate customer key causing fan-out. The same failure would happen. Customer 7 has three clean orders. Without the dedupe, those orders would double in the indicator merge.
- `validate="many_to_one"` is recommended but not used. The findings and README advise it as the guard against fan-out. The code itself dedupes instead. Both habits are good. A reader should know the code demonstrates dedupe, and only mentions validation.
- The cross-join guard cap of 200 is arbitrary. It is a teaching cap for a 55-line file. It is not a production limit. The guard also only computes the Cartesian size. It does not build a cross join under the cap, so the pack never shows a successful cross join.
- The technique 8 total price difference needs care. The summary value, PKR −100, is the sum of per-unit price differences, one per differing line. It is not weighted by quantity. The as-of revenue gap is also PKR 100, but in the other direction: the shop charged PKR 100 more than the effective prices give. The two numbers match in size by coincidence, because one differing line has quantity 2. Read the as-of revenue for the money impact. Read the per-line differences for the pricing errors.
- Net revenue after returns subtracts matched returns from clean revenue only. It ignores the planted lines. That is stated in the findings, but it is a definition choice, not the only possible one.
- Employee names reuse customer names. E01 to E06 carry the same names as the first six customers. That is a sample-data shortcut. They are meant to be different people in different tables, but the names collide.
- The monthly files store only the month in `order_date`, not a full date. That is enough for stacking and dedupe. It is not enough for date joins. Technique 8 uses the full order dates from the orders file instead.
- Parts of the code name the sample shape directly. `run_techniques.py` fixes the clean orders at 32, clean lines at 52, and clean revenue at PKR 346,800. It fixes the planted bad-line count at 3. It decides clean lines by `line_id` up to 52. The chart script asserts 55 rows in both files it reads. On different data, those parts need small edits. The ten join patterns themselves are general.
- The findings template has some fixed text with sample numbers. The indicator counts, the concat counts, the self-join counts, and the cross-join sizes are written as fixed phrases, while other numbers come from the computed summary. They are correct for this data, and the check script verifies the underlying values. If the data changed, those phrases would need an edit.
- One helper is unused. `run_techniques.py` defines a `_key()` function for normalising a join key to string. The script reads key columns as text instead, so `_key()` is never called. It is harmless, but it is dead code.
- The validation summary's matched count for technique 1 is the output row count, 59. That counts the duplicated keyboard rows as matched. The distinct matched lines are 53. The note column explains the fan-out, but a reader who only reads the numbers could misread 59 as 59 distinct lines.
- The chart PNG bytes depend on the matplotlib version. A rebuild on a different matplotlib version gives the same chart with different bytes. The CSV, JSON, and findings outputs are byte-identical across rebuilds.

## 13. File structure

```text
mini22-python-pandas-merging-joining/
├── README.md
├── DOCUMENTATION.md          (this file)
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md             (data dictionary and planted mess list)
│   └── raw/
│       ├── orders_SAMPLE.csv
│       ├── order_items_SAMPLE.csv
│       ├── products_SAMPLE.csv
│       ├── customers_SAMPLE.csv
│       ├── employees_SAMPLE.csv
│       ├── returns_SAMPLE.csv
│       ├── price_history_SAMPLE.csv
│       └── monthly/
│           ├── orders_2026-01_SAMPLE.csv
│           ├── orders_2026-02_SAMPLE.csv
│           ├── orders_2026-03_SAMPLE.csv
│           ├── orders_2026-04_SAMPLE.csv
│           ├── orders_2026-05_SAMPLE.csv
│           └── orders_2026-06_SAMPLE.csv
├── outputs/
│   ├── findings.md
│   ├── summary.json
│   ├── revenue_by_category.png
│   ├── technique_01_inner_merge.csv
│   ├── technique_02_left_merge.csv
│   ├── technique_03_outer_merge.csv
│   ├── technique_04_multikey_merge.csv
│   ├── technique_05_indicator_merge.csv
│   ├── technique_06_concat_monthly.csv
│   ├── technique_07_map_lookup.csv
│   ├── technique_08_merge_asof.csv
│   ├── technique_09_self_join.csv
│   └── technique_10_validation_summary.csv
└── src/
    ├── generate_data.py      (250 lines, deterministic, no randomness)
    ├── run_techniques.py     (502 lines, the 10 techniques)
    ├── build_chart.py        (62 lines)
    └── checks.py             (520 lines, 520 checks)
```

File line counts I verified while writing this document:

- `README.md`: 190 lines.
- `data/README.md`: 137 lines.
- `outputs/findings.md`: 144 lines.
- `outputs/summary.json`: 69 lines, 55 keys.
- `src/generate_data.py`: 250 lines.
- `src/run_techniques.py`: 502 lines.
- `src/build_chart.py`: 62 lines.
- `src/checks.py`: 520 lines.

The licence is my standard one. The repo is public for viewing only. Copying, modifying, distributing, or using any part of it needs my written permission.

That is the whole project. One fictional shop, thirteen sample files with the mess planted on purpose, ten pandas merging techniques, one chart, and 520 independent checks that rebuild every join a second way.
