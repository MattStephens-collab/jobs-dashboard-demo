# Jobs spreadsheet dashboard (demo)

A one-page dashboard that turns a small service business's jobs spreadsheet into revenue and gross profit by month, profit per crew hour by service, quote win rate, an unpaid-invoice chase list and top customers.

- Opens on **made-up sample data** for a pretend landscaping company (`sample-jobs-2026.csv`) or a pretend hardscape and masonry company (`sample-hardscape-2026.csv`). Neither is a real business.
- "Your local market" uses **real data**: U.S. Census Bureau County Business Patterns 2023 (and 2022 for change), for 9 trades in every state.
- Anyone can load their own CSV. The file is read in the browser only and is never uploaded.

CSV columns: `date, customer, customer_type, service, status, quote_amount, revenue, labor_hours, materials_cost, paid`

Built with plain HTML, CSS and JavaScript; the data prep (Census API pull, sample generator) is in Python.

Contact: Matt Stephens, mattstephens.data@gmail.com
