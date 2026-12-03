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

# How do I combine several Sources into one simulation?

Add them with `+`. The result is one `Source` that you pass to the simulation
as usual. Positions are in arcsec relative to the fibre bundle's centre, so a
neighbour can be placed inside or outside the fibres. Here a galaxy with a
foreground star 0.2″ to the side:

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

galaxy = sim_tp.extragalactic.galaxy("kc96/s0", z=0.5, amplitude=23 * u.ABmag, filter_curve="r",
                                     pixel_scale=0.02, r_eff=0.3, n=1, ellip=0.4)
star = sim_tp.misc.point_source(sed="pickles/g2v", amplitude=24 * u.ABmag,
                                filter_curve="r", x=0.2, y=0)
scene = galaxy + star
scene.plot()

mosaic = sim.Simulation("MOSAIC", "MOS-LR-J", properties={"!INST.pixel_scale": 0.02})  # ~4x less RAM
hdul = mosaic(scene, exptime=600)
plt.figure()
plt.plot(hdul[1].data["wavelength"], hdul[1].data["spectrum"], lw=0.5)
plt.xlabel("Wavelength [um]"); plt.ylabel("Counts [adu]");
```

`scene.plot()` shows where each component sits; extended components appear as
their image outline. The simulated spectrum is dominated by sky emission lines:
see [Sky subtraction](14_sky_subtraction) to get at the sources. To move a whole source afterwards, use `src.shift(dx, dy)`
(in arcsec).

```{warning}
**VIS modes need a lot of memory.** With the default settings a VIS-mode run
with a real source peaks at about 9 GB of RAM. `"!INST.pixel_scale": 0.02`
brings this under 3 GB (see [Set the exposure time](04_exposure_time)).
NIR modes need under 1 GB with it, so this page uses MOS-LR-J.
```

```{note}
Any `Source` can be added: from scopesim-templates, from scopesim-targets
(`.to_source(...)`), or built with `sim.Source(...)` directly.
```

**See also:** [Fibre footprints](11_fibre_footprints) ·
[What does the output look like?](12_output_format_per_mode)
