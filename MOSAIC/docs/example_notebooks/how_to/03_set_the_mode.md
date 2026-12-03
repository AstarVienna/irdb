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

# How do I set the observing mode?

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

Pass the mode name as the second argument when you create the `Simulation`.
Without one, you get the default mode, `MOS-LR-R`.

```{code-cell} ipython3
import scopesim as sim

mosaic = sim.Simulation("MOSAIC", "MOS-LR-J")
print(mosaic.mode)
```

To use a different mode, create a new `Simulation`. Each one builds its own
optical model, so you can keep several side by side:

```{code-cell} ipython3
mosaic_vis = sim.Simulation("MOSAIC", "MOS-LR-B")
mosaic_ifu = sim.Simulation("MOSAIC", "mIFU-LR-H")
print(mosaic.mode, mosaic_vis.mode, mosaic_ifu.mode)
```

```{note}
Mode names are case-sensitive: `mIFU-LR-H`, not `MIFU-LR-H`. A name that
doesn't exist (e.g. `MOS-LR-K`) raises
`ValueError: mode 'MOS-LR-K' was not recognised`. See
[Which modes exist?](02_list_modes) for the full list.
```

**See also:** [Which modes exist?](02_list_modes) ·
[How do I set the exposure time?](04_exposure_time)
