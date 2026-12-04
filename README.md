# CSV import check examples

Before importing supplier data, check the header, identify the fields that make a row unique, and compare the export with an earlier file. This repository gives you a small fictional example for trying that workflow. It does not contain the paid kit.

| Sample | What to look for |
|---|---|
| [Previous export](samples/previous.csv) | Starting data with one row per SKU. |
| [Received file](samples/received.csv) | A renamed price header, a duplicate SKU and a blank price. |
| [Corrected example](samples/corrected.csv) | A cleaned comparison case: one addition, one removal and one change. |

### Try a broken supplier export

Open the [received export](samples/received.csv). The destination expects `price`, but the file uses `supplier_price`. SKU `B20` appears twice, and one of its rows is missing a price. Compare it with the [corrected example](samples/corrected.csv) to see how those three issues are resolved in this fictional dataset. In a real import, check the source before deciding which duplicate row to keep.

1. Decide which columns the destination expects and identify the key.
2. Check both files separately. A missing value is different from a zero.
3. Review differences before importing. A file passing your checks does not guarantee the destination will accept it.

Use the [free browser check and field guide](https://vat-csv-import-guide.frozengem1.chatgpt.site/#quick-check) to try the example without uploading the data. For recurring exports, the [CSV Import Audit Kit page](https://vat-csv-import-guide.frozengem1.chatgpt.site/csv-import-audit.html?from=github) explains the local Python tool and its Gumroad purchase option.

### Automate a recurring task without replacing your tools

[Compare three small automation pilots by deliverable](services/pilots.md).

Victoria Ops Tools also takes on small, fixed-scope automation projects. Examples: clean a supplier export for import, compare deliveries against purchase orders, or turn a recurring CSV export into an exceptions report. Tell us what you copy or compare by hand, what goes in, and what you need out. We start with one workflow and agree on the deliverable and price before any paid work.

[Describe the workflow](https://github.com/alonsozaid3606-cpu/victoria-ops-resources/issues/new?template=workflow-automation.md). This form is public: use fictional rows only. Do not include real files, customer names, credentials or other sensitive data.

### More small-business pilots

- [Improve one step in the tools you already use (EN/NL/ES/IT)](services/improve-one-step.md): staffing, industry, logistics, admin and content.

- [Start with an online workflow diagnostic](services/workflow-diagnostic.md) if you are not sure what to automate.

- [Quote follow-up and content reuse](services/new-pilots.md) are two separate services you can ask about.

### Compare costs across sales channels

- [Precio mínimo en un marketplace (ES)](guides/precio-minimo-marketplace.md): one fictional example and the Margen por Canal template.

### Other import workflows

- [Try the free PrestaShop CSV check (EN)](https://vat-csv-import-guide.frozengem1.chatgpt.site/prestashop-csv-en?utm_source=github&utm_medium=repository&utm_campaign=catalog_preflight) or [prueba en español](https://vat-csv-import-guide.frozengem1.chatgpt.site/prestashop-csv?utm_source=github&utm_medium=repository&utm_campaign=catalog_preflight): fictional catalogue, four review flags, no upload.
- [Revisar un CSV de catálogo para PrestaShop (ES)](guides/prestashop-csv-catalogo-es.md): invented stock rows and clearly scoped checks.
- [Catalogue PrestaShop : checklist fournisseur (FR)](guides/prestashop-csv-catalogue-fr.md): five checks to forward before a test import.

- [CSV-bestelling controleren (NL)](guides/csv-bestelling-controleren-nl.md) with a free fictional purchase-order file.

- [Validación previa de JSONL (ES)](guides/jsonl-validacion-previa.md) with a fictional example.

- [CSV-productfeed controleren (NL)](guides/productfeed-controleren-nl.md) for Belgian wholesalers and retailers.

- [Supplier CSV import checklist](guides/supplier-csv-import-checklist.md) for catalogues, price lists and reusable checks.
- [Compare ordered and received stock](guides/compare-ordered-and-received-stock.md) for warehouse, wholesale and purchasing teams.

Victoria Ops Tools is a project of Victoria Advanced Technologies. All sample records in this repository are invented.
