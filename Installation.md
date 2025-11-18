# Installation  
  
This page provides detailed instructions for setting up MLX_convertion on your machine.  
  
## Prerequisites  
  
- A Mac with Apple Silicon (M1, M2, or newer). MLX requires Apple‑only hardware for on‑device inference ([[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)).  
- Python 3.8 or later.  
- [[Homebrew](https://brew.sh/)](https://brew.sh/) installed for installing dependencies.  
  
## Installing MLX  
  
1. Install the MLX framework. Follow the official instructions:   
   ```  
   brew install apple/tap/mlx  
   ```  
  
2. Verify that MLX is installed correctly by running a simple script:  
   ```  
   python -c "import mlx.core as mx; print(mx.array([1,2,3]))"  
   ```  
  
## Clone the repository  
  
Clone the MLX_convertion repository from GitHub:  
  
```bash  
git clone https://github.com/BenjaminSRussell/MLX_convertion.git  
cd MLX_convertion  
```  
  
## Install Python dependencies  
  
The repository provides two requirements files:  
  
- `requirements.txt` – the latest compatible versions of required packages.  
- `requirements-stable.txt` – pinned versions that have been tested.  
  
Install either file via pip:  
  
```bash  
pip install -r requirements.txt  
# or for stable versions  
pip install -r requirements-stable.txt  
```  
  
You may also run the compatibility script to automatically install stable versions:  
  
```bash  
python scripts/check_compatibility.py --fix  
```  
  
This script will check your current environment against known compatible versions and install the recommended packages.  
  
## Optional: set up a virtual environment  
  
To avoid dependency conflicts, you may want to use a virtual environment (e.g., via `python -m venv .venv` and `source .venv/bin/activate`).  
  
## Checking your setup  
  
After installation, try converting a small model to ensure everything works (see the **Usage** page for details). If you encounter issues, consult the **Troubleshooting** page.
