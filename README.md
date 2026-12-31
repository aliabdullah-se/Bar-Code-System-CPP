# BarcodeHub

![Scan · EAN-8 barcode  /  Build an order · Check stock  /  Checkout · Record the bill](.github/images/guide.svg)

BarcodeHub is a C++17 point-of-sale project for the Introduction to Software Engineering course at FAST-NUCES. A Qt 6 desktop interface connects camera scanning, product lookup, a shopping cart and billing. OpenCV handles image processing.

## Try a sample product

<img src="data/barcodes/40001029.png" alt="EAN-8 barcode for milk, 40001029" width="240">

Look up **40001029** in the [product catalogue](data/Product.txt). For the first seven digits, the alternating weights 3 and 1 give a total of 21. The final 9 brings the sum to 30, a multiple of ten. The [worked example](docs/increment-2/presentation/ean8-worked-example.md) explains how the decoder uses this check.

## Reviewer quick start

| Goal | Start here | Follow up |
| --- | --- | --- |
| Run the application | [Build guide](docs/increment-2/build.md) | [Demo walkthrough](docs/increment-2/demo.md) |
| Trace a purchase | [Cart and stock](docs/increment-2/cart-and-stock.md) | [Checkout](docs/increment-2/checkout.md) and [billing](docs/increment-2/billing.md) |
| Review a scan | [Worked EAN-8 example](docs/increment-2/presentation/ean8-worked-example.md) | [Scanner results](docs/evaluation/scanner-results.md) |
| Reproduce a finding | [Manual checks](docs/evaluation/manual-testing.md) | [Backend file map](docs/evaluation/backend-file-map.md) |

Use a disposable copy of the sample data for a checkout demonstration. Compare the stock quantity and order history before and after the sale.

## Development milestones

| Increment | Scope | Reference |
| --- | --- | --- |
| 1 | Generate and read barcodes. | [Barcode foundation](Project%20Planning/Increment-1.md) |
| 2 | Scan a product, validate stock, record an order and produce a bill. | [Point of sale](Project%20Planning/Increment-2.md) |
| 3 · planned | Add product categories, discount rules, manager reporting and extended billing. | [Inventory and reporting plan](Project%20Planning/Increment-3.md) |

The [changelog](CHANGELOG.md) separates delivered features from planned work.

## Source and records

| Directory | Responsibility |
| --- | --- |
| [Frontend](Frontend/) | Qt windows, actions and camera interface |
| [Backend](Backend/) | Product, order and billing logic |
| [Sample data](data/) | Product catalogue, order headers, order lines, bills and barcode images |
| [Tests](tests/) | Checks for project components |

The sample files use `#` to end a record. Follow one sale across [Order.txt](data/Order.txt), [OrderDetail.txt](data/OrderDetail.txt) and [Bill.txt](data/Bill.txt). Compare the recorded quantities and bill total with the cart from the demo.

## 🎓 Academic Information

| Detail | Information |
|---|---|
| Project | BarcodeHub |
| Repository | Bar-Code-System-CPP |
| Course | Introduction to Software Engineering (ISE) |
| Institution | FAST-NUCES |
| Semester | 3rd Semester |
| Instructor | Professor Rana Zeeshan |
| Language | C++ |
| Methodology | Incremental Development |
| Submission Platform | GitHub |

---

## 👥 Project Team & Credits

| Team Member | Roll Number | GitHub Profile |
|---|---|---|
| **Muhammad Mustafa Amir** | 25L-3107 | [@Syntrojex](https://github.com/Syntrojex) |
| **Ali Abdullah** | 25L-3022 | [@aliabdullah-se](https://github.com/aliabdullah-se) |
| **Farzam Zeeshan** | 25L-3049 | [@farzamzeeshan1](https://github.com/farzamzeeshan1) |
| **Shauzab Mukhtar** | 25L-3084 | [@shauzab-72](https://github.com/shauzab-72) |

---

## Contributing

Read the [contribution guide](.github/CONTRIBUTING.md) before proposing a change. Include a reproducible test case and the increment it affects.

---

Forked from [Syntrojex/Barcode-POS-System](https://github.com/Syntrojex/Barcode-POS-System).
