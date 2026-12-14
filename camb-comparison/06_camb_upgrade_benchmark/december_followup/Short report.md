# CAMB and CAMB2: where they differ and what happens at higher precision

**This is a follow-up to the [November benchmark](../Report.md)**

I compared the linear matter power spectrum, $P(k)$, from CAMB 1.3.4 (from CBL) and CAMB 2.0.5. I wanted to know where the largest differences occur, whether they survive at higher precision, and which numerical setting matters most at the worst point.  
I focused on the version bundled with CBL because that is the solver we are considering replacing. The [November benchmark](../Report.md) also includes CAMB 1.6.6.

**Neither higher-precision run showed a difference above 1%.** I checked 49 flat $\Lambda$CDM cosmologies at four redshifts, without massive neutrinos. The largest absolute difference was **0.1937%** at the tighter settings and **0.0676%** at the tightest settings tested on the full grid.

## What the three settings mean

**Original settings** use CAMB’s default precision for this calculation. I increased the numerical precision in two stages: **Tighter settings** and **Tightest tested settings**. The last column describes the most demanding run on the full grid. It does not represent an exact solution or a limit on CAMB’s settings.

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

I paired seven values of $\Omega_b$ from 0.030 to 0.060 with seven values of $\Omega_{\mathrm{cdm}}$ from 0.070 to 0.700. For each pair, I compared the spectra at $z=0,\,0.5,\,1,\,2$ and at 308 common points in $0.02<k<0.3\,\mathrm{Mpc}^{-1}$. That gives **60,368 comparisons per profile**. The internal $k$ sampling changed, but the output grid stayed the same.

At each point, I divided the absolute difference between the two predictions by their average and expressed it as a percentage. I flagged a cosmology and redshift if the gap exceeded 1% at any sampled $k$.

## Where the gaps were, and what remained

At the original settings, **7 of 49 cosmologies** had a gap above 1%. All seven had the lowest tested $\Omega_{\mathrm{cdm}}=0.070$, and their largest gaps were near $k=0.03\,\mathrm{Mpc}^{-1}$. With both solvers at higher precision and the recombination calibration matched, **none crossed 1%** on the same grid at $z=0,\,0.5,\,1,\,2$.

The same density pair had the largest gap in both comparisons: $\Omega_b=0.060$ and $\Omega_{\mathrm{cdm}}=0.070$. Its largest gap went from **1.5321%** at the original settings to **0.0676%** at the tightest tested settings. The largest remaining gap was at a different scale, $k=0.09280\,\mathrm{Mpc}^{-1}$. These are peak differences, not shifts of that size across the whole spectrum.

![Largest gap in each density pair at the original, tighter and tightest tested settings](figures/01_native_vs_high_precision.png)

Since no higher-precision case crossed 1%, I plotted the largest remaining gap at the tightest tested settings instead. The upper panel compares both spectra at $z=0$. The lower panel shows the signed percentage difference at all four redshifts. The negative peak means CAMB2 predicts slightly less power there.

![Both spectra and their signed percentage difference versus k at the largest remaining gap](figures/02_largest_remaining_gap.png)

## Which setting explained the drop between the two higher-precision runs?

At the largest-gap cosmology, I changed each of the four settings separately. Starting with the tighter settings, raising only `lAccuracyBoost` from 2 to 3 reduced the peak gap from **0.19366%** to **0.06760%**, almost the same as the **0.06763%** at the tightest tested settings. Starting from the tightest tested settings and lowering just that one value brought the larger gap back. The other three individual changes had little effect. This explains the drop between the two higher-precision runs at that cosmology, not the 1.5% peak at the original settings.

I then tested a range of values for each setting. In the plot below, both versions use the same `lAccuracyBoost` value, and the other settings are held fixed along each curve. Each marker is the largest absolute difference over the four redshifts and 308 wavenumbers, measured as a percentage of the average of the two spectra.

![Peak absolute difference between CAMB 1.3.4 and CAMB 2.0.5 as lAccuracyBoost varies](figures/07_l_accuracy_boost_sweep.png)

On both backgrounds, the peak gap fell from about **0.562% at `lAccuracyBoost = 1`** to **0.034% at 4**. It did not fall at every step: the gap was smaller at 2.75 than at 3. In the [other three sweeps](Figure%20index.md#precision-sweeps), changing each setting moved the peak gap by less than **0.0005 percentage points** within either background. This tells us which input matters most for agreement at this cosmology. It does not tell us whether either solver has reached its numerically stable result.

## Which spectrum moved?

At $k=0.05569\,\mathrm{Mpc}^{-1}$ and $z=0.5$, CAMB 1.3.4 initially predicted more power than CAMB2. Raising only `lAccuracyBoost` from 2 to 3 lowered the CAMB 1.3.4 prediction by **0.1434%** and the CAMB2 prediction by **0.0167%**. The gap shrank because the higher prediction fell more. [Figure 10](figures/10_power_response.png) shows what happened at other scales.

## How long would it take to generate the training spectra?

CBL’s emulator uses 400 values of $k$ extending to $75\,\mathrm{Mpc}^{-1}$ at $z=0$. I timed CAMB2 for three cosmologies on this grid, keeping recombination fixed. **The tightest settings worked over the shorter range but failed for all three cosmologies on the full CBL range.** CAMB2 stopped because it could not meet the requested integration tolerance.

The median time per full spectrum was **0.164 s** at original precision and **17.1 s** at the tighter settings. Changing just `IntTolBoost` from 2 to 1 in the tightest settings let all three runs finish in a median of **28.2 s**. For 80,000 spectra computed one after another on this machine, those times suggest roughly **3.6 hours, 16 days and 26 days**, respectively. These are estimates for generating spectra, not for training the network. The modified settings still need an accuracy check over the full range.

![CAMB2 timings for three cosmologies on the short and full CBL grids](figures/12_training_cost.png)

[Detailed report](Report.md) · [Data appendix](Data%20appendix.md) · [Figure index](Figure%20index.md)
