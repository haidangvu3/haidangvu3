[← All projects](../../README.md)

# Offshelf

**Inventory reconciliation prototype** · TypeScript · React · Next.js · Excel

An ended eBay listing can mean there is stock to relist, or it can reflect an item that already sold. Offshelf cross-checks listing exports against an inventory spreadsheet and surfaces which discrepancies an operator should review first.

![Fictional inventory audit showing an ended listing with two units to review and another with a later sale to hold.](overview.svg)

*Illustrative audit using fictional records.*

## From spreadsheets to an audit

The input can be a CSV, an Excel workbook with multiple sheets, or pasted tabular data. Offshelf detects the usable headers, maps fields such as SKU, quantity, and location, and asks for confirmation on uncertain mappings. It checks exact matches first, then tries normalized identifiers and fallback comparisons. Each finding records why the rows matched.

## A decision the tool can explain

A match does not settle whether to relist. An ended listing with stock on hand can become a candidate. A later sale or a quantity of zero removes it from the relist queue. The audit separates candidates, contradictions, and uncertain records, then exports the findings to Excel.

## Where the calculation runs

Core parsing, matching, and valuation run in the browser. An optional model can help with ambiguous records or summarize computed results. Estimated listing value is a prioritization measure. It does not predict sales or profit.

[← All projects](../../README.md)
