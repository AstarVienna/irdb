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

# Which observing modes exist, and what wavelengths do they cover?

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

The MOSAIC package has 12 modes: fibre MOS in the visible (`MOS-*-B/R`) and
near-infrared (`MOS-*-J/H`), and the NIR multi-object IFU (`mIFU-*`). `LR` and
`HR` stand for low and high spectral resolution. The wavelength range of each
mode is defined by its spectral trace file:

```{code-cell} ipython3
import numpy as np
import matplotlib.pyplot as plt
from astropy.io import fits
import scopesim as sim
from scopesim.utils import find_file

modes = sim.Simulation("MOSAIC").settings.modes_dict

fig, ax = plt.subplots(figsize=(8, 4))
for i, mode in enumerate(modes):
    with fits.open(find_file(f"TRACE_{mode}.fits")) as hdul:
        wave = np.concatenate([hdu.data["wavelength"] for hdu in hdul[3:]])
    ax.barh(i, wave.max() - wave.min(), left=wave.min())
    print(f"{mode:10s} {wave.min():.3f} - {wave.max():.3f} um")
ax.set_yticks(range(len(modes)), list(modes))
ax.set_xlabel("Wavelength [um]");
```

**See also:** [How do I set the mode?](03_set_the_mode)
