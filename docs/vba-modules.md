# VBA modules

Back to the [README](../README.md).

The [vba](../vba) folder holds the exported source of the workbook macros. Each `.frx` file stores the layout of the form of the same name.

| File | Type | Role |
|---|---|---|
| `Automate.bas` | Module | Bank CSV import and parsing |
| `Triage.bas` | Module | Transaction consolidation engine |
| `Build_Budget.bas` | Module | Budget dataset construction |
| `Extrapolation.bas` | Module | Budget extrapolation and multilingual support |
| `Chart_Analyse.bas` | Module | Dynamic chart updates |
| `AddButton.bas` | Module | Dynamic button management |
| `APIForm.bas` | Module | Windows API utilities for UserForm rendering |
| `InputData.frm` | UserForm | Manual and semi-automated transaction entry |
| `ChangeCAT.frm` | UserForm | Category management (add, move, rename) |
| `AutoAsk.frm` | UserForm | Bank source and import format selection |
| `MOY.frm` | UserForm | Budget adjustment console (averages and weightings) |
| `SETEP.frm` | UserForm | Long-term financial planning and FIRE calculation |
| `ExtraP.frm` | UserForm | Extrapolation parameters |
| `Epargne.frm` | UserForm | Annual savings target entry |
| `EPProgress.frm` | UserForm | Capital savings progress recording |
| `NetIncome.frm` | UserForm | Tax bracket input for net income calculation |
| `CELIF.frm` | UserForm | Registered account contribution ceiling |
| `AddAn.frm` | UserForm | Add a new year to the tracking period |
| `AddCat.frm` | UserForm | Add a subcategory |
| `InputAsk.frm` | UserForm | Dialog for unrecognised transactions during sorting |
| `Sheet2 - Input.cls` | Class | Input sheet module (entry, extrapolation, analysis) |
| `Sheet3 - WB_Data.cls` | Class | WB_Data sheet module (buttons, settings) |
| `Sheet5 - DashBoard.cls` | Class | Dashboard module (interactivity, budget views, KPIs) |

## Repository layout

```
├── README.md
├── WealthFinPilot_v3.0.xlsm   ← the workbook, with placeholder data
├── vba/                       ← exported VBA source (.bas, .cls, .frm, .frx)
└── docs/                      ← screenshots, diagram and this page
```
