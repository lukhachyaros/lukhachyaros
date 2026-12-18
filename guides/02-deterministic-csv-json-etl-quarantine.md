# Deterministic RFC-4180 CSV/JSON Data Cleaning and Quarantine Logging Without Silent Row Loss

Real-world spreadsheet exports rarely arrive clean. Naive `line.split(",")` parsers silently corrupt datasets whenever a product description contains a comma inside double quotes, embeds a multi-line address, includes a UTF-8 BOM (`\uFEFF`), or comes from a European Excel locale using semicolons (`;`). Even worse, automated cleanup scripts often `continue` past malformed rows—leaving accounting or inventory imports silently short of real transactions.

This guide outlines a **zero-dependency, deterministic ETL cleaning architecture** in JavaScript / Node.js v24 (and Python 3.13) that repairs structural CSV glitches and writes every unparseable record to a dedicated **`quarantine_rows`** audit artifact so zero data disappears unnoticed.

---

## 1. Normalize Line Endings, Strip UTF-8 BOM, and Auto-Detect Delimiter

Before parsing characters, strip any leading BOM marker (`0xEF 0xBB 0xBF` / `\uFEFF`), normalize `\r\n` and stray `\r` line endings to `\n`, and inspect the first unquoted header line to choose between `,`, `;`, or `\t`.

```js
export function normalizeTextAndDetectDelimiter(rawText) {
  const cleaned = rawText
    .replace(/^\uFEFF/, "")
    .replace(/\r\n/g, "\n")
    .replace(/\r/g, "\n");

  const firstNewline = cleaned.indexOf("\n");
  const headerLine = firstNewline === -1 ? cleaned : cleaned.slice(0, firstNewline);

  const candidates = [",", ";", "\t"];
  let bestDelim = ",";
  let bestCount = 0;

  for (const delim of candidates) {
    let count = 0;
    let inQuotes = false;
    for (const ch of headerLine) {
      if (ch === '"') inQuotes = !inQuotes;
      else if (!inQuotes && ch === delim) count++;
    }
    if (count > bestCount) {
      bestCount = count;
      bestDelim = delim;
    }
  }
  return { text: cleaned, delimiter: bestDelim };
}
```

---

## 2. State-Machine RFC-4180 Parser (Handling Quoted Newlines & Escaped Quotes)

Splitting on `\n` breaks whenever a CSV cell legitimately spans multiple lines inside double quotes (for instance: `"123 Main St\nSuite 4B"`). A small character state machine handles multiline cells, `""` escaped quotes, and trailing empty fields cleanly:

```js
export function parseRfc4180Records(text, delimiter = ",") {
  const rows = [];
  let row = [];
  let field = "";
  let inQuotes = false;

  for (let i = 0; i < text.length; i++) {
    const ch = text[i];
    const next = text[i + 1];

    if (inQuotes) {
      if (ch === '"' && next === '"') {
        field += '"';
        i++; // consume escaped quote pair
      } else if (ch === '"') {
        inQuotes = false;
      } else {
        field += ch;
      }
      continue;
    }

    if (ch === '"') {
      inQuotes = true;
    } else if (ch === delimiter) {
      row.push(field);
      field = "";
    } else if (ch === "\n") {
      row.push(field);
      rows.push(row);
      row = [];
      field = "";
    } else {
      field += ch;
    }
  }

  if (field.length > 0 || row.length > 0) {
    row.push(field);
    rows.push(row);
  }

  return rows.filter((r) => !(r.length === 1 && r[0].trim() === ""));
}
```

Notice how blank trailing lines are discarded safely without dropping genuine multi-column records containing empty fields.

---

## 3. Canonical Normalization + Explicit Quarantine Routing

Once rows are structurally aligned against the header column count, avoid mutating values silently when an ambiguous date or invalid currency string appears. Instead, split output cleanly into two streams:

1. **`clean_records`** — validated records formatted to canonical schema (ISO-8601 dates `YYYY-MM-DD`, normalized decimals, deduplicated natural keys).
2. **`quarantine_rows`** — an audit array/JSONL recording the exact `rowNumber`, `reason`, and untouched `rawRow` so operators fix source exports instead of chasing silent mismatches later.

```js
export function cleanAndQuarantine(rawText, keyColumn = "sku") {
  const { text, delimiter } = normalizeTextAndDetectDelimiter(rawText);
  const allRows = parseRfc4180Records(text, delimiter);
  if (allRows.length === 0) return { headers: [], clean: [], quarantine: [] };

  const headers = allRows[0].map((h) => h.trim().toLowerCase().replace(/\s+/g, "_"));
  const seenKeys = new Set();
  const clean = [];
  const quarantine = [];

  for (let idx = 1; idx < allRows.length; idx++) {
    const rawRow = allRows[idx];
    const lineNum = idx + 1;

    if (rawRow.length !== headers.length) {
      quarantine.push({
        line: lineNum,
        reason: `column_count_mismatch (expected ${headers.length}, got ${rawRow.length})`,
        raw: rawRow,
      });
      continue;
    }

    const record = {};
    for (let c = 0; c < headers.length; c++) {
      record[headers[c]] = rawRow[c].trim();
    }

    const naturalKey = (record[keyColumn] || "").toUpperCase();
    if (!naturalKey) {
      quarantine.push({ line: lineNum, reason: `missing_${keyColumn}`, raw: rawRow });
      continue;
    }

    if (seenKeys.has(naturalKey)) {
      quarantine.push({ line: lineNum, reason: `duplicate_${keyColumn}:${naturalKey}`, raw: rawRow });
      continue;
    }

    seenKeys.add(naturalKey);
    clean.push(record);
  }

  return { headers, clean, quarantine };
}
```

### Safe Currency & Date Parsing Tips
- **Never guess `DD/MM/YYYY` vs `MM/DD/YYYY` silently:** Accept an explicit `--date-order dmy|mdy` CLI flag when `/` dates appear, and quarantine ambiguous or invalid calendar dates like `2026-02-30`.
- **Strip currency formatting carefully (`1,250.50` vs `1.250.000đ`):** Match expected locale decimal rules first rather than blindly deleting dots and commas, which multiplies European prices by 100x.
- **CSV Injection Guard on Output:** When writing cleaned CSVs back for Excel users, neutralize leading formula characters (`=`, `+`, `-`, `@`) on untrusted free-text cells if spreadsheets will reopen them.

## Reproducible ETL Summary Contract
Every production data-cleaning delivery should emit a concise summary line alongside outputs:
`processed=N | clean=M | quarantined=Q | delimiter=, | output_sha256=...`
so clients can verify **every single input row is accounted for (`clean + quarantine == input_data_rows`)**.
