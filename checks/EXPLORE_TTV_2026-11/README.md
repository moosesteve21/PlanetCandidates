# Transit times of five TOIs, re-measured from TESS light curves

**Report checked:** a TOI-wide transit-timing (TTV) screening shared with the BAA EXPLORE group on 2026-11-24.
Its timings came from the LcTools TOI timing library. It listed TOI-1287.01, 475.01, 6973.01, 2556.01 and 2892.01
as notable unpublished TTV signals.

**Checked 2026-11-24.** Every time here is measured directly from the TESS light curves, without the timing library.

## Method

[`ttv_remeasure.py`](ttv_remeasure.py) does the following:

- **Light curves:** one per sector, through lightkurve. It prefers SPOC 120 s, then TESS-SPOC, then QLP. It uses
  the PDCSAP or KSPSAP flux with the default quality mask, and times in BTJD.
- **Transit shape:** a symmetric trapezoid with the ExoFOP duration (T14) and an ingress of 15% of T14, the same
  for every transit. Only the mid-time, the depth and a local cubic baseline are fitted.
- **Search:** a matched-filter scan over the **whole orbit** around each predicted time, in 2-minute steps. This
  finds a transit wherever it is, not just near the prediction.
  - At each trial time, the data within ±(1.5 T14 + 2.4 h) are fitted with and without the transit.
  - The detection statistic is Δχ² = χ²(baseline only) − χ²(baseline + transit).
- **Per sector:** the Δχ² scans of every transit in a sector are summed for one common offset. This is close to
  what the timing library provides.
- **Errors:** the 1σ error is where Δχ² falls by 1 from its peak.
- **Visual check:** [`fold_check.py`](fold_check.py) folds groups of sectors at the ExoFOP ephemeris.

Ephemerides are from the ExoFOP TOI table, downloaded 2026-11-24. Files for each TOI:

| File | Contents |
|---|---|
| `TOI*_sectors.csv` | per-sector O−C against the ExoFOP prediction (`o_c_min`), its error, Δχ² at the best offset (`dchi2`) and within ±1 h of the prediction (`dchi2_pred`) |
| `TOI*_transits.csv` | the same for single transits |
| `TOI*_oc.png` | O−C plots |

## Results

O−C is per sector, relative to the ExoFOP prediction. "Residual" is the half peak-to-peak O−C after refitting a
straight-line ephemeris to the per-sector times. "Report" is the amplitude given in the screening.

**Sectors left out of the residuals (added 2026-12-24).** The whole-orbit scan takes the strongest dip, and in four
sectors that dip is far from the others: S48 (102 h late) and S85 (30 h early, weak: Δχ² 18) for TOI-1287.01, S78 for
TOI-6973.01 and S35 for TOI-2892.01. They were left out of the residuals below, which the first version of this page
did not say. With them, the half ranges would be 69, 141 and 85 h. The same correction gives ±9.9 h for TOI-1287.01,
where the first version had ±10–15 h.

| TOI | What the light curves show | Residual | Report |
|---|---|---|---|
| 1287.01 | On time (within ±1.3 h) in S15–58 (2019–22). In S75–85 (2024–25) there is no dip at the predicted time: Δχ² 0–5, against 60–250 per sector before. A dip of the same depth is 17 h late in S75, and moves steadily to 30 h late by S84 (about 0.5 h per orbit). | ±9.9 h | 10.4 h |
| 475.01 | On time in S5–6 and S32–33, then 32–36 h early in S87–108. | ±5.7 h | 6.1 h |
| 6973.01 | On time in S17–58, then 14–15 h early in S84–85. | ±4.7 h | 4.9 h |
| 2556.01 | Deep transits (Δχ² > 1,000 per sector). The ExoFOP period is about 0.020 d too long (P ≈ 7.9949 d), so the predicted times drift by days. After a linear refit the residuals are ±3.8 h, the largest in S34 (+5.1 h). | ±3.8 h | 4.4 h |
| 2892.01 | QLP S4–37 about +1 h, SPOC S61–67 about −3.5 h, SPOC S87–97 about +2 h, after a linear refit. Part of this may come from the two pipelines (QLP 30 min against SPOC 2 min). | ±2.9 h | 3.0 h |

![TOI-1287.01 folded at the ExoFOP ephemeris, by sector group](TOI1287_fold_check.png)

![TOI-475.01 folded at the ExoFOP ephemeris, by sector group](TOI475_fold_check.png)

## What this does and doesn't show

- **The shifts are real:** the amplitudes in the report are reproduced without the timing library, so the timing
  shifts are in the light curves. The 2024–25 sectors make them obvious.
- **They are not shown to be planetary.**
  - TOI-1287 has a crowded field, a 0.1″ binary host and a centroid that varies between sectors. The abrupt change
    after S58 and the steady drift since would also fit a dip whose source or period is not what the ephemeris
    assumes.
  - Sector 48 of TOI-1287 also has a strong extra dip 102 h from the prediction, which is not explained here.
  - TOI-475 and 6973 each rest on three groups of sectors, so a steady period change cannot be told apart from a
    TTV.
- **Not done here:** per-sector centroids or depth maps for the late sectors, odd/even checks per group, and the
  S48 dip.

---

## Extended report (25 November 2026): the observable deep targets

**Checked 2026-11-25.** The second version of the report adds the targets observable from the north (Dec > +5°)
and south (Dec < −5°) with transits at least 4 ppt deep (its Tables 2a and 3a). All 15 not checked above were
re-measured the same way, with ExoFOP ephemerides downloaded on 2026-11-25. Results are in [`extended/`](extended/).

**Keeping only the TOI's own transits** ([`ttv_robust.py`](ttv_robust.py)). The whole-orbit scan takes the strongest
dip in each window. In a multi-planet system, or where systematics are strong, a window that holds no transit of
this planet locks onto another dip, hundreds of hours from the prediction. So a transit is kept only if its depth
is 0.5-2 times the ExoFOP depth and it lies within 24 h of the prediction, wider than every published TTV here except
TOI-4504's. For TOI-4504 and TOI-2525.01 the 24 h limit is replaced by removing single outliers (see the note in the
table). Summary files in `extended/`: `robust_summary_maxoc24h.csv` (the 24 h limit; most rows below) and
`robust_summary.csv` (no 24 h limit; TOI-2525.01 and TOI-4504.01 only). A straight-line ephemeris is then refitted, and **A** is half the peak-to-peak range of the per-sector mean O−C.

| TOI | Status | A here | A in report | Notes |
|---|---|---|---|---|
| 216.01 | published | 7.6 h | 7.2 h | Smooth swing from −8 to +7 h across 25 sectors |
| 4504.01 | published | 53 h | 51.5 h | No 24 h limit; 12 sectors |
| 2525.01 | published | 8.4 h | 7.0 h | Most windows lock onto the deeper .02, so depth filter plus outlier removal, no 24 h limit; 24 transits |
| 2525.02 | published | 1.3 h | 73 min | |
| 2202.01 | published | 1.5 h | 99 min | |
| 4562.01 | published | 34 min | 42 min | 6 transits |
| 7510.02 | confirmed | 38 min | 86 min | Only 3 sectors left after removing the other planets' dips |
| 2361.01 | candidate | 2.1 h | 5.5 h | **Corrected 2026-12-30:** the period is P ≈ 8.733 d, not ExoFOP's 8.71546 d or the report's 8.842 d, but the transits do vary around it ([details](extended/TOI2361_period.md)). The first version said there was no clear TTV. A 2025 poster by Stefanov et al. ([doi](https://doi.org/10.13140/RG.2.2.32234.17608)) attributes the TTVs to a pair of warm giant planets; a paper has been submitted |
| 6293.01 | candidate | 22 min | 2.4 h | Only 3 sectors kept; both S85 transits sit 11 h late against ExoFOP's ephemeris, which a 3-sector refit absorbs, so not settled |
| 3850.01 | published | 53 min | 53 min | **Corrected 2026-12-31** (listed as a candidate before): two warm planets near a 2:1 resonance, TTVs of about 1 h over 513 d (Collins et al. 2026, [arXiv:2608.11328](https://arxiv.org/abs/2608.11328)) |
| 7125.01 | candidate | 1.1 h | 62 min | 4 transits, all QLP |
| 7026.01 | candidate | 38 min | 42 min | |
| 4053.01 | FP (NEB) | 37 min | 67 min | |
| 590.01 | EB | 11 min | 38 min | 3 sectors |

**In short:** the published amplitudes are reproduced, which supports both the screening and this check. Among the
unpublished targets, TOI-2361.01 has a wrong catalogue period, but its transit times also vary by about ±2 h around the right one
(corrected 2026-12-30; the first version called the "TTV" a period error). It had already been studied by Stefanov et al. (poster, 2025; see the [details](extended/TOI2361_period.md)). TOI-6293.01 needs more sectors.

**Single bad points (checked 2026-12-24).** One flagged QLP point can spoil a transit time, because the default quality
mask keeps it. The QLP sectors of TOI-475.01, 2892.01, 2202.01, 2525.01, 2525.02, 4504.01, 7026.01, 7125.01 and 7510.02 were timed
again without points more than 5σ from their neighbours: no amplitude changes by more than 6%. With only the points that
carry no quality flag at all (often a quarter to a third fewer), TOI-2525.02 goes from 1.25 to 1.74 h and the others
change by less than 9%.

One further unpublished candidate from the extended report is discussed only within the EXPLORE group and is not
listed here.
