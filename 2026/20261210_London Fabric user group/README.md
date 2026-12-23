# Modeling Power BI with Code: Semantic Link notebooks

These are the notebooks from my session *Modeling Power BI with Code: Unlocking the Power of Semantic Link*, as I gave it at the London Fabric User Group (December 2026). Earlier versions are in the dataMinds Connect 2026 folder.

Everything here runs in a Microsoft Fabric notebook with Semantic Link (sempy). It's built in, so you don't need to install anything. The idea is simple: things you normally do by clicking through models one at a time, you do with code, for every model in a workspace at once.

## What's in here

| Notebook | What it does |
|---|---|
| 02_Create_Date_Table | Creates the date table in the lakehouse |
| 03_Create_Model_DirectLake | Builds a Direct Lake semantic model from code: tables, relationships, date table, measures |
| 11_Explore_Models | Lists every semantic model in a workspace, so you can see what a notebook can reach |
| 12_Create_Model_Import | The same model, but in Import mode |
| 13_BPA_and_Cleanup | Runs Best Practice Analyzer and VertiPaq memory analysis, fixes the findings with code, then measures again |
| 14_Rename_All_Models | Renames a column in every model in a workspace in one go |
| 50_Daily_Inventory | Saves workspaces, models, sizes and reports to Delta tables every day, so you can monitor your tenant over time |
| 99_Reset_Lakehouse | Resets the demo lakehouse. Not part of the session |

## How to use them

1. Import the notebooks into a Fabric workspace.
2. Attach a lakehouse and put your own workspace and model names in the settings cell at the top.
3. Run 02 and 03 (or 12) to build the demo model, or go straight to 11, 13, 14 and 50 to run them on your own models.

Start in a test workspace. Notebook 13 and 14 make changes to your models, and 99 drops tables.

## Slides

The slides are in the PDF in this folder.

## Questions

Found a bug or have an idea? Open an issue, or find me on LinkedIn: [Peter van den Bos](https://www.linkedin.com/in/petervdbos). More on Power BI modeling and performance on [dutchbigeek.nl](https://www.dutchbigeek.nl).
