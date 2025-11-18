## Limitations

Although MLX_convertion enables the conversion of many models to 8‑bit MLX format, there are notable limitations:  

- **Apple-only runtime** – The MLX framework currently runs exclusively on Apple Silicon (M1/M2/M3) with macOS ([[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)). Users with Windows or Linux cannot run converted models natively.  
- **Ecosystem maturity** – MLX is a young framework with fewer pre-built models and a smaller community than PyTorch or TensorFlow ([[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)](https://github.com/Blaizzy/mlx-embeddings#:~:text=,compared%20to%20PyTorch%20or%20TensorFlow)). This means users must convert models manually and may encounter undiscovered bugs.  
- **Model support gaps** – Official MLX-LM support covers only a handful of LLM families (LLaMA, Mistral, Phi‑2, Qwen) ([[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=Using%20MLX%20at%20Hugging%20Face,v0.2)](https://github.com/Blaizzy/mlx-embeddings#:~:text=Using%20MLX%20at%20Hugging%20Face,v0.2)). Other architectures may require custom adaptation, and some features (e.g., rotary embeddings, mixture-of-experts) might not be fully supported.- **Quantization trade-offs** – Quantizing models to 8‑bit reduces memory and increases speed but can slightly degrade accuracy. Tasks demanding high precision may suffer.  
- **Memory requirements** – Even quantized models can require several gigabytes of RAM. Running multiple models concurrently or very large models (70B+, 175B) might exceed device memory.  
- **Lack of cross-platform GPU acceleration** – MLX currently leverages Apple GPU/CPU but not other accelerators like Nvidia GPUs or integrated GPUs on Windows.  
- **Missing documentation** – The repository previously lacked clear documentation and examples, which we have addressed with this wiki but still requires upkeep.  

These limitations should be considered when deciding whether to use MLX_convertion. Contributors are encouraged to help address them.
