## Troubleshooting  
This page helps you diagnose and resolve common issues when using **MLX_convertion**.  
### MLX installation problems  
- **Homebrew not found:** If the `brew` command is not recognized, install Homebrew first (`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`) and then run `brew install mlx` to install MLX.  
- **Incompatible macOS version:** MLX requires macOS 13.3+ running on Apple Silicon (M1/M2/M3). Upgrading your macOS or using a supported machine is necessary ([[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)).  
### Import errors  - **`Transformers` version mismatch:** The `requirements-stable.txt` file pins the recommended versions of `transformers`, `torch`, and `numpy`. If you encounter import errors, install dependencies from this file (`pip install -r requirements-stable.txt`) to avoid version conflicts.  
### Out-of-memory (OOM) errors  
- Converting large models (e.g., LLaMA‑70B) may exceed available RAM on consumer Macs. Try converting smaller variants (e.g., 7B or 13B), use a machine with more memory, or modify the script to process one layer at a time.  
- Ensure other memory-intensive applications are closed before running conversion scripts.  
### Unsupported models
- The MLX ecosystem currently supports specific model families, including LLaMA, Mistral, Phi‑2, and Qwen for LLMs, and BERT, ModernBERT, XLM‑RoBERTa, and Qwen3 for encoders ([MLX Framework FAQ Explained: Model Support, Fine ...](https://medium.com/tutorial-by-winston-wang/mlx-framework-faq-explained-model-support-fine-tuning-conversion-and-mlx-community-5fd95db35269#:~:text=,learning%20models%20does%20MLX%20support), [[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=Using%20MLX%20at%20Hugging%20Face,v0.2)](https://github.com/Blaizzy/mlx-embeddings#:~:text=Using%20MLX%20at%20Hugging%20Face,v0.2)). Trying to convert unsupported architectures may result in errors.  
- Check the **Supported Models** page before attempting a conversion. If your model is not listed, consider opening an issue or contributing support.  
### File path issues  
- The conversion scripts expect valid paths for `--model_name` and `--output_dir`. For local models, provide the full path to the model directory. For models from Hugging Face, supply the model name or repository ID.  
- Use absolute paths for the `--output_dir` to avoid permission issues.  
### Other tips- If you encounter unexpected errors, try reinstalling dependencies (`pip install --force-reinstall -r requirements-stable.txt`).  
- Search open and closed issues in this repository for similar problems.  
- Feel free to open a new issue with detailed logs, system specs, and steps to reproduce.
- **`ModuleNotFoundError: No module named 'mlx'`:** Ensure you have installed MLX using `pip install mlx` or via Homebrew. Activate your virtual environment if you created one.