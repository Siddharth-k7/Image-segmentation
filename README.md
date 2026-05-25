# Image Segmentation

One-line version: YOLO and Detectron2 image segmentation notebooks for learning how models find object pixels, not just object boxes.

<p align="center">
  <img src="assets/banner.png" alt="Image Segmentation banner" width="900">
</p>

<p align="center">
  <a href="https://github.com/Siddharth-k7/Image-segmentation/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/Siddharth-k7/Image-segmentation/ci.yml?branch=main&style=for-the-badge&label=CI" alt="CI status">
  </a>
  <img src="https://img.shields.io/badge/tests-unittest-22C55E?style=for-the-badge" alt="Tests">
  <img src="https://img.shields.io/badge/coverage-not%20tracked-lightgrey?style=for-the-badge" alt="Coverage">
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="MIT license">
  <img src="https://img.shields.io/badge/version-v0.1.0-7C3AED?style=for-the-badge" alt="Version">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/YOLO-111827?style=for-the-badge" alt="YOLO">
  <img src="https://img.shields.io/badge/Detectron2-2563EB?style=for-the-badge" alt="Detectron2">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## What It Does

This repo collects my image segmentation practice notebooks:

- YOLO image segmentation basics
- YOLO custom segmentation training
- Detectron2 segmentation basics
- Detectron2 custom segmentation training

It is useful because segmentation is the next step after detection. Detection says "there is an object here." Segmentation says "these exact pixels belong to it." Very picky, very useful.

## Demo Preview

<p align="center">
  <img src="assets/segmentation-reel.gif" alt="Image segmentation practice reel" width="760">
</p>

<p align="center">
  <img src="assets/detectron2-segmentation-output.png" alt="Detectron2 segmentation output" width="360">
  <img src="assets/yolo-segmentation-output.jpg" alt="YOLO segmentation output" width="360">
</p>

## Quick Start

Clone the repo:

```bash
git clone https://github.com/Siddharth-k7/Image-segmentation.git
cd Image-segmentation
```

Install common notebook tools:

```bash
pip install jupyter numpy pandas matplotlib opencv-python ultralytics
```

Open the notebooks:

```bash
jupyter notebook
```

Detectron2 setup can be environment-specific, especially with CUDA. Follow the official docs if a notebook needs Detectron2 installed.

## Repo Structure

```text
.
├── assets/       # banner, GIF, and notebook output previews
├── docs/         # project notes
├── notebooks/    # YOLO and Detectron2 segmentation notebooks
├── tests/        # lightweight repository checks
├── .github/      # GitHub Actions CI
├── CHANGELOG.md
├── LICENSE.md
└── README.md
```

## Topics And Files

| Topic | File |
| --- | --- |
| YOLO custom image segmentation training | `notebooks/Copy_of_Custom_Training_YOLO_Image_Segmentation.ipynb` |
| Detectron2 custom segmentation training | `notebooks/Custom_Training_Detectron2_Segmentation_Notebook (1).ipynb` |
| Detectron2 segmentation basics | `notebooks/Getting_Started_with_Detectron2_Segmentation.ipynb` |
| YOLO image segmentation basics | `notebooks/Getting_Started_YOLO_Image_Segmentation.ipynb` |

## Quality Signals

- GitHub Actions CI runs on pushes and pull requests.
- Tests check expected files and guard against huge accidental commits.
- Large model weights, datasets, virtual environments, cache files, and temporary files are ignored.
- Version starts at `v0.1.0`; changes are tracked in `CHANGELOG.md`.

## Links

- Repo: https://github.com/Siddharth-k7/Image-segmentation
- Docs: [docs/overview.md](docs/overview.md)
- Ultralytics docs: https://docs.ultralytics.com/
- Detectron2 docs: https://detectron2.readthedocs.io/
- OpenCV docs: https://docs.opencv.org/
- Live demo: not hosted; the GIF and notebook outputs above are the visual demo.

## License

MIT License. See [LICENSE.md](LICENSE.md).

