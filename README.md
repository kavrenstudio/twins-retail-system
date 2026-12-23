<p align="center"><img src="assets/cover.jpg" alt="TWINS Retail Management System" width="100%"></p>

# TWINS Retail Management System
> A custom back office for a fashion boutique: barcode point of sale, stock, purchasing, accounting and online orders — in one system.

**Status:** In daily use  ·  **Category:** Business software  ·  **Year:** 2026  ·  **Role:** Product design & development

## The challenge
The boutique tracked stock, sales and supplier payments across notebooks and spreadsheets. Online and in-store stock had to match, and every product variant (colour × size) needed its own barcode.

## The solution
- **Point of sale:** barcode scanning with standard wireless scanners, quick sale and cash desk
- **Stock:** variant-level stock (colour × size), stock movements, stock counts
- **Labels:** barcode label printing for thermal label printers
- **Purchasing:** supplier records, purchase entries and supplier payments
- **Accounting:** income and expenses, accounts, VAT overview, invoices, end-of-day report
- **Customers & marketing:** customer records, campaigns and discount coupons
- **Online orders:** orders from the e-commerce site land in the same system
- **Team:** user accounts with invitations and an activity log
- **Reports & statistics**

## Interface

<p align="center"><img src="assets/interface-demo.png" alt="TWINS Retail System — point of sale (demo data)" width="100%"></p>

<sub>Point of sale and daily summary. Shown with demo products and figures only — no real sales, stock or customer data.</sub>

## Architecture (overview)
```mermaid
flowchart LR
  SC[Barcode scanner] --> POS[POS screen]
  POS --> DB[(Retail database)]
  ST[Storefront orders] --> DB
  DB --> STK[Stock & counts]
  DB --> ACC[Accounting & reports]
  DB --> LBL[Label printing]
```
<sub>Overview only. Data model details, business rules and source code are proprietary.</sub>

## Technology
`PHP` · `SQL` · `JavaScript` · `HID barcode scanners` · `Thermal label printers (ZPL)`

## Scale
Roughly 40 management screens and 28 data tables.

## Türkçe özet
Butik için sıfırdan geliştirilmiş yönetim sistemi: barkodlu satış, varyant bazlı stok, sayım, etiket basımı, tedarikçi ve alış, muhasebe, KDV, fatura, gün sonu, müşteri, kampanya ve online siparişler tek panelde. Her gün mağazada kullanılıyor.

---
<sub>© KAVREN — Proprietary project. Source code is not published.</sub>
