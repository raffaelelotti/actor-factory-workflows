# Apify hiring signals and ecommerce QA for n8n, Make and MCP

[Open the workflow guide](https://raffaelelotti.github.io/actor-factory-workflows/#live) · [Configure the first run](#first-run) · [Run with MCP](#run-with-mcp)

## Weekly hiring signals for CRM

Find companies hiring across engineering and sales. Give recruiters and B2B teams two job links per account to verify before a CRM update. USD 0.040 per start, even with no matches, plus 0.004 per employer. Five employers by default. **Default Apify cap per run USD 0.060.**

[Download n8n JSON](https://raffaelelotti.github.io/actor-factory-workflows/hiring-n8n.json) · [Use this scenario on Make](https://eu1.make.com/public/shared-scenario/7m6hLa0fmB6/apify-weekly-hiring-signals-for-crm) · [Make JSON](https://raffaelelotti.github.io/actor-factory-workflows/hiring-make.json) · [Actor and current pricing](https://apify.com/actor_factory/job-search-hiring-signals?utm_source=workflow_docs&utm_medium=documentation&utm_campaign=af_workflows_v2)

## Product page QA on three devices

Check a product title, price and stock message after a release. Separate desktop, tablet and mobile findings from incomplete coverage. USD 0.018 per delivered audit view. One public product page at three sizes. **Default Apify cap per run USD 0.054.**

[Download n8n JSON](https://raffaelelotti.github.io/actor-factory-workflows/audit-n8n.json) · [Use this scenario on Make](https://eu1.make.com/public/shared-scenario/JsXSOy4c9f0/apify-live-storefront-qa-by-device) · [Make JSON](https://raffaelelotti.github.io/actor-factory-workflows/audit-make.json) · [Actor and current pricing](https://apify.com/actor_factory/website-visual-intelligence-pro?utm_source=workflow_docs&utm_medium=documentation&utm_campaign=af_workflows_v2)

## First run

Both workflows call Apify directly. Pick **one** platform. Start with scheduling off. You need your own Apify account with available credit and permission to run the selected Actor. Review the current price. Caps apply separately to every execution, including repeats. Set an account spending limit too. Make operations and n8n executions are separate.

- **n8n** — Import the JSON into an empty workflow. In **Run Apify once**, select a Bearer Auth credential containing just your scoped Apify token. Review **Campaign settings** including capUsd. Execute manually and download the file from **Export review CSV**. To automate delivery connect your private destination to the preceding structured rows or to the CSV file.
- **Make** — Choose **Use this scenario** or import the blueprint into an empty scenario. Open HTTP and select an API key keychain. Use header **Authorization** and a private key value consisting of **Bearer**, a space and your token. Check **maxTotalChargeUsd** in query parameters and the JSON request body. Run once. Map the final Tools variables to your own destination. Make emits a bundle per delivered row. With confidential processing, execution details can be hidden.
- Verify that the credential is attached only to https://api.apify.com and keep redirects off. Never put secrets in workflow fields, files, chat or URLs. A timeout can leave a completed, billable run. Inspect Apify Console and recover its dataset before retrying. Do not retry POST automatically.

### Staffing agencies and B2B sales

Start with two US searches over 30 days. For a recruiting desk try **Engineer | GB | London** as the only search. In Make set minSearches to 1 for that case. Two distinct titles are still required. Use excludeCompanies for existing clients. In n8n enter one search or excluded company per line. In Make use JSON arrays for those two fields.

Use key (Make upsertKey) to update an existing CRM account or insert a new one. Check both job links before treating a signal as current. Keep CHECK_COVERAGE or incomplete coverage in a separate queue. Skip NO_NEW_ROWS and empty keys. No bundles can also mean no matches. Inspect the run summary. Neither workflow sends outreach.

For recurring use, connect a private destination first. The n8n weekly trigger starts disabled. Confirm the time zone, enable Monday 08:00 and publish only when ready. Successful triggered production runs keep employer keys in workflow static data. Manual tests do not persist them. Changing the campaign, searches or days resets that scope. Archive before 2,000 keys and avoid overlapping runs. Use an idempotent CRM upsert even with this cache. Optional priorKeys seeds n8n. Make needs its own schedule and state. Feed saved keys into previousKeys as one newline-separated JSON string (empty string initially), or deduplicate downstream. Downstream filtering does not reverse charges. For 1–50 employers budget USD 0.040 + 0.004 × rows, up to 0.240 in n8n.

### Storefront QA after a release

The first run checks a real Books to Scrape sandbox product. For an authorized store replace the page, three distinct CSS selectors and stock text together. Use one public HTTPS URL without queries, commas or fragments. Set permission to true in n8n only after verifying access rights. In Make the supplied authorized flag is for the sandbox. Never submit unapproved URLs.

Require exactly one result per expected device. Inspect REVIEW findings and screenshots, send UNKNOWN to manual review and log CLEAR only for checks performed. n8n reconciles missing and repeated devices. Make handles delivered rows only, so reconcile the three devices before approval. A visible price is not a checkout test.

## Run with MCP

Use [the two scoped tool profiles](mcp-actors.json) with OAuth for individual Actor access. Enable only the one you need. These presets do not enforce a budget. For a capped execution configure the [Apify MCP server](https://docs.apify.com/mcp) with this HTTP URL instead.

    https://mcp.apify.com?tools=call-actor,get-actor-run,get-dataset-items

Restrict approval to the selected Actor. Use **call-actor** once with one argument object below. Keep maxTotalChargeUsd under callOptions. If the client omits the cap, stop and use the capped workflows. For a pending run use **get-actor-run** and then **get-dataset-items** with the existing defaultDatasetId. Do not start a second run. Apply the same evidence checks as above.

### Weekly hiring signals for CRM via MCP

    {
      "actor": "actor_factory/job-search-hiring-signals",
      "input": {
        "searches": [
          "Engineer | US",
          "Account Executive | US"
        ],
        "mode": "employers",
        "minDistinctTitles": 2,
        "minSearches": 2,
        "postedWithinDays": 30,
        "maxResults": 5,
        "excludeCompanies": [],
        "previousKeys": ""
      },
      "waitSecs": 45,
      "callOptions": {
        "memory": 1024,
        "timeout": 180,
        "maxTotalChargeUsd": 0.06
      }
    }

### Product page QA on three devices via MCP

    {
      "actor": "actor_factory/website-visual-intelligence-pro",
      "input": {
        "mode": "audit",
        "authorized": true,
        "urls": [
          "https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html"
        ],
        "devices": [
          "desktop",
          "tablet",
          "mobile"
        ],
        "checks": [
          {
            "selector": ".product_main h1",
            "label": "Product title"
          },
          {
            "selector": ".product_main .price_color",
            "label": "Product price"
          },
          {
            "selector": ".product_main .availability",
            "label": "Availability",
            "expectedText": "In stock"
          }
        ],
        "maxCaptures": 3,
        "bundleImages": false
      },
      "waitSecs": 45,
      "callOptions": {
        "memory": 2048,
        "timeout": 180,
        "maxTotalChargeUsd": 0.054
      }
    }

## Optional offline walkthrough

The remaining examples process existing data without starting an Actor. Keep their HTTP steps free of credentials while using sample data.

**Can shoppers see the price on mobile after a theme release?** Turn a product page audit into an exception queue and a CSV checklist. Try the synthetic example first. No Apify account or Actor run is needed for the sample. Your automation platform may count workflow operations.

[Workflow handbook](https://raffaelelotti.github.io/actor-factory-workflows/) · [n8n workflow](n8n.json) · [Make blueprint](make.json) · [Sample rows](sample.json) · [MCP configuration](mcp.json)

## 1. Reconcile expected devices in n8n

1. Download the raw [n8n JSON](https://github.com/raffaelelotti/actor-factory-workflows/raw/refs/heads/main/n8n.json). Import it into an empty workflow and execute manually.
2. Open **Download review CSV** and download the binary output. For the sample, expect three rows. Desktop is CLEAR, tablet is UNKNOWN and mobile is REVIEW.
3. Try removing a row from your own copy of the input. A missing or duplicate device stays UNKNOWN. Unexpected pages stop the workflow. A finding remains visible even if other checks have gaps.
4. For a real audit, set **Expected views** to the exact page URLs (one per line) and comma-separated device names. Use one dataset, up to 1,000 planned views. Avoid URLs with commas or sensitive parameters.

## 2. Route exceptions in Make

[Use this scenario on Make](https://eu1.make.com/public/shared-scenario/ktDo5tORYJ3/flag-hidden-product-prices-and-incomplet) or import [make.json](make.json) as a blueprint into a **new empty scenario**. Save with scheduling off. Run once and inspect the output of the final Tools module. The expected two bundles are a tablet coverage check and a mobile screenshot review. Connect a private ticket queue after the filter if needed. This route examines delivered rows only. Use the n8n reconciliation above to catch absent views.

## 3. Connect a completed audit

Open the [three-device product audit](https://apify.com/actor_factory/website-visual-intelligence-pro/examples/wvip-product-detail-audit?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) and review the sandbox settings, price and run cap before you start. Actor runs may incur charges. Use only pages you are allowed to test. Change the selectors for your own storefront. Keep the title, price and availability checks tied to a single product. One URL at three widths is three views. A rendered control does not prove that checkout works.

In the HTTP step **replace the sample URL first** with the following address using your own completed dataset ID.

    https://api.apify.com/v2/datasets/DATASET_ID/items?format=json&limit=1001

Use a scoped Bearer credential for api.apify.com in the platform credential manager. Never attach credentials to the GitHub sample. In Make, use the HTTP app's secure API key connection for the Authorization header with a Bearer prefix, retaining the raw response body for Parse JSON. Keep redirects off. Never share populated execution data. Compare screenshot evidence with each exception before opening tickets. Reuse the same scope after each deployment.

## Discover Actors from an MCP client

Merge the servers entry in [mcp.json](mcp.json) into a VS Code workspace MCP configuration. For other clients use the remote HTTP endpoint https://mcp.apify.com?tools=fetch-actor-details. This preset only reads public Actor details. Ask the client:

> Use fetch-actor-details for actor_factory/website-visual-intelligence-pro. Explain the input, price and coverage limits. Do not start a run.

To use one specific Actor with OAuth, copy the corresponding tool URL from the [handbook](https://raffaelelotti.github.io/actor-factory-workflows/). Check the proposed input, budget and permissions before allowing a run. [Apify MCP documentation](https://docs.apify.com/mcp)

## Recipes by intent

| Workflow | Who uses it | Reuse |
| --- | --- | --- |
| [responsive ecommerce visual testing](https://apify.com/actor_factory/website-visual-intelligence-pro/examples/wvip-product-detail-audit?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Ecommerce QA teams | Retest the same authorized pages after the next release and keep the evidence with the deployment ticket. |
| [companies hiring for multiple roles](https://apify.com/actor_factory/job-search-hiring-signals/examples/us-sales-and-engineering-hiring-signals?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Recruiting agencies | Carry forward the keys from this run to focus the next weekly review on new evidence. |
| [local business leads by city](https://apify.com/actor_factory/local-business-leads-crm/examples/local-leads-exclude-crm-domains?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Territory managers | Use the exclusion list for the next territory and review group ownership before merging records. |
| [competitor store map by city](https://apify.com/actor_factory/competitor-store-locations/examples/competitor-store-map-bakeries?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Retail analysts | Compare the same boundary after the next weekly data release. |
| [US job postings with base salary ranges](https://apify.com/actor_factory/us-job-salary-data/examples/remote-jobs-base-salary-120k?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Compensation teams | Review fresh postings weekly with the same role and location. Published offers cannot establish actual wages. |
| [bulk business address validation](https://apify.com/actor_factory/business-lookup-name-city/examples/vendor-address-postcode-conflict-check?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | CRM operations teams | Repeat this check before the next directory import. |
| [Shopify variant price and stock monitoring](https://apify.com/actor_factory/variant-watch/examples/compare-variant-price-and-stock?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Merchandising teams | Repeat after promotions and confirm changed variants before updating a feed. |
| [Greenhouse and Lever job board changes](https://apify.com/actor_factory/ats-hiring-changes/examples/track-ats-hiring-changes?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Talent researchers | Save each successful snapshot for comparison at the next review. |
| [public department email verification](https://apify.com/actor_factory/role-inbox-finder/examples/refresh-support-directory?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Directory editors | Recheck the source when refreshing your directory. Exclude personal contacts. |
| [supplier SKU matching by GTIN](https://apify.com/actor_factory/catalog-match-desk/examples/catalog-match-supplier-sku-crosswalk?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Procurement teams | Rerun the comparison on the next supplier price list. |
| [incremental website content extraction](https://apify.com/actor_factory/site-content-ledger/examples/scl-editorial-refresh?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Documentation teams | Reuse the prior state to focus the next export on changed pages. |
| [compare PDF revisions by page](https://apify.com/actor_factory/pdf-revision-desk/examples/pdr-edition-changes?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Document reviewers | Keep the previous edition for the next comparison. |
| [DOI citation verification](https://apify.com/actor_factory/doi-citation-audit/examples/check-ai-generated-citations-for-doi-title-mismatches?utm_source=github&utm_medium=documentation&utm_campaign=af_workflows_v1) | Journal editors | Run the same check when the revised manuscript arrives. |

Maintained by Actor Factory, the publisher of these Apify Actors. You may copy and adapt the example workflows for your own use. Only the sample rows are synthetic. Live workflows include no private connections or Actor source code. Review all imported workflows before using them with your data.
