# Cabinet Tech: Cabinet Vision 2026 setup (read 2026-12-02)

Guillermo's Cabinet Tech PC (device d-6qm2n34), where the CV agent runs for Cabinet Tech jobs. This is not the Bodie setup: the paths, version, catalog and machines are different. Keep Bodie and Cabinet Tech evidence separate.

## Installed
- **Cabinet Vision 2026.1** (build 2617.1515) and **S2M Center 2026.1** (same build) in `C:\Program Files\Hexagon\CABINET VISION\CV 2026` and `...\S2M 2026`. Start CV with `CV 2026\CV.exe` (or `CVLaunch.exe`).
- CV 2024 and CV 2025, and S2M 2024 and 2025, are installed beside it. **Always use 2026** for Cabinet Tech work: a job saved in 2026 won't open in an older version. Before you change anything, check the CV window's version and the open job's path.
- CV data (catalog, construction methods, schedules, UCS, report layouts): `C:\ProgramData\Hexagon\CABINET VISION\CV 2026\Database` and `\Repository`. S2M data (machines, tools, optimizer): `...\S2M 2026\Database` and `\Optimizer`. Not read yet. Guillermo has to connect these folders before Claude can read them; the agent can read them locally.
- License client: `Common 2026\CLS 2026.1` (licenses.exe, LicenseWizard.exe). On any license error: stop and tell Guillermo. Never run the license tools.
- Offline help for 2026: `CV 2026\Help\CVEnglish.chm` (full), `CVEnglish_Cabinetmaker.chm`, `CVEnglish_Casebuilder.chm`, `CVEnglish_Essential.chm`, `CREnglish.chm`, `CEEnglish.chm`. Index these as "CV 2026 help (Cabinet Tech install)".
- UCS JavaScript in 2026 runs on ClearScript V8 (`ClearScript.V8.dll`, `ClearScriptV8.win-x64.dll`). The UCS:JS rules in AGENT_INSTRUCTIONS should carry over, but re-test any UCS on 2026 before calling it verified.

## What CV 2026 lets a program do (CVAutomate 2026 type library)
- `CVABackup`: SilentBackup with AddFile, SetCreateZip, SetComment, SetReadonly, SetDeleteOldbackups. Use it (or a plain file copy) to back up a job before any change.
- `CVARestore`: FillCheckedFilesList, FillBackupFoldername, CompleteRestore.
- `CVAKey`: KeyFound, IsLicensed, IsNetworked, InitializeKeyEx. Use only to check that CV is licensed before a run; never change licensing.
- `CVAJob`: BuildNumber, InvokeDBOperation. `CVAObject`: GetParamValue. `CVATemplate`: shape templates.
- Bid and pricing library (`ILibrary`, `IRoom`, `ICabinet`, `IPart`, `IMaterial`, `IDoorStyle`, `ITop`, `IMoldings`, `ILineItem`): read-only views of a job's rooms, cabinets, parts and materials for pricing.
- There is **no call to draw walls, rooms or cabinets**. Drafting stays UI automation (cv_* tools) plus UCS, and every result is checked through CV's reports and part lists.
- S2M (`PNCAutomate`): zip, label admin (LabelIT), machine and tool editors, tool select. Not used to run nests. The agent does not output CNC programs (no CNC operations without approval).

## Where Cabinet Tech work lives
- CV jobs: `P:\Jobs\<job#> ....cvj`; big jobs have a folder with one file per area (`P:\Jobs\26-30-016 ...\... - Dry Areas.cvj`, `- Wet Areas`, `- Reception`, `- East Side Sills`, `- Wood Trim`). **Customer jobs: never change them in place.** Copy to `CV-Agent\sandbox\cabinet-tech\<job#>\` and work on the copy.
- S2M runs: `P:\PNC\Sent To CNC\` (sent), `...\Cutted Jobs\` (cut), `P:\PNC` root (in progress); files .pnx (S2M job backups), .snx, .tmp, .pnc (older). Read only.
- Production as-built prints and cover sheets: `P:\As-Builts`. Labels: `P:\Label Print\PDF`.
- Job folders: Guillermo's `N:\Users\Cabinet Tech\Guillermo (Moe)\Jobs\2026\<job# name>` (new template: AS Builts, Drawings, Estimates, Purposals, Reports, Returned Submittals, Submittals, Orders, Misc) and the master folders `N:\Users\Tri-Ply\2026 Cabinet Tech Jobs\<job# name>` (old template: AS BUILTS, ESTIMATING, FIELD DIMENSIONS, SUBMITTALS, Order or Material Order, MISCELLANEOUS). The `.jce`/`.txt` at a job root are job-cost exports: never read or use them.
- CNC: two Biesse routers, **Rover A** and **Rover B** (label and .snx names end in RA / RB).

## Example jobs to learn from
- **26-30-016**: the most complete job. CD set and full spec book, three submittal revisions, a returned Revise & Resubmit and the approved set, five area CV files, about 40 S2M runs, per-room as-builts, material orders, punch list, RFIs.
- **26-30-009**: CNC cut list, order sheet, approved submittal with markups and resubmittal, as-built, field dimensions.
- Measured from the 009, 205 and 016 CV files (523 cabinets): reveals 1/16" at cabinet edges and 1/8" between fronts; upper doors box height − 1/16"; drawer boxes opening − 1 1/32" (1/2" side-mount slides); bases built with a deck, two top stretchers and drawer stretchers; 6" top drawer fronts; base box 30 3/4" (28 1/4" ADA), 24" deep; uppers 13 1/8" deep; material schedule PL-1/Wh FE.
