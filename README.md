# Interview Questions with Answers

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24909845.svg)](https://doi.org/10.5281/zenodo.24909845)

3,001 real interview questions with short sample answers: behavioral, product, system design, algorithms, SQL, machine learning and more, grouped by company (Google, Meta, Amazon, Microsoft…) and by topic.

Every answer is 40–60 words and was checked for accuracy. Each question links to a full page with two longer sample answers and what the interviewer is looking for. Want to practice saying them out loud? [Prepin](https://prepin.ai/ai-mock-interview/) has a free AI interviewer that gives written feedback on each answer.

## By company

| Company | Questions |
|---|---|
| [Google](companies/google.md) | 728 |
| [Meta](companies/meta.md) | 482 |
| [Amazon](companies/amazon.md) | 284 |
| [Microsoft](companies/microsoft.md) | 147 |
| [LinkedIn](companies/linkedin.md) | 102 |
| [Apple](companies/apple.md) | 72 |
| [DoorDash](companies/doordash.md) | 59 |
| [Capital One](companies/capital-one.md) | 59 |
| [Uber](companies/uber.md) | 52 |
| [Lyft](companies/lyft.md) | 38 |
| [TikTok](companies/tiktok.md) | 34 |
| [Stripe](companies/stripe.md) | 34 |
| [Dropbox](companies/dropbox.md) | 29 |
| [Asana](companies/asana.md) | 28 |
| [Walmart Labs](companies/walmart-labs.md) | 26 |
| [Coinbase](companies/coinbase.md) | 23 |
| [Airbnb](companies/airbnb.md) | 23 |
| [Robinhood](companies/robinhood.md) | 22 |
| [JP Morgan Chase](companies/jp-morgan-chase.md) | 22 |
| [Pinterest](companies/pinterest.md) | 21 |
| [Shopify](companies/shopify.md) | 20 |

## By topic

| Topic | Questions |
|---|---|
| [General Interview Questions](topics/general.md) | 670 |
| [Product Design Interview Questions](topics/product-design.md) | 640 |
| [Behavioral Interview Questions](topics/behavioral.md) | 528 |
| [Product Strategy Interview Questions](topics/product-strategy.md) | 249 |
| [Execution Interview Questions](topics/execution.md) | 164 |
| [Technical Interview Questions](topics/technical.md) | 155 |
| [Analytical Interview Questions](topics/analytical.md) | 142 |
| [System Design Interview Questions](topics/system-design.md) | 139 |
| [Algorithm Interview Questions](topics/algorithms.md) | 108 |
| [Estimation Interview Questions](topics/estimation.md) | 102 |
| [Program Sense Interview Questions](topics/program-sense.md) | 47 |
| [Machine Learning Interview Questions](topics/machine-learning.md) | 33 |
| [SQL Interview Questions](topics/sql.md) | 24 |

## Example

### Check If Parentheses Are Balanced in a String

Use a stack to check if parentheses are balanced by pushing for each opening parenthesis and popping for each closing one. If the stack is empty at the end and never negative during the scan, the string is balanced. This approach runs in linear time and is optimal for this problem.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/balanced-parentheses-check-algorithm/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

## Data

- [`data/questions.json`](data/questions.json) and [`data/questions.csv`](data/questions.csv): every question with its short answer, topic, companies and a link to the full page.
- Fields: `slug`, `title`, `question`, `short_answer`, `category`, `companies`, `url`.
- Updated 2026-11-28. Questions come from Prepin's public question bank at [prepin.ai/questions](https://prepin.ai/questions/).

## How to use this for interview prep

1. Pick the company or topic you're interviewing for.
2. Read the question, answer it out loud *before* reading the short answer.
3. Compare, then open the full page for two complete sample answers.
4. Rehearse with a [free AI mock interview](https://prepin.ai/ai-mock-interview/) and get feedback on your delivery.

## Contributing

Found a mistake or got asked a question that's missing? [Open an issue](../../issues) with the question, the company and the role. Corrections to answers are welcome as pull requests to `data/questions.json`.

## License

The questions and answers are licensed under [CC BY 4.0](LICENSE): free to use, share and adapt, including commercially, with attribution to "Prepin (prepin.ai)" and a link to the question's page.

Maintained by [Prepin](https://prepin.ai), a free AI career team for candidates.

## How to cite

Savchuk, O. (2026). Interview Questions with Sample Answers: 3,001 questions by company and topic (Prepin) [Data set]. Prepin LLC. https://doi.org/10.5281/zenodo.24909845
