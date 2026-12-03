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

# How do I make a point source with a given magnitude?

`scopesim_templates.misc.point_source` takes a spectrum (a
[speXtra](https://spextra.readthedocs.io) template name or a `synphot`
spectrum), scales it to a magnitude in a filter, and returns a ScopeSim
`Source` at position `(x, y)` in arcsec:

```{code-cell} ipython3
:tags: [remove-cell]

# Hidden in the rendered docs: keep ScopeSim log lines out of the page output
import scopesim
scopesim.set_console_log_level("ERROR")
```

```{code-cell} ipython3
import astropy.units as u
import matplotlib.pyplot as plt
import scopesim_templates as sim_tp

star = sim_tp.misc.point_source(sed="pickles/g2v", amplitude=22 * u.ABmag,
                                filter_curve="r", x=0, y=0)

spec = star.spectra[0]                    # the scaled spectrum ScopeSim will use
wave = spec.waveset[(spec.waveset > 3500 * u.AA) & (spec.waveset < 19000 * u.AA)]
plt.plot(wave.to(u.um), spec(wave, flux_unit="flam"))
plt.xlabel("Wavelength [um]")
plt.ylabel(r"$f_\lambda$ [erg s$^{-1}$ cm$^{-2}$ Å$^{-1}$]");
```

```{warning}
**Always give magnitudes with units.** `u.ABmag` is AB and `u.mag` is Vega.
A plain number is read as AB by scopesim-templates but as **Vega** by
scopesim-targets, so the same `22` means different fluxes in the two packages.
```

```{note}
The filter must lie completely inside the template's wavelength range,
otherwise synphot raises `PartialOverlap` or `DisjointError`. Filter names are
those of speXtra / the SVO filter service: `"r"` is SDSS r, `"R"` is
Johnson-Cousins R (broader).
```

**See also:** [scopesim-templates docs](https://scopesim-templates.readthedocs.io) ·
[Redshifted templates](06_redshifted_template) ·
[Emission-line sources](07_emission_line_source)
