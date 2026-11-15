# StockMap

Web dashboard to find parts in a warehouse by **rack and level**, reconcile stock with the SAP report and prepare the weekly restocking of field technicians.

🔗 **Demo:** [stockmap-demo.netlify.app](https://stockmap-demo.netlify.app) · edit PIN in the demo: `9999`

![StockMap](docs/screenshot.png)

> This is a demo version with **fictional data**. The original version is used by a warehouse team, with data in Firebase Firestore. No real company data is in this repository.

## The problem

Part locations lived in an outdated Excel file. To find what was missing, someone had to cross-check it by hand (VLOOKUP) with the SAP stock report. The weekly restocking for technicians was also prepared line by line.

## Features

**Map and search**
- Search by code or description, with the position highlighted on the rack map (A–J) and in special locations
- Counters: total parts, in stock, minimum stock, out of stock and parts without a location

**Parts**
- Parts list with code, description, rack and level
- SAP report import (`.xlsx`) with automatic reconciliation:
  - quantity **0** → out of stock
  - quantity **1** → minimum stock
  - quantity **2+** → in stock
  - a part on the map but missing from the report → treated as 0
  - a new code in SAP → added without a location, to be located later
- Editing protected by a PIN

**Restocking**
- Imports the weekly restock request (Excel file received by email)
- Builds each technician's list with the rack and level of every part
- Prints a ready-to-use sheet for each technician

## Technical decisions

- **SAP is the source of truth for quantities.** The app doesn't record stock in/out movements, so there are no duplicate movements between the app and SAP.
- **Single file** (`index.html`), no build step: easy to put on the company's internal portal.
- **Excel is read in the browser** with SheetJS, no server needed.
- In production, data lives in **Firestore** and the team sees the same changes in real time. In this demo, a small layer with the same interface as Firestore (`getDocs`, `setDoc`, `onSnapshot`) saves to `localStorage`, so the app code is the same and the data can be reset.
- The importers accept both English and Portuguese column names (the original SAP exports are in Portuguese).

## Tech stack

HTML · CSS · JavaScript (ES6+) · SheetJS (xlsx) · Firebase Firestore (production) · Netlify

## Try it

In the yellow bar of the demo you can download the sample files (`examples/`):
1. **Sample SAP report**: import it in *Parts* to see the stock reconciliation
2. **Sample restock file**: import it in *Restocking* to build the lists per technician

## Author

**Anderson Frota** · [andersonfrota.netlify.app](https://andersonfrota.netlify.app) · [LinkedIn](https://www.linkedin.com/in/andersongfrota) · [GitHub](https://github.com/AndersonFrotaGoncalves)
