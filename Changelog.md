## Changelog

- **v0.3 – Added encoder model support (June 2025)**  
  - Added script `convert_encoder.py` to handle encoder-only models such as BERT.  
  - Updated documentation to include encoder-only conversion instructions.  

- **v0.2 – Resolve library version conflicts (May 2025)**  
  - Pinned versions of PyTorch, Transformers, and NumPy to stable releases to fix compatibility issues.  
  - Added `requirements-stable.txt` with tested version matrix.  

- **v0.1 – Initial release (April 2025)**  
  - Provided script `convert_pytorch.py` for converting decoder-only and encoder-decoder models.  
  - Added `scripts/check_compatibility.py`, `scripts/test_encoder.py`, and `scripts/verify_quantization_accuracy.py` for diagnostics.  
  - Wrote basic wiki and pipeline scripts.

This changelog highlights recent milestones. For complete commit history, see the repository’s commit log on GitHub.
