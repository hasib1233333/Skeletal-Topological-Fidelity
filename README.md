# Skeletal Topological Fidelity (STF)

Code and results for the paper

> M. Hasibuzzaman and C.-Y. Yang, "Skeletal Topological Fidelity: A Structure-Preservation Benchmark for Evaluating Image Denoising Algorithms," submitted to *Signal, Image and Video Processing*.

STF is a reference-based score that measures how well a denoiser preserves the skeleton (medial axis) of the structures in an image. It combines two terms:

- **Branch Correspondence Score (BCS):** the F1 score of a Hungarian matching between the endpoints and junctions of the reference skeleton and those of the denoised skeleton.
- **Skeletal Persistence Distance (SPD):** the bottleneck distance between the zero-dimensional persistence diagrams of the distance transforms, capped at τ and mapped to [0, 1].

The two terms are combined by their harmonic mean. The paper also reports where STF fails: against binary ground truth (MPEG-7, Omniglot) it identifies the topologically best denoiser less often than PSNR, and on real camera noise (PolyU) it does not separate the denoisers. All numbers in the paper can be reproduced from the files in this repository.

## Repository layout

```
code/
  benchmark/      ImageNetV2 benchmark (120,000 rows)
    degrade.py            noise models (Gaussian, Poisson, speckle, salt-and-pepper)
    denoise_baselines.py  classical denoisers (Gaussian blur, median, NLM, wavelet, BM3D)
    skeleton_metrics.py   structure mask, skeleton, BCS, SPD and STF
    run_benchmark.py      runs the benchmark and writes one CSV row per combination
    analyze_results.py    figures and tables of the benchmark
    data_prep.py          downloads and prepares the image corpora
  experiments/    additional experiments
    revexp.py             seeded noise, learned denoisers, STF at several radii and
                          resolutions, ground-truth topology (clDice, Betti error), loaders
    run_rev.py            runs one corpus and writes one CSV row per combination
    nets/                 DnCNN, FFDNet and SwinIR network definitions from KAIR
  analysis/
    stf_analysis.ipynb    all statistical analyses and Fig. 2
results/
  benchmark/stf_results.csv   120,000 rows: image, noise type, level, denoiser,
                              PSNR, SSIM, BCS precision/recall/F1, raw SPD, normalised SPD, STF
  experiments/                mpeg7.csv, omniglot.csv, polyu_syn.csv, polyu_real.csv,
                              polyu_real_swinir.csv
  stats/                      summary tables behind the tables and figures of the paper
figures/
  tau_sensitivity.png         Fig. 2 of the paper
```

## Installation

```
pip install -r requirements.txt
```

Tested with Python 3.13 on CPU. Main package versions: PyWavelets 1.8, bm3d 4.0.3, GUDHI 3.13.

## Data

The datasets are public and are not included in this repository.

| Dataset | Source | Expected location |
|---|---|---|
| ImageNetV2 (matched frequency) | https://github.com/modestyachts/ImageNetV2 | `data/imagenetv2/images` |
| MPEG-7 CE-Shape-1 (Part B) | public MPEG-7 shape set | `data/mpeg7/B` (PNG files, any subfolders) |
| Omniglot | https://github.com/brendenlake/omniglot | `data/omniglot/images_background.zip` |
| PolyU real-world noisy images | https://github.com/csjunxu/PolyU-Real-World-Noisy-Images-Dataset | `data/polyu/repo/CroppedImages` |

Pretrained weights for the learned denoisers go in `data/weights/`:

- `dncnn_gray_blind.pth` and `ffdnet_gray.pth` from KAIR (https://github.com/cszn/KAIR);
- the SwinIR grayscale denoising model for σ = 25 (`004_grayDN_DFWB_s128w8_SwinIR-M_noise25.pth`, https://github.com/JingyunLiang/SwinIR), renamed to `swinir_gray_noise25.pth`.

## Usage

ImageNetV2 benchmark:

```
python code/benchmark/run_benchmark.py --data_dir data/imagenetv2/images --n_images 2000 \
    --noise_types gaussian poisson speckle saltpepper \
    --denoisers gaussian median nlm wavelet bm3d \
    --out results/benchmark/stf_results.csv --workers 6
```

Additional experiments (one corpus per call; `0 1` means worker 0 of 1):

```
python code/experiments/run_rev.py mpeg7 results/experiments/mpeg7.csv 0 1 --n 80 --levels high
python code/experiments/run_rev.py omniglot results/experiments/omniglot.csv 0 1 --n 80 --levels high
python code/experiments/run_rev.py polyu_syn results/experiments/polyu_syn.csv 0 1 --n 80 --levels medium --res 128,384
python code/experiments/run_rev.py polyu_real results/experiments/polyu_real.csv 0 1
```

Use `--denoisers` to choose the denoisers (for example `--denoisers swinir` for the SwinIR subset) and `--data` to point to another data folder. Runs can be interrupted and resumed.

Statistical analysis: open `code/analysis/stf_analysis.ipynb` from the repository root and run all cells. It reads the CSV files in `results/`, writes the summary tables to `results/stats/` and redraws `figures/tau_sensitivity.png`. It runs in under a minute on a laptop.

## Notes on reproducibility

- Noise in the ImageNetV2 benchmark was not seeded, so the exact noisy images cannot be regenerated; the stored results are complete. All additional experiments use seeded noise (seed derived from the image identifier, noise type and level).
- Default parameters: matching radius r = 6 pixels and persistence cap τ = 20 at 256 × 256.

## Citation

If you use this code, please cite the paper above. The citation will be updated after publication.

## Licence and third-party code

The network definitions in `code/experiments/nets/` are taken from KAIR (https://github.com/cszn/KAIR) and remain under their original licence.

## Contact

Md Hasibuzzaman, hsbuzzaman@gmail.com
