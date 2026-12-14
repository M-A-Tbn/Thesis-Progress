# Figure index — December CAMB2 follow-up

### [Figure 01 — Differences across the density grid](figures/01_native_vs_high_precision.png)

Each square is one density pair. The colour shows the largest absolute difference over the sampled $k$ and $z$. From left to right, the panels show the original, tighter and tightest tested settings. Recombination is matched in the middle and right panels. All three use the same logarithmic colour scale. A white box marks a density pair with at least one gap above 1%; only the original settings have any such cases.

### [Figure 02 — The largest remaining gap](figures/02_largest_remaining_gap.png)

Both panels use the tightest tested settings. The upper panel shows the two linear spectra at $z=0$. The lower panel shows the signed gap at all four redshifts; positive means CAMB2 predicts more power. The dot marks the largest absolute gap, even though its signed value is negative. The 1% threshold is outside the zoomed vertical range.

### [Figure 03 — Numerical stability within each solver](figures/03_stability_within_each_solver.png)

These are not gaps between versions. Each panel shows how much that solver moves between the tighter and tightest tested settings. White boxes mark density pairs that miss the separate 0.02% stability criterion.

### [Figure 04 — Earlier two-value test](figures/04_single_setting_controls.png)

Panel (a) starts at the tighter settings and changes one setting to its value in the tightest tested run. Panel (b) reverses the test. Each row shows the exact starting and changed values, such as `k_per_logint` going from 150 to 100. The horizontal axis shows how much the peak gap changed, in percentage points, relative to the starting gap in that panel. A negative change means a smaller gap. The right-hand columns give the resulting peak gap and the change numerically, including effects too small to see on the common axis.

### [Figure 05 — Which solver moved at the peak for the tighter settings?](figures/05_hierarchy_residuals.png)

Both panels show $z=0.5$. The vertical dotted line marks the $k$ of the peak for the tighter settings. In the upper panel, raising only `lAccuracyBoost` produces almost the same curve as the tightest tested settings. The lower panel shows each solver relative to its own tighter run: CAMB 1.3.4 moves more at the marked scale.

## Precision sweeps

Each sweep changes the named input in both versions and keeps the other settings fixed within each panel. At each marker, the plotted value is the largest absolute CAMB–CAMB2 difference on the common $k,z$ grid, with the percentage taken relative to the mean of the two spectra. Lines connect sampled settings; they do not represent extra calculations. Figure 07 uses the same vertical scale in both panels. The other figures zoom each panel separately so that small changes are visible; read the axis values when comparing them. The [data appendix](Data%20appendix.md#one-setting-sweeps) records the $k$ and $z$ of each peak.

### [Figure 06 — `AccuracyBoost` sweep](figures/06_accuracy_boost_sweep.png)

Varies the overall precision multiplier from 1 to 4. The value of `lAccuracyBoost` does not change along either curve.

### [Figure 07 — `lAccuracyBoost` sweep](figures/07_l_accuracy_boost_sweep.png)

Varies the angular-hierarchy multiplier from 1 to 4, with closer spacing around the earlier comparison from 2 to 3. `AccuracyBoost` stays fixed at 3 for the tighter background and 4 for the tightest tested background.

### [Figure 08 — `k_per_logint` sweep](figures/08_k_per_logint_sweep.png)

Varies the density setting for the solver's internal wavenumber grid. `0` tells CAMB to choose the sampling automatically; it is plotted as a separate point because it does not mean zero samples. The output grid used to compare the spectra stays fixed.

### [Figure 09 — `kmax` sweep](figures/09_kmax_sweep.png)

Varies the upper wavenumber requested for CAMB's matter transfer calculation, from 2 to 5 $\mathrm{Mpc}^{-1}$. These are solver inputs. The gap is still measured over $0.02<k<0.3\,\mathrm{Mpc}^{-1}$.

### [Figure 10 — What changed in each spectrum?](figures/10_power_response.png)

Each panel raises one setting from the tighter run. At $z=0.5$, the curves show each version’s percentage change relative to its own starting spectrum. The dotted line marks the scale where the two versions initially disagreed most. Read the vertical scale separately in each panel.

### [Figure 11 — How much can one setting move each spectrum?](figures/11_response_by_setting.png)

Each marker is the largest absolute change from that version’s starting spectrum across 308 wavenumbers and four redshifts. The left column starts at the tighter settings and the right at the tightest tested settings. A zero at the dotted line means that the run was compared with itself. [Numerical values](Data%20appendix.md#changes-within-each-version).

### [Figure 12 — Time to generate a CAMB2 spectrum](figures/12_training_cost.png)

Each marker is one cosmology and the number beside each group is the median time. The short calculation and the full 400-mode CBL calculation are shown separately on the same logarithmic scale. A failed integration produced no spectrum. The last row shows a separate test that relaxed only `IntTolBoost`. [Individual timings and settings](Data%20appendix.md#training-spectrum-timings).

The original [November plot appendix](../Plot%20appendix.md) remains available for full-spectrum plots at the original settings. Its comparisons retain the November percentage definition.

[Short report](../../../meetings/2026-12-14.md) · [Detailed report](Report.md) · [Data appendix](Data%20appendix.md)
