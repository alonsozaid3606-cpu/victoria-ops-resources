# Supplier CSV import checklist

Use this checklist before importing a supplier price list into a store, an ERP, or a catalogue. You can try it with the fictional files in this repository. Do not upload client files to a public issue or send them in a support message.

## 1. Check the destination schema

- Start from the destination's current import template. Write down required headers and accepted formats for price, currency, dates and stock.
- Match names explicitly. In [the received sample](../samples/received.csv), the supplier calls the price column `supplier_price`, while the destination for this exercise expects `price`.
- Check the separator, encoding and decimal convention against the destination. A spreadsheet can display a file without showing you what the importer will read.

## 2. Verify keys and required fields

- Identify what makes a row unique, such as a SKU or a combination of SKU and location. Keep codes as text when leading zeros matter.
- Check blank keys, duplicate keys and missing prices separately. The received sample has two rows for `B20`; one is missing its price. Do not assume the last row is the right one.
- Resolve conflicts from the source export or with the supplier. A blank price is not zero, and an intentional blank should follow the destination's rules.

## 3. Compare with a baseline

- Use the last accepted export as the baseline. Compare only after both files pass their own structural checks.
- In the fictional exercise, compare [the corrected export](../samples/corrected.csv) with [the previous export](../samples/previous.csv). You should find one added, one removed and one changed record.
- Inspect removals before any destructive import. A record missing from an export does not necessarily mean it should be deleted in your destination.

## 4. Import a small batch first

Test in a sandbox or use the destination's preview if available. Spot-check a few records after a test import and keep a copy of the input and the accepted mapping. A preflight check does not guarantee that the destination will accept the file.

Try the [free browser check with the fictional samples](https://vat-csv-import-guide.frozengem1.chatgpt.site/#quick-check). For recurring exports, [read about the local Python CSV Import Audit Kit](https://vat-csv-import-guide.frozengem1.chatgpt.site/csv-import-audit.html?from=github-checklist). The kit checks structure and compares exports; it does not clean or import data for you.

[View the paid CSV Import Audit Kit on Gumroad](https://alejandro1761.gumroad.com/l/bkxrz?referrer=https%3A%2F%2Fgithub.com) if you want to check its requirements, price and contents before purchasing.

## Need a check for your own supplier format?

[Describe the workflow for a custom CSV preflight check](https://github.com/alonsozaid3606-cpu/victoria-ops-resources/issues/new?template=custom-csv-pilot.md). This is a public request, not an order. Use only invented examples; never attach supplier files, customer data or credentials.
