# Opening the Power BI report

`StreetDirections.pbip` is a Power BI Project: the report (`StreetDirections.Report`, PBIR format) and the semantic model (`StreetDirections.SemanticModel`, TMDL) saved as text, so the repo can show every change. Power BI Desktop opens it like a `.pbix`.

## What you need

- Power BI Desktop for Windows, a recent version (2026). If Desktop is older than about mid 2025, turn on **File, Options and settings, Options, Preview features, Power BI Project (.pbip) save option** and **Store reports using enhanced metadata format (PBIR)**, then restart Desktop.
- The repo folder on the Windows machine.

## Open it

1. In Windows, open File Explorer and go to the repo's `powerbi` folder.
2. Double-click `StreetDirections.pbip`, or in Desktop: **File, Open report, Browse reports**, file type *Power BI project files (\*.pbip)*.
3. The visuals are empty the first time. Select **Refresh** on the Home ribbon.
   - By default the data is read from the repo's public copy on GitHub (`DataFolder` is `https://raw.githubusercontent.com/cjmuldoon/plotlay-street-directions-australia/main/data/`). If Desktop asks how to connect, choose **Anonymous** and **Connect**.
   - To read the files on disk instead: **Home, Transform data, Edit parameters**, set `DataFolder` to the full path of the repo's `data` folder **ending with a backslash**, then **OK** and **Apply changes**.
   - If Desktop warns about privacy levels, choose **Ignore privacy levels** for this file (all sources are public open data) or set them to Public.
4. Check the numbers (below).

If the report was updated while open, close Power BI and reopen the .pbip rather than using Apply external changes.

## Check the numbers after Refresh

After **Refresh**:

| Page | Card | Should read |
|---|---|---|
| One centre (Adelaide picked) | Entropy (0 grid, 1 every way) | 0.16 |
| One centre | On its grid | 94% |
| One centre | Street km | 60.5 |

On **Eight centres**, Adelaide has the shortest entropy bar (0.16) and Canberra the longest (0.89). On **One centre** with Adelaide picked, the columns at 0, 90, 180 and 270 tower over the rest.

## The pages

- **Eight centres**: entropy and the share on each city's own grid, one bar per city.
- **One centre**: the share of street length in each 10-degree bin of compass bearing (0 north, 90 east), with a city slicer. Power BI has no polar chart among its built-in visuals, so the bins stand in a row; the roses in `visuals/` are the same numbers drawn round the compass in Plotlay.

## What the numbers are

Streets for vehicles from OpenStreetMap within 1 km of each centre, each straight piece weighted by its length and counted both ways, in 36 bins of 10 degrees centred on north. Entropy is the Shannon entropy of the bins, set between a perfect grid (0) and every direction alike (1), after Boeing (2019).
