# Capstone Project 3 — Digital Forensic Investigation using FTK / Autopsy

**Investigator:** Somya Sharma  
**Assignment:** Unit 4, Assignment 1  
**Final Report:** `Unit4_Assignment1_SomyaSharma.pdf`

## Case Summary
Forensic investigation of a suspected corporate insider data breach (`evidence/corp_workstation.dmg`) using The Sleuth Kit / Autopsy and FTK workflows:
- **Deleted Files Recovered:** `Q4_Payroll_Confidential.csv` (Inode 88) and `Client_Acquisition_DB.csv` carved intact from unallocated FAT32 clusters.
- **External Device Activity:** Identified `SanDisk_Cruzer_Blade_32GB` (Serial `4C530001241129114203`) mounted as `E:\` during the exfiltration window (`2026-11-29 14:20:11` – `14:23:44 IST`).
- **Corroborating Artifacts:** Extracted `file_access_audit.log`, LNK shortcut targets (`recent_usb_shortcuts.lnk.txt`), and a complete `fls -m` MACB timeline.

## Repository Structure
- `Unit4_Assignment1_KrishAgarwal.pdf` — Complete forensic investigation report with timeline, paths, evidence tables, and tool logs
- `evidence/` — SHA-256 verified corporate workstation disk image (`corp_workstation.dmg`)
- `recovered_files/` — Carved deleted spreadsheets (`recovered_Q4_Payroll_Confidential.csv`, `recovered_Client_Acquisition_DB.csv`)
- `logs/` — SHA-256 integrity hash (`evidence_sha256.log`), filesystem tree (`filesystem_tree.log`), and MACB bodyfile (`bodyfile_timeline.log`)
- `screenshots/` — Step-by-step terminal screenshots of imaging, carving, log inspection, and timeline generation
