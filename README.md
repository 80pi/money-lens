# MoneyLens — Personal Expense Dashboard

MoneyLens is a personal finance dashboard for consolidating bank and credit card statements. It was created to make it easier to see where monthly income goes, understand personal spending alongside investments, and spot categories where spending can be controlled.

## Features

- Import HDFC bank statements in Excel or CSV format and multiple credit card PDFs together.
- Extract selectable PDF text and run English OCR on scanned PDF pages.
- View an interactive spending breakdown, monthly trends, spending by account and editable budgets (Shopping and Groceries start at ₹5,000 each).
- Review and edit extracted transaction details and categories before saving.
- Keep browser-local history, flag likely duplicate imports, export transactions to Excel, and back up or restore data as JSON.
- Reconcile bank cash flow using running balances in the bank statement.

Credit card purchases count as spending. Bank payments toward credit card bills appear in bank outflow but are excluded from expense totals, which prevents counting the same purchase twice.

## Technology

The dashboard is intended as a single standalone HTML file with embedded CSS, JavaScript and libraries.

| Technology | What it does |
| --- | --- |
| HTML, CSS and JavaScript | Dashboard interface, transaction calculations, local persistence and interactions |
| SheetJS Community Edition | Reads Excel workbooks and exports transactions to Excel |
| PDF.js | Extracts selectable text from PDF statements |
| Tesseract.js and English trained data | OCR for scanned statement pages, processed in the browser |
| Canvas 2D | Draws the interactive spending chart |
| Browser Local Storage | Stores transaction history and budget settings on the current device |

The dashboard file bundles its libraries and OCR model. It requires no build step, backend or external OCR service.

## How to use

1. Download `MoneyLens_Expense_Dashboard.html` from this repository.
2. Open it in a current desktop browser such as Chrome or Edge.
3. Select **Try sample** to explore the dashboard, or choose **Choose statements** to import your own.
4. Select multiple `.xlsx`, `.xls`, `.csv` and password-free `.pdf` statements together. You can also drag files onto the import area.
5. Review the extracted rows. Confirm date, description, amount, debit/credit direction, account and category. Correct unclear entries, uncheck unwanted or duplicate rows, and add missing transactions if needed.
6. Select **Save transactions**. Choose a month, hover the chart for category totals, and use the filters to inspect accounts and transactions.
7. Use **Backup** to download local history, **Restore backup** to recover a JSON backup, and **Export Excel** to download an Excel workbook.

You may also serve the file as a static page, such as with GitHub Pages. No package installation or build command is required.

## Categories and calculations

Investment categories include Groww mutual funds, stocks and ETFs, gold, cryptocurrency, chitti, and other investments. Personal categories include shopping, groceries, dining, travel, bills, insurance, healthcare and more. Categories are assigned from transaction descriptions and can be changed in the ledger.

Refunds and cashback are shown separately and reduce budget calculations when correctly categorized. Shopping and grocery limits are editable. Opening and closing bank balances are calculated from running balances in the imported HDFC statement; they remain blank if usable balances are absent. Import the complete period and review it for missing entries to reconcile accurately.

Statement formats differ, so verify parsed data before saving, especially OCR output, dates, payment transactions and refunds. Duplicate detection flags likely matches but cannot tell whether identical transactions are legitimate.

## Privacy and limits

- Statement parsing and OCR happen locally in the browser; statement files are not sent to an application server.
- Original statement files are not retained by the dashboard.
- Browser storage belongs to the current browser and device and is not encrypted. Back up before clearing browser data or moving devices; use a trusted device.
- OCR supports English. Automatic categorization and statement parsing can require corrections.
- This is a personal tracking tool. It does not connect to banks, fetch live account data or provide investment advice.

## Third-party components

SheetJS Community Edition, PDF.js, Tesseract.js and English trained data are bundled in the standalone dashboard. Refer to the respective upstream projects for license terms. No separate project license is specified.
