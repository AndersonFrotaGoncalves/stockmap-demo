# StockMap

Web dashboard to find parts in a warehouse by **rack and level** or **drawer cabinet and position**, reconcile stock with the SAP report, keep every location up to date and prepare the weekly restocking of field technicians.

🔗 **Demo:** [stockmap-demo.netlify.app](https://stockmap-demo.netlify.app) · edit PIN in the demo: `9999`

![StockMap](docs/screenshot.png)

> This is a demo version with **fictional data** and illustrated product photos. The original version is used by a warehouse team, with data in Firebase Firestore. No real company data is in this repository.

## The problem

Part locations lived in an outdated Excel file. To find what was missing, someone had to cross-check it by hand (VLOOKUP) with the SAP stock report. Nobody knew when a part had moved, small parts in drawer cabinets were hard to find, and the weekly restocking for technicians was prepared line by line.

## Features

**Map and search**
- Search by code or description; the page scrolls straight to the result
- 3D map of 14 racks (A–O, 26 levels each): the rack lights up in yellow and the exact level in red
- Drawer cabinet map (7 cabinets, positions 1–21) seen from the front, with the position highlighted
- Part card with photo (click to enlarge), stock status and the last location change
- **Barcode reading**: a USB scanner works anywhere on the Map tab, and the 📷 *Scan code* button reads barcodes and QR codes with the camera

**Shelf QR labels**
- Prints A4 sheets of 21 labels (63.5 × 38.1 mm) for any rack or for the drawer cabinets
- Scanning a label opens the app on that shelf and lists what is stored there (`?loc=L-6`, `?loc=E-ARM3-8`)

**Parts**
- Parts list with photo, code, description, location and filters (no photo, multiple locations, **wrong position**)
- Location validation: a level or drawer position that doesn't exist in that location is blocked and flagged
- **Location history**: every move is recorded on the part (from → to, date)
- Product photos taken with the phone, resized in the browser before saving
- SAP report import (`.xlsx`) with automatic reconciliation:
  - quantity **0** → out of stock
  - quantity **1** → minimum stock
  - quantity **2+** → in stock
  - a part on the map but missing from the report → treated as 0
  - a new code in SAP → added without a location, to be located later
- Editing protected by a PIN

**Team rules built into the app**
- **SAP update rule**: a reminder on Mondays, a warning after 7 days and the map is locked after 10 days without importing the SAP report
- **Daily photo goal** (10 photos a day) with progress until every part has a photo

**Maintenance** (⚙ at the bottom of the page)
- Excel backup of every part, location history and photo list, and restore from a backup
- PIN change, stored as a SHA-256 hash and shared by the whole team
- Contact person shown on the lock screen, plus a short "if something goes wrong" guide

**Restocking**
- Imports the weekly restock request (Excel file received by email)
- Builds each technician's list with the location of every part
- Prints a ready-to-use sheet for each technician

## Technical decisions

- **SAP is the source of truth for quantities.** The app doesn't record stock in/out movements, so there are no duplicate movements between the app and SAP.
- **Single file** (`index.html`), no build step: easy to host on the company's internal portal or any static host.
- **Excel is read and written in the browser** with SheetJS, no server needed.
- **Photos are compressed in the browser** (canvas → JPEG) and stored per part code, with an index document so the list loads without downloading every photo.
- In production, data lives in **Firestore** and the team sees changes in real time. In this demo, a small layer with the same interface as Firestore (`getDocs`, `getDoc`, `setDoc`, `onSnapshot`, `writeBatch`, `runTransaction`) saves to `localStorage`, so the app code is the same and the data can be reset.
- The importers accept both English and Portuguese column names (the original SAP exports are in Portuguese). Code comments are in Portuguese.

## Tech stack

HTML · CSS · JavaScript (ES6+) · SheetJS (xlsx) · BarcodeDetector / ZXing · qrcode-generator · Web Crypto (SHA-256) · Firebase Firestore (production) · Netlify

## Try it

1. Search for `CL-93743` (rack L, level 6) or open [`?loc=E-ARM3-8`](https://stockmap-demo.netlify.app/?loc=E-ARM3-8) to see a drawer position.
2. In *Parts*, click **⚠ Wrong position** to see the locations flagged as impossible.
3. In the yellow bar, download the sample files (`examples/`):
   - **Sample SAP report**: import it in *Parts* to see the stock reconciliation
   - **Sample restock file**: import it in *Restocking* to build the lists per technician
4. Open **⚙ Maintenance** (PIN `9999`) to download a backup or print QR labels.
5. **↺ Reset data** in the yellow bar brings back the original demo data.

## Author

**Anderson Frota** · [andersonfrota.netlify.app](https://andersonfrota.netlify.app) · [LinkedIn](https://www.linkedin.com/in/andersongfrota) · [GitHub](https://github.com/AndersonFrotaGoncalves)
