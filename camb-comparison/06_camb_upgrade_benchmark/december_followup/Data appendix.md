# Data appendix — December CAMB2 follow-up

Except in the explicitly labelled November table below, differences between versions are calculated as CAMB2 minus CAMB 1, expressed as a percentage of the average of their spectra. The three profiles were compared on the same 308 output $k$ points and at $z=0,\,0.5,\,1,\,2$. The full [November numerical records](../Data%20appendix.md) and [plot appendix](../Plot%20appendix.md) remain available.

## Numerical settings

**Original settings** are the saved November settings. **Tighter settings** are the first increase in numerical precision. **Tightest tested settings** are the most demanding configuration tested on the full grid, not an exact solution.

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

`IntTolBoost` is set to 2 in both tighter profiles. Raising the overall `AccuracyBoost` can still tighten the effective integration tolerance, even when the `IntTolBoost` entry itself stays fixed.

At the original settings, CAMB 1.3.4 uses its legacy RECFAST calibration, while CAMB2 uses the CosmoRec-calibrated RECFAST fit. For the two higher-precision runs, CAMB2 is switched to the older calibration with `p.Recomb.set_params(recfast_approx_model="planck")`. The calibration is matched, not necessarily every detail of the implementation. All profiles calculate linear matter power without massive neutrinos, with CMB spectra and lensing switched off.

See the [November data appendix](../Data%20appendix.md) for the original comparison and separate recombination-only test.

## Threshold results

There are 308 sampled wavenumbers in the focus range, four redshifts and 49 density pairs: 60,368 samples per profile. No point exceeded 1% at the tightest tested settings, so the threshold list for those runs is empty.

| Profile | Density pairs with a gap above 1% | Sampled points above 1% | Largest absolute gap (%) | $k$ at max (Mpc⁻¹) | $z$ at max |
|:---|---:|---:|---:|---:|---:|
| Original settings | 7 | 348 | 1.53211 | 0.032834 | 1 |
| Tighter settings | 0 | 0 | 0.19366 | 0.055688 | 0.5 |
| Tightest tested settings | 0 | 0 | 0.06763 | 0.092799 | 0 |

## Where the seven peaks occur at the original settings

All seven density pairs below have $\Omega_{\mathrm{cdm}}=0.070$. These are signed peaks using the December definition, not the original November percentages.

| $\Omega_b$ | Signed peak (%) | $k$ at peak (Mpc⁻¹) | $z$ at peak |
|---:|---:|---:|---:|
| 0.030 | +1.38571 | 0.030333 | 1 |
| 0.035 | +1.46841 | 0.030333 | 2 |
| 0.040 | +1.49475 | 0.030601 | 0 |
| 0.045 | +1.47260 | 0.030871 | 1 |
| 0.050 | +1.47788 | 0.031978 | 0 |
| 0.055 | +1.50788 | 0.032261 | 0 |
| 0.060 | +1.53211 | 0.032834 | 1 |

## All 49 density pairs

The original and tighter columns give absolute maxima between versions. For the tightest tested settings, the table gives the signed difference at the point where its absolute value is greatest; positive means CAMB2 predicts more power. The last two columns give the maximum change *within* each version between the tighter and tightest tested settings, expressed relative to the tightest tested spectrum. Values above 0.02% in those columns fail the stability check.

| $\Omega_b$ | $\Omega_{\mathrm{cdm}}$ | Original max (%) | Tighter max (%) | Tightest tested signed peak (%) | $k$ at tightest tested peak (Mpc⁻¹) | $z$ at tightest tested peak | 1.3.4 stability (%) | 2.0.5 stability (%) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.030 | 0.070 | 1.38571 | 0.17490 | -0.06332 | 0.050104 | 1 | 0.12472 | 0.08363 |
| 0.030 | 0.175 | 0.43314 | 0.05193 | -0.02191 | 0.095283 | 1 | 0.03495 | 0.00952 |
| 0.030 | 0.280 | 0.15189 | 0.02921 | -0.01492 | 0.104973 | 0 | 0.01770 | 0.00456 |
| 0.030 | 0.385 | 0.05176 | 0.02039 | -0.01205 | 0.112634 | 0 | 0.01106 | 0.00276 |
| 0.030 | 0.490 | 0.03873 | 0.01585 | -0.01049 | 0.120854 | 0.5 | 0.00774 | 0.00190 |
| 0.030 | 0.595 | 0.03115 | 0.01343 | -0.00952 | 0.181201 | 1 | 0.00579 | 0.00141 |
| 0.030 | 0.700 | 0.02760 | 0.01191 | -0.00913 | 0.299312 | 2 | 0.00455 | 0.00119 |
| 0.035 | 0.070 | 1.46841 | 0.18214 | -0.06431 | 0.050994 | 0 | 0.12922 | 0.08351 |
| 0.035 | 0.175 | 0.45249 | 0.05303 | -0.02259 | 0.096126 | 0 | 0.03588 | 0.00981 |
| 0.035 | 0.280 | 0.12975 | 0.02979 | -0.01528 | 0.105902 | 0.5 | 0.01819 | 0.00474 |
| 0.035 | 0.385 | 0.05238 | 0.02077 | -0.01226 | 0.113630 | 0.5 | 0.01137 | 0.00289 |
| 0.035 | 0.490 | 0.04190 | 0.01618 | -0.01065 | 0.121923 | 0 | 0.00797 | 0.00199 |
| 0.035 | 0.595 | 0.03297 | 0.01379 | -0.00964 | 0.182804 | 2 | 0.00598 | 0.00157 |
| 0.035 | 0.700 | 0.02868 | 0.01222 | -0.00914 | 0.192721 | 0.5 | 0.00468 | 0.00123 |
| 0.040 | 0.070 | 1.49475 | 0.18602 | -0.06510 | 0.051900 | 0.5 | 0.13295 | 0.08155 |
| 0.040 | 0.175 | 0.45988 | 0.05396 | -0.02312 | 0.097834 | 0 | 0.03666 | 0.01007 |
| 0.040 | 0.280 | 0.10839 | 0.03029 | -0.01555 | 0.106838 | 1 | 0.01862 | 0.00492 |
| 0.040 | 0.385 | 0.05302 | 0.02112 | -0.01243 | 0.115649 | 0.5 | 0.01168 | 0.00301 |
| 0.040 | 0.490 | 0.04456 | 0.01656 | -0.01078 | 0.123001 | 2 | 0.00819 | 0.00208 |
| 0.040 | 0.595 | 0.03438 | 0.01412 | -0.00976 | 0.184421 | 2 | 0.00612 | 0.00165 |
| 0.040 | 0.700 | 0.02950 | 0.01248 | -0.00924 | 0.194425 | 1 | 0.00483 | 0.00130 |
| 0.045 | 0.070 | 1.47260 | 0.18878 | -0.06578 | 0.053289 | 0.5 | 0.13611 | 0.07459 |
| 0.045 | 0.175 | 0.45675 | 0.05468 | -0.02351 | 0.098699 | 2 | 0.03735 | 0.01036 |
| 0.045 | 0.280 | 0.08778 | 0.03067 | -0.01574 | 0.107783 | 1 | 0.01898 | 0.00508 |
| 0.045 | 0.385 | 0.05369 | 0.02141 | -0.01257 | 0.116672 | 2 | 0.01192 | 0.00313 |
| 0.045 | 0.490 | 0.04681 | 0.01692 | -0.01088 | 0.124089 | 0.5 | 0.00837 | 0.00221 |
| 0.045 | 0.595 | 0.03573 | 0.01438 | -0.00984 | 0.184421 | 2 | 0.00630 | 0.00169 |
| 0.045 | 0.700 | 0.03012 | 0.01271 | -0.00929 | 0.194425 | 1 | 0.00496 | 0.00141 |
| 0.050 | 0.070 | 1.47788 | 0.19050 | -0.06629 | 0.054236 | 1 | 0.13888 | 0.07534 |
| 0.050 | 0.175 | 0.44817 | 0.05534 | -0.02385 | 0.100452 | 0 | 0.03800 | 0.01064 |
| 0.050 | 0.280 | 0.08068 | 0.03107 | -0.01592 | 0.109698 | 0.5 | 0.01934 | 0.00526 |
| 0.050 | 0.385 | 0.05433 | 0.02168 | -0.01271 | 0.117704 | 2 | 0.01218 | 0.00325 |
| 0.050 | 0.490 | 0.04875 | 0.01721 | -0.01097 | 0.125187 | 0.5 | 0.00855 | 0.00225 |
| 0.050 | 0.595 | 0.03705 | 0.01461 | -0.00992 | 0.187697 | 1 | 0.00644 | 0.00184 |
| 0.050 | 0.700 | 0.03072 | 0.01288 | -0.00935 | 0.197879 | 0 | 0.00508 | 0.00146 |
| 0.055 | 0.070 | 1.50788 | 0.19251 | -0.06670 | 0.055199 | 1 | 0.14140 | 0.06432 |
| 0.055 | 0.175 | 0.42911 | 0.05588 | -0.02407 | 0.102237 | 1 | 0.03852 | 0.01089 |
| 0.055 | 0.280 | 0.08172 | 0.03141 | -0.01604 | 0.110668 | 2 | 0.01969 | 0.00543 |
| 0.055 | 0.385 | 0.05499 | 0.02191 | -0.01280 | 0.119795 | 0.5 | 0.01239 | 0.00339 |
| 0.055 | 0.490 | 0.05077 | 0.01744 | -0.01104 | 0.126294 | 0.5 | 0.00874 | 0.00250 |
| 0.055 | 0.595 | 0.03834 | 0.01481 | -0.01001 | 0.189357 | 1 | 0.00659 | 0.00194 |
| 0.055 | 0.700 | 0.03124 | 0.01305 | -0.00941 | 0.199629 | 0 | 0.00519 | 0.00145 |
| 0.060 | 0.070 | 1.53211 | 0.19366 | -0.06763 | 0.092799 | 0 | 0.14367 | 0.06780 |
| 0.060 | 0.175 | 0.40130 | 0.05630 | -0.02431 | 0.103141 | 0.5 | 0.03901 | 0.01118 |
| 0.060 | 0.280 | 0.08371 | 0.03171 | -0.01616 | 0.112634 | 1 | 0.01994 | 0.00561 |
| 0.060 | 0.385 | 0.05560 | 0.02216 | -0.01288 | 0.120854 | 0 | 0.01260 | 0.00350 |
| 0.060 | 0.490 | 0.05281 | 0.01764 | -0.01111 | 0.128537 | 1 | 0.00890 | 0.00256 |
| 0.060 | 0.595 | 0.03936 | 0.01497 | -0.01004 | 0.191032 | 1 | 0.00672 | 0.00186 |
| 0.060 | 0.700 | 0.03174 | 0.01318 | -0.00942 | 0.197879 | 1 | 0.00530 | 0.00156 |

## One-setting tests at the largest-gap cosmology

All rows are for the same flat cosmology ($\Omega_b=0.060$, $\Omega_{\mathrm{cdm}}=0.070$) and the same four redshifts as the grid scan. The recombination calibration was held fixed. `IntTolBoost=2`, `lSampleBoost=1`, high-precision matter transfer on, and late radiation truncation off also stayed fixed. The internal $k_{\max}$ in the table is not the upper bound of the comparison, which remains $0.3\,\mathrm{Mpc}^{-1}$.

The first four controls raise one value from the tighter settings. The last four lower one value from the tightest tested settings. “Maximum” means the largest absolute difference over all sampled $k$ and $z$. The last column instead uses the **same fixed point in every row**, $k=0.055687527\,\mathrm{Mpc}^{-1}$ and $z=0.5$, where the tighter run peaked. A negative gap means CAMB2 gives less power.

| Test | `AccuracyBoost` | `lAccuracyBoost` | `k_per_logint` | $k_{\max}$ (Mpc⁻¹) | Max. gap (%) | $k$ at max. (Mpc⁻¹) | $z$ at max. | Signed gap at the tighter run's peak (%) |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Tighter settings | 3 | 2 | 100 | 4 | 0.19366 | 0.055688 | 0.5 | -0.19366 |
| Raise only `AccuracyBoost` | 4 | 2 | 100 | 4 | 0.19366 | 0.055688 | 0 | -0.19364 |
| Raise only `lAccuracyBoost` | 3 | 3 | 100 | 4 | 0.06760 | 0.092799 | 0 | -0.06690 |
| Raise only `k_per_logint` | 3 | 2 | 150 | 4 | 0.19370 | 0.055688 | 0 | -0.19367 |
| Raise only `kmax` | 3 | 2 | 100 | 5 | 0.19366 | 0.055688 | 0.5 | -0.19366 |
| Tightest tested settings | 4 | 3 | 150 | 5 | 0.06763 | 0.092799 | 0 | -0.06680 |
| Lower only `AccuracyBoost` | 3 | 3 | 150 | 5 | 0.06759 | 0.092799 | 0 | -0.06687 |
| Lower only `lAccuracyBoost` | 4 | 2 | 150 | 5 | 0.19355 | 0.055688 | 0 | -0.19353 |
| Lower only `k_per_logint` | 4 | 3 | 100 | 5 | 0.06755 | 0.092799 | 1 | -0.06678 |
| Lower only `kmax` | 4 | 3 | 150 | 4 | 0.06763 | 0.092799 | 0 | -0.06680 |

## Diagnostic: which spectrum moved?

These are comparisons of the same saved spectra. For the middle two rows only, the solvers intentionally use different settings: one keeps the tighter settings while the other's `lAccuracyBoost` is raised to 3. This shows which spectrum moved; these rows are not proposed settings for production comparisons.

| Where only `lAccuracyBoost` was raised | Signed gap at the tighter run's peak (%) | Max. absolute gap over all samples (%) |
|:---|---:|---:|
| Neither | -0.19366 | 0.19366 |
| CAMB 1.3.4 only | -0.05019 | 0.08278 |
| CAMB2 only | -0.21038 | 0.21038 |
| Both | -0.06690 | 0.06760 |

At that fixed point, raising only `lAccuracyBoost` moves the predictions by −0.14337% for CAMB 1.3.4 and −0.01672% for CAMB2 relative to their own spectra at the tighter settings.

## One-setting sweeps

Each row varies the named input in both solver versions. The other settings are held at the tighter or tightest tested full-grid profile, as indicated by the columns. Both variants use matched recombination and the same flat cosmology ($\Omega_b=0.060$, $\Omega_{\mathrm{cdm}}=0.070$). The gap is the maximum absolute difference relative to the average of the two spectra, over the same $308\times4$ wavenumber and redshift samples. $k$ at the peak is in $\mathrm{Mpc}^{-1}$. In the input column, `kmax` has those same units, while `k_per_logint = 0` denotes automatic spacing. Extra digits are retained to show the size of small changes, not to claim that numerical accuracy.

| Setting | Input value | Tighter: gap (%) | $k$ | $z$ | Tightest tested: gap (%) | $k$ | $z$ |
|:---|---:|---:|---:|---:|---:|---:|---:|
| `AccuracyBoost` | 1 | 0.193646564 | 0.056180 | 0 | 0.067597740 | 0.092799 | 0 |
| — | 1.5 | 0.193665613 | 0.055688 | 0.5 | 0.067521924 | 0.092799 | 2 |
| — | 2 | 0.193633264 | 0.055688 | 2 | 0.067552570 | 0.092799 | 0.5 |
| — | 2.5 | 0.193732044 | 0.055688 | 0 | 0.067634083 | 0.092799 | 1 |
| — | 3 | 0.193658718 | 0.055688 | 0.5 | 0.067594100 | 0.092799 | 0 |
| — | 3.5 | 0.193625164 | 0.055688 | 0 | 0.067616165 | 0.092799 | 0.5 |
| — | 4 | 0.193656816 | 0.055688 | 0 | 0.067631785 | 0.092799 | 0 |
| `lAccuracyBoost` | 1 | 0.562350482 | 0.034312 | 0.5 | 0.562267065 | 0.034312 | 0 |
| — | 1.5 | 0.255939046 | 0.034615 | 0.5 | 0.255896326 | 0.034615 | 0 |
| — | 2 | 0.193658718 | 0.055688 | 0.5 | 0.193546526 | 0.055688 | 0 |
| — | 2.25 | 0.165511155 | 0.055688 | 0.5 | 0.165561552 | 0.055688 | 2 |
| — | 2.5 | 0.100610127 | 0.055688 | 0.5 | 0.100575046 | 0.055199 | 0.5 |
| — | 2.75 | 0.058728926 | 0.070632 | 1 | 0.058758588 | 0.070632 | 0 |
| — | 3 | 0.067602750 | 0.092799 | 0 | 0.067631785 | 0.092799 | 0 |
| — | 3.25 | 0.067599272 | 0.092799 | 0.5 | 0.067629774 | 0.092799 | 0 |
| — | 3.5 | 0.048592174 | 0.070632 | 0 | 0.048585583 | 0.070632 | 2 |
| — | 4 | 0.034025780 | 0.093620 | 0 | 0.034103121 | 0.093620 | 1 |
| `k_per_logint` | 0 | 0.193519580 | 0.055688 | 0 | 0.067598172 | 0.092799 | 0 |
| — | 25 | 0.193255587 | 0.055688 | 2 | 0.067481568 | 0.092799 | 2 |
| — | 50 | 0.193637665 | 0.055688 | 2 | 0.067570312 | 0.092799 | 0 |
| — | 75 | 0.193733586 | 0.055688 | 0 | 0.067609101 | 0.092799 | 0 |
| — | 100 | 0.193658718 | 0.055688 | 0.5 | 0.067545178 | 0.092799 | 1 |
| — | 125 | 0.193739588 | 0.055688 | 0.5 | 0.067624640 | 0.092799 | 2 |
| — | 150 | 0.193699194 | 0.055688 | 0 | 0.067631785 | 0.092799 | 0 |
| — | 175 | 0.193695964 | 0.055688 | 0 | 0.067638237 | 0.092799 | 0.5 |
| — | 200 | 0.193600587 | 0.055688 | 0.5 | 0.067544726 | 0.092799 | 1 |
| `kmax` | 2 | 0.193657206 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |
| — | 2.5 | 0.193657203 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |
| — | 3 | 0.193657206 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |
| — | 3.5 | 0.193657206 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |
| — | 4 | 0.193658718 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |
| — | 4.5 | 0.193657216 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |
| — | 5 | 0.193657216 | 0.055688 | 0.5 | 0.067631785 | 0.092799 | 0 |

## Changes within each version

For each entry, the starting spectrum is the same solver's unmodified run in the indicated column group. Only the named setting changes. The numbers are the largest values of $|100(P_{\rm changed}/P_{\rm start}-1)|$ over the 308 common $k$ points and four redshifts at $\Omega_b=0.060$ and $\Omega_{\mathrm{cdm}}=0.070$. The maximum can occur at a different point in each column. Values below $10^{-10}$ percent are shown as zero. The [curves](figures/11_response_by_setting.png) show the same results.

| Setting | Input | Tighter: 1.3.4 (%) | Tighter: 2.0.5 (%) | Tightest tested: 1.3.4 (%) | Tightest tested: 2.0.5 (%) |
|:---|---:|---:|---:|---:|---:|
| `AccuracyBoost` | 1 | 0.0142064 | 0.0142696 | 0.0140226 | 0.0140905 |
| `AccuracyBoost` | 1.5 | 0.0048690 | 0.0367186 | 0.0051032 | 0.0109943 |
| `AccuracyBoost` | 2 | 0.0030389 | 0.0304431 | 0.0032918 | 0.0033240 |
| `AccuracyBoost` | 2.5 | 0.0009615 | 0.0171304 | 0.0015258 | 0.0100600 |
| `AccuracyBoost` | 3 | 0 | 0 | 0.0008010 | 0.0134668 |
| `AccuracyBoost` | 3.5 | 0.0005284 | 0.0287715 | 0.0003483 | 0.0135114 |
| `AccuracyBoost` | 4 | 0.0008011 | 0.0175867 | 0 | 0 |
| `lAccuracyBoost` | 1 | 0.5846479 | 0.5270104 | 0.6654280 | 0.5662239 |
| `lAccuracyBoost` | 1.5 | 0.3099727 | 0.2137995 | 0.2635669 | 0.1508992 |
| `lAccuracyBoost` | 2 | 0 | 0 | 0.1435661 | 0.0612735 |
| `lAccuracyBoost` | 2.25 | 0.0708205 | 0.0569084 | 0.0726654 | 0.0335735 |
| `lAccuracyBoost` | 2.5 | 0.3058521 | 0.1095020 | 0.1627057 | 0.0384302 |
| `lAccuracyBoost` | 2.75 | 0.2795006 | 0.1039534 | 0.1404212 | 0.0338316 |
| `lAccuracyBoost` | 3 | 0.1433687 | 0.0663865 | 0 | 0 |
| `lAccuracyBoost` | 3.25 | 0.1624605 | 0.0738816 | 0.0191319 | 0.0178597 |
| `lAccuracyBoost` | 3.5 | 0.2490498 | 0.0971754 | 0.1164465 | 0.0279410 |
| `lAccuracyBoost` | 4 | 0.1848372 | 0.0819894 | 0.0415374 | 0.0144120 |
| `k_per_logint` | Auto | 0.0008087 | 0.0315179 | 0.0001963 | 0.0103488 |
| `k_per_logint` | 25 | 0.1182969 | 0.1188009 | 0.1186279 | 0.1188279 |
| `k_per_logint` | 50 | 0.0049037 | 0.0242018 | 0.0044049 | 0.0088121 |
| `k_per_logint` | 75 | 0.0008865 | 0.0105910 | 0.0008481 | 0.0035426 |
| `k_per_logint` | 100 | 0 | 0 | 0.0002717 | 0.0021085 |
| `k_per_logint` | 125 | 0.0001757 | 0.0104383 | 0.0001008 | 0.0010821 |
| `k_per_logint` | 150 | 0.0002374 | 0.0402107 | 0 | 0 |
| `k_per_logint` | 175 | 0.0002455 | 0.0368912 | 0.0001531 | 0.0011191 |
| `k_per_logint` | 200 | 0.0002384 | 0.0312801 | 0.0000994 | 0.0022646 |
| `kmax` | 2 | 0.0000341 | 0.0000260 | 0.0000280 | 0.0000257 |
| `kmax` | 2.5 | 0.0000341 | 0.0000244 | 0.0000280 | 0.0000257 |
| `kmax` | 3 | 0.0000308 | 0.0000295 | 0.0000245 | 0.0000235 |
| `kmax` | 3.5 | 0.0000305 | 0.0000295 | 0.0000280 | 0.0000191 |
| `kmax` | 4 | 0 | 0 | 0.0000280 | 0.0000257 |
| `kmax` | 4.5 | 0.0000352 | 0.0000244 | 0.0000263 | 0.0000257 |
| `kmax` | 5 | 0.0000341 | 0.0000295 | 0 | 0 |

## Training spectrum timings

The current CBL bundle specifies $z=0$ and 400 physical $k$ values in `External/Emulator_trained/Pk_def/modes`. The short test used the first 301 values ($k\leq1\,\mathrm{Mpc}^{-1}$) with `kmax = 5`. The full test used all 400 values through $75\,\mathrm{Mpc}^{-1}$ with `kmax = 76` to cover the last point without extrapolation. These limits replace the `kmax` entries in the [settings table](#numerical-settings) for timing only. All timing runs used Planck-era RECFAST, including original precision. The last row differs from the preceding row only in `IntTolBoost`.

The baseline has $h=0.6736$, $\Omega_b h^2=0.0224$ and $\Omega_{\mathrm{cdm}} h^2=0.120$. The two corners have $(\Omega_b,\Omega_{\mathrm{cdm}})=(0.060,0.070)$ and $(0.030,0.700)$ at the same $h$. The flat, massless-neutrino calculation retains the comparison’s $N_{\rm eff}=3.044$ rather than the bundle’s 3.04. This test reproduces the requested output grid, not the original training calculation.

| Range | CAMB 2.0.5 precision | Baseline (s) | Low $\Omega_{\mathrm{cdm}}$ corner (s) | High $\Omega_{\mathrm{cdm}}$ corner (s) | Median (s) |
|:---|:---|---:|---:|---:|---:|
| Short | Original | 0.02669 | 0.03017 | 0.02856 | 0.02856 |
| Short | Tighter | 1.91456 | 2.33321 | 1.76408 | 1.91456 |
| Short | Tightest tested | 4.71388 | 5.74198 | 4.36331 | 4.71388 |
| Full | Original | 0.15799 | 0.16419 | 0.18483 | 0.16419 |
| Full | Tighter | 17.13223 | 21.35477 | 15.54046 | 17.13223 |
| Full | Tightest tested | Failed | Failed | Failed | — |
| Full | Tightest with `IntTolBoost = 1` | 28.19581 | 33.11030 | 27.72342 | 28.19581 |

Each cell is one elapsed time on an Apple Silicon Mac with Python 3.14.5 and eight OpenMP threads requested. After an untimed warm-up, one cosmology ran at a time, rotating the order of the settings across cosmologies. The clock covered `camb.get_results`, construction of the linear matter power interpolator and evaluation at the requested modes. Parameter setup, file writing and network training were excluded. All three failures returned `RungeKuttaDP45 error -3`. No time to failure was counted as a time to produce a spectrum.

The ratio of medians uses original precision on the same range as the denominator. The estimates multiply the unrounded full-range median by 80,000 training spectra, or 100,000 including the 20,000 test spectra in Emmanuel’s thesis (Section 4.2.1). For the larger set, the estimates are **4.56 hours** at original precision, **19.8 days** at the tighter settings and **32.6 days** with the modified tolerance. Three cosmologies do not measure the runtime distribution of the full training set. No estimate is given for settings that failed.

In the timing follow-up, the two tolerance settings were run one after the other for each cosmology. The order was alternated, and the settings and timed operations were otherwise the same. The percentage in the last column compares the two times for that same cosmology; each pair was timed once.

| Cosmology | `IntTolBoost = 1` (s) | `IntTolBoost = 1.5` (s) | Extra time at 1.5 |
|:---|---:|---:|---:|
| Flat baseline | 27.096 | 29.306 | 8.2% |
| Low $\Omega_{\mathrm{cdm}}$ corner | 33.270 | 35.336 | 6.2% |
| High $\Omega_{\mathrm{cdm}}$ corner | 27.754 | 31.520 | 13.6% |
| Median | 27.754 | 31.520 | 8.2% |

Using the median at `1.5`, the estimate is **29.2 days** for 80,000 spectra or **36.5 days** for 100,000 spectra computed one after another.

## Earlier November check: recombination and AccuracyBoost alone

The November table below retains the original convention of dividing by the older solver's prediction. It is included to show what was tested earlier, not to compare its last digits with the symmetric percentages above.

The table gives the largest absolute gaps **between versions** at the two retested grid points. Both have $\Omega_{\rm cdm}=0.070$. The three columns after the original settings all use the same older recombination calibration. The boost-only test was done at one corner; a dash means it was not run for that case.

| $\Omega_b$ | Older version | Original settings (%) | Matched recombination only (%) | Matched + only `AccuracyBoost = 4` (%) | Matched + tightest tested settings (%) |
|---:|:---|---:|---:|---:|---:|
| 0.055 | 1.3.4 | 1.51933 | 1.52077 | — | 0.06668 |
| 0.055 | 1.6.6 | 1.53089 | 1.53232 | — | 0.06410 |
| 0.060 | 1.3.4 | 1.54393 | 1.54521 | 0.56402 | 0.06761 |
| 0.060 | 1.6.6 | 1.55562 | 1.55688 | 0.57536 | 0.06595 |

At $\Omega_b=0.060$, the difference between the two tightest profiles **within the same build** was 0.14367%, 0.14369% and 0.06780% for CAMB 1.3.4, 1.6.6 and 2.0.5, respectively. All three exceed the separate 0.02% stability check. This is why the 0.07% gap between builds is not an absolute error estimate.

## Flat baseline: numerical target and runtime

Here the comparison is **within each version**, against that version's higher-precision spectrum with denser internal $k$ sampling. The same recombination calibration was used throughout. Times are medians of three solver calls, each returning all four spectra. “Within target” means the largest difference from the denser-sampling run was no more than 0.1%; it is not an observational accuracy claim. The labels “Lower” and “Tight” apply only to this earlier timing test: “Lower” uses `AccuracyBoost = 1`, while “Tight” also changes settings other than `AccuracyBoost`.

| CAMB version | Timing profile | Max. difference from own denser-sampling run (%) | Median time (s) | Within 0.1%? |
|:---|:---|---:|---:|:---|
| 1.3.4 | Lower | 0.16883 | 0.539 | No |
| 1.3.4 | Tight | 0.02100 | 7.146 | Yes |
| 1.6.6 | Lower | 0.16885 | 0.543 | No |
| 1.6.6 | Tight | 0.02100 | 7.070 | Yes |
| 2.0.5 | Lower | 0.08666 | 0.133 | Yes |
| 2.0.5 | Tight | 0.00570 | 3.618 | Yes |

The lower CAMB2 profile took 0.156 s at $\Omega_b=0.060$, $\Omega_{\rm cdm}=0.070$. It differed by 0.61162% from its own tightest run in the focus interval. The extra sampling check used for the flat baseline was not run at this corner.

The bundled 1.3.4 source was built locally with GNU Fortran 15. The 1.6.6 and 2.0.5 prebuilt macOS packages contained GNU Fortran 14.3.0 and 14.4.0 runtimes, respectively, and used different macOS SDKs. The timings apply to these builds; the effect of changes in the solver code was not isolated from build differences.

[Short report](../../../meetings/2026-12-14.md) · [Detailed report](Report.md) · [Figure index](Figure%20index.md)
