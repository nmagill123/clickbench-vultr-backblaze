# ClickBench on Vultr and Backblaze B2

[Blog post](https://noahmagill.com/blog/clickhouse-backblaze-vs-s3/) · [Results summary](results/summary.csv) · [Script and configuration diffs](diffs/)

Seven runs on Vultr New Jersey and two [official EC2 references](https://github.com/ClickHouse/ClickBench/tree/4e59f251ca03dba18bfc60d2505837bbee0642cd) from December 16, 2026. Each CSV records 43 queries in seconds. Best repeat sums the faster repeat per query. Blank concurrency fields mean unavailable or incomplete.

The tuned Parquet patches each build on the single-file B2 endpoint change. V2 used ClickHouse 27.1.1.336 instead of 27.1.1.294. MergeTree used a separate runner on 26.11.22.26. Its cached patch compares the two local runners. Diffs are for reference only.
