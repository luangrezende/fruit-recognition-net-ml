# Fruit Recognition ML

![Build](https://img.shields.io/github/actions/workflow/status/luangrezende/fruit-recognition-net-ml/ci-cd.yml)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![ML.NET](https://img.shields.io/badge/ML.NET-4.0-FF6F00)
![License](https://img.shields.io/badge/License-MIT-green)

A **CPU-based image classification system** built with **.NET 8 and ML.NET**, designed for **simple, reproducible training and inference** using structured datasets.

The project focuses on **performance, reproducibility, and clean separation between training and inference**, avoiding experimental abstractions and unnecessary framework complexity.

---

## Overview

This repository contains a complete pipeline for **image-based classification**, covering:
- Dataset ingestion
- Model training
- Evaluation
- Batch inference

The solution is split into **independent executables** for training and testing, allowing deterministic runs and simplified deployment.

The implementation targets **practical ML workloads** rather than academic experimentation.

---

## Key Characteristics

- CPU-only training and inference (no GPU or CUDA support)
- ML.NET 4.0 with SDCA-based classification
- Deterministic, repeatable runs via JSON configuration
- No runtime dependencies beyond the generated binaries
- Cross-platform .NET 8 code (Windows / Linux builds are produced by the release workflow)

---

## Project Structure

```
fruit-recognition-net-ml/
├── src/
│   ├── Fruit.Recognition.MachineLearning.Domain/     # ML domain, services and data models
│   ├── Fruit.Recognition.MachineLearning.Training/   # Training application
│   └── Fruit.Recognition.MachineLearning.Testing/    # Inference application
├── data/                                             # You create this (git-ignored)
│   ├── training/<class>/                             # Training images, one folder per class
│   └── test/                                         # Images to classify
├── models/                                           # Trained model artifacts
├── docs/CONFIGURATION.md                             # Configuration reference
├── release-assets/                                   # Template files shipped in release packages
└── .github/                                          # CI/CD workflows
```

---

## Getting the Dataset

No dataset is included or referenced by this repository. Supply your own images:

- Put training images in `data/training/<class>/` (for example `data/training/apple/`, `data/training/banana/`).
- Put images to classify in `data/test/`.
- Supported formats: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.tif`, `.webp`.

---

## Dataset Model

- Images are loaded recursively from directories
- Folder names define class labels
- Each immediate subfolder of the dataset path is one class (images may be nested deeper inside it)
- Multiple image formats supported

This allows the same pipeline to be reused for **custom classification problems** without code changes.

---

## Configuration

Runtime behavior is driven by `appsettings.json` in each application project. See [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for every key, including the ones the code currently ignores.

### Training Configuration (Example)

```json
{
  "ModelConfiguration": {
    "ImageWidth": 64,
    "ImageHeight": 64,
    "TestFraction": 0.3,
    "ValidationFraction": 0.2,
    "Seed": 123
  },
  "PathConfiguration": {
    "DatasetPath": "../../data/training",
    "ModelPath": "../../models/fruit-recognition-sdca.zip",
    "TestImagesPath": "../../data/test"
  }
}
```

The shipped `appsettings.json` also lists `Epochs`, `BatchSize`, `LearningRate`, `Architecture`, `UseTransferLearning`, `UseGpu`, `DeviceId` and `FallbackToCpu`; the code ignores them. The SDCA trainer is configured in `ModelTrainerService` (L1 0.1, L2 0.2, 100 iterations).

---

## Usage

Both applications load `appsettings.json` from the **current working directory** and resolve relative paths from it, so run them from their project directory. With the default configuration, `../../data` and `../../models` then point at the repository root.

### Training

```bash
cd src/Fruit.Recognition.MachineLearning.Training
dotnet run
```

Optional arguments override the configured paths: `dotnet run -- <datasetPath> <modelPath>`.

This process:
- Validates and scans the dataset
- Trains an SDCA multiclass classifier on CPU
- Outputs validation and test metrics
- Persists the trained model

---

### Inference

```bash
cd src/Fruit.Recognition.MachineLearning.Testing
dotnet run
```

Optional arguments: `dotnet run -- <modelPath> [imagePath]`. With an image path, only that image is classified; otherwise every image under `TestImagesPath` is.

This process:
- Loads a trained model
- Runs predictions on the test images
- Outputs classification results with confidence scores

---

## Performance (Reference Figures)

| Metric | Value |
|------|------|
| Accuracy | ~95% |
| Training time | ~12s |
| Inference throughput | ~390 images/sec |
| Dataset size | ~4.6k images |

These figures were recorded by the author on earlier runs and were not re-measured for this update. Training runs on CPU, so results vary with hardware, dataset quality and configuration.

---

## Build & CI

The repository uses **GitHub Actions** for:
- Continuous integration
- Cross-platform builds
- Release packaging

Releases are versioned via Git tags.

---

## Scope and Intent

This project is not intended as:
- A general-purpose AutoML framework
- A deep learning research platform
- A plug-and-play production ML service

It is intended as:
- A small ML.NET reference
- A reproducible training/inference pipeline
- A practical example of CPU-based image classification with ML.NET

---

## License

MIT License.
