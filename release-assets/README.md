# Fruit Recognition ML - Setup Guide

## Quick Setup

### 1. Create Required Folders
```
Training/        # Training app (run it from here)
Testing/         # Inference app (run it from here)
data/
├── training/    # Your training images
│   ├── apple/   # Create folders for each fruit type
│   ├── banana/
│   └── orange/
└── test/        # Images for prediction
models/          # Trained models (auto-created)
```

### 2. Add Your Images
- Place training images in `data/training/[fruit-name]/`
- Place test images in `data/test/`
- Supported formats: .jpg, .jpeg, .png, .bmp, .gif, .tiff, .webp

### 3. Train Your Model
```bash
# Double-click, or run from inside the Training folder
cd Training
./Fruit.Recognition.MachineLearning.Training.exe
```

### 4. Test Predictions
```bash
# Double-click, or run from inside the Testing folder
cd Testing
./Fruit.Recognition.MachineLearning.Testing.exe
```

## Configuration

Edit `appsettings.json` to customize:
- Image resolution
- Dataset and model paths: each app has its own `appsettings.json` in its folder (`Training/`, `Testing/`), and the paths are relative to the folder you run it from. The packaged defaults (`../data/...`, `../models/...`) point at the `data/` and `models/` folders next to `Training/` and `Testing/`
- Training parameters

## System Requirements
- Windows 10/11 x64 or Linux x64
- 4GB RAM minimum
- No GPU required (training and inference run on CPU)

## Support
- Issues: https://github.com/luangrezende/fruit-recognition-net-ml/issues
- Documentation: https://github.com/luangrezende/fruit-recognition-net-ml
