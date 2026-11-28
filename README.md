# Kalaban | کالابان

Kalaban is a Persian-language inventory and replenishment dashboard for small teams. It runs in a browser and analyzes inventory and sales CSV files locally.

## Run

Open `dist/index.html` in a current browser and select **شروع با داده‌های نمونه** to load fictional stock and sales records. No server or dependencies are required. The app stores data in the current browser. Use its backup and restore tools to move data between browsers.

To import your own files, open **فایل‌ها و تنظیمات** and select inventory and sales CSV files separately. The app accepts UTF-8 and UTF-16LE.

| File | Headers |
| --- | --- |
| Inventory | `ID,ProductID,Title,Stock,Price,ComparePrice,Type` |
| Sales | `شناسه,محصولات,زمان ثبت,وضعیت,وضعیت پرداخت` |

## Features

- Sales analysis over 7, 30, and 90 days with Jalali date support
- Inventory tracking by variant and expiration date
- Estimated days until stock runs out and suggested purchase quantities
- Manual correction of product categories and sales matches
- CSV and XLSX export, plus local backup and restore

Sales estimates use completed, paid orders from the imported data. Suggested quantities depend on the sales rate, lead time, safety stock, and current stock.

## Tests

Run with Node.js 18 or later.

```sh
node --test tests/*.test.cjs
```
