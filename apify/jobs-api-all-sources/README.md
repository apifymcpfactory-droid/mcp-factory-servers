# The Ultimate Jobs App | Job board scraper and feeds for Apify MCP

Howth Technology Factory built this for job board owners. Check up to 500 new or changed jobs per update, keep up to 5,000 on one saved board and take a feed in XML, CSV or JSON.

[Open on Apify](https://apify.com/apifmcpfactory/jobs-api-all-sources) · [Check current prices](https://apify.com/apifmcpfactory/jobs-api-all-sources/pricing) · [Read the agent guide](../../skills/ultimate-jobs-app/SKILL.md) · [Get the price and preview inputs in JSON](https://howthtechnologyfactory.pro/assets/ultimate-jobs/agent-offer.json)

## What would your agent take down?

A nursing board has 12 jobs and two paid adverts. One morning the feed goes blank. [See day 6 without signing in](https://howthtechnologyfactory.pro/guides/job-board-feed-outage.html). A failed check leaves the 12 jobs for review. Then try day 37 to see why a known closing date still matters.

[Check the receipt with your agent](../../skills/apify-job-board-refresh-review/SKILL.md) before an XML import. Start with the run you already have. If your target is 5,000 places and the file has 500 jobs, [see how much of a sample fits your board](https://howthtechnologyfactory.pro/insights/job-board-feed-filters.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261226-jobs-fit-01&utm_content=uja-fit-receipt-26) before counting what is missing.

## Would you send an $88,000 job to the $100,000 list?

The top of the range is $126,000. The starting salary still misses the cut. [Try the n8n example](./n8n-editor-check/) to check pay, work locations and repeated listings before your next alert. The example uses fictional jobs and doesn’t need an Apify account.

## Quote the first import and the repeat

A paid Apify plan is required for live jobs. At $0.0009 in job fees per eligible new job, adding 500 new jobs costs $0.45. If the next refresh adds 37 new jobs and the others are unchanged and remembered, that update costs $0.0333 in job fees. Reuse the same saved board ID. The plan is separate. The original Jobs API charges each returned row.

## Try a practice board before spending on jobs

Ask your agent to price the feed first. For a practice run on an authorised Apify account, choose `apifmcpfactory--jobs-api-all-sources` and give it just these two fields.

```json
{"mode":"example","budgetUsd":0}
```

Look in the run’s key-value store for `SUMMARY.json`. The 90 days are under `practice.days`. In `DELIVERY.json`, expect `status` to be `complete` and `accepted` to be 0. No live jobs go to the results table.

For live data, confirm the sources and cap with the owner. The [five-job preview](../../skills/ultimate-jobs-app/SKILL.md#preview-live-jobs-with-a-hard-cap) shows how to limit job fees to $0.0045. Availability depends on your market. Review the feed privately before any import or publication.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/jobs-api-all-sources
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-jobs-api-all-sources": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/jobs-api-all-sources"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-jobs-api-all-sources": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/jobs-api-all-sources",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## Compare the earlier mixed-source example

For one employer, start with the source documentation for [Greenhouse](https://docs.greenhouse.io/job-board.html#list-jobs), [Lever](https://github.com/lever/postings-api) or [Ashby](https://developers.ashbyhq.com/docs/public-job-posting-api). Compare how the source identifies a posting and distinguishes the listing link from the application link.

For a recurring report across supported platforms, open the [mixed-board walkthrough](https://howthtechnologyfactory.pro/products/jobs-api-all-sources.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261207-multi-ats-feed-001&utm_content=github-multi-ats-feed-evaluation-01&htf_campaign=HTF-20261207-MULTI-ATS-FEED-001&htf_post=github-multi-ats-feed-evaluation-01#evaluate-mixed-job-boards) and inspect the dated output first. Decide which fields your downstream report requires and test them on a small set of approved employer boards. Retain the source and employer board with the posting ID or link so a repeated pull can be compared consistently.

The earlier [Apify example](https://apify.com/apifmcpfactory/jobs-api-all-sources/examples/sample-a-mixed-set-of-employer-job-boards) caps the returned records per input. A posting missing from a capped or failed pull still needs verification before you treat it as closed. Check [current pricing](https://apify.com/apifmcpfactory/jobs-api-all-sources/pricing) and your account allowance before running the example.

## Keep an existing integration working

The technical name stays `apifmcpfactory/jobs-api-all-sources`. Check the [live input fields](https://apify.com/apifmcpfactory/jobs-api-all-sources/input-schema) before using an older configuration.

The earlier Jobs API used these fields at the time of its original connection check. `companies`, `dataPreset`, `includeDescription`, `onlyNewSinceLastRun`, `titleIncludes`, `titleExcludes`, `locationIncludes`, `departmentIncludes`, `employmentTypes`, `remoteOnly`, `postedWithinDays`, `maxJobsPerCompany`, `sortBy`, `generateReport`, `reportFormat`, `reportCompanyName`, `reportLogoUrl`, `reportAccentColor`, `reportFooterText`, `exportFormat`, `webhookUrl`, `userAgent`, `requestsPerSecond`, `waitSecs`. Query the live schema for types, required values and current limits.

## What we verified

On 21 December 2026 we used Apify MCP to run the fictional example on build 2.0.9. We read all 90 days, with zero outside job lookups and zero job fees. A separate live preview through Apify on build 2.0.8 returned five jobs for $0.0045 in job fees. That preview used Apify directly. The paid MCP template has not been tested end to end.

If a call times out, check the existing run ID in Apify before starting another run. Keep saved boards, access tokens and feed URLs private. Read [the product guide](https://howthtechnologyfactory.pro/products/jobs-api-all-sources.html) or [ask for help on Apify](https://apify.com/apifmcpfactory/jobs-api-all-sources/issues) without sharing private data.
