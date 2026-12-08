# School Order Invoices

A one-page web app for weekly school sushi-roll orders (e.g. Dobroyd School Canteen).

1. **Week** – press **Upload order image** (or paste the order text). The order date starts as today and can be changed (e.g. yesterday's order); the order goes into that date's week. Check the quantities, then **Put into week**.
2. **Send invoice by email** – nothing is sent automatically. When the week is finished, send it by hand (default recipient is the customer's email in Settings) and it is marked **Sent**. Finished weeks that are still **Unsent** are listed at the top of the Week page.
3. **Invoices** – every week with Sent / Unsent and Paid / Unpaid (click to change), filters for unsent or unpaid, and the unpaid total.
4. **Settings** – seller details, bank details, customers (price per roll, email) and products (keywords used to read orders). **Backup** downloads everything as a `.json` file; restore it on another device.

All data stays in the browser (localStorage). Nothing is sent to a server; screenshots are read on the device (Tesseract.js). Prices include GST; GST = total × rate ÷ (1 + rate).
