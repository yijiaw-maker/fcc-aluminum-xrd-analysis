### Synthetic FCC Aluminum XRD Analysis

Yijia Wang tested the live app using synthetic FCC aluminum patterns with known crystallite sizes and microstrains. All patterns used Cu Kα₁ radiation (λ = 1.5406 Å), a lattice parameter of 4.0495 Å, five FCC reflections, Lorentzian peak profiles, and a true instrumental FWHM of 0.050° 2θ.

#### The Effect of Instrumental Broadening Errors on the Scherrer Equation

Patterns with true sizes of 40 and 100 nm were analyzed using assumed instrument FWHM values of 0.040°, 0.050°, and 0.060° 2θ. The simulated instrument width remained 0.050° 2θ.

| True size (nm) | Assumed instrument FWHM (° 2θ) | Scherrer size (nm) | Relative error |
|---:|---:|---:|---:|
| 40 | 0.040 | 38.20 | −4.50% |
| 40 | 0.050 | 40.02 | +0.05% |
| 40 | 0.060 | 42.02 | +5.05% |
| 100 | 0.040 | 89.25 | −10.75% |
| 100 | 0.050 | 99.84 | −0.16% |
| 100 | 0.060 | 113.28 | +13.28% |

![Instrument FWHM sensitivity](validation/fcc_aluminum_app_test/figures/instrument_fwhm_sensitivity.png)

*Figure 1. Scherrer size estimates for the 40 and 100 nm patterns at different assumed instrument FWHM values.*

Underestimating the instrument width led to lower Scherrer size estimates, while overestimating it led to higher estimates. The 100 nm pattern was more sensitive to the width error.

#### Williamson–Hall Size–Strain Separation Analysis

Nine patterns covered sizes of 40, 70, and 100 nm and microstrains of 0.1%, 0.2%, and 0.3%. The true instrument FWHM remained 0.050° 2θ.

| True size (nm) | True microstrain (%) | Scherrer size (nm) | W–H size (nm) | W–H microstrain (%) | W–H size error | W–H strain error |
|---:|---:|---:|---:|---:|---:|---:|
| 40 | 0.1 | 24.61 | 39.43 | 0.0970 | −1.43% | −3.00% |
| 40 | 0.2 | 17.80 | 39.00 | 0.1942 | −2.50% | −2.90% |
| 40 | 0.3 | 13.96 | 37.12 | 0.2820 | −7.20% | −6.00% |
| 70 | 0.1 | 33.64 | 69.88 | 0.0996 | −0.17% | −0.44% |
| 70 | 0.2 | 22.09 | 66.41 | 0.1931 | −5.13% | −3.44% |
| 70 | 0.3 | 16.44 | 65.50 | 0.2906 | −6.43% | −3.12% |
| 100 | 0.1 | 39.37 | 99.37 | 0.0995 | −0.63% | −0.51% |
| 100 | 0.2 | 24.46 | 95.58 | 0.1958 | −4.42% | −2.12% |
| 100 | 0.3 | 17.67 | 91.15 | 0.2914 | −8.85% | −2.86% |

![Estimated size versus true size](validation/fcc_aluminum_app_test/figures/estimated_size_vs_true_size.png)

*Figure 2. Scherrer and Williamson–Hall size estimates compared with the true sizes.*

![Williamson–Hall microstrain recovery](validation/fcc_aluminum_app_test/figures/williamson_hall_microstrain_recovery.png)

*Figure 3. Williamson–Hall microstrain estimates compared with the true microstrain values.*

Williamson–Hall size errors ranged from −0.17% to −8.85%, and microstrain errors ranged from −0.44% to −6.00%. Scherrer underestimated size in all nine strained cases, with errors from −38.48% to −82.33%. These simulations show that strain broadening can substantially lower Scherrer size estimates, while Williamson–Hall separates size and strain contributions more closely to their specified values.
