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

# How do I build an emission-line source from scratch?

When no template fits, combine simple `synphot` pieces and wrap the result in a
`scopesim.Source`. Here a z = 9 Lyman-α emitter: a flat continuum at
J<sub>AB</sub> = 28, no flux blueward of Lyα (neutral IGM), plus a Gaussian
line of 10⁻¹⁸ erg s⁻¹ cm⁻².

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
from synphot import SourceSpectrum, SpectralElement
from synphot.models import ConstFlux1D, GaussianFlux1D, Empirical1D
import scopesim as sim

lya = 1215.67 * (1 + 9.0)                                        # observed Lyα [Å]
continuum = SourceSpectrum(ConstFlux1D, amplitude=28 * u.ABmag)  # flat in f_nu
igm = SpectralElement(Empirical1D, points=[1e3, lya - 1, lya, 1e6], lookup_table=[0, 0, 1, 1])
line = SourceSpectrum(GaussianFlux1D, mean=lya, fwhm=12, total_flux=1e-18 * u.erg / u.s / u.cm**2)
spec = continuum * igm + line

lae = sim.Source(x=[0], y=[0], ref=[0], spectra=[spec])   # x, y in arcsec; ref = index into spectra

wave = np.arange(11800, 12600, 0.5) * u.AA
plt.plot(wave, spec(wave, flux_unit="flam"))
plt.xlabel("Observed wavelength [Å]"); plt.ylabel(r"$f_\lambda$ [erg s$^{-1}$ cm$^{-2}$ Å$^{-1}$]");
```

`x`, `y` and `ref` are lists, so one `Source` can hold many point sources that
share or reuse spectra (e.g. `ref=[0, 0, 1]`).

```{note}
Plain numbers in synphot models are in Å (`mean`, `fwhm`) and the line is a
symmetric Gaussian: a first-order approximation of a real, asymmetric Lyα
profile.
```

**See also:** [synphot docs](https://synphot.readthedocs.io) ·
[Combine several Sources](10_combine_sources)
