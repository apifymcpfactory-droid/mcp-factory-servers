# HTF Agentic · Apify tools for AI workflows

HTF Agentic publishes tools for website research, business checks, document processing and hiring workflows. Use them in the Apify Store or connect individual products to an MCP client through Apify's hosted Model Context Protocol (MCP) server.

[Browse our products on Apify](https://apify.com/apifmcpfactory) · [Howth Technology Factory](https://howthtechnologyfactory.pro/)

## Try a worked example

[The Ultimate Jobs App | Price a job board feed](skills/ultimate-jobs-app/SKILL.md) shows what the first import costs and what you pay when only 37 jobs are new. [Try 90 fictional days through Apify MCP](apify/jobs-api-all-sources/README.md).

[The Ultimate Tenders App | Check a bid deadline](skills/check-tender-deadlines/SKILL.md) gives your agent three public cases. [Try the test](https://howthtechnologyfactory.pro/insights/uk-tender-deadline-quiz.html?utm_source=github&utm_medium=referral&utm_campaign=uta-agents&utm_content=studio-skill) or [review a UK search on Apify](https://apify.com/apifmcpfactory/eu-procurement-lead-review/examples/uk-tender-deadline-changes).

[The Ultimate Sales Signals App | Prepare a public bid search with an AI agent](skills/the-ultimate-sales-signals-app/SKILL.md) gives your agent ten searches and a no-login price preview. Look up the exact Actor before you authorise a run.

Open any of these examples without an Apify account. Each points to its product and current Apify pricing.

- [The Ultimate Sales Signals App | Find software bids](https://howthtechnologyfactory.pro/insights/software-bids-crm-check.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=mcp-bids) — Give your team 14 days to bid and see which of 25 real notices survive. [Connect through MCP](apify/company-profile-evidence-review/README.md).
- [Check a promotion across storefronts](https://howthtechnologyfactory.pro/insights/storefront-promotion-check.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-storefront-drift-001&utm_content=github-readme-storefront-worksheet-01) — Download the worksheet and check one matching variant across authorised stores.
- [Approve supplier spreadsheet changes](https://howthtechnologyfactory.pro/insights/supplier-sheet-approval.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-sheet-recon-001&utm_content=github-readme-sheet-preview-01#agent-sample) — Inspect a four-cell example before choosing which changes to apply.
- [Keep existing jobs through an incomplete refresh](https://howthtechnologyfactory.pro/insights/?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-career-feed-001&utm_content=github-readme-career-replay-01#career-feed-replay) — Run a fictional replay and see how the importer handles an incomplete result.
- [Review changes on a fixed Lever shortlist](https://howthtechnologyfactory.pro/insights/?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-lever-compare-001&utm_content=github-readme-lever-review-01#hiring) — See how a reviewer checks specific posting changes and incomplete source coverage.

## Find the right connection

[Open the complete Actor connection catalogue](apify/README.md) for product descriptions, direct Apify links, HTF guides and ready-to-adapt OAuth or Bearer-token configurations.

Each connection selects one live Apify Actor. The catalogue currently documents 61 products. Choose the products needed for your task; you do not need to deploy another server.

## Connect and use

1. Open the product's Apify page and check its current inputs, limitations and price.
2. Use the product's remote MCP URL in a client that supports Streamable HTTP.
3. Authorize your own Apify account with OAuth, or use a locally protected API token where your client supports custom headers.
4. Discover the live tool schema, prepare your inputs and review the proposed run before execution.

Actor execution and applicable platform usage can be charged to the account you authorize. Directory listings and these configuration files do not include free Actor usage. Keep credentials out of shared configurations, repositories and support requests.

## What this repository contains

This repository provides documentation and connection examples for hosted products. The [HTF Actor MCP Launcher](launcher/README.md) adds executable source for selecting these products, generating native MCP configurations and starting Apify's official stdio runtime.

The [MIT license](launcher/LICENSE) applies only to the `launcher/` directory. It does not relicense other repository content or the hosted Actors. Actor business logic remains hosted on Apify.

The per-product guides record the scope and date of MCP discovery checks. A successful initialization and tool listing establishes discoverability; it does not establish execution correctness or compatibility with every client. Refer to [Apify's MCP documentation](https://docs.apify.com/mcp) for current client setup details.

## Get help

Use the Issues tab on the relevant Apify product page for product support. Each connection guide links directly to that page and its corresponding HTF guide.

HTF Agentic is the product publisher identity used by [Howth Technology Factory](https://howthtechnologyfactory.pro/).
