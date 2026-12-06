# HTF Agentic · Apify tools for AI workflows

HTF Agentic publishes tools for website research, business checks, document processing and hiring workflows. Use them in the Apify Store or connect individual products to an MCP client through Apify's hosted service.

[Browse our products on Apify](https://apify.com/apifmcpfactory) · [Howth Technology Factory](https://howthtechnologyfactory.pro/)

## Find the right connection

[Open the complete Actor connection catalogue](apify/README.md) for product descriptions, direct Apify links, HTF guides and ready-to-adapt OAuth or Bearer-token configurations.

Each connection selects one live Apify Actor. The catalogue currently documents 59 products. Choose the products needed for your task; you do not need to deploy another server.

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
