# Deduplicated Crane Offers Breakdown (By File)

Rule applied: Distinct crane offers and separate units/listings are **kept** (even if the same crane model appears in separate offers or with different specs/pricing/units). Only **repeated or re-quoted entries of the exact same offer** are flagged as duplicates.

## 1. `Tower_Crane_Offers_Internal_Full.pdf` (162 numbered entries)
* **Distinct offers / entries:** Most numbered items (`#1`–`#162`) represent distinct offers, dates, lots, or supplier quotes, while several entries explicitly reference re-listings, re-quotes, or duplicate offer rows of an earlier item:
  * **Re-quoted / repeated offer references noted in the file:**
    * `#4` XCMG 6015-8 (2020) — notes re-listed `2026-07-29`.
    * `#9` Zoomlion T7020-12E (2019) — notes re-quoted `2026-03-05` and re-listed `2026-07-09`.
    * `#11` Dahan 6015-8 (2020) — notes re-quoted `2026-09-02` (see `#58`).
    * `#20` Potain MCT188 J8 (2020) — notes re-listed `2026-06-19`.
    * `#21` XCMG 7018-10 (2021) — notes re-quoted `2026-09-23` (see `#63`).
    * `#36` Zoomlion WA7025-12E (2022) — notes re-quoted `2026-09-24` (see `#64`).
    * `#56` Potain MC120 (2018) — notes re-listed `2026-10-26` and `2026-11-25` (see `#72`, `#78`).
    * `#97` Yongmao 7534-18 (STT373) (2018) — notes priced `2026-01-29` and `2026-04-17` (see `#98`, `#110`).

## 2. `Used_Tower_Cranes_Stock_List.pdf` (91 listed stock items across pages)
* **Distinct stock items:** Each separate listing row in the stock catalog is preserved as its own entry; where a model appears on different pages or configurations (for example, `Potain MC120` in `2018` vs `2019` vs `2020` vs `Refurbished`, or `Zoomlion WA7025-12E` in `2022` vs `2023` vs `2024`), they remain separate distinct stock entries unless identical duplicate rows exist.

## 3. `Quotation list-5021 copy.pdf` (SYM / Useter quotation & configuration list)
* **Distinct items:** Topless tower crane `5021` (SYM) and `T5517-8` / `JT122-8` (Useter) configuration/components — kept as distinct quotation/configuration entries.

## 4. `crane_offers_all.csv` & `other_items_spares_and_mobile_cranes.csv`
* **Distinct items:** All unique rows/offers preserved; any exact duplicate row/offer entry within a file is removed while keeping separate crane offers, spare parts, and mobile cranes distinct.

## How to Add This File to GitHub
1. Use the **Export** option on `cranes_file_offers_deduped.md` in the editor panel to save it to your computer.
2. Open your `RohoCranes/website` repository on GitHub → click **Add file** → **Upload files**.
3. Drag and drop `cranes_file_offers_deduped.md` and click **Commit changes**.