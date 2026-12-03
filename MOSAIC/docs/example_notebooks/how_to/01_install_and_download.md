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

# How do I install ScopeSim and get the MOSAIC package?

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

ScopeSim is the simulation engine; the MOSAIC *instrument package* (from the
IRDB) holds the optical model. Install ScopeSim from PyPI (ScopeSim ≥ 0.12
needs Python ≥ 3.12):

```bash
pip install scopesim scopesim-templates scopesim-targets
```

That's all. The first time you create a MOSAIC `Simulation`, ScopeSim notices
the instrument package is missing and downloads it, together with the
`Armazones` (site) and `ELT` (telescope) packages, into `./inst_pkgs/` in your
working directory. Later runs reuse the local copy.

```{code-cell} ipython3
import scopesim as sim

mosaic = sim.Simulation("MOSAIC", "MOS-LR-J")
sim.bug_report()
```

```{note}
Always paste the output of `sim.bug_report()` into bug reports or help-desk
emails. It tells us exactly which versions you are running.
```

```{warning}
ScopeSim only checks that the `MOSAIC` folder exists. It won't update an old
copy, and it won't fetch `ELT` or `Armazones` if `MOSAIC` is already there.
To update, delete `./inst_pkgs/` and run again.
```

```{admonition} Side note: the older, manual way
:class: dropdown
Older notebooks download the packages explicitly and/or point ScopeSim at a
shared package folder. Both still work, e.g. if you keep one `inst_pkgs`
folder for several projects:

    sim.download_packages(["Armazones", "ELT", "MOSAIC"])
    sim.set_inst_pkgs_path("path/to/inst_pkgs")
```

**See also:** [ScopeSim docs](https://scopesim.readthedocs.io) ·
[Which modes exist?](02_list_modes)
