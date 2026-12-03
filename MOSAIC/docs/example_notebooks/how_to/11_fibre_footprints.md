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

# Where do the fibres sit on my source?

Only light falling into a fibre is simulated. Each mode's fibre positions
(in arcsec, relative to the source plane's origin) are in the "Aperture List"
of its trace file. The MOS modes use a bundle of 7 fibres, the mIFU a bundle of
169:

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

```{code-cell} ipython3
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle
from astropy.table import Table
import scopesim as sim
from scopesim.utils import find_file

fig, axes = plt.subplots(1, 2, figsize=(9, 4.5))
for ax, mode in zip(axes, ["MOS-LR-J", "mIFU-LR-H"]):
    sim.Simulation("MOSAIC", mode)                        # makes the mode's files findable
    fibres = Table.read(find_file(f"TRACE_{mode}.fits"), hdu="Aperture List")
    for f in fibres:
        ax.add_patch(Rectangle((f["left"], f["bottom"]), f["right"] - f["left"],
                               f["top"] - f["bottom"], fill=False))
    width = (fibres["right"] - fibres["left"]).mean()
    ax.set(xlim=(-1.3, 1.3), ylim=(-1.3, 1.3), aspect="equal", xlabel="x [arcsec]",
           title=f'{mode}: {len(fibres)} fibres of {width:.2f}"')
```

To check what a source puts into the fibres, draw the same rectangles on the
axes returned by `src.plot()`, or over an `imshow` of an extended source's
image.

```{note}
The bundle is centred on (0, 0). The PSF (by default a 0.2″ FWHM Gaussian,
not a real MOAO PSF) spreads a point source over several MOS fibres, and a
galaxy with r<sub>eff</sub> ≳ 0.3″ is larger than the MOS bundle.
```

**See also:** [Combine several Sources](10_combine_sources) ·
[3D cube sources](09_3d_cube_source)
