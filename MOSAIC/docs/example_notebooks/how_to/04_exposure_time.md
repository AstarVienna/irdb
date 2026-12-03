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

# How do I set the exposure time?

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

Pass the total exposure time in seconds as `exptime` when you run the
simulation. Here we observe an empty patch of sky:

```{code-cell} ipython3
import scopesim as sim
from scopesim.source.source_templates import empty_sky

mosaic = sim.Simulation("MOSAIC", "MOS-LR-J", properties={"!INST.pixel_scale": 0.02})  # ~4x less RAM, see note
hdul = mosaic(empty_sky(), exptime=3600)

obs = mosaic.settings
print("exptime:", obs["!OBS.exptime"], "s")
print("split into DIT x NDIT:", obs["!OBS.dit"], "s x", obs["!OBS.ndit"])
```

In the **NIR modes**, ScopeSim splits `exptime` into NDIT sub-exposures of
length DIT, so that the brightest pixel fills about 75 % of the detector's full
well. The **VIS modes** don't do this split:

```{code-cell} ipython3
mosaic_vis = sim.Simulation("MOSAIC", "MOS-LR-B", properties={"!INST.pixel_scale": 0.02})
hdul_vis = mosaic_vis(empty_sky(), exptime=3600)
print("DIT x NDIT:", mosaic_vis.settings["!OBS.dit"], "x", mosaic_vis.settings["!OBS.ndit"])
```

```{note}
The output FITS headers don't record DIT/NDIT, so read them from
`mosaic.settings` right after the run if you need them.
```

```{note}
**Memory.** ScopeSim samples the field inside the fibres on a 0.01″ grid by
default, which needs 2.5–9 GB of RAM per run (most for VIS and mIFU modes).
`properties={"!INST.pixel_scale": 0.02}` cuts this about 4x, to under 3 GB,
and changes the output by about 1 %. The other how-to pages use it too.
Write the dict out in each call: `Simulation` empties the `properties` dict
you pass, so a shared variable only works the first time.
```

```{warning}
To change the exposure time, call the simulation again with the new
`exptime`. `Simulation.readout(exptime=...)` currently fails for MOSAIC in
ScopeSim 0.12.0.
```

**See also:** [What does the output look like?](12_output_format_per_mode)
