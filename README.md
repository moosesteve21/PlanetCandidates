# PlanetCandidates

Discoveries from an independent search of TESS light curves, as submitted: transit
candidates posted for the community, and variable stars submitted to the AAVSO
International Variable Star Index (VSX). Each object has its own folder. Its README
records when and how it was found, its parameters, the vetting or analysis, and what
has been submitted where.

Only material that has been submitted, or is drafted for submission, is kept here.

[discovery_log.md](discovery_log.md) holds dated fingerprints (SHA-256 hashes) of candidates
found but not yet made public, so the date each was found can be checked later.

[Is it a planet?](guide/) is a write-up of lessons learned from signals that looked like
planets and weren't, with annotated examples from the search (a request for comments).

## Transit candidates

| Candidate | Found | Summary | Status |
|---|---|---|---|
| [TIC 147226218](TIC147226218/) (CD−43 9842) | 2026-10-13, batch b018 | P = 3.872 d, ~530 ppm, ~1.7 R⊕, K dwarf. **2026-11-21 (current pipeline): fails criterion A**: depth map not detected, NFPP 0.14, likely a nearby star; no longer a candidate on this star | [Posted to Planet Hunters TESS](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4155277) |
| [TIC 240488148](TIC240488148/) (TYC 3191-503-1) | 2026-10-12, batch b012 | P = 1.513 d, ~390 ppm, ~1.45 R⊕, K dwarf. **2026-11-21 (current pipeline): meets A, fails B** (NFPP 0.010); a second, weaker signal at 3.600 d also meets A, fails B | [Posted to Planet Hunters TESS](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4154549) |
| [TIC 302453503](TIC302453503/) (L 642-3) | 2026-10-12, batch b007 | P = 3.629 d, ~440 ppm, ~1.2 R⊕, M1.5 dwarf. **2026-11-21 (current pipeline): meets A and B** (depth map on target, TARS 3.1σ, FPP 0.054, NFPP 0.0005) | Posted to Planet Hunters TESS |

## Checks of community reports

Independent checks of candidates reported by others, with the figures linked from the replies.

| Star | Report | Result |
|---|---|---|
| [TIC 233236594](checks/TIC233236594/) | [PHT Talk, 2026-11-23](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4188077): three transits (S22, S74, S85), P ~282.48 d, ~5,500 ppm, TTVs? | P = 282.451 d is unique (every alias P/2–P/80 excluded at 25–30σ by other sectors); depths agree (5,137–5,316 ppm); the times miss a constant period by −4.1, +2.7 and −1.0 h, far beyond the timing errors |
| [TIC 143901397](checks/TIC143901397/) | [PHT Talk, 2026-11-17](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4183497): 2.929 d, 173 ppm, ~2 R⊕; is the 58″ neighbour TIC 143901368 the source? | The neighbour's own TGLC S8 light curve shows no dip (0.29 ± 0.55 %), excluding the 2.4 % eclipse it would need at 3.8σ; KESTREL's FFI depth map prefers the target but can't locate a 173 ppm dip firmly (Δχ² 7.5 against no dip, 5.7 against the neighbour; S7 is off the science pixels) |
| [TOI-1287, 475, 6973, 2556, 2892; extended: 15 more](checks/EXPLORE_TTV_2026-11/) | BAA EXPLORE email, 2026-11-24 (extended 2026-11-25): TOI-wide TTV screening from the LcTools timing library | Re-measured from the light curves: the reported shifts are real (TOI-1287 transits on time to 2022, then 17–30 h late in 2024–25; TOI-475 35 h early in S87–108); amplitudes reproduced, planetary cause not shown. Extended (15 deep targets): published amplitudes reproduced (TOI-216 7.6 h, TOI-4504 53 h); TOI-2361.01 has a wrong catalogue period (P ≈ 8.733 d fits), but its transit times also vary by about ±2 h (corrected 2026-12-30) |
| [TIC 437709086](checks/TIC437709086/) | [PHT Talk, 2026-11-20](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4186562): P 2.925 d, ~2,000 ppm, ~7 R⊕ (S83) | Blind search finds it (SDE 11.2, 8 transits); fit consistent with the star (0.2σ); depth map on target (Δχ² ≈ 17, one sector); FPP 0.059 ± 0.003, NFPP < 0.0001 |
| [TIC 88481081](checks/TIC88481081/) | [PHT Talk, 2026-11-19](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4185529): P ~1.730 d, ~0.45%, possible hot Jupiter (S108) | Eclipsing binary in the companion: odd/even depths differ by 6.5σ (true P 3.4608 d); depth map puts the dips on the co-moving neighbour TIC 88481083 (20.7″, Gaia RS CVn), Δχ² 1,507 over the target |
| [TIC 88408426](checks/TIC88408426/) | [PHT Talk, 2026-11-11](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4178908): single ~27.7 h, ~9,200 ppm transit (S108), F9/G0 dwarf, P ~1,616 d from the transit shape | Real and on target: own-aperture depth 8,540 ± 150 ppm, flat-bottomed; depth map Δχ² 643 against no dip and every neighbour; no second dip in S4, S31, S97, S105–S108, so P > 81 d, and 1,086–2,146 d is open |
| [TIC 382043650](checks/TIC382043650/) | [PHT Talk, 2026-11-07](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4174827): M dwarf with a wave and deep dips; uncatalogued W UMa binary? (posted as TIC 382045026) | Rotational variable: 6.08 d (5.85–6.29 d over 23 sectors), shape changes between sectors, frequent flares, no eclipses in the residuals; SIMBAD eruptive variable, M3; not in VSX |
| [TIC 32606889](checks/TIC32606889/) | [PHT Talk, 2026-11-07](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4174822): 4.687 d, ~12 ppt, Teff 6530 K; uncatalogued EB or hot Jupiter? | Eclipsing binary: Gaia DR3 SB1 orbit at the eclipse period (K 20.3 ± 0.9 km/s) gives a ~0.21 M☉ companion; secondary eclipse 572 ± 56 ppm at phase 0.445. Already CTOI 32606889.01 (2020, PC) and an S107 SPOC TCE |
| [KOI-5005.01 (KIC 3755522)](checks/KOI5005/) | [PHT Talk, 2026-10-30](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4167529): Kepler 252 d, ~200 ppm, four dips; Kepler false positive (centroid offset); signal on the 2.4″ companion? | Four dips 179–239 ppm, consistent (χ² 3.6, 3 dof), 10.9σ against random times; only 3 other windows in four years dip ≥ 150 ppm. Centroid shifts point away from B in all four events (A χ² 20.1, B 0.5): on B, ~680 ppm, ~2.2 R⊕ |
| [TIC 278708716](checks/TIC278708716/) | [PHT Talk, 2026-10-30](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4167303): 17.214 d, ~2.5 ppt, ~4 h, K dwarf; is the 22 Jun 2026 (S105) transit too shallow? | 2672 ± 112 ppm over five transits (S28, S68, S95); TARS 10.5σ against random phases; in S105 TESScut photometry the 22 Jun transit is 2.1–2.6 ppt, within about 2σ of the rest; depth map puts the dip on the target (the 55″ neighbour 502 worse in Δχ²) |
| [TIC 306990399 (TOI-5034)](checks/PHT4165442/) | [PHT Talk, 2026-10-28](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4165442): second signal, 4.705 d | Recovered blind (third signal; 4.70516 d, TARS 7.5σ, on-target centroid). The blind search also finds 13.375 d (SPOC TCE 2, unpromoted): TARS 8.8σ, on target by centroid and depth map |
| [TIC 149628034](checks/TIC149628034/) | [PHT Talk, 2026-10-28](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4165512): ~1.4 R⊕, 6.767 d, K7 dwarf, unpromoted TCE | 425 ± 27 ppm over ~125 transits; TARS 9.0σ against random phases; on target by the SPOC centroid (TIC 149628035 at 21.6″ excluded at 7.0σ) and the depth map (40 sectors); imaging for anything closer |
| [TIC 121389437](checks/TIC121389437/) | [PHT Talk, 2026-10-26](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4163707): V-shaped dips, ~11.9 d, CTOI | Recovered blind at 11.8979 d (9 transits, 2.2 ppt, odd/even and sector depths consistent, grazing fit); depth map can't separate the target from TIC 121389438 at 5.2": S34 favours the neighbour strongly, S61/S88/S99 the target |
| [TOI-2940, 2954, 3157, 3207](checks/PHT4163752/) | [PHT Talk, 2026-10-26](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4163752): four TOIs listed without radii (no TIC stellar radius) | All four recovered at the TOI periods; all show eclipsing-binary signs (secondaries on 2940 and 3157, V shapes, odd/even 4.2σ on 3207, SPOC depth changes; Gaia RUWE 51.6 / 1.0 / 17.9 / 4.7) |
| [TIC 50717149](checks/TIC50717149/) | [PHT Talk, 2026-10-26](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4162521): possible ~0.4 d single transit in S99, F dwarf | A 0.4 d box at the event gives 87 ± 108 ppm (a 5 R⊕ planet would make ~1,400-2,700 ppm); a blind KESTREL search of S7, 34, 61, 88, 99 found no periodic signal |
| [TIC 302492175](checks/TIC302492175/) | [PHT Talk, 2026-09-03](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4126968): S32 event, P 41.6538 d, HD 35956 | One ~150 ppm, ~5 h event that ends at a momentum dump on a saturated star; the period is not supported (S98 predicted time flat) |
| [TIC 92350382](checks/TIC92350382/) | [PHT Talk, 2026-10-21](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4160105): 2.90 d, 442 ppm and 7.37 d, 638 ppm, M0.5 dwarf | Both in the independent TARS light curves (3.0σ and 5.6σ against random phases); depth map puts signal 1 on the target; the S1 single dip is a background artefact |
| [TIC 348760393](checks/TIC348760393/) | [PHT Talk, 2026-10-23](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4161335): 12.389 d, ~865–1240 ppm (~1.7 R⊕), M dwarf | Top peak of our search (SDE 17.8); in TARS at 5.3σ against random phases, and in TASOC, ELEANOR-LITE and TGLC; depth map puts it on the target (Δχ² ≥ 57 against catalogued neighbours to T 17.7); 14″ G≈19.7 neighbour untested (NFPP 0.0023, RUWE 1.25): needs imaging |
| [TIC 100796276](checks/TIC100796276/) | [PHT Talk, 2026-10-19](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4158970): 18.15 d, ~3.6 ppt, M dwarf | Independently recovered by KESTREL (single-star run): 18.15207 d, SNR 18, clean (replied on Talk 2026-10-20) |
| [TIC 254296688](checks/TIC254296688/) | [PHT Talk, 2026-10-19](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4159237): 0.64 d, ~90 ppm on an F2V star | Fold is a sinusoid, not a box; periodogram shows gamma Doradus frequency groups: pulsation (checked and replied on Talk 2026-10-20) |
| [TIC 277713012](checks/TIC277713012/) | [PHT Talk, 2026-10-19](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4158825): single ~5.5 h event (S89), possible event (S8) | S89 dip tracks a scattered-light rise in the SAP background; QLP and TARS flat; S8 is post-restart settling (checked and replied on Talk 2026-10-19; accepted by the reporter as a false positive, closed) |
| [TIC 259477022](checks/TIC259477022/) | [PHT Talk, 2026-10-17](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess/talk/2110/4157680): two ~2300 ppm, ~8 h events (S3, S5), P 60.8 or 30.4 d | Dips in SPOC 2-min PDCSAP only; SAP and TESS-SPOC FFI flat: most likely PDC artefacts (checked and replied on Talk 2026-10-18; accepted by the reporter, closed) |

## Variable stars (VSX)

Folders under [vsx/](vsx/) hold the submitted form data, the plots and light curve
uploaded to VSX, and a PDF of the full report.

| Star | Found | Summary | Status |
|---|---|---|---|
| [TIC 434331752](vsx/TIC434331752/) (ATO J093.6734+17.5725) | 2026-10-10 | Spotted star, P = 1.38477 d, V 13.53–13.57; second period 2.28 d in TESS | Submitted 2026-10-11; under VSX review |
| [TIC 348773952](vsx/TIC348773952/) (BD-13 1046) | 2026-10 | Eclipsing binary (EA), P = 5.078277 d, 10.47 V (0.151) TESS; Gaia DR3 spectroscopic binary | Draft saved 2026-10-14; waits for the previous submission |

**Research note (draft):** [eb-note/](eb-note/) has the material for a planned RNAAS note: 4 new eclipsing
binaries, eclipses in an unresolved system, 6 eclipsing binaries whose VSX entries lack the period or type, and
TESS rotation periods for 27 variables already in VSX, with folds, periodograms and depth maps for each star.
