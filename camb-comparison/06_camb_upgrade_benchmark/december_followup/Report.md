# CAMB and CAMB2: where the spectra differ and why tighter settings matter

In the [November benchmark](../Report.md) we found the largest linear matter-power differences at the lowest tested $\Omega_{\mathrm{cdm}}$ when both solvers used the original settings. This December follow-up asks whether those gaps survive at higher precision, then tests which of the four numerical changes matters at the point with the largest gap. We also ran a timing test to measure the cost benefit of using higher accuracy settings.

## What the three settings mean

**Original settings** are the saved November settings. **Tighter settings** are a mid-level increase in numerical precision. **Tightest tested settings** are the most demanding configuration tested on the full grid, not an exact solution and not the maximum possible settings that can be aplied to the solvers.

| Setting | Original settings | Tighter settings | Tightest tested settings |
|:---|:---|:---|:---|
| `AccuracyBoost` (overall precision) | 1 | 3 | 4 |
| `lAccuracyBoost` (angular terms in the perturbation equations) | 1 | 2 | 3 |
| `IntTolBoost` (integration tolerance) | 1 | 2 | 2 |
| `k_per_logint` (internal $k$ points per logarithmic interval) | 0 (automatic spacing) | 100 | 150 |
| `kmax` for matter transfer ($\mathrm{Mpc}^{-1}$) | 2 | 4 | 5 |
| `DoLateRadTruncation` (late-time radiation approximation) | On | Off | Off |
| `lSampleBoost` (CMB multipole sampling) | 1 | 1 | 1 |
| `Transfer.high_precision` (matter-transfer precision) | On | On | On |
| Recombination calibration | Each version's default | Planck-era RECFAST in both | Planck-era RECFAST in both |

The three profiles use the same cosmologies, the same four redshifts, and the same 308 output $k$ points in $0.02<k<0.3\,\mathrm{Mpc}^{-1}$. The table's $k_{\max}$ and sampling density apply to the solver's internal calculation, not to the grid used to compare the spectra.

## What the paper tells us to check

[Sections VIII–IX of the CAMB2 paper](https://arxiv.org/html/2607.14854#S8) describe the effect of internal $k$ sampling and check numerical accuracy by comparing ordinary CAMB2 calculations with tighter runs. [Section V.B](https://arxiv.org/html/2607.14854#S5.SS2) describes the new recombination calibration. Matching the older calibration in the [November check](../Report.md#does-the-change-in-recombination-explain-the-gap) barely changed the largest gap, so that change alone did not explain it.

The CAMB2 paper directly compares CAMB 2.0.0 with CAMB 1.6.6 for lensed CMB calculations. [Section IX, Figure 3](https://arxiv.org/pdf/2607.14854#page=15) compares the numerical accuracy of both versions against the same high-precision reference, while [Section XI, Table I](https://arxiv.org/pdf/2607.14854#page=17) compares their computational performance. However, the paper does not provide an equivalent systematic comparison of the linear matter power spectrum across the cosmological parameter range relevant to CBL’s emulator. The present analysis investigates this question directly.

## What was compared

CAMB 1.3.4 and CAMB 2.0.5 were run through CAMB's own Python interface. CAMB 1.6.6 is retained in the earlier timing comparison below; the two new tests concern 1.3.4 and 2.0.5.

The grid pairs seven values of $\Omega_b$ from 0.030 to 0.060 with seven values of $\Omega_{\mathrm{cdm}}$ from 0.070 to 0.700. All 49 cosmologies were flat $\Lambda$CDM models without massive neutrinos. The four redshifts, $z=0,\,0.5,\,1,\,2$, and the 308 comparison $k$ points give 60,368 comparison points per settings profile.

The signed difference was calculated as $100(P_{\rm CAMB2}-P_{\rm CAMB\,1})/[(P_{\rm CAMB2}+P_{\rm CAMB\,1})/2]$. A positive value means CAMB2 predicts more power. The 1% test uses its absolute value.

At the original settings, CAMB 1.3.4 uses its legacy RECFAST calibration and CAMB2 uses the CosmoRec-calibrated RECFAST fit. The [appendix](Data%20appendix.md#numerical-settings) records how CAMB2 was switched to the Planck-era calibration for the two higher-precision runs.

## Where the biggest gaps were and what remained

At the original settings, **348 sampled points** exceeded 1%, all in seven cosmologies at the lowest tested $\Omega_{\mathrm{cdm}}=0.070$. Their peaks fell near $k=0.0303$–$0.0328\,\mathrm{Mpc}^{-1}$. At both the tighter and the tightest tested settings, **no sampled point exceeded 1%**.

For each of the 196 cosmology and redshift pairs, the largest absolute difference over the 308 wavenumbers was checked against 1%. No pair met the condition for a follow-up plot at higher precision. The figure below therefore shows the largest remaining gap at the three different precision settings.

![Largest absolute gaps on the same density grid at the original, tighter and tightest tested settings](figures/01_native_vs_high_precision.png)

The same cosmology had the largest gap throughout: $\Omega_b=0.060$ and $\Omega_{\mathrm{cdm}}=0.070$. At the original settings it reached **1.5321%** at $k=0.03283\,\mathrm{Mpc}^{-1}$ and $z=1$. At the tightest tested settings the largest remaining gap was **0.0676%** at $k=0.09280\,\mathrm{Mpc}^{-1}$ and $z=0$. These maxima do not track the same point in the spectrum. The four redshift curves nearly overlap in the [plot of the largest remaining gap](figures/02_largest_remaining_gap.png), (figure below) so the change in the redshift of the maximum does not imply that there is a strong redshift dependence.

![The two spectra at z = 0 and the signed percentage difference at all four redshifts for the largest remaining gap](figures/02_largest_remaining_gap.png)

At the tightest tested settings, the lowest $\Omega_{\mathrm{cdm}}$ column still had the seven largest per-cosmology maxima: 0.0633–0.0676%, compared with a maximum of about 0.0243% in the rest of the grid.

## Which setting reduced the gap between the two higher-precision runs?

At the largest-gap cosmology, each setting was raised on its own starting from the tighter settings, then, as a reverse test, lowered on its own starting from the tightest tested settings. Only `lAccuracyBoost` made a large difference. Raising it from 2 to 3 reduced the maximum from **0.19366% to 0.06760%**, almost the same as changing all four settings (**0.06763%**). Lowering only `lAccuracyBoost` from the tightest tested settings brought the maximum back to **0.19355%**. The other three settings each moved the maximum by less than 0.0001 percentage points in these tests.

The two-value test is shown in [Figure 04](figures/04_single_setting_controls.png). The sweeps below test whether the same conclusion holds when intermediate values are used and when each setting is moved beyond the values in that test.

At the peak for the tighter settings ($k=0.05569\,\mathrm{Mpc}^{-1}$, $z=0.5$), raising only `lAccuracyBoost` lowered $P(k)$ by **0.14337% in CAMB 1.3.4** and **0.01672% in CAMB2**, relative to each solver's own spectrum at those settings. CAMB 1.3.4 started with the higher prediction and moved more, bringing the two spectra closer. [Figure 05 shows both changes at the same scale](figures/05_hierarchy_residuals.png).

[`lAccuracyBoost`](https://camb.readthedocs.io/en/latest/model.html#camb.model.CAMBparams.set_accuracy) controls how many angular terms are kept when evolving radiation perturbations. Our test only identifies the main setting behind the drop between the two higher-precision runs at this cosmology. It does not separate the contributions of different radiation species or explain the gap at the original settings.

### Sweeping one setting at a time

The same cosmology ($\Omega_b=0.060$, $\Omega_{\rm cdm}=0.070$) was used for all four sweeps. Within each curve, the named setting was set to the same value in CAMB 1.3.4 and CAMB 2.0.5. All other settings were left at the values of the tighter or tightest tested full-grid profile and Recombination stayed matched.

At each setting value, the absolute value of percentage difference was evaluated at each point on the common $k,z$ grid ($308\times4$ samples). The largest value is plotted, even if it occurs at a different $k$ or $z$ than the maximum for the preceding setting value. The [data appendix](Data%20appendix.md#one-setting-sweeps) records the position of each peak.

| Setting | Values tested | Figure |
|:---|:---|:---|
| `AccuracyBoost` | 1 to 4, every 0.5 | [Figure 06](figures/06_accuracy_boost_sweep.png) |
| `lAccuracyBoost` | 1, 1.5, 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 4 | [Figure 07](figures/07_l_accuracy_boost_sweep.png) |
| `k_per_logint` | Automatic (0), then 25 to 200, every 25 | [Figure 08](figures/08_k_per_logint_sweep.png) |
| `kmax` | 2 to 5 $\mathrm{Mpc}^{-1}$, every 0.5 $\mathrm{Mpc}^{-1}$ | [Figure 09](figures/09_kmax_sweep.png) |

![Peak absolute difference between CAMB 1.3.4 and CAMB 2.0.5 as lAccuracyBoost varies](figures/07_l_accuracy_boost_sweep.png)

`lAccuracyBoost` had the largest effect in both backgrounds. The gap fell from about **0.562% at 1** to **0.034% at 4**, the smallest gap measured in either sweep. The decrease was not steady: the gap was about **0.059% at 2.75** but rose to about **0.068% at 3**. The peak also moved from $k=0.07063$ to $0.09280\,\mathrm{Mpc}^{-1}$ between those two settings. In contrast, the largest change from varying `AccuracyBoost`, `k_per_logint`, or `kmax` over its full sweep was less than **0.0005 percentage points** within either background.


## How much did each version change its own prediction?

A smaller gap can mean that one spectrum moved or that both did. To distinguish these cases, each version was compared with its own tighter run at the same $k$ and $z$. The table shows $100(P_{\rm changed}/P_{\rm tighter}-1)$ at the point where the two tighter runs disagreed most: $k=0.05569\,\mathrm{Mpc}^{-1}$, $z=0.5$, for $\Omega_b=0.060$ and $\Omega_{\mathrm{cdm}}=0.070$. Each row starts again from the tighter settings.

| Only change made | CAMB 1.3.4 | CAMB 2.0.5 |
|:---|---:|---:|
| `AccuracyBoost`: 3 → 4 | −0.000112% | −0.000091% |
| `lAccuracyBoost`: 2 → 3 | −0.143369% | −0.016715% |
| `k_per_logint`: 100 → 150 | +0.000021% | +0.000010% |
| `kmax`: 4 → 5 $\mathrm{Mpc}^{-1}$ | −0.000002% | 0.000000% |

Before the change, CAMB 1.3.4 predicted more power here than CAMB2. Raising `lAccuracyBoost` lowered both predictions, but it lowered the larger one much more. That is why the two curves came closer together.

![Signed change in each version's spectrum at z = 0.5 when one setting is raised](figures/10_power_response.png)

The table describes one point. For example, increasing `k_per_logint` from 100 to 150 barely changed CAMB2 there, but raised its prediction by **0.0402%** near $k=0.03007\,\mathrm{Mpc}^{-1}$ at the same redshift. [Figure 11](figures/11_response_by_setting.png) shows the largest change anywhere in the comparison range for every value tested. These changes measure sensitivity to a setting, not the error relative to an exact solution.

## How much longer would CAMB2 take to generate training spectra?

The comparison above focuses on $0.02<k<0.3\,\mathrm{Mpc}^{-1}$. A training spectrum for CBL’s current emulator must cover a much wider range. Its `Pk_def/modes` file contains 400 wavenumbers from $0.00015$ to $75\,\mathrm{Mpc}^{-1}$ at $z=0$. The timing test therefore asked CAMB2 for the full spectrum, not just the scales where the two versions were compared.

Three flat cosmologies were timed: the flat $\Lambda$CDM [baseline](Data%20appendix.md#training-spectrum-timings), the density pair with the largest gap, and the opposite corner of the grid. The same Planck-era RECFAST calibration was used throughout. Within each panel, the transfer limit `kmax` was fixed so that all runs covered the same output points.

![Time per CAMB2 spectrum at z = 0 for the shorter range and the full CBL range](figures/12_training_cost.png)

On the shorter grid, the tightest settings took **4.71 s** per spectrum compared with **0.0286 s** at original precision. On the full grid, all three attempts at the tightest settings stopped before returning a spectrum. The integrator reported that it could not meet its error tolerance. This is why the short-range slowdown of about 165 times cannot be used to estimate the time needed for the full calculation.

CAMB follows the growth of perturbations one time step at a time. If the estimated error of a step is too large, it tries a smaller step. In the full-range runs, CAMB stopped because it could not meet the error tolerance even at the smallest step it was allowed to take. At `AccuracyBoost = 4`, raising `IntTolBoost` from 1 to 2 makes the [allowed error for the integration step](https://github.com/cmbant/CAMB/blob/2.0.5/fortran/cmbmain.f90#L1063-L1083) about 55 times smaller. That factor describes how strictly CAMB checks its steps, not how accurate the final spectrum is.

The failure was reproduced for the baseline cosmology. At `IntTolBoost = 2`, the run completed when CAMB calculated transfers up to `kmax = 40`, but failed at `kmax = 76` even though the same output points below or at $1\,\mathrm{Mpc}^{-1}$ were requested. So the failure came from calculating the transfer functions over the wider range, before the final spectrum was interpolated. The exact wavenumber and the reason the step error stayed too large were not identified.

Lowering only `IntTolBoost` to 1 allowed all three full-range runs to finish. A separate check with `IntTolBoost = 1.5` also finished for all three cosmologies. Across all 400 CBL wavenumbers, the largest change in $P(k)$ compared with `IntTolBoost = 1` was **0.000046%**. The two settings therefore gave nearly identical spectra in these three tests. That does not establish their accuracy across the full training set.

In a separate timing test, both tolerances were run back to back for each cosmology, with all other settings unchanged. The runs at `IntTolBoost = 1.5` took **6–14% longer**, with a median increase of **8%** across the three pairs. The median time per spectrum was **27.75 s** at `1` and **31.52 s** at `1.5`. The table retains the earlier measurement at `1` and adds the new measurement at `1.5`.

| Precision on the full CBL range | Median per spectrum | Time relative to original precision | Estimate for 80,000 spectra |
|:---|---:|---:|---:|
| Original precision | 0.164 s | 1× | 3.65 hours |
| Tighter | 17.13 s | 104× | 15.9 days |
| Tightest tested on the density grid | No spectrum returned | — | — |
| Tightest with `IntTolBoost = 1` | 28.20 s | 172× | 26.1 days |
| Tightest with `IntTolBoost = 1.5` (follow-up) | 31.52 s | 192× | 29.2 days |

The sample size comes from  thesis, Section 4.2.1, *Data set creation*. The estimate assumes one spectrum after another on this machine, using the median of just three cosmologies. A cluster running many cosmologies in parallel would have a different elapsed time. The [individual measurements](Data%20appendix.md#training-spectrum-timings) cover spectrum generation only.

[Short report](../../../meetings/2026-12-14.md) · [Data appendix](Data%20appendix.md) · [Figure index](Figure%20index.md)
