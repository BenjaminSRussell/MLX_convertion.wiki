### Roadmap  
This roadmap outlines planned improvements and features for **MLX_convertion**.  The timeframes are approximate and subject to change based on contributor availability.  
- **Short‑term (0–3 months)**:  
  - Improve the README and wiki pages to provide comprehensive documentation and examples.  
  - Expand support for additional Hugging Face models, including more encoder‑only architectures and multilingual variants.  
  - Add unit tests for decoder and encoder conversion scripts to catch regressions quickly.  
  - Implement a CLI wrapper that simplifies running conversion scripts with sensible defaults.  
- **Medium‑term (3–6 months)**:  
  - Explore advanced quantization strategies (e.g., 4‑bit or mixed precision) to further reduce model size.  
  - Create a web dashboard that reports conversion status, model sizes and benchmark results across different models.  
  - Add support for partially fine‑tuning models on‑device after conversion (e.g., LoRA or adapters).  
  - Collaborate with the MLX team to upstream improvements to MLX core APIs that benefit model conversion.  
- **Long‑term (6–12 months)**:  
  - Investigate cross‑platform support beyond Apple Silicon by contributing to MLX or building fallback paths using ONNX or TVM.  
  - Build a CI pipeline that automatically converts and tests new models when they are released on Hugging Face.  
  - Develop interactive tutorials demonstrating end‑to‑end workflows (e.g., converting, quantizing, and deploying models in an iOS app).  
  - Evaluate the feasibility of converting even larger models (e.g., GPT‑4 sized) using memory mapping and streaming techniques.  
This roadmap is a living document; feel free to open issues or pull requests if you have suggestions or want to take ownership of any item.
