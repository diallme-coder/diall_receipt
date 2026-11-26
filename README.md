# diall_receipt

A single-page web app for making professional client receipts, printing them, and keeping every receipt to look up later.

## Features

- **Five receipt designs** to choose from above the preview: Classic, Modern, Minimal, Elegant and Thermal (80 mm till-slip style; its PDF is sized to an 80 mm roll)
- Business details, logo and brand colour, **remembered for every new receipt**
- Client details, receipt number, date, payment method and reference
- Line items with quantity and unit price
- Discount and tax percentages, total, amount paid and balance due
- "PAID" stamp when the balance is zero
- Currency choice (USD, EUR, GBP, CAD, XOF, MAD, NGN, JPY)
- **Print** button, plus PDF (US Letter or A4) and HTML downloads
- **Saved receipts** tab: every receipt you save, print or download is stored. Search by client, company, receipt number or item, filter by Paid / Balance due, then Open, Duplicate or Delete (with undo)
- **Export backup / Import backup** of all saved receipts, clients and business details as a JSON file
- **Client list**: every client on a saved receipt is added automatically. "Choose saved client" fills a client in; clients can be removed from the list (with undo)
- **New receipt** saves the current one, then asks: *previous client* (search and pick) or *new client* (empty client details), and starts the next number

## Run it

Open `index.html` in a browser, or host it on GitHub Pages. No build step. PDF export loads html2canvas and jsPDF from cdnjs.

## Where receipts are stored

- **Opened directly or on GitHub Pages:** receipts, clients and business details are kept in that browser's local storage. Receipts stay on that one browser and device, and clearing browser data deletes them, so use Export backup regularly.
- **Opened as a Claude artifact:** in the artifact's database, under your own account, private to you (receipts, clients and business details).

## Printing

- In a normal browser, Print opens the browser's print dialog. Only the receipt is printed.
- Inside the Claude viewer, printing directly is blocked, so Print saves a small HTML file that opens the print dialog when you open it.
