# School Order Invoices

A one-page web app for weekly school sushi-roll orders (e.g. Dobroyd School Canteen).

1. **Week** – pick the customer and the week. For each order day, paste the order text (or drop a screenshot of it) and press **Read order** → **Put into week**. Quantities can also be typed straight into the grid.
2. **Download PDF / Email invoice** – builds an A4 tax invoice for the whole week (Mon–Fri by item). *Email invoice* shares the PDF to the Mail app on phones; on a computer it downloads the PDF and opens your mail app with the email filled in.
3. **Invoices** – every week's invoice with Draft / Sent / Paid status and the unpaid total.
4. **Settings** – seller details, bank details, customers (price per roll, email) and products (keywords used to read orders). **Backup** downloads everything as a `.json` file; restore it on another device.

All data stays in the browser (localStorage). Nothing is sent to a server; screenshots are read on the device (Tesseract.js). Prices include GST; GST = total × rate ÷ (1 + rate).
