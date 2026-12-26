# Invoice ingestion dashboard

The new product dashboard for invoice ingestion: every invoice that needs a customer-portal upload, and whether it was actually uploaded.

**All data here is sample data.** Customer names are invented. The MVP is shown as live since September 2026.

- Live page: https://dusan-kolenovic.github.io/invoice/
- Two views: **Management** (is it working, what is it worth) and **Operations** (what to fix today).

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The whole page: styles, layout, calculations and charts (d3 from a CDN). |
| `data/monthly.csv` | Per month: invoices that need a portal upload, bot tries, bot-reported uploads, verified uploads, invoices already on the portal, MVP customers, first-time pass, average days. |
| `data/weekly.csv` | Per week: invoices moved to same-day upload, count and dollars. |
| `data/daily.csv` | Per working day: verified, failed, not attempted, wrong-document uploads, and the run time. |
| `data/open_queue.csv` | Every invoice still waiting: amount, age, state, reason, and the portal's own message for failures. |

## Run it locally

The page loads the CSV files, so open it through a small web server, not as a file:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.
