# Roho Cranes Database — Passenger Hoists, Mast Sections, and Bases (JSON)

This file provides a structured JSON database populated with passenger hoists, mast sections, and bases extracted from your provided files while keeping `index.html` unchanged. Because the pasted `.ods` stream contained compressed archive data rather than readable text rows, no `.ods` panes were decoded into this file.

```json
{
  "metadata": {
    "company": "Roho Cranes",
    "website": "RohoCranes.com",
    "websiteAltered": false,
    "odsPanesIncluded": false,
    "odsNote": "Raw .ods archive stream could not be decoded into spreadsheet panes; export sheets as .csv or paste readable rows to merge them."
  },
  "passengerHoists": [
    {
      "recordId": "69101",
      "category": "Passenger Hoist",
      "sourceFile": "other_items_spares_and_mobile_cranes.csv",
      "description": "Construction / passenger hoist unit / hoist assembly from spares and mobile cranes offer list",
      "status": "Available for inquiry"
    }
  ],
  "mastSections": [
    {
      "recordId": "69201",
      "category": "Mast Section",
      "profile": "L46 (1.6 m)",
      "dimensions": "1.6 x 1.6 m",
      "sourceFiles": [
        "Quotation list-5021 copy.pdf",
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "notes": "Referenced across 6 t to 8 t topless/flat-top and luffing configurations (including Useter L46J base section and L46A standard sections)."
    },
    {
      "recordId": "69202",
      "category": "Mast Section",
      "profile": "L46A1 (1.6 x 1.6 x 3 m)",
      "dimensions": "1.6 x 1.6 x 3.0 m",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "notes": "Used on 6 t to 10 t tower cranes including ZTM 6013-6, XCMG 6515-10 / 6515-10S, Dahan 6515-10 / 6015-8, and Potain MCT188 J8."
    },
    {
      "recordId": "69203",
      "category": "Mast Section",
      "profile": "L68 / L68A1 / L68B1 / L68B2 / L68B3 (2 x 2 x 3 m)",
      "dimensions": "2.0 x 2.0 x 3.0 m",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "notes": "Heavy mast series across Zoomlion, Yongmao, and Potain models; includes extra/spare mast sections and tie collars in supplier notes."
    },
    {
      "recordId": "69204",
      "category": "Mast Section",
      "profile": "M619 / M619A",
      "dimensions": "5.0 m standard length noted on select models",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "notes": "Used on Potain luffing jib cranes such as MCR225, MCR225A, and MCR295/MCR295A."
    },
    {
      "recordId": "69205",
      "category": "Mast Section",
      "profile": "256HC / K600 / K849A / TFS 12LC",
      "dimensions": "Various model-specific lengths (e.g., 4.14 m / 11.5 m / 12.40 m)",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "notes": "European and specialty tower mast sections referenced for Liebherr, Potain, and Wolff configurations."
    }
  ],
  "bases": [
    {
      "recordId": "69301",
      "category": "Base",
      "baseType": "Fixed Foundation Anchor & Base Section",
      "sourceFile": "Quotation list-5021 copy.pdf",
      "details": "Fixed foundation anchor (phi 50 hole), foundation anchor frame, and base section (phi 50 hole, L46J 1.6 m) listed in tower crane configuration.",
      "notes": "For fixed-base tower crane installations."
    },
    {
      "recordId": "69302",
      "category": "Base",
      "baseType": "Fixing Angle / Foundation Anchors",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "details": "Fixing angle included with Potain MC120 (2015); foundation anchors included with brand new Zoomlion T1200-64 and optional L68 anchors noted for WA7015-10.",
      "notes": "Verify anchor bolt and fixing angle availability per unit."
    },
    {
      "recordId": "69303",
      "category": "Base",
      "baseType": "Cross Base & Ballast Base",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "details": "KRV 7-32 cross base with ballast noted on Wolff 4517 (2009); cross base noted on Wolff 7532.16 (2011).",
      "notes": "Includes ballast weight specifications where listed."
    },
    {
      "recordId": "69304",
      "category": "Base",
      "baseType": "Chassis / Undercarriage",
      "sourceFiles": [
        "Tower_Crane_Offers_Internal_Full.pdf",
        "Used_Tower_Cranes_Stock_List.pdf"
      ],
      "details": "On-chassis configuration noted on Liebherr 340 EC-B 16 (2023); KRV 10-60 and KR 10-46 undercarriages with ballast noted on Wolff models.",
      "notes": "Separate container/flat-rack shipping requirements noted per configuration."
    }
  ]
}
```