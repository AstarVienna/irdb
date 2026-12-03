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

# How do I subtract the sky?

ScopeSim's output always contains the sky (continuum and, in the NIR, bright
OH lines). Simulate the same mode and exposure time once with your source and
once with an empty field, then subtract. Here a G2V star at J<sub>AB</sub> = 22
in one hour:

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

```{code-cell} ipython3
import astropy.units as u
import matplotlib.pyplot as plt
import scopesim as sim
import scopesim_templates as sim_tp
from scopesim.source.source_templates import empty_sky

star = sim_tp.misc.point_source(sed="pickles/g2v", amplitude=22 * u.ABmag, filter_curve="J")
mosaic = sim.Simulation("MOSAIC", "MOS-LR-J", properties={"!INST.pixel_scale": 0.02})  # ~4x less RAM
obj = mosaic(star, exptime=3600)[1].data
sky = mosaic(empty_sky(), exptime=3600)[1].data
net = obj["spectrum"] - sky["spectrum"]

fig, (top, bottom) = plt.subplots(2, 1, sharex=True, figsize=(8, 6))
top.plot(obj["wavelength"], obj["spectrum"], lw=0.5, label="star + sky")
top.plot(sky["wavelength"], sky["spectrum"], lw=0.5, label="sky only")
bottom.plot(obj["wavelength"], net, lw=0.5)
top.set_ylabel("Counts [adu]"); top.set_yscale("log"); top.legend()
bottom.set_ylabel("star − sky [adu]"); bottom.set_xlabel("Wavelength [um]");
```

The dip around 1.11–1.15 µm in the subtracted spectrum is absorption by water
vapour in the atmosphere, which ScopeSim's sky model includes.

```{danger}
**Always subtract a sky-only run.** At faint magnitudes the sky is many times
brighter than the source, and OH lines are orders of magnitude brighter still.
```

```{note}
Both runs must use the same mode and `exptime`. Each run draws its own noise,
so the subtracted spectrum contains the noise of both. If you fix the random
seed (`!SIM.random.seed`), use a different seed for the sky run, otherwise the
noise partly cancels and the S/N looks too good.
```

**See also:** [Plot the spectrum and estimate S/N](15_plot_spectrum_and_snr)
