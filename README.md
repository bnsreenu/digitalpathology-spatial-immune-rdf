# Spatial Immune Analysis from H&E
## Radial Distribution Function for Tumor Microenvironment Characterization

**DigitalSreeni Tutorial**

This repository contains the Colab/Jupyter notebook and supporting image for the tutorial on quantifying the spatial organization of immune cells relative to tumor nests in H&E stained tissue using the radial distribution function — without deep learning, without training data, and without special staining.

---

## Clinical motivation

Counting lymphocytes in a tumor biopsy is not enough. What matters is where they are relative to the tumor. The same lymphocyte count can correspond to completely different immune phenotypes with completely different clinical implications:

| Phenotype | Description | Immunotherapy response |
|---|---|---|
| **Hot (inflamed)** | Lymphocytes inside and around tumor nests | Generally good |
| **Excluded** | Lymphocytes at the nest boundary only | Intermediate, may need combination therapy |
| **Cold (desert)** | Lymphocytes sparse and distant | Poor |

The TIL score used in routine pathology scoring partially captures this but collapses all spatial information into a single number. The radial distribution function preserves the full spatial gradient at every distance scale.

---

## Method overview

The radial distribution function g(r) measures how lymphocyte density varies with distance from the tumor nest boundary, normalized by what you would expect from a random distribution:

$$g(r) = \frac{\rho(r)}{\rho_0}$$

- **g(r) > 1**: lymphocytes are enriched at this distance (active recruitment)
- **g(r) = 1**: random baseline
- **g(r) < 1**: lymphocytes are depleted (active exclusion or boundary crowding)

**Important methodological note:** this implementation uses the tumor nest boundary as the reference point, not individual tumor cell centroids. Centroid-based RDF gives the wrong result on mixed-population tissue because at short distances from a centroid you are still inside the nest, surrounded by other tumor cells rather than lymphocytes. The notebook demonstrates this explicitly.

**Pipeline:**

```
H&E image
    → Cellpose nucleus segmentation       (diameter = 15px)
    → Two-feature cell classification     (area + intensity)
    → Gaussian tumor nest mask            (sigma = 25px, threshold = 8% of peak)
    → Signed boundary distances           (negative = TIL, positive = stromal)
    → Normalize by available tissue area  (converts histogram to enrichment ratio)
    → RDF curve g(r) + immune phenotype
```

---

## Key results on the tutorial image

```
Total nuclei detected:     3997
Lymphocytes:               2591  (64.8%)
Tumor cells:                531  (13.3%)
Unclassified (stromal):     875  (21.9%)

TIL fraction (inside nest):   24.9%
Nest area:                    34.0% of image
Stroma area:                  66.0% of image

RDF results:
  Peak g(r):                  3.090  at distance 3px
  g(r) at 10px:               2.998
  g(r) at 50px:               1.315
  g(r) at 150px:              0.285
  g(r) at 250px:              0.090

Immune phenotype metrics:
  Short-range g(r)  (0-50px):    2.422
  Mid-range g(r)    (50-150px):  0.583
  Long-range g(r)   (>150px):    0.164

Classified phenotype: EXCLUDED
Interpretation: Lymphocytes strongly enriched at the nest boundary
                but depleted in the mid and distal stroma.
                Consistent with active exclusion mechanism.
```

---

## Running the notebook

Open directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bnsreenu/digitalpathology-spatial-immune-rdf/blob/main/RDF_immune_spatial_analysis.ipynb)

**Note on Cellpose and Colab:** Cellpose has several dependencies that can conflict with Colab's pre-installed PyTorch. If you encounter issues, run this cell before importing:

```python
!pip install cellpose --no-deps
!pip install fastremap tifffile fill_voids
```
You may have to install additional dependencies. 

If CUDA is not detected after installation, reinstall PyTorch with CUDA support before Cellpose:

```python
!pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
!pip install cellpose --no-deps
!pip install fastremap tifffile fill_voids
```

For a smoother experience, running locally in a conda environment with Cellpose pre-installed is recommended.

To run locally:

```bash
pip install cellpose numpy scipy scikit-image matplotlib pillow
jupyter notebook RDF_immune_spatial_analysis.ipynb
```

---

## Parameters

| Parameter | Value used | What it controls | How to adjust |
|---|---|---|---|
| `diameter` | 15px | Cellpose nucleus detection size | Match to lymphocyte nucleus size at your magnification |
| `AREA_THRESH` | 60px | Nucleus area boundary between lymphocytes and tumor cells | Adjust based on your cell size distribution histogram |
| `INTENSITY_THRESH` | 60 | Mean grayscale intensity boundary | Adjust based on your staining intensity |
| `NEST_SIGMA` | 25px | Gaussian smoothing for nest mask | Larger = smoother nest boundary |
| `NEST_THRESHOLD` | 0.08 | Fraction of peak density to define nest edge | Lower = larger nest region |
| `r_max` | 300px | Maximum distance to evaluate | Set to roughly the image half-width |
| `n_bins` | 50 | Number of distance bins | More bins = finer resolution, more noise |

---

## About the H&E image

The image used in this tutorial was generated using ChatGPT image generation with the following prompt:

> A realistic H&E (hematoxylin and eosin) stained histology image at 20x magnification showing invasive carcinoma with immune infiltration. The image should contain two or three irregular tumor nests with pleomorphic cells and prominent nuclei in the upper left and lower center of the field. The surrounding stroma should contain collagen fibers and fibroblasts. Critically, lymphocytes should be distributed non-uniformly: densely clustered immediately adjacent to the tumor nest boundaries forming a partial rim, moderately present in the peri-tumoral stroma within approximately 100 micrometers of the tumor edge, and sparse in the distal stroma further away. A few small capillaries visible in the stroma. Some lymphocytes should also be present within the tumor nests themselves (tumor infiltrating lymphocytes). Overall the immune distribution should look heterogeneous and realistic, not uniform. The color palette should be authentic H&E: blue-purple nuclei for both tumor cells and lymphocytes (lymphocyte nuclei are smaller and rounder and darker than tumor nuclei), pink cytoplasm and collagen, white background. No labels, no annotations, no scale bars, no text of any kind. Flat 2D microscopy view, sharp focus across the entire image, square crop. Include subtle staining variation across the field and occasional tissue processing artifacts such as small tissue folds or slight nuclear overlap to make it realistic.

---

## Note on the implementation

The RDF is implemented from scratch for transparency. The same computation is available in:
- `astropy.stats.RipleysKEstimator` (convert Ripley K to g via differentiation)
- `pointpats` (spatial point pattern analysis)
- `squidpy` (spatial omics toolkit with built-in RDF for spatial transcriptomics data)

For large-scale processing across many whole slide image patches, these libraries are recommended over the pure implementation shown here.

---

## References

- Galon J et al. (2006) Type, density, and location of immune cells within human colorectal tumors predict clinical outcome. *Science* 313(5795):1960-1964.

- Tumeh PC et al. (2014) PD-1 blockade induces responses by inhibiting adaptive immune resistance. *Nature* 515(7528):568-571.

- Binnewies M et al. (2018) Understanding the tumor immune microenvironment (TIME) for effective therapy. *Nature Medicine* 24(5):541-550.

- Bankhead P et al. (2017) QuPath: Open source software for digital pathology image analysis. *Scientific Reports* 7(1):16878.

---

## Related videos

This tutorial is part of the **Digital Pathology** playlist on the DigitalSreeni YouTube channel, which covers both classical and AI-based methods for histology image analysis.

A related tutorial using the structure tensor coherence map for collagen organization analysis is available at: [github.com/bnsreenu/digitalpathology-structure-tensor-coherence](https://github.com/bnsreenu/digitalpathology-structure-tensor-coherence)

Full playlist: [DigitalSreeni YouTube channel](https://www.youtube.com/@DigitalSreeni)

---

## License

MIT License. See LICENSE file for details.
