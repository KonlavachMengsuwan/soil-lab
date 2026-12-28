# How the four-tray comparison works

The question is whether the cooler surface belongs to the tray containing more water or to the tray losing mass faster. A single thermal median describes the surface at one instant. It cannot measure a cooling rate. The mass balance measures a change over an interval. Keep these observations separate.

This T01 worksheet is a proposed laboratory diagnostic. It does not authorise a trial or establish AX8 performance. The four trays yield six **dependent** pairs. Each tray appears in three pairs. A second pair that reuses a tray is not an independent experiment.

## Before interpreting a run

Record the plan and the smallest differences you can resolve before looking at outcomes. Attach a traceable source to each tray. The four evidence fields and their separate review confirmations cover these checks.

| Check | Evidence to record |
| --- | --- |
| AX8 repeatability | The L01 fixed and repositioned medians, their spread, the camera route and any drift across the sequence. |
| Marked area | The physical corner marks and mask, valid coverage, registration shifts and changes after moving the camera. |
| Balance behaviour | Repeated measurements of check objects spanning the tray load, display step, zero return, drift and holding time. |
| Resolution | The basis for the temperature, water and loss-rate limits and the allowed timing differences. Consider measurement variability, timing, area and water sampling as well as readout precision. |

The app checks for recorded evidence and explicit confirmation. A researcher must still judge its quality. Retain the original L01 records. The timing and difference limits in practice are fictional. Editing a limit in response to an observed result is a sensitivity exercise.

## Measurements and units

- **Depth** is the lower boundary of the sampled layer in millimetres, measured down from the surface. The example uses 0–5 mm. Record centimetres and millimetres carefully. A 5 cm layer is ten times as deep as a 5 mm layer.
- **Water** comes from an independent measurement. Enter a percentage of dry soil mass or a percentage by volume. Choose one basis for all four trays. A value of 0.18 means 0.18%. Water can exceed 100% of dry mass. Volumetric water must remain between 0 and 100%. The tool makes no conversions between bases.
- **Temperature** is a reviewed median in °C over the marked surface. Use comparable exposure, timing and masks. Check for changes in shade, airflow, illumination or surface condition.
- **Mass** is the gross weight in grams of the same assembly at both ends of the interval. Use the exposed soil area in cm². Weigh before destructive sampling whenever possible. A sample taken before the final weighing must not change the weighed mass. Flag any removal, addition, spill, drainage or unexplained disturbance.
- **Time** uses one fixed UTC offset throughout. Record sample collection time separately from laboratory processing time. Use local dates and times, including the date after crossing midnight. Do not mix offsets across a clock change.

### Normalising a mass change

1. Subtract the end mass from the start mass in grams.
2. Divide exposed area by 10,000 to convert cm² to m².
3. Divide elapsed seconds by 3,600 to get hours.
4. Divide the change in grams by both the area in m² and the elapsed hours. This gives g/m²/h.

A zero change is valid. Negative loss records a gain and blocks affected comparisons. A flagged mass can still yield a signed rate for diagnosis. Exclude it from scientific comparisons. The calculation does not identify which process caused a change in mass.

### Timing rules

Each end must follow its start. The thermal capture must fall within that tray's weighing interval, including the endpoints. The distance in time from water sampling to the end of weighing must be within the declared time limit on either side. An invasive sample that changes the mass before the final weighing still invalidates the interval. Handling requires a separate check.

Compare start with start, end with end, thermal time with thermal time, and water sample with water sample for each pair. A gap **equal to** the time limit is acceptable. One larger gap blocks that pair. The software cannot establish whether the two surfaces experienced equivalent conditions.

## How to read each pair

A clear direction requires an absolute gap **strictly greater than** its corresponding difference limit. At or below that limit, including exact equality, the direction remains unresolved. A zero limit requests strict ordering. A blank limit leaves comparisons pending. Decimal values and rate fractions are compared before any display rounding.

The cooler tray has the lower temperature. The wetter tray has the greater water percentage. The faster loss belongs to the tray with the greater area- and time-normalised mass loss. A clear direction for one quantity does not imply a clear direction for the others.

| Status in the exported comparison | Decision rule |
| --- | --- |
| `blocked` | Study evidence, review, settings, tray data or timing failed a required check. All three pair selections are blank. Inspect the associated issue columns. |
| `unclear` | Water or loss has no resolved direction, or their directions oppose and the temperature gap is unresolved. Other resolved directions stay visible. |
| `aligned` | Water and loss both favour the same tray. This status is possible even if temperature ties or favours the opposite tray. It says nothing about which explanation is better. |
| `water` | The wetter tray loses mass more slowly. It is also cooler. |
| `loss` | The tray losing mass faster contains less water. It is also cooler. |

All six pairs remain in the output, including blocked ones. When any pair is blocked, the next step prioritises checking records and timing. An opposing pair where temperature also resolves motivates an independent repeat. Differing ranks are a way to **separate predictions**, never proof of a physical cause.

## Reproduce the fictional examples

Both examples use 400 cm² of exposed soil and 30 minutes per tray. Each starts at 850.00 g. The illustrative minimum gaps are 0.3 °C, 1 percentage point and 5 g/m²/h. The timing limit is 3 minutes.

| Tray | °C | Water (% dry mass) | DEMO-01 end (g) | DEMO-01 loss (g/m²/h) | DEMO-02 end (g) | DEMO-02 loss (g/m²/h) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 19.2 | 24 | 848.20 | 90 | 848.20 | 90 |
| B | 20.8 | 19 | 848.60 | 70 | 849.10 | 45 |
| C | 22.1 | 14 | 849.10 | 45 | 848.60 | 70 |
| D | 23.7 | 9 | 849.50 | 25 | 849.50 | 25 |

**DEMO-01.** All six water and loss directions agree. Temperatures cannot separate those two explanations.

**DEMO-02.** The end masses of B and C are exchanged. B loses 0.90 g over 0.04 m² and 0.5 h, or 45 g/m²/h. C loses 70 g/m²/h. B is 1.3 °C cooler and 5 percentage points wetter than C. This single opposing pair follows water. The other five pairs remain aligned. As a sensitivity exercise, set the temperature gap to exactly 1.3 °C. B and C now have an unresolved temperature direction. Restore the demonstration before trying another change.

## Verification and limits

Use the [split](../examples/split.json) and [matching](../examples/aligned.json) examples to reproduce these values offline. In **Pairs**, select the B–C comparison and inspect the three directions before and after the change.

The calculation accepts decimal strings with a point and optional scientific notation. It rejects nonnumeric input, nonfinite values, numbers beyond the range of the displayed numeric type, strings longer than 128 characters and exponents outside ±324. Dates use `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`. UTC offsets range from −14:00 to +14:00. Enter +00:00 for UTC. The value −00:00 represents an unknown offset.

The chosen laboratory comparison rules, teaching values and examples are proposals for review. The study record is where the researcher documents an independent next decision.
