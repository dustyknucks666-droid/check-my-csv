# Check My CSV

Check a CSV in your browser for duplicate records, formatting problems and spreadsheet import risks before using it in QuickBooks, Xero or another application.

[Open Check My CSV](https://dustyknucks666-droid.github.io/check-my-csv/) and choose a file, drag one onto the page, or select **Try a Sample File**. Expand a finding to see the affected records. Download the Markdown summary or the findings CSV to review later. The scanner reads the source file without changing it.

![Results from scanning the included sample store export, showing its row and column counts and findings](sample-scan.png)

## Checks

| Area | What the scanner reports |
|---|---|
| File and structure | Empty input, an unclosed quoted field, decoding fallback from UTF-8, and records with more or fewer fields than the header. It detects comma, semicolon, tab and pipe delimiters. |
| Headers | Empty names, leading or trailing whitespace, and duplicate names after normalizing whitespace and case. |
| Records | Repeated rows and differing rows that share the same trimmed key. It uses the first matching ID, email or code header, including names such as `product_id`. |
| Empty and placeholder values | Empty or whitespace-only cells, plus the case-insensitive placeholders `N/A`, `NA`, `null`, `none`, `-` and `--`. |
| Text | Leading or trailing whitespace, line breaks inside a field, and values longer than 32,767 JavaScript string units. |
| Spreadsheet risks | Digit strings with leading zeros, digit strings of 16 or more digits, and formula-like values beginning with `=`, `+`, `-` or `@` after trimming. Signed numeric literals are exempt from the formula check. |
| Dates | Day/month/year or month/day/year values separated by slashes or hyphens with a four-digit year and **both** leading components above 12, such as `31/13/2025`. |

Row numbers count CSV records, with the header as row 1. A quoted multiline field still belongs to one record. These are general file checks. QuickBooks and Xero account settings, import templates and acceptance are outside their scope.

## Privacy and limits

**Your file never leaves the browser.** The page reads it into memory with `FileReader` and parses it with JavaScript embedded in the HTML. It makes no network calls during a scan. Its Content Security Policy includes `connect-src 'none'` and `form-action 'none'`. No analytics, local storage or session storage are used. Downloaded findings can contain original cell values.

Use delimited text (`.csv`, `.tsv` or `.txt`) up to **25 MiB** (26,214,400 bytes). The supported size is **100,000 data rows**; only the byte limit is enforced. Export Excel workbooks as CSV first. The scanner cannot interpret `.xlsx` files.

## Run locally

Download and open [index.html](index.html) in a modern browser. No server, installation or internet connection is needed. To reproduce the screenshot, choose [sample-store-export.csv](sample-store-export.csv) from this repository.

Need a file cleaned, not just checked? https://obsidianventuresystems.tech
