# Sales Order Automation Workflow (n8n)

A self-hosted n8n workflow, run in Docker, that automates sales order intake and daily sales analysis. One workflow, two triggers, 21 nodes.

## Flow 1: Order intake and fulfillment

Fourteen nodes handle intake, validation, stock branching, sheet updates, email, and the HTTP response.

![Flow 1: 14 nodes from webhook to HTTP 200 or 409](flow-1-order-automation.png)

The `Pesanan Customer` webhook receives an order payload with `kode_cust`, `nama_cust`, `email_cust`, `kode_barang`, and `qty`. A Code node normalizes the payload. `Cek Stock` and `Ambil Harga Barang` read the `data_stock` and `barang` tabs in Google Sheets, then `Hitung dan Validasi` computes the line total and checks availability. `Stok Tersedia?` selects the path.

On the true path, the workflow updates stock in `data_stock`, appends one sales row to `detail_sales`, sends an invoice email through Gmail, and responds with HTTP 200 plus the invoice number and total.

On the false path, it sends a stock-empty email through Gmail, responds with HTTP 409 and the reason `Stok kosong`, and leaves `data_stock` and `detail_sales` unchanged.

## Flow 2: Daily sales analysis

Seven nodes run every day at 07:00 Jakarta time.

![Flow 2: 7 nodes from daily schedule to dashboard tab](flow-2-daily-analysis.png)

`Setiap Hari 07:00` triggers the flow. It reads `detail_sales`, aggregates revenue, quantity, transactions, products, and customers in `Agregasi Penjualan`, and sends the summary to Google Gemini through a Basic LLM Chain with a Google Gemini Chat Model sub-node. `Siapkan Baris Analisis` formats the output, and `Tulis ke Sheet Analisis` writes it to `analisis_penjualan`. The `dashboard` tab reads that sheet through built-in formulas.

The five spreadsheet tabs used by the workflow are `dashboard`, `barang`, `data_stock`, `detail_sales`, and `analisis_penjualan`.

## Test checkpoints

These scenarios come from end-to-end tests run in Bruno against the local n8n instance.

| Scenario | Response | Spreadsheet and email |
| --- | --- | --- |
| `BRG001`, qty 3 | HTTP 200 with `total` 255000 and an invoice number | One new row in `detail_sales`, stock updated in `data_stock`, invoice email received |
| `BRG002` (stock 0), qty 1 | HTTP 409 with reason `Stok kosong` | Rejection email received, `data_stock` and `detail_sales` unchanged |

Negative validation tests, such as a missing `qty` field, and a full two-flow run were also covered.

## Why there is no live demo

The workflow authenticates with its owner's Google OAuth client, Gemini API key, and a writable spreadsheet, and runs on a local n8n container. A public live instance would expose those credentials and data. This repository holds the two flow diagrams and documents the node layout instead.

## Repository contents

```text
flow-1-order-automation.png   Flow 1 diagram, 14 nodes
flow-2-daily-analysis.png     Flow 2 diagram, 7 nodes
README.md
```

## Notes

- Team project of four people. The team built the foundation from scratch (environment, credentials, spreadsheet, and intake nodes); Yanuar Arifin Ilham owned the validation and stock-check branches.
- Contact: [LinkedIn](https://www.linkedin.com/in/yanuararifinilham) | [GitHub](https://github.com/Pluuvv) | [Portfolio](https://pluuvv.github.io/Portofolio/)
