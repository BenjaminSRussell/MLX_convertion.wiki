# MLX_convertion Home  
## Overview  
MLX_convertion is a toolkit for converting natural language inference (NLI) models to an 8‑bit quantized format using Apple's MLX framework. It aims to enable efficient deployment of models on Apple Silicon by converting PyTorch or Hugging Face transformer models into an optimized format.  

This repository currently lacks a README file and the project name is spelled 'MLX_convertion'. It may be worth renaming the repository to 'MLX_conversion' for clarity, and adding a detailed README.  

## Installation  
Make sure you have Python 3.8+ running on Apple Silicon (M1/M2) with MLX installed. Use the requirements files to install dependencies:  
```
pip install -r requirements.txt  
# or use stable versions  
pip install -r requirements-stable.txt  
```  
You may also run `python scripts/check_compatibility.py --fix` to automatically install tested stable versions.  

## Usage  
The repository contains scripts for converting language models and encoder models to MLX format:  
- `scripts/convert_pytorch.py`: convert decoder-only or encoder-decoder language models (e.g., GPT‑style) from PyTorch.  
- `scripts/convert_encoder.py`: convert encoder-only models (e.g., BERT, RoBERTa) to MLX.  
- Use `test_encoder_conversion.sh` to verify the conversion of encoder models.  

To convert a model:  
```
python scripts/convert_pytorch.py --model <model_name> --bits 8 --output_dir <out_dir>  
```
Replace `<model_name>` with the Hugging Face model identifier. See `docs/ENCODER_MODELS.md` for more details on encoder models.  

## Troubleshooting  
If you encounter version conflicts or compilation errors, consult the `TROUBLESHOOTING.md` file. You can run the diagnostics script:  
```
python scripts/check_compatibility.py --fix  
python scripts/diagnose.py  
```  

## Contributing  
Feel free to open issues or pull requests to improve this project. A full README will be added soon.
