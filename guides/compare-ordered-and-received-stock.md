# Compare ordered and received stock before updating inventory

Use a purchase-order export and a receipt export to find discrepancies before a stock adjustment. This is a local, manual example with invented data. The current CSV Import Audit Kit checks the structure of each export; it is not a two-file stock reconciliation service.

## A three-line test

Download the fictional [purchase order](../samples/receiving/purchase-order.csv) and [receipts](../samples/receiving/receipts.csv), or use the same rows inline:

```csv
po_line,sku,location,ordered_units
PO-A-1,WIDGET-01,WH-A,12
PO-A-2,WIDGET-02,WH-A,8
PO-A-3,WIDGET-03,WH-B,5
```

```csv
po_line,sku,location,receipt_id,received_units
PO-A-1,WIDGET-01,WH-A,RC-01,7
PO-A-1,WIDGET-01,WH-A,RC-02,5
PO-A-2,WIDGET-02,WH-A,RC-03,6
```

1. Check that purchase-order line IDs are unique in the order export. Receipt IDs should be unique, but multiple receipts for one order line can be legitimate.
2. Check that SKU, location and unit of measure agree. Never combine boxes with units unless you have an explicit conversion.
3. Group receipts by order line. These samples produce **12 of 12 received** for line 1, **6 of 8 received** for line 2, and **no matching receipt** for line 3. A missing record does not prove goods never arrived; check the date range and any transfer still in progress.
4. Send exceptions for review rather than rewriting the inventory. Check unmatched receipts, over-receipts, returns and cancellations separately.

This workflow is useful for inventory and purchasing teams that already work from spreadsheet exports. Shopify, for example, describes exporting an ordered-versus-received report for spreadsheet reconciliation in its [inventory migration guide](https://help.shopify.com/en/manual/inventory-and-locations/transitioning-from-stocky). The same comparison can be done without Shopify if your two exports have a shared order-line key.

If you only need schema checking, see our [supplier CSV checklist](supplier-csv-import-checklist.md). If a local check for your own export format would help, [describe the workflow on GitHub](https://github.com/alonsozaid3606-cpu/victoria-ops-resources/issues/new?template=custom-csv-pilot.md). Use invented rows only. The request is public and does not place an order.
