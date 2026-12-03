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

# What does the simulation output look like?

A simulation returns an `astropy.io.fits.HDUList`: an empty primary HDU plus
one table. **MOS modes** sum the 7 fibres of the bundle into one spectrum,
giving a table with one row per wavelength pixel:

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

```{code-cell} ipython3
import matplotlib.pyplot as plt
import scopesim as sim
from scopesim.source.source_templates import empty_sky

mos = sim.Simulation("MOSAIC", "MOS-LR-J", properties={"!INST.pixel_scale": 0.02})  # ~4x less RAM
hdul = mos(empty_sky(), exptime=60)
hdul.info()
print(hdul[1].columns)
```

**mIFU modes** keep the fibres separate: one row per fibre, with its position
on the sky and its whole spectrum stored as arrays:

```{code-cell} ipython3
ifu = sim.Simulation("MOSAIC", "mIFU-LR-H", properties={"!INST.pixel_scale": 0.02})
fibres = ifu(empty_sky(), exptime=60)[1].data
print(len(fibres), "fibres, columns:", fibres.columns.names)
print("first fibre:", fibres["id"][0], "at x, y =", fibres["x"][0], fibres["y"][0], "arcsec")

plt.plot(fibres["wavelength"][0], fibres["spectrum"][0], lw=0.5)
plt.xlabel("Wavelength [um]"); plt.ylabel("Counts [adu]");
```

The format is set by `!OBS.output_format`: `"collapse1d"` (MOS default),
`"table"` (mIFU default) or `"image"` (a pseudo-detector image, one fibre per
row). To get the individual MOS fibres, set it when creating the simulation:

```{code-cell} ipython3
mosaic = sim.Simulation("MOSAIC", "MOS-LR-J", properties={"!OBS.output_format": "table",
                                                          "!INST.pixel_scale": 0.02})
print(len(mosaic(empty_sky(), exptime=60)[1].data), "fibres")
```

```{danger}
**The spectra are in adu and include the sky.** Nothing is flux-calibrated or
sky-subtracted. See [Sky subtraction](14_sky_subtraction).
```

```{warning}
Set `!OBS.output_format` via `properties=` when creating the `Simulation`.
Changing `mosaic.settings["!OBS.output_format"]` afterwards is silently
ignored.
```

**See also:** [Save the output](13_save_output) ·
[Fibre footprints](11_fibre_footprints)
