# Forensic Analysis of Mobile Data Persistence in the Irish Secondary Market

**Does a factory reset reliably stop data being recovered from second-hand phones?**

Final-year group research project at TU Dublin (BSc Computing in Digital Forensics & Cyber Security), supervised by Mark O'Neill. Three factory-reset second-hand Android phones bought on the Irish market were forensically examined for residual data, and the findings were assessed against Irish and EU privacy rules.

**[Read the full thesis (PDF)](Forensic-Analysis-of-Mobile-Data-Persistence-Irish-Secondary-Market.pdf)**

**Authors:** Luke Douglas, Joy Martin, Ben Cranley

## Devices

| Device | Outcome |
|---|---|
| Sony Xperia E4 | Most residual data, accessible flash partitions, some user videos and screenshots |
| Samsung Galaxy XCover 4s | Some residual data incl. a user screenshot; flash partition access failed |
| Samsung Galaxy A5 | Least data; physical acquisition failed, only corrupt duplicates and database remnants |

## Method

- Logical and physical acquisition attempts, file-system analysis, hash verification, forensic duplication and data carving
- Handling aligned with **NIST** guidelines and **ISO** standards
- Tools: **Paraben E3**, **Autopsy**, **FTK**, **FTK Imager**

## Conclusion

A factory reset does **not** reliably prevent data recovery from second-hand mobile devices in the Irish market. How much survives depends on the device, its hardware and software, and how far the acquisition gets.

## Notes

Data recovered during the investigation is not published, and identifying details of third parties are redacted in the thesis.
