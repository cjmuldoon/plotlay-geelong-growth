# Opening the Power BI report

`GeelongGrowth.pbip` is a Power BI Project: the report (`GeelongGrowth.Report`, PBIR format) and the semantic model (`GeelongGrowth.SemanticModel`, TMDL) saved as text, so the repo can show every change. Power BI Desktop opens it like a `.pbix`.

## What you need

- Power BI Desktop for Windows, a recent version (2026). Projects and the PBIR report format are standard in current versions. If Desktop is older than about mid 2025, turn on **File, Options and settings, Options, Preview features, Power BI Project (.pbip) save option** and **Store reports using enhanced metadata format (PBIR)**, then restart Desktop.
- The repo folder on the Windows machine. In Parallels the Mac home folder is usually shared as `\\Mac\Home`.

## Open it

1. In Windows, go to the repo's `powerbi` folder and double-click `GeelongGrowth.pbip`, or in Desktop use **File, Open report, Browse reports** with the file type set to *Power BI project files (\*.pbip)*.
2. The visuals are empty the first time. Select **Refresh** on the Home ribbon.
   - By default the data is read from the repo's public copy on GitHub (`DataFolder` is `https://raw.githubusercontent.com/cjmuldoon/plotlay-geelong-growth/main/data/`). If Desktop asks how to connect, choose **Anonymous** and then **Connect**.
   - To read the files from disk instead, go to **Home, Transform data, Edit parameters** and set `DataFolder` to the full path of the repo's `data` folder, **ending with a backslash** (for example `\\Mac\Home\plotlay-geelong-growth\data`). Then select **OK** and **Apply changes**.
   - If Desktop warns about privacy levels, choose **Ignore privacy levels** (all the sources are public open data).
3. Check the numbers (below).

If the report was updated while open, close Power BI and reopen the .pbip rather than using Apply external changes.

## Check the numbers after Refresh

After **Refresh**, on **Geelong region** (as the report opens):

| Card | Should read |
|---|---|
| People in 2001 | 222,969 |
| People in 2025 | 355,990 |
| People added since 2001 | 133,021 |
| Share on the southern edge | 31.2% |

Torquay is the top bar (16,356). On **Year by year**, the columns rise from 222,969 to 355,990.

## The model

- **Areas**: one row per SA2 of the ABS Geelong region (`data/tables/areas.csv`): its name, the SA3 it is part of, its area, the people in 2001, 2015 and 2025, the people added since 2001, the growth, whether it is on the southern edge, and a point inside it (`lat`, `lng`). Measures: `People 2001`, `People 2025`, `People added`, `Growth`, `Southern edge share`.
- **PeopleByYear**: one row per area and year, 2001 to 2025 (`people_by_year.csv`), related to Areas by `sa2_code`. Measure: `People`.

## The maps

- **Azure Maps** (page 1): a point inside every area, sized by the people added. The filled map is in the README and on the showcase page. Azure Maps needs to be allowed in your tenant (**File, Options and settings, Options, Security, Map and filled map visuals**); if it is off, the map shows as blank and the other visuals still work.

## Save a .pbix too

After the refresh, use **File, Save as** with the type **Power BI file (\*.pbix)** to save `powerbi\GeelongGrowth.pbix`. It includes the data, so it opens without a refresh.

## Publish (only if you choose to)

Use **Home, Publish**. In the Power BI service, set the semantic model's **Data source credentials** for the GitHub address to **Anonymous**. Scheduled refresh then works with no gateway. **Publish to web** makes a public link, so only use it if you mean the report to be public.
