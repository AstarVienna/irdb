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

# How do I make an extended (Sersic) galaxy?

`scopesim_templates.extragalactic.galaxy` makes a Sersic-profile image with
one spectrum everywhere, scaled so the **total** magnitude matches `amplitude`.
It redshifts the template for you via `z`.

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
import scopesim_templates as sim_tp

pixel_scale = 0.02                                  # [arcsec] model sampling
gal = sim_tp.extragalactic.galaxy("kc96/s0", z=0.5, amplitude=23 * u.ABmag,
                                  filter_curve="r", pixel_scale=pixel_scale,
                                  r_eff=0.3, n=1, ellip=0.4, theta=np.deg2rad(30))

img = gal.fields[0].data
half = img.shape[0] * pixel_scale / 2
plt.imshow(np.log10(img), origin="lower", extent=[-half, half, -half, half])
plt.xlabel("x [arcsec]"); plt.ylabel("y [arcsec]"); plt.colorbar(label="log weight");
```

```{note}
`r_eff` is in arcsec, `theta` (position angle) is in **radians**, and the image
is `extend` × `r_eff` wide (default 3). Use a `pixel_scale` well below the
fibre size (0.14–0.18″).
```

```{warning}
The extended-source classes of scopesim-targets (`Sersic`, `Disk`, …) don't
work with MOSAIC in scopesim-targets 0.3.0: `to_source()` asks the optical
train for a `pixel_scale`, which a fibre spectrograph doesn't define.
```

**See also:** [3D cube sources](09_3d_cube_source) ·
[Fibre footprints](11_fibre_footprints)
