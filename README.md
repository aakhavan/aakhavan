Hi, I'm [Amir](https://www.linkedin.com/in/amir-akhavan-40217684)

I work on data platforms, and lately on how AI can use company data safely.

## AI on company data

### [Hallmark](https://github.com/aakhavan/hallmark): an agent that builds a data warehouse you can trust
Give it raw tables. It designs and builds a tested dbt warehouse, a person approves each step, and business users get answers only from KPIs that somebody has certified. When the data can't back up an answer, it says so instead of guessing.

[Try it in three commands](https://github.com/aakhavan/hallmark#try-it-in-3-commands). You only need Docker, no API key.

## Machine learning

### [ml-platform-golden-path](https://github.com/aakhavan/ml-platform-golden-path): my MLOps route
The way a model goes from training to release: every version is tracked, has to beat the live one to replace it, goes out through git, and is watched for drift.

- **[Late-delivery forecasting](https://github.com/aakhavan/ml-platform-golden-path):** which orders of an online shop will arrive late? The first model on this route.
- **[Customer matching](https://github.com/aakhavan/customer-matching):** gives every customer one stable ID, for an online shop or a gaming app. It runs on DuckDB, fully separate from the company's warehouse, and every match comes with a reason you can read.
