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

# How do I make a source whose spectrum changes across the object?

For the mIFU you often need a spatially resolved source, e.g. a rotating disk.
`scopesim_templates.extragalactic.galaxy3d` builds one from a Sersic profile
plus a rotation curve: it splits the galaxy into velocity zones, each with its
own Doppler-shifted copy of the input spectrum. Here an [OII] doublet at
z = 3.121:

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
from scopesim_templates.extragalactic import galaxy3d

z = 3.121
oii = np.array([3727.09, 3729.88]) * u.AA * (1 + z)                     # observed frame
waves = np.arange(oii[0].value - 60, oii[1].value + 60, 0.25) * u.AA    # ≤ 0.5 Å steps
sed = Spextrum.emission_line_spectrum(center=oii, fwhm=[2, 2] * u.AA, waves=waves,
                                      flux=[1.5e-18, 1.8e-18] * u.erg / u.s / u.cm**2,
                                      amplitude=40 * u.ABmag)           # ~no continuum
disk = galaxy3d(sed=sed, z=z, pixel_scale=0.02, r_eff=0.24, n=1, ellip=0.47,
                theta=0, vmax=100, sigma=60, extend=4, ngrid=10)

for spec in disk.spectra.values():
    plt.plot(waves, spec(waves), lw=0.5)
plt.xlim(oii[0].value - 15, oii[1].value + 15)
plt.xlabel("Observed wavelength [Å]"); plt.ylabel("Flux [ph s$^{-1}$ cm$^{-2}$ Å$^{-1}$]")
plt.title(f"{len(disk.spectra)} velocity zones");
```

```{danger}
**Keep `theta=0` in scopesim-templates 0.9.0.** `galaxy3d` passes the position
angle in degrees to a model that expects radians, so the light and velocity
maps end up misaligned for any other value.
```

```{note}
`vmax` and `sigma` are in km/s and `ellip=0.47` corresponds to a ~60°
inclination. A `Spextrum` passed as `sed` is used as it is: `galaxy3d` doesn't
redshift or rescale it, so build it in the observed frame with absolute fluxes.
Sample it in steps of ≤ 0.5 Å; ScopeSim interpolates (not rebins) onto the
detector's wavelength grid.
```

```{admonition} Alternative: your own data cube
:class: dropdown
Any numpy cube can be wrapped as `sim.Source(cube=hdu)` with an `ImageHDU` that
has a celestial + `WAVE` WCS. For MOSAIC, ScopeSim **assumes the data are in
ph s⁻¹ cm⁻² Å⁻¹ arcsec⁻²**, whatever `BUNIT` says.
```

**See also:** [Extended galaxies](08_extended_galaxy) ·
[Fibre footprints](11_fibre_footprints)
