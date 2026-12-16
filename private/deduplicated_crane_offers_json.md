# Deduplicated Crane Offers Database (JSON)

This file contains the deduplicated JSON database of distinct crane offers and separate units/listings from your provided files, while keeping `index.html` unchanged.

```json
{
  "metadata": {
    "company": "Roho Cranes",
    "website": "RohoCranes.com",
    "deduplicationRule": "Distinct crane offers and separate units/listings are kept (even when the same crane model appears across separate offers or with different specs, pricing, or units). Only repeated or re-quoted entries of the exact same offer are flagged.",
    "websiteAltered": false
  },
  "offers": [
    {
      "offerId": "INTERNAL-001",
      "sourceFile": "Tower_Crane_Offers_Internal_Full.pdf",
      "sourceRef": "#1",
      "model": "Zoomlion WA7025-12E (2021)",
      "status": "Rejected",
      "supplier": "Frank (Suzhou MiuKin), WhatsApp",
      "pricing": {
        "askingFobUsd": 61000,
        "costCfrUsd": 61000,
        "sellCfrUsd": 76000,
        "landedThailandThb": 3061711
      },
      "packing": "5x40HQ+1x40FR",
      "notes": "Frank's stated cost 57,428 FOB. You: expected price ~45,000 FOB; 'a crane we are not buying'. No photos."
    },
    {
      "offerId": "INTERNAL-002",
      "sourceFile": "Tower_Crane_Offers_Internal_Full.pdf",
      "sourceRef": "#2",
      "model": "Zoomlion WA7025-12E (2023)",
      "status": "New",
      "supplier": "Frank (Suzhou MiuKin), WhatsApp",
      "specs": {
        "maxCapacity": "12 t",
        "tipCapacity": "2.5 t",
        "jibLength": "70 m",
        "freeStandingHeight": "60 m"
      },
      "packing": "5x40HQ+1x40FR",
      "notes": "No price given."
    },
    {
      "offerId": "INTERNAL-003",
      "sourceFile": "Tower_Crane_Offers_Internal_Full.pdf",
      "sourceRef": "#3",
      "model": "Zoomlion WA7025-12E (2022)",
      "status": "New",
      "supplier": "Frank (Suzhou MiuKin), WhatsApp",
      "pricing": {
        "askingExwUsd": 52200,
        "costCfrUsd": 52200,
        "sellCfrUsd": 67200
      },
      "packing": null,
      "notes": "Frank: FOB would add transport to port, customs and loading. Said he'd buy at 55,000 FOB if your friend can source at that price."
    },
    {
      "offerId": "INTERNAL-004",
      "sourceFile": "Tower_Crane_Offers_Internal_Full.pdf",
      "sourceRef": "#4",
      "model": "XCMG 6015-8 (2020)",
      "status": "New",
      "supplier": "Frank (Suzhou MiuKin), WhatsApp",
      "specs": {
        "maxCapacity": "8 t",
        "tipCapacity": "1.5 t",
        "jibLength": "60 m",
        "freeStandingHeight": "45 m"
      },
      "packing": "5x40HQ",
      "duplicateOrRequoteFlag": "Re-listed 2026-07-29",
      "notes": "No price. Re-listed 2026-07-29."
    },
    {
      "offerId": "INTERNAL-005",
      "sourceFile": "Tower_Crane_Offers_Internal_Full.pdf",
      "sourceRef": "#5",
      "model": "ZTM 6013-6 (2021)",
      "status": "New",
      "supplier": "Frank (Suzhou MiuKin), WhatsApp",
      "specs": {
        "maxCapacity": "6 t",
        "tipCapacity": "1.3 t",
        "jibLength": "60 m",
        "freeStandingHeight": "45 m",
        "mastSection": "L46"
      },
      "pricing": {
        "askingFobUsd": 25000,
        "sellCfrUsd": 40000,
        "landedThailandThb": 1647776
      },
      "packing": "5x40HQ",
      "notes": "Christmas special offer."
    },
    {
      "offerId": "STOCK-POTAIN-MC120-2018",
      "sourceFile": "Used_Tower_Cranes_Stock_List.pdf",
      "sourceRef": "Page 11",
      "model": "Potain MC120 (2018)",
      "condition": "Used",
      "specs": {
        "maxCapacity": "6 t",
        "tipCapacity": "1.15 t",
        "jibLength": "60 m",
        "freeStandingHeight": "45 m"
      },
      "shipping": "3 x 40' HC",
      "location": "China",
      "price": "US$ 50,000 FOB",
      "notes": "No counterweight"
    },
    {
      "offerId": "STOCK-POTAIN-MC120-2019",
      "sourceFile": "Used_Tower_Cranes_Stock_List.pdf",
      "sourceRef": "Page 11",
      "model": "Potain MC120 (2019)",
      "condition": "Used",
      "specs": {
        "maxCapacity": "6 t",
        "tipCapacity": "1.3 t",
        "jibLength": "60 m",
        "freeStandingHeight": "45 m",
        "mastSection": "L46A1"
      },
      "shipping": "4 x 40' HC",
      "location": "China",
      "price": "US$ 48,000 FOB"
    },
    {
      "offerId": "QUOTE-SYM-5021",
      "sourceFile": "Quotation list-5021 copy.pdf",
      "sourceRef": "Page 1",
      "model": "Topless tower crane 5021 (SYM)",
      "specs": {
        "jibLength": "50 m",
        "height": "45 m",
        "internalClimbingDevice": true
      },
      "pricing": {
        "exwUsd": 22300,
        "fobDalianUsd": 39600,
        "cifLaemChabangUsd": 55600
      },
      "packing": "6*40HQ",
      "notes": "Includes internal climbing device ($10,000), port/export/freight breakdown on quotation sheet."
    }
  ]
}
```