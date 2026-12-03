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

# How do I estimate the S/N of a simulated spectrum?

A simple, honest estimate: take the sky-subtracted spectrum (see
[Sky subtraction](14_sky_subtraction)), drop the pixels on or near bright OH
lines, and compare the signal with the pixel-to-pixel scatter in a window.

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
import scopesim as sim
import scopesim_templates as sim_tp
from scopesim.source.source_templates import empty_sky

star = sim_tp.misc.point_source(sed="pickles/g2v", amplitude=22 * u.ABmag, filter_curve="J")
mosaic = sim.Simulation("MOSAIC", "MOS-LR-J", properties={"!INST.pixel_scale": 0.02})  # ~4x less RAM
obj, sky = (mosaic(s, exptime=3600)[1].data for s in (star, empty_sky()))
lam, net = obj["wavelength"], obj["spectrum"] - sky["spectrum"]

good = sky["spectrum"] < np.percentile(sky["spectrum"], 75)   # mask pixels on/near OH lines
win = good & (lam > 1.0) & (lam < 1.1)
noise = np.std(np.diff(net[win])) / np.sqrt(2)                # pixel-to-pixel scatter
print(f"S/N per pixel in 1.0-1.1 um: {np.median(net[win]) / noise:.1f}")

plt.plot(lam[good], net[good], lw=0.3)
plt.axvspan(1.0, 1.1, alpha=0.1, label="S/N window")
plt.xlabel("Wavelength [um]"); plt.ylabel("star − sky [adu], OH masked"); plt.legend();
```

Taking differences of neighbouring pixels removes the continuum's slope, so
`std(diff) / √2` measures only the noise. Binning N pixels raises the S/N by
about √N.

```{warning}
This S/N is for **one detector pixel** of the summed 7-fibre spectrum, in one
simulated exposure. Quote it with the pixel size (or the binning) and the
exposure time, and remember the simulated sky subtraction is perfect: real
results are limited by sky-subtraction systematics too.
```

**See also:** [Set the exposure time](04_exposure_time) ·
[Sky subtraction](14_sky_subtraction)
