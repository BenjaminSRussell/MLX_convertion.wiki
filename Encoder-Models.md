# Encoder Models  
  
This page describes the support for encoder‑only transformer models in **MLX_convertion**.  
  
## What is an encoder‑only model?  
  
Encoder‑only models process input text and produce a fixed‑size vector or contextual embeddings. Examples include BERT, RoBERTa, DistilBERT, DeBERTa, XLM‑RoBERTa, and other sentence‑transformer models.  
  
## Supported architectures  
  
The MLX ecosystem (via `mlx‑embeddings` and `mlx‑lm`) supports several encoder families. According to the MLX‑embeddings documentation, supported architectures include **BERT**, **ModernBERT**, **XLM‑RoBERTa**, **Qwen3** and other sentence‑transformer variants ([[Blaizzy/mlx-embeddings](https://github.com/Blaizzy/mlx-embeddings#:~:text=Supported%20Models%20Archictectures)](https://github.com/Blaizzy/mlx-embeddings#:~:text=Supported%20Models%20Archictectures)). These models can be converted using the `scripts/convert_encoder.py` script in this repository.  
  
## How to convert  
  
Use the `scripts/convert_encoder.py` script:  
  
```bash  
python scripts/convert_encoder.py \  
  --model_name bert-base-uncased \  
  --output_dir ./converted_models/bert-base  
```  
  
The script downloads the specified Hugging Face model, quantizes it to 8‑bit, and saves the weights in the MLX format.  
  
## Use cases  
  
Encoder models are commonly used for:  
  
- Natural language inference (NLI)  
- Sentence similarity and clustering  
- Embedding generation for retrieval systems  
- Classification tasks  
  
After conversion, you can load the model into MLX‑based inference pipelines to run on Apple Silicon.  
  
## Limitations  
  
While encoder models are lighter than full LLMs, they still require loading the original FP16 or FP32 weights before quantization. For large multilingual models, ensure you have enough RAM. See the **Limitations** page for more details.
