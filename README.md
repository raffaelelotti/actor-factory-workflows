# Apify workflows for n8n, Make and MCP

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

Maintained by Actor Factory, the publisher of these Apify Actors. You may copy and adapt the example workflows for your own use. The examples contain synthetic observations, no private integrations and no Actor implementation. Review all imported workflows before using them with your data.
