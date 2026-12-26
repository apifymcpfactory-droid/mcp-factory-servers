# The Ultimate Jobs App | Check a remote jobs alert in n8n

A reader signed up for US remote jobs **starting** at $100,000. A job pays $88,000 to $126,000. Would you put it in the email?

This manual example turns a batch of jobs into one CSV for your editor. It keeps two jobs with the same title apart, groups repeat listings by reference and asks for a decision when two copies disagree.

[Preview the finished CSV](./job-board-review.csv) · [Get the n8n file](./review.n8n.json) · [See the 14 made-up listings](./practice.json) · [Try the filters on a real batch of 500](https://howthtechnologyfactory.pro/insights/job-board-feed-filters.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261226-jobs-fit-01&utm_content=uja-fit-n8n-26#mix/US/Remote/year/USD)

## Try it without an Apify account

1. Download the [workflow JSON](https://raw.githubusercontent.com/apifymcpfactory-droid/mcp-factory-servers/main/apify/jobs-api-all-sources/n8n-editor-check/review.n8n.json). If your browser shows the text, save it as `review.n8n.json`.
2. Open a new workflow in n8n. Choose **Import from File**, select that file and click **Execute workflow**.
3. Open **Download the review list** and save **job-board-review.csv**. You'll have 12 references to check.

The example makes one public request to GitHub for the [fictional jobs](./practice.json). It uses 20 December 2026 as the example date. No credentials, AI, schedule or paid Actor run are needed. It doesn't send email, post to your site or open application links. Your n8n host may charge for running a workflow.

We tested this example with n8n 2.50.20. [Compare your result with the CSV from our test](./job-board-review.csv).

## What to look for

* **P01 and P02** have the same title and employer. Their references differ. One says Arizona only. The other doesn't say where the person can work. Your editor needs both.
* **P03** is an hourly job. **P04** quotes Canadian dollars. Neither belongs in a list promising a yearly salary in US dollars.
* **P05** tops out at $126,000. It starts at $88,000. It misses the cut.
* **P07** is the same advert twice. It appears once, with a count of two.
* **P09** appears with two different states. The list shows one disagreement to resolve, without guessing which version is right.
* **P11** closes on the review date. The exact local closing time matters.

The expected result is one disagreement, two holds, one location check, one pay check, two jobs for editorial review and five to leave out. Leaving a job out of this email never takes it off your website.

## Why this matters for a real feed

On 20 December 2026, Howth Technology Factory collected 500 records through The Ultimate Jobs App on Apify. The sources were Stapply's daily Greenhouse, Lever and Ashby files. We ran the check in this example against those saved results on 26 December.

There were 36 records marked US and remote with a yearly pay figure in US dollars. Twenty-seven started at $100,000 or more. All 27 lacked a separate entry in the remote scope field. The original adverts might still explain the restrictions. That's exactly what the editor needs to check.

The [interactive sample](https://howthtechnologyfactory.pro/insights/job-board-feed-filters.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261226-jobs-fit-01&utm_content=uja-fit-n8n-26#mix/US/Remote/year/USD) takes you as far as the 36. The extra pay threshold is in this example. The sample contains counts only.

## Use your own completed run

1. Make a separate copy. In **Check the promises in the alert**, set the country code, work pattern, currency and minimum annual starting pay. No currency conversion takes place.
2. Open [The Ultimate Jobs App on Apify](https://apify.com/apifmcpfactory/jobs-api-all-sources) and choose a completed run with the jobs you have permission to use. Check that the run succeeded and the sources you expected actually responded.
3. In the copy, replace **Read 14 fictional rows** with the [Apify integration](https://docs.apify.com/integrations/n8n) and its **Get Dataset Items** operation. Select your own Apify credential in n8n. Use the completed run's dataset ID. Keep the token out of the workflow file.
4. Pass one dataset row per item, up to 500. Use the full dataset fields, including `jobId`, `countryCodes`, `workplace`, `remoteScope`, `salaryMin`, `salaryMax`, `currency` and `payPeriod`. A saved board's XML file has different columns.
5. Check the first results yourself. The example uses today's UTC date for a real batch. Verify the deadline in the employer's own time zone, the original application route, permission to reuse the job and who can apply.

The file checks one batch. It cannot infer that an absent job has closed. A saved board can send only the new and changed jobs on later runs. Keep your full list separate. If the dataset is empty, check the run receipt. Never use an empty file to clear your website.

## What costs money?

Howth Technology Factory makes [The Ultimate Jobs App](https://howthtechnologyfactory.pro/products/jobs-api-all-sources.html). The manual example is free. Live searches need a paid Apify plan. On the same saved board, the job fee is $0.90 per 1,000 new jobs over multiple updates. Each update can return up to 500 new or changed jobs. A board can hold up to 5,000. [Check current pricing on Apify](https://apify.com/apifmcpfactory/jobs-api-all-sources/pricing) before starting a live run.

To try the board itself with fictional jobs, [open the Apify practice example](https://apify.com/apifmcpfactory/jobs-api-all-sources/examples/the-ultimate-jobs-app-free-job-board-demo).
