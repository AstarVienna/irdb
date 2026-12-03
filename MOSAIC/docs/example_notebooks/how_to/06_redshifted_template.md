---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
mystnb:
  execution_mode: force
  output_stderr: remove
---

# How do I use a redshifted spectral template?

[speXtra](https://spextra.readthedocs.io) has a library of galaxy, stellar and
AGN templates. `Spextrum(...).redshift(z=...)` moves one to the observed frame.
Here, the Shapley et al. (2003) composite spectrum of z ≈ 3 Lyman-break
galaxies:

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

```{code-cell} ipython3
import numpy as np
import astropy.units as u
import matplotlib.pyplot as plt
from spextra import Spextrum
import scopesim_templates as sim_tp

sed = Spextrum("shapley/lyb").redshift(z=3)
lbg = sim_tp.misc.point_source(sed=sed, amplitude=25.5 * u.ABmag, filter_curve="r")
print("template covers", sed.waveset.min(), "to", sed.waveset.max())

wave = np.linspace(3500, 10000, 4000) * u.AA
plt.plot(wave.to(u.um), lbg.spectra[0](wave, flux_unit="flam"))
plt.axvspan(0.390, 0.629, alpha=0.1, label="MOS-LR-B")
plt.axvline(sed.waveset.max().to_value(u.um), c="r", ls=":", label="end of template")
plt.xlabel("Observed wavelength [um]"); plt.ylabel(r"$f_\lambda$ [erg s$^{-1}$ cm$^{-2}$ Å$^{-1}$]")
plt.legend();
```

```{danger}
**Outside the template's range, synphot extends the last flux value flat.**
Anything simulated beyond 0.8 µm here, e.g. the red half of `MOS-LR-R`, is not
real spectrum. Always check the template's `waveset` against the mode's range.
```

```{note}
Normalise in a filter that sits inside the redshifted template: `"r"` works
here, `"R"` raises `PartialOverlap` because it extends past 8000 Å.
```

**See also:** [Point source from a magnitude](05_point_source_from_magnitude) ·
[Which modes exist?](02_list_modes)
