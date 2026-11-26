# diall_receipt

A single-page web app for making professional client receipts.

Fill in the form and the receipt updates as you type. Download it as a PDF or as an HTML page to send to your client.

## Features

- Business details, logo and brand colour (saved in the browser for next time)
- Client details, receipt number, date, payment method and reference
- Line items with quantity and unit price
- Discount and tax percentages, total, amount paid and balance due
- "PAID" stamp when the balance is zero
- Currency choice (USD, EUR, GBP, CAD, XOF, MAD, NGN, JPY)
- PDF export in US Letter or A4, plus an HTML export you can print
- "New receipt" clears the client and items and increments the receipt number, with undo

## Run it

Open `index.html` in a browser. No build step. PDF export loads html2canvas and jsPDF from cdnjs.

The Download buttons use the Claude artifact `downloads` capability, so they appear only when the page is opened as a Claude artifact. When `index.html` is opened directly, the form and live preview work but the Download buttons stay hidden.
