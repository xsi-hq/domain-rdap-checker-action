# Domain Availability Checker (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/domain-rdap-checker/

GitHub Action that runs the public Apify Actor [xsi/domain-rdap-checker](https://apify.com/xsi/domain-rdap-checker) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run Domain Availability Checker
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/domain-rdap-checker-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          domains: |
            example.com
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: domain-rdap
          path: domain-rdap
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| domains | no |  | Domains to check, one per line, with or without a scheme. Optional if keywords is set. |
| keywords | no |  | Optional name labels, one per line, combined with tlds. Labels must not contain a dot. |
| tlds | no |  | TLDs used with keywords, one per line. Required when keywords is not empty. |
| output-dir | no | domain-rdap | Directory where results.json is written. |
| check-dns | no | true | If true, use public DNS as a fallback. Schema default is true. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/domain-rdap-checker/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one domain with a definite answer costs $0.0004. Invalid names, duplicates and lookups without a definite answer are free. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/domain-rdap-checker
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/domain-rdap-checker
- XSI-Ai: https://xsi-ai.com


## n8n workflow

Importable n8n workflow: [n8n/domain-rdap-checker-n8n.json](n8n/domain-rdap-checker-n8n.json). It calls the public paid Apify Actor [xsi/domain-rdap-checker](https://apify.com/xsi/domain-rdap-checker) at `https://api.apify.com/v2/acts/xsi~domain-rdap-checker/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/domain-rdap-checker-make.json](make/domain-rdap-checker-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/domain-rdap-checker](https://apify.com/xsi/domain-rdap-checker) at `https://api.apify.com/v2/acts/xsi~domain-rdap-checker/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/domain-rdap-checker-activepieces.json](activepieces/domain-rdap-checker-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/domain-rdap-checker](https://apify.com/xsi/domain-rdap-checker) at `https://api.apify.com/v2/acts/xsi~domain-rdap-checker/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
