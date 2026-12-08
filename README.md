# Retail Business Analytics Pipeline (ERP → Power BI)

> **Note on Data Privacy (NDA):** This repository presents the architecture, code snippets, and anonymized/masked visuals of a real commercial BI project implemented for a retail business (~10,000 SKUs, 240,000+ transactions, 2024–2026). All sensitive financial figures, store identifiers, and proprietary credentials are hidden or masked.

---

## 📌 Project Overview & Business Goal
The company lacked automated visibility into daily profitability, inventory efficiency, and pricing accuracy across ~10,000 SKUs.  
**Objective:** Build an end-to-end automated ETL & BI reporting system to replace manual reporting, track true historical margins, freeze less capital in slow-moving stock, and detect pricing discrepancies on store shelves.

---

## 🏗 Data Pipeline Architecture
`ERP System (JSON Export)` ➔ `Google Apps Script (ETL / Parsing)` ➔ `Google Sheets (Staging Layer)` ➔ `Power BI (Power Query + DAX)` ➔ `Power BI Service (Scheduled Cloud Refresh)`

---

## 🛠 Tech Stack
* **BI & Modeling:** Power BI, Power Query (M), DAX
* **ETL & Automation:** Google Apps Script, JSON
* **Storage / Staging:** Google Sheets

---

## ⚙️ Key Contributions & Technical Solutions
* **Automated ETL Pipeline:** Built a Google Apps Script integration to automatically extract and parse JSON data from the ERP system into Google Sheets, connected to Power BI Cloud for scheduled auto-refresh.
* **Data Validation & Modeling:** Cleaned transactional inconsistencies, handled missing/duplicate records, and designed a clean star-schema data model in Power BI.
* **Historical COGS Calculation (DAX):** Implemented dynamic DAX logic to calculate historical Cost of Goods Sold (COGS) accurately as of each exact transaction date, ensuring true net profit tracking despite supplier price changes.
* **2-Page Executive Dashboard:**
  * *Page 1 (Sales & Profitability):* Revenue, Net Profit, Margin %, Seasonality trends, and Top/Bottom categories.
  * *Page 2 (Inventory & Pricing Control):* Capital tied up in inventory (dead/slow-moving stock) and automated detection of outdated price tags on store shelves.

---

## 📊 Dashboard Preview (Anonymized)


https://github.com/user-attachments/assets/c7f1939a-23a5-419b-8c22-abc4b8d05cc6


<img width="1594" height="905" alt="Page_1" src="https://github.com/user-attachments/assets/ccb798ad-c9e6-48e1-9799-295fa01e8dff" />
<img width="1596" height="904" alt="Page_2" src="https://github.com/user-attachments/assets/d2ddb5ad-fa4f-4671-905f-01272ecfa285" />

---

## 💻 Code Snippets (Sanitized)
## 💻 Code Snippets (Sanitized)

### 1. Google Apps Script — Automated Data Ingestion (`doPost`)
```javascript
function doPost(e) {
  var lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    var payload = JSON.parse(e.postData.contents);
    var ss = SpreadsheetApp.getActiveSpreadsheet();
    var sheetName = payload.sheet;
    var mode = payload.mode;
    var rows = payload.rows;

    var sheet = ss.getSheetByName(sheetName);

    if (mode === "clear") {
      if (sheet && ss.getSheets().length > 1) {
        ss.deleteSheet(sheet);
        sheet = ss.insertSheet(sheetName);
      } else if (sheet) {
        sheet.clearContents();
      } else {
        sheet = ss.insertSheet(sheetName);
      }
      SpreadsheetApp.flush();
      return ContentService.createTextOutput("OK: cleared " + sheetName)
        .setMimeType(ContentService.MimeType.TEXT);
    }

    if (!sheet) {
      sheet = ss.insertSheet(sheetName);
    }

    if (rows && rows.length > 0) {
      var startRow = sheet.getLastRow() + 1;
      sheet.getRange(startRow, 1, rows.length, rows[0].length).setValues(rows);
    }

    return ContentService.createTextOutput("OK: " + sheetName + " (" + rows.length + " rows)")
      .setMimeType(ContentService.MimeType.TEXT);
  } catch (err) {
    return ContentService.createTextOutput("Error: " + err.toString())
      .setMimeType(ContentService.MimeType.TEXT);
  } finally {
    lock.releaseLock();
  }
}
```

### 2. DAX — Historical Cost of Goods Sold (COGS) Lookup
```dax
Historical Purchase Price = 
VAR SaleDate = Data[Дата]
VAR CurrentItem = Data[Товар]
// Find the latest purchase price date active on or before the transaction date:
VAR LastPriceDate = 
    CALCULATE(
        MAX(Prices[Дата]),
        FILTER(
            Prices,
            Prices[Номенклатура] = CurrentItem 
            && Prices[Дата] <= SaleDate
        )
    )
// Retrieve the exact unit cost as of that date:
VAR ExactPrice = 
    CALCULATE(
        MAX(Prices[Ціна закупки]),
        FILTER(
            Prices,
            Prices[Номенклатура] = CurrentItem 
            && Prices[Дата] = LastPriceDate
        )
    )
RETURN
// Use the historical cost if available; otherwise apply fallback 75% cost ratio:
IF(
    ISBLANK(ExactPrice) || ExactPrice = 0, 
    DIVIDE(Data[Виторг], Data[Кількість], 0) * 0.75, 
    ExactPrice
)
```
