# fruit-recognition-net-ml

[![CI](https://github.com/luangrezende/fruit-recognition-net-ml/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/luangrezende/fruit-recognition-net-ml/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/luangrezende/fruit-recognition-net-ml)](https://github.com/luangrezende/fruit-recognition-net-ml/releases/latest)

Two .NET 8 console apps that train an image classifier with ML.NET from a folder of labeled images and then classify new images with the saved model. Training and inference run on CPU. Download Windows and Linux builds from the [latest release](https://github.com/luangrezende/fruit-recognition-net-ml/releases/latest).

```mermaid
flowchart LR
    A[data/training/&lt;class&gt;/ images] --> B[Training app]
    B --> C[Resize 64x64, extract RGB pixels,<br/>min-max normalize]
    C --> D[SDCA maximum entropy<br/>multiclass trainer]
    D --> E[Validation and test metrics]
    D --> F[(models/fruit-recognition-sdca.zip)]
    F --> G[Testing app]
    H[data/test/ images] --> G
    G --> I[Label and confidence per image]
```

## What it does

- Trains a multiclass classifier where each subfolder of the dataset folder is one class and the folder name is the label.
- Resizes images (64x64 by default), uses the normalized RGB pixels as features, and trains ML.NET `SdcaMaximumEntropy` with L1 0.1, L2 0.2 and 100 iterations.
- Splits the data into train, validation and test sets (defaults 50%, 20%, 30%), logs validation and test accuracy and log loss, and saves the model as a zip file.
- Classifies one image, or every image under a folder, and logs the predicted label with its confidence.

It does not use transfer learning or a pretrained network: the features are raw pixels.

## Quick start

Requirements: .NET 8 SDK, and your own labeled images. No dataset is included.

```bash
git clone https://github.com/luangrezende/fruit-recognition-net-ml.git
cd fruit-recognition-net-ml
# put training images in data/training/<class>/ (for example data/training/apple/)
# put images to classify in data/test/
cd src/Fruit.Recognition.MachineLearning.Training
dotnet run
cd ../Fruit.Recognition.MachineLearning.Testing
dotnet run
```

Run each app from its own project directory: `appsettings.json` and the relative paths are resolved from the current working directory. Both apps wait for a key press before exiting.

To skip the SDK, download a package from the [releases page](https://github.com/luangrezende/fruit-recognition-net-ml/releases/latest) (`fruit-recognition-windows-complete.zip` or `fruit-recognition-linux-complete.tar.gz`). The package layout (`Training/`, `Testing/`, `data/`, `models/`) is described in [release-assets/README.md](release-assets/README.md); the latest release, v1.0.2, predates the packaging fix on `main`, so its layout may differ.

## Usage

Training reads the dataset, validates it, trains, prints metrics and saves the model. Optional arguments override the configured paths:

```bash
dotnet run -- <datasetPath> <modelPath>
```

Testing loads the model and classifies images. With an image path it classifies only that image; otherwise it scans `TestImagesPath` recursively.

```bash
dotnet run -- <modelPath> [imagePath]
```

Image formats:

- Training reads `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.tif` and `.webp`, searched recursively inside each class folder.
- The batch scan in the Testing app reads only `.jpg`, `.jpeg`, `.png` and `.bmp`.

## Configuration

Each app reads its own `appsettings.json` from the working directory (the file is required) and accepts command-line overrides such as `--PathConfiguration:DatasetPath=...`. Defaults:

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

The Training `appsettings.json` also lists `Epochs`, `BatchSize`, `LearningRate`, `Architecture`, `UseTransferLearning`, `UseGpu`, `DeviceId` and `FallbackToCpu`. The code ignores them. See [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for every key.

## Project structure

```
src/
  Fruit.Recognition.MachineLearning.Domain/     data loading, training, prediction services and models
  Fruit.Recognition.MachineLearning.Training/   training app
  Fruit.Recognition.MachineLearning.Testing/    inference app
docs/CONFIGURATION.md                           configuration reference
release-assets/                                 template folders copied into release packages
.github/workflows/                              CI and release workflows
```

`data/` and the trained model files are git-ignored.

## What it does not do

- No GPU or CUDA support, and no transfer learning. Earlier entries in the [CHANGELOG](CHANGELOG.md) that mention GPU are marked there as inaccurate.
- No accuracy or speed figures are published for it. Metrics depend on your dataset and hardware; the Training app prints them after each run.
- No automated tests: the CI workflow restores and builds the solution only.

## Development

```bash
cd src
dotnet build Fruit.Recognition.MachineLearning.sln --configuration Release
```

Pushing a tag like `v1.0.3` runs the release workflow, which builds self-contained win-x64 and linux-x64 packages and attaches them to a GitHub release.

## License

MIT, see [LICENSE](LICENSE).
