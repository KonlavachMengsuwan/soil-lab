# Using the four-tray tool

[Back to the project](../README.md) · [Open the live simulator](https://konlavachmengsuwan.github.io/soil-lab/index.html)

## Read and rehearse before a lab visit

- **[Play L01 Decision Lab](../L01-Decision-Lab.html)** offline. Read the measurements and choose green, amber or red. Use **Test a change** after answering to explore the thresholds without changing your score. The first round follows the five simulated workbook cases. **Rounds** offers a fresh ten-run exercise. The [illustrated practice guide](../output/pdf/L01-Practice-Workbook-Guide.pdf) gives worked answers, so keep it closed for a blind attempt.
- Before the first L01 session, use the [acceptance plan](../output/pdf/L01-Acceptance-Plan.pdf) with the [fillable session checklist](../output/pdf/L01-First-Session-Checklist.pdf). The [offline threshold planner](../L01-threshold-planner.html) recalculates the design examples. Print your chosen plan before viewing results. The example criteria need local evidence before use in T01.
- In the [illustrated laboratory guidebook](../output/pdf/Cooler-Wetter-or-Drying-Guidebook.pdf), pages 3–6 explain the three measurements. Pages 7–15 walk through the app. Pages 16–22 cover the L01 instrument checks. Pages 23–28 describe a proposed T01 pilot, review and independent dry-mass water measurement. Page 29 links to sources.
- Print pages 30–32 or save a separate copy of the fillable pilot records for each run. After completing a copy in a PDF form reader, reopen it to check the entries. These forms record working notes. Enter the reviewed values into the app separately.
- For the timing exercise on page 25, use **Open** to load [Clock-rehearsal.json](../guidebook/examples/Clock-rehearsal.json). Compare with the [clock and calculation table](../guidebook/examples/Clock-rehearsal.csv). The example is fictional. Check the real pace with inert loads before collecting observations.
- For a real session, bring a verified radiometric reader for your AX8 files. The tray tool accepts a reviewed numerical median. Keep the original images, reader settings and measurement log with your own records.

## Three things to try

1. **Find a useful comparison.** On first launch the two middle trays cross in **Split rankings**. Select **B–C**. Tray B is 1.3 °C cooler and 5 percentage points wetter. Tray C loses mass 25 g/m²/h faster. The cooler tray agrees with the water measurement in this example. The crossing makes the question testable.
2. **Remove the crossing.** Open the case selector beside **New study** and choose **Matching rankings**. Only the two middle end masses change. All six pairs now point to the same tray for water and loss. A temperature match is compatible with both explanations.
3. **Test sensitivity without editing your record.** Return to **Split rankings**. In **Pairs**, select **B–C**, then **Try different limits**. Enter 1.3 for temperature. The two water and loss directions remain clear. The temperature contrast becomes unresolved because the gap equals the limit. **Done** closes the preview and discards the temporary values.

[See the sensitivity check](screens/sensitivity.png) · [Visible tray view](screens/visible.png) · [Phone layout](screens/mobile.png) · [Example printed report](../examples/Split-practice-report.pdf)

All practice records and tolerances are fictional. The visible textures are Blender illustrations. Practice thermal colours use a generated pattern. For a study, a uniform relative colour encodes each tray's entered median. The scale adjusts to the current run. Two runs may use different colour ranges. Use the numbers and limits for comparisons.

## Your own laboratory record

- **New study** starts four empty slots A–D. Give them distinct IDs and keep the raw data separately. Start a new record for every run. Do not mix the laboratory layer measured in millimetres with a deeper field sample in centimetres.
- **Setup** records common depth, water basis, fixed UTC offset and four predeclared limits. Summarise the L01 AX8 repeatability, marked-area coverage, balance behaviour and resolution evidence. Confirm each only when justified. Editing evidence clears that confirmation. In a study, changes to limits, time offset, depth or basis also require a new resolution check. The program does not convert values when you change the water basis.
- **Measurements** uses two gross masses and the exposed area per tray. Enter times including dates, the reviewed surface median, independent water measurement, sample collection time and references to originals. Use a decimal point. If copying times from A, check all four against the source. Flag changes in tray contents including any destructive sampling before the final weighing. Spills, drainage and other disturbances hold affected pairs.
- **Pairs** shows all six comparisons, including exclusions. A held tray can still show the signed rate for diagnosis. Inspect the selected pair and state one decision for the next trial. Repeated appearances of the same tray do not provide independent replicates.
- **Export** downloads a JSON backup, tray CSV, pair CSV, or a blank two-page PDF. The report opens the browser print dialog. For a PDF, use A4 and disable browser headers and footers. **Open** restores the JSON backup and recalculates the outcomes. CSV files are for downstream analysis. Their UTC offsets include the UTC prefix. Text resembling a spreadsheet formula is prefixed with an apostrophe. Original strings are retained in JSON.

When opened as a local file, the app keeps one working study draft if your browser permits storage. On the web, keep a separate JSON backup before you close or reload the page. Practice edits are temporary. Switching to practice leaves the saved study available in the case selector. If the browser reports a storage issue or a changed draft in another tab, export a JSON backup before leaving. Keep backups for each run. Changing browsers, moving the page or clearing site data may make a draft unavailable. Treat measurements, filenames and exported notes as private.

## Scientific scope

The tool accepts **reviewed summaries**, without controlling hardware or decoding raw AX8 imagery. Its output concerns surface temperature at one instant and gross mass change over an interval. A lower temperature does not measure a cooling rate. The scale alone cannot isolate evaporation. A pair with opposing directions suggests a contrast for an independent repeat. None of the examples establishes causality, a field result, camera accuracy or approval to run an experiment.

See [the methods and worked calculation](calculations.md) for all timing checks, units and status definitions. Record any exploratory limit choices separately from the original plan.

## Move a study between editions

On the original computer, open the previous copy and export the study backup as JSON. In the new tool, select **Open**, choose the JSON, then check the study ID, tray masses, time offset and limits. Older version 1 backups are supported. Browser drafts and game scores stay with the original copy.
