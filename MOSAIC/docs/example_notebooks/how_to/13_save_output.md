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

# How do I save the output to a FITS file?

The simulation returns an `HDUList` in memory. Save it with astropy's
`writeto`, and read it back with `astropy.table.Table` (or `fits.open`):

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

```{code-cell} ipython3
import scopesim as sim
from astropy.table import Table
from scopesim.source.source_templates import empty_sky

hdul = sim.Simulation("MOSAIC", "MOS-LR-J")(empty_sky(), exptime=60)
hdul.writeto("mosaic_mos_lr_j.fits", overwrite=True)

spectrum = Table.read("mosaic_mos_lr_j.fits", hdu=1)
print(spectrum[:5])
```

```{danger}
**Don't use the `filename` argument of the simulation** (`mosaic(src,
"out.fits", ...)`). In ScopeSim 0.12.0 it writes a table header with the wrong
size, and astropy then warns that the file "may have been truncated"
([ScopeSim#1070](https://github.com/AstarVienna/ScopeSim/issues/1070)).
```

```{note}
The headers don't record the exposure settings (DIT/NDIT). If you need them
later, add them yourself before saving, e.g.
`hdul[0].header["EXPTIME"] = 3600`.
```

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: clean up the example file
from pathlib import Path
Path("mosaic_mos_lr_j.fits").unlink()
```

**See also:** [What does the output look like?](12_output_format_per_mode) ·
[Sky subtraction](14_sky_subtraction)
