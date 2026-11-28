# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Fixed
- Documentation: correct earlier claims of GPU/CUDA acceleration. Training uses ML.NET `SdcaMaximumEntropy`, which runs on CPU only, and no GPU package is referenced. The 1.0.0 entries below that mention GPU/CUDA are kept as historical record and are inaccurate.
- Removed hardcoded "RTX 4090 detected" and "ResNetV2101" log messages; training logs now say SDCA on CPU.
- Removed the `ML_USE_GPU` environment variable assignment, which had no effect.
- Configuration keys `UseGpu`, `DeviceId`, `FallbackToCpu`, `Architecture`, `UseTransferLearning`, `Epochs`, `BatchSize`, `LearningRate` and `ProcessorCount` are ignored by the code (documented in `docs/CONFIGURATION.md`).
- `appsettings.json` paths use forward slashes and point at the repository-root `data/` and `models/` folders when run from the project directory; default model file renamed to `fruit-recognition-sdca.zip`.
- Complete release packages: Training and Testing now ship in their own folders, each with its own `appsettings.json` (before, one overwrote the other), and the packaged paths point at the `data/` and `models/` folders next to them.

### Added
- CI/CD pipeline with GitHub Actions
- Cross-platform builds (Windows, Linux)
- Automated releases

## [1.0.0] - Initial Release

### Added
- GPU-accelerated ML training with ML.NET 4.0
- SDCA algorithm with anti-overfitting measures
- Flexible image loading with recursive directory scanning
- Support for multiple image formats
- Cross-platform compatibility
- Training and Testing applications

### Performance
- 95%+ accuracy on balanced datasets
- GPU training with CUDA support
- Batch processing capabilities
