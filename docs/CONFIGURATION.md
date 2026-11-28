# Configuration

Both applications read `appsettings.json` from the **current working directory** (the file is required) and also accept command-line overrides such as `--PathConfiguration:DatasetPath=...`. Relative paths are resolved against the current working directory.

## ModelConfiguration (Training only)

| Key | Default in `appsettings.json` | Used | Description |
|-----|------------------------------|------|-------------|
| `ImageWidth` | 64 | Yes | Width images are resized to before feature extraction |
| `ImageHeight` | 64 | Yes | Height images are resized to before feature extraction |
| `TestFraction` | 0.3 | Yes | Fraction of the data held out for the final test evaluation |
| `ValidationFraction` | 0.2 | Yes | Fraction of the data held out for validation (overfitting check) |
| `Seed` | 123 | Yes | Seed for `MLContext` and the data splits |
| `Epochs` | 100 | No | Ignored. SDCA uses a fixed `maximumNumberOfIterations: 100` in code |
| `BatchSize` | 32 | No | Ignored |
| `LearningRate` | 0.001 | No | Ignored |
| `Architecture` | `Anti-Overfitting-SDCA` | No | Ignored (label only) |
| `UseTransferLearning` | true | No | Ignored |
| `UseGpu` | true | No | Ignored. Training runs on CPU only |
| `DeviceId` | 0 | No | Ignored |
| `FallbackToCpu` | false | No | Ignored |
| `ProcessorCount` | (not set) | No | Ignored |

## PathConfiguration

| Key | Default | Used by | Description |
|-----|---------|---------|-------------|
| `DatasetPath` | `../../data/training` | Training | Folder with one subfolder per class, each holding that class's images |
| `ModelPath` | `../../models/fruit-recognition-sdca.zip` | Training, Testing | Where the trained model is written (Training) or read from (Testing) |
| `TestImagesPath` | `../../data/test` | Testing | Folder scanned recursively for images to classify |

With the defaults, run each application from its own project directory (`src/Fruit.Recognition.MachineLearning.Training` or `.Testing`), so `../../` resolves to the repository root.

## Command-line arguments

- Training: `[datasetPath] [modelPath]` override `DatasetPath` and `ModelPath`.
- Testing: `[modelPath] [imagePath]` override `ModelPath`; when `imagePath` is given, only that image is classified instead of scanning `TestImagesPath`.

Supported image extensions: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.tif`, `.webp`.
