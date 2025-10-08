# Modified HiFi-GAN Speech-to-Speech Translation System

## 🎯 Project Overview

This repository contains a complete Speech-to-Speech (S2ST) translation system built on Modified HiFi-GAN with ODConv and GRC+LoRA enhancements. The system provides real-time Spanish-to-English speech translation with improved quality and efficiency.

## 🏗️ Key Features

- **Enhanced Desktop Application**: GUI for real-time speech processing
- **Modified HiFi-GAN**: Improved vocoder with ODConv and GRC+LoRA
- **Speech-to-Speech Pipeline**: Complete ASR → Translation → TTS pipeline
- **Multi-model Comparison**: Compare original vs modified implementations
- **Professional Training System**: Comprehensive training pipeline
- **Defense System**: Validation and testing framework

## 📁 Repository Structure

```
Modified-Hifigan-Updated/
├── Important files - for tool/          # Core implementation files
│   ├── complete_s2st_pipeline.py        # Main S2ST pipeline
│   ├── enhanced_desktop_app.py          # Desktop GUI application
│   ├── modified_hifigan.py              # Enhanced HiFi-GAN model
│   ├── requirements_s2st.txt            # Python dependencies
│   ├── colab_complete_training*.py      # Training scripts
│   └── test_*.py                        # Testing and validation
├── Original Streamspeech/               # Base StreamSpeech reference
├── utils/                               # Utility functions
├── diagnostics/                         # System diagnostics
├── Thesis_Development_Files/            # Documentation and reports
└── config.json                          # Main configuration
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- CUDA 11.8+ (for GPU acceleration)
- 8GB+ RAM recommended
- 5GB+ free disk space

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/LeoTheAlcaraz/Modified-Hifigan-Updated.git
   cd Modified-Hifigan-Updated
   ```

2. **Install dependencies:**
   ```bash
   cd "Important files - for tool"
   pip install -r requirements_s2st.txt
   ```

3. **Run the desktop application:**
   ``bash
   python enhanced_desktop_app.py
   ```

### Alternative: Run the complete pipeline
```bash
python complete_s2st_pipeline.py
```

## 💻 Usage

### Desktop Application
The enhanced desktop application provides:
- Real-time audio input/output
- Model selection (Original vs Modified)
- Performance metrics display
- Audio file processing

### Command Line Pipeline
For batch processing or integration:
```python
from complete_s2st_pipeline import S2STPipeline

pipeline = S2STPipeline()
output_audio = pipeline.translate_speech("input.wav", "es", "en")
```

## 🔧 Training

To train your own models:

1. **Prepare your dataset** (place in appropriate directory)
2. **Run training script:**
   ```bash
   python colab_complete_training_final_working.py
   ```

## 📊 System Components

- **ASR**: Whisper-based Spanish speech recognition
- **Translation**: Helsinki-NLP Spanish-English models
- **TTS**: Modified HiFi-GAN with ODConv and GRC+LoRA
- **GUI**: Tkinter-based desktop interface

## 🧪 Testing

Run the test suite:
```bash
python test_final_system.py
python test_defense_final.py
```

## 📄 Documentation

- See `Thesis_Development_Files/` for detailed documentation
- Check `diagnostics/` for system reports
- Review `FINAL_STATUS_REPORT.md` for current status

## 🤕 Contributing

This is an academic research project. For questions or collaboration:
- Create issues for bugs or feature requests
- Follow the existing code structure
- Ensure all tests pass before submitting

## 📜 License

Academic research project - see institution guidelines.

## 🙏 Acknowledgments

Built upon:
- StreamSpeech frameworh
- HiFi-GAN vocoder
- Hugging Face Transformers
- OpenAI Whisper

---

**Note**: This system requires trained models to function. Some model files may need to be downloaded separately due to size constraints.