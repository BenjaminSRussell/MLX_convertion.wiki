# Usage  
  
This page explains how to use **MLX_convertion** to convert models to MLX format.  
  
## Converting decoder-only or encoder-decoder language models  
  
Use the `scripts/convert_pytorch.py` script to convert PyTorch or Hugging Face models that are either decoder‑only (e.g., GPT, LLaMA) or encoder‑decoder (e.g., T5). Example:  
  
```bash  
python scripts/convert_pytorch.py \  
  --model_name meta-llama/Llama-2-7b-chat-hf \  
  --output_dir ./converted_models/llama2-7b  
```  
  
Parameters:  
- `--model_name`: name or path of the Hugging Face model to convert.  
- `--output_dir`: directory where the MLX-format model will be saved.  
- `--quantize`: optional flag to enable 8‑bit quantization (enabled by default).  
  
The script downloads the model (if needed), converts weights, and stores them in MLX format.  
  
## Converting encoder-only models  
  
Use the `scripts/convert_encoder.py` script to convert encoder‑only models such as BERT, RoBERTa, DistilBERT, DeBERTa, etc. Example:  
  
```bash  
python scripts/convert_encoder.py \  
  --model_name bert-base-uncased \  
  --output_dir ./converted_models/bert-base  
```  
  
Encoder models produce embeddings rather than generating sequences. After conversion, you can load them using MLX-based frameworks for tasks like classification, similarity search, or embeddings.  
  
## Testing the converted model  
  
After conversion, you can run inference using MLX-compatible libraries (e.g., `mlx-lm` or custom scripts). For language models, try generating a short prompt; for encoder models, check the embeddings dimension.  
  
## Tips  
  
- Make sure your environment has enough RAM to load the original model before quantization.  
- For extremely large models, consider using the `--device` option (if provided) to specify CPU/GPU.  
- See the **Supported Models** page for examples of models that can be converted.
