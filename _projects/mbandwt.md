---
layout: single
title: "mbandwt: M-Band Transform Experiments"
description: "A Python library for experimenting with M-band filter banks, multilevel signal transforms, and reconstruction."
date: 2026-10-13
display_date: "Mar–Oct 2026"
category: project
kind: "Software project"
materials: "Python code, examples, numerical experiments, and a companion exposition"
primary_label: "View source code"
primary_url: "https://github.com/JiayuEllieSu/mbandwt"
secondary_label: "Read exposition (PDF)"
secondary_url: "https://github.com/JiayuEllieSu/mbandwt/blob/main/docs/paper/mband_wavelets.pdf"
classes: wide
author_profile: true
---

{% include work-meta.html %}

**mbandwt** is a Python project I started while learning about wavelets and multirate signal processing. A typical discrete wavelet transform separates a signal into two channels at each level. I wanted to see how the same ideas work with *M* channels, and what it takes to reconstruct the original signal from the resulting coefficients.

The project began with a one-level orthogonal cosine *block* transform in NumPy. I later expanded it to experiment with overlapping finite impulse response (FIR) filter banks and multilevel M-band decomposition. The block transform remains as a simpler example; it is not itself an overlapping wavelet filter bank.

## What it includes

- **M-channel FIR filter banks:** analysis filters split a signal into downsampled subbands; synthesis filters combine them to reconstruct the signal.
- **Multilevel transforms:** `wavedec` recursively decomposes the approximation channel, and `waverec` reverses the process.
- **Polyphase analysis:** matrix representations and numerical checks for perfect reconstruction, including gain and delay.
- **Filter families:** two-channel Haar and Daubechies examples, plus M-channel cosine, lapped, and paraunitary constructions.
- **Experiments:** frequency responses, coefficient energies, boundary extension, padding, and reconstruction error.


## Expository paper

I wrote a companion exposition, *From Fourier Analysis to M-Band Wavelets: Multiresolution and Perfect-Reconstruction Filter Banks* (October 2026). It develops the Haar and Daubechies transforms from orthogonal decompositions, extends the discussion to general M-band FIR filter banks, and examines vanishing moments, polyphase matrices, and perfect reconstruction. The final sections explain how these ideas appear in `mbandwt`, with numerical illustrations of frequency responses and multilevel signal decomposition.

**[Read the exposition (PDF)](https://github.com/JiayuEllieSu/mbandwt/blob/main/docs/paper/mband_wavelets.pdf)**  
[LaTeX source](https://github.com/JiayuEllieSu/mbandwt/blob/main/docs/paper/mband_wavelets.tex) | [Reproduce the figures](https://github.com/JiayuEllieSu/mbandwt/blob/main/docs/paper/generate_figures.py)

## Installation

With Python 3.9 or newer, install [version 0.1.1](https://github.com/JiayuEllieSu/mbandwt/releases/tag/v0.1.1) from GitHub. Pip installs NumPy and SciPy automatically.

```bash
python -m pip install https://github.com/JiayuEllieSu/mbandwt/releases/download/v0.1.1/mbandwt-0.1.1-py3-none-any.whl
```

## Example: three bands, four levels

```python
import numpy as np
from mbandwt import wavedec, waverec
from mbandwt.families import mlt

bank = mlt(3)
signal = np.random.default_rng(4).normal(size=486)

coeffs = wavedec(signal, bank, level=4, mode="periodic")
recovered = waverec(coeffs)

print("levels:", coeffs.level)
print("max error:", np.max(np.abs(signal - recovered)))
```

The example uses a three-channel lapped filter bank. Each level decomposes only the approximation channel, leaving the other two channels as detail coefficients. The inverse combines the saved bands in reverse order.

## What I was interested in

The main questions were how the number and design of filters affect the decomposition, how boundary handling changes coefficient lengths, and how to tell whether analysis followed by synthesis actually reconstructs the input. I also experimented with polyphase conditions for perfect reconstruction rather than relying only on a small numerical error in a single test signal.

The library is an **experimental learning project**, not production signal-processing software. In particular, a custom filter bank is not guaranteed to have perfect reconstruction merely because it has *M* analysis and synthesis filters.

**[View the code on GitHub](https://github.com/JiayuEllieSu/mbandwt)**

The repository includes [installation instructions and examples](https://github.com/JiayuEllieSu/mbandwt#readme), [multilevel analysis code](https://github.com/JiayuEllieSu/mbandwt/blob/main/examples/multilevel_analysis.py), and [mathematical conventions](https://github.com/JiayuEllieSu/mbandwt/blob/main/docs/conventions.md).


## Citing the software

Su, Jiayu Ellie (2026). *[mbandwt: M-Band Discrete Wavelet Transforms and Perfect-Reconstruction Filter Banks in Python](https://github.com/JiayuEllieSu/mbandwt/releases/tag/v0.1.1)* (version 0.1.1). Zenodo. [10.5281/zenodo.25617503](https://doi.org/10.5281/zenodo.25617503)

[Download the citation file](https://github.com/JiayuEllieSu/mbandwt/raw/main/CITATION.cff)
