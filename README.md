# WealthFinPilot

An Excel workbook that turns bank exports into a yearly budget, a spending dashboard and a retirement savings plan.

Find this project on my portfolio: **[WealthFinPilot](https://sebastienoger.ca/projets/financial-management-tool)**

<img src="docs/dashboard-main.png" alt="WealthFinPilot dashboard: balance, spending by category, monthly charts and retirement projection" width="100%">

[Watch the 1-minute tour](https://youtu.be/nTWMh1e4jyk) · [Download the workbook](WealthFinPilot_v3.0.xlsm)

**5** interface languages · **3** retirement strategies compared · up to **99** subcategories

## The problem

At the end of the month, the bank provides a list: a date, a label, an amount, line after line. It says where the money went, one payment at a time. It does not say whether the year is on track, which category is drifting, or what today's savings will be worth at 65.

Answering those questions means sorting every line, comparing it with a budget, then projecting the result over decades. Done by hand in a spreadsheet, that work has to start again every month.

## The solution

WealthFinPilot keeps the whole path in one Excel file, from the bank line to the retirement projection. Everything is driven by buttons and forms, and the data stays on the user's computer.

- **Import or type.** Load a bank CSV export, or enter transactions in a form.
- **Categorise.** Go through the imported lines one at a time and choose a category for each. Categories can be added, renamed and moved.
- **Budget.** Start from past spending, then adjust it by a fixed amount or a percentage. Two budgets can run side by side.
- **Track.** Compare actual spending with the budget, by category and by quarter. A quarterly surplus can be shared between categories or kept in its own.
- **Plan.** Compare three growth strategies for retirement, with or without inflation, and see how many years the savings would fall short.

<img src="docs/management-fire.png" alt="Retirement form: age, salary and savings on the left, projected capital and missing years for three strategies on the right" width="720">

*Three strategies, one set of inputs: projected capital at retirement and the years left uncovered.*

The other screens are in the [screenshot gallery](docs/screenshots.md), and four short videos show them in use:

- [Setting up categories](https://youtu.be/6Szk2CZGKi8)
- [Importing and categorising bank lines](https://youtu.be/oVEUhhg7ReM)
- [Building a budget](https://youtu.be/-tL8nu7FVmA)
- [Planning for retirement](https://youtu.be/ehYVkPfbrTc)

## My role

I designed WealthFinPilot and wrote its VBA code, with occasional help from AI on parts of the code. I defined the categories, the budget rules and the retirement scenarios, and I built the forms and the dashboard. I use the tool for my own finances.

## How it is built

<img src="docs/how-it-works.svg" alt="Five steps: bank export or form entry, categorise, single table, budget and plan, dashboard" width="100%">

| Tool | What it does here |
|---|---|
| VBA | Bank import, forms, sorting, budgets, projections and chart updates |
| Power Query | Prepares the sorted table of monthly totals used for analysis |
| Excel data model and PivotTables | Totals by month, quarter and category |

Every macro is also exported as text, so the code can be read without opening Excel. The [module list](docs/vba-modules.md) says what each file does.

## Checks and data

- **Unknown category:** the analysis names it, then lets the user continue or stop. If they stop, it reports how many transactions were processed and missed.
- **Ambiguous amount:** in the generic import, a line with both a withdrawal and a deposit, or with neither, stops the import with a message.
- **Surplus rules:** each category follows one of three modes, fixed, regular or independent, which decide where its quarterly surplus goes.

The workbook comes with placeholder categories and near-zero amounts. The figures in the screenshots are illustrative.

## Limits

- The tool runs on Excel for Windows with macros enabled. Mac has not been tested.
- Direct CSV import follows the layout of two banks. Other statements can be pasted into the generic import, in the expected column order.
- Net income uses federal and provincial tax brackets, and the savings ceiling follows the Canadian TFSA. Brackets and ceilings are entered by the user and need a yearly update.
- Projections assume constant growth and inflation rates. They compare scenarios and are not financial advice.
- The file is made for one user, and large transaction volumes have not been tested.

## Try it

1. Download [WealthFinPilot_v3.0.xlsm](WealthFinPilot_v3.0.xlsm). If Windows blocks the macros, open the file's Properties and tick **Unblock**.
2. Open it in Excel and enable macros.
3. Click **SETTINGS** to choose the language, the currency and your categories.
4. Click **ENTER DATA** to type transactions, or **Automation** to import a bank export. The CSV folder and file name are set under **SETTINGS**, **Parameters**.
5. Click **ANALYSIS** to update the dashboard, then **BUDGETIZE** to build a budget.

## Contact

Questions and suggestions are welcome in the [issues](https://github.com/WealthFinPilot/Financial-management-tool/issues) or on LinkedIn: [Sébastien Oger](https://www.linkedin.com/in/s%C3%A9bastien-oger-49009382).

Released under the [MIT License](LICENSE).
