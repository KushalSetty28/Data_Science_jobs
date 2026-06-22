# Data Science Jobs Analytics Dashboard

An end-to-end analysis of 660 real-world Data Science job postings — from raw data cleaning in Python through to an interactive Power BI dashboard. The project covers salary benchmarking, skill-demand analysis, and a deliberate second dashboard view that audits the *reliability* of the headline numbers rather than just presenting them.

![Dashboard Overview](screenshots/dashboard_overview.png)

## What's in this repo

| File | Description |
|---|---|
| `Data_Science_job.ipynb` | Python (pandas/matplotlib/seaborn) notebook covering data cleaning, EDA, and a MySQL load step |
| `Cleaned_DS_Jobs.csv` | The cleaned dataset (660 rows × 27 columns) used as the source for both the notebook and the dashboard |
| `jobs.pbix` | Power BI dashboard file (self-contained — open directly in Power BI Desktop, no external data connection needed) |
| `screenshots/` | Static previews of both dashboard pages |

## Dataset

The source data is the widely-used **Glassdoor Data Science job postings** dataset — a standard dataset for data analytics portfolio projects, originally compiled from a public Glassdoor scrape. After cleaning, it contains 660 unique postings across 425 companies, with fields for salary range, company rating, industry/sector, location, and binary flags for whether a posting mentions Python, Excel, Hadoop, Spark, AWS, Tableau, or "big data."

> This dataset is used here for analytical and educational purposes. If you're redistributing or building on this repo commercially, verify current licensing on the dataset's original source before doing so.

## Methodology

1. **Load & inspect** — checked shape, dtypes, nulls, and duplicates (12 exact duplicate rows found and dropped).
2. **Clean** — standardized column names (lowercase, underscores), dropped the free-text `Job Description` column for the structured analysis, verified zero nulls post-cleanup.
3. **Explore** — univariate and grouped analysis across salary, job title, seniority, skill flags, state, industry, and sector.
4. **Correlate** — Pearson correlation against `avg_salary` across all numeric fields.
5. **Load to SQL** — pushed the cleaned dataset into a local MySQL instance via SQLAlchemy as a persistence/query layer step (credentials are read from environment variables, not hardcoded — see *Running the notebook* below).
6. **Visualize** — built a two-page Power BI dashboard: an overview page and a dedicated **data-quality page** that flags where the underlying sample size makes a metric unreliable.

## Key findings

**Salary**
- Average salary across all postings: **$123.6K**, ranging from $43K to $271K, with a median of $114K (right-skewed — a small number of high-paying postings pull the mean above the median).
- By role: **Managers** average highest at $137.9K, followed by Directors ($127K) and Data Scientists ($125.4K). Data Engineers average lowest among defined roles at $114.1K.
- By state: Delaware tops the list at $271K — but this is a **single posting**, not a market rate. Excluding single-posting outliers, North Carolina ($150K), Wisconsin ($144K), and Arizona ($141K) lead.

**Skills**
- Python is the most commonly mentioned skill in postings (470 of 660 — 71%), followed by Excel (290), Spark (174), AWS (161), Hadoop (139), Big Data (135), and Tableau (121).
- Counterintuitively, **none of the individual skill flags meaningfully move average salary** — the spread between "mentions Python" and "doesn't" is under $1.5K, and AWS postings actually average *lower* ($120.9K vs $124.6K) than non-AWS postings. This is a useful finding to state carefully: it shows that *which specific tool is named in a posting* is a weak salary predictor on its own — title, seniority framing, and industry matter far more than individual keyword flags. It should not be read as "these skills don't pay," since the postings dataset doesn't capture skill depth, combination effects, or causal direction.
- Correlation analysis confirms this: of all numeric fields, only `min_salary` and `max_salary` correlate strongly with `avg_salary` (expected, as they construct it). Every skill flag correlates with `avg_salary` at under 0.04 in either direction — functionally no linear relationship in this sample.

**Seniority — a structural data quality problem**
- Of 660 postings, only **91 are tagged "senior"** and just **1 is tagged "junior."** The remaining 556 (84%) have no seniority specified at posting time.
- This makes any senior-vs-junior salary comparison statistically meaningless here — it is not safe to draw a "seniority pay gap" conclusion from one junior data point. The dashboard's data-quality page explicitly surfaces this (14% specified / 86% unspecified) rather than letting the headline numbers imply more precision than the data supports.

**Industry and company ratings**
- Highest-paying industries by average (Publishing, Health/Beauty/Fitness, State & Regional Agencies) are each based on a **handful of postings** — not broad market signal. The dashboard flags this directly: *"Industry averages based on fewer than 5 job postings may not reflect broader market trends."*
- Company rating shows **no meaningful correlation with salary** (r ≈ −0.075) — a slightly negative, statistically weak relationship. Highly-rated companies are not systematically paying more in this sample.
- By volume, **Information Technology** (178 postings) and **Business Services** (120) dominate the sector mix; by sector-level pay, Consumer Services and Media lead, though again on thin samples.

## The two-page dashboard design

**Page 1 — Overview:** total jobs, companies, salary range, skill-demand donut, and an explorable industry/job-title comparison.

**Page 2 — Data Quality & Caveats:** This page exists specifically to prevent the overview page from being over-read. It surfaces:
- Which titles' salary figures are based on small samples
- That "Unknown" industry values reflect missing data at the listing stage, not a real category
- That seniority is genuinely unspecified for 86% of postings
- An explicit note that industry-level averages are the least reliable metric in the dataset

This second page is the difference between a dashboard that *looks* authoritative and one that *is* trustworthy. Any narrative built on top of this data — internal benchmarking, public-facing content, client-facing claims — should defer to page 2's caveats before citing page 1's headline numbers.

![Dashboard Data Quality View](screenshots/dashboard_data_quality.png)

## Running the notebook

```bash
pip install pandas matplotlib seaborn sqlalchemy pymysql jupyter
jupyter notebook Data_Science_job.ipynb
```

The notebook's SQL-loading section expects database credentials as environment variables rather than hardcoded values:

```bash
export DB_USERNAME=root
export DB_PASSWORD=your_password_here
export DB_HOST=127.0.0.1
export DB_PORT=3306
export DB_NAME=job
```

If you don't need the MySQL persistence step, you can skip those cells entirely — the pandas/EDA sections run independently of the database connection.

## Opening the dashboard

Open `jobs.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows only). The data model is embedded in the file, so it opens and refreshes without any external connection setup.

## Tools used

Python (pandas, matplotlib, seaborn), MySQL + SQLAlchemy, Power BI Desktop.
