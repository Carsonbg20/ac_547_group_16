# ac_547_group_16

MLB Team Payroll Analysis

Before starting this project, make sure you have completed the Getting Started notebook. It walks you through installing the software and creating the course virtual environment. This project assumes that environment is already in place and that the course folder is open in VS Code.

To get started, open the mlb payroll notebook, select the .venv kernel, and follow the instructions. In this folder, you will also find the datasets used in the analysis.

Project Overview

This project examines how much each MLB team spent on player salaries in each of the past ten seasons (2016-2025). [Add your research question, e.g., "Is a team's payroll rank associated with its regular-season wins?"]

Datasets

The datasets used in this project are stored in this folder alongside the notebook, so the notebook loads them by filename (e.g., pd.read_csv('mlb_payrolls.csv')). Update the filenames below to match the files in your folder.

MLB Team Payrolls (MLB_Cash_Payroll_2015-2026_AllYears.xlsx)

The payroll dataset contains one row per team per season, with the team's payroll in dollars for 2016-2025. [State which payroll definition is used: Opening Day, year-end, or Competitive Balance Tax payroll. Do not mix definitions across years.]

Source: Cot's Baseball Contracts (hosted by Baseball Prospectus), https://legacy.baseballprospectus.com/compensation/cots/. Accessed [date].

Team Results (MLB_World_Series_Winners_2015-2026.xlsx)

The team results dataset contains season records (wins and losses) for each team, used to compare spending with on-field performance.

Source: Lahman's Baseball Database, SABR, https://sabr.org/lahman-database/. Note that the Lahman Salaries table stops at 2016, so it is not used for payroll after that year.

Assumptions and Data Limitations
Unofficial data: Cot's figures are compiled from published reports and are not official MLB or MLBPA releases. [Describe any cross-check against a second source.]
2020 season: The season was shortened to 60 games and salaries were prorated. [State how 2020 is handled: excluded, footnoted, or adjusted.]
Inflation: Dollars are [nominal / adjusted to constant dollars using CPI base year ____].
Team names: Team names are standardized across sources before merging. [Describe any relocations or renames handled.]
Libraries

All packages are pinned in requirements.txt and installed in the .venv. This project uses pandas, numpy, seaborn, matplotlib, and statsmodels. Do not install additional packages.
