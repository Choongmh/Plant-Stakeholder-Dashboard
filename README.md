# Demo Production Dashboard (GitHub Pages)

Production page of a plant dashboard: Plant Utilisation by complex, 32 unit tiles (Actual vs Plan),
Utilities Monitoring (steam / hydrogen / flare), and Production + Utilities Insight pages
with Daily / Weekly / Monthly / Custom periods.

**All plant names, units, tags and values are synthetic.**

## How the data works
In the original setup an Excel macro exported the workbook sheets
(Inputs, Calc_Units, Calc_Utilities, Calc_Highlights, Insight_*, Utility_Insight_*) to a JS file
that sat next to the HTML on SharePoint. GitHub Pages cannot read Excel, so the same
export (`window.DEMO_XL_SHEETS`) is embedded at the top of `index.html`.
The dashboard code then reads it exactly as it read the live file.

## Run
Open `index.html`, or enable GitHub Pages: Settings ▸ Pages ▸ Deploy from branch ▸ `main` / root.

Drill-down layers (Layer 1.5 / 2 / 3) and the equipment passport are not included in the public demo.
