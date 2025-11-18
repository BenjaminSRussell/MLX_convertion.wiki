<h2>Compatibility Matrix</h2><p>This page lists the verified versions of key dependencies for <strong>MLX_convertion</strong>. These versions align with the <code>requirements-stable.txt</code> file and ensure compatibility across MLX, PyTorch and Transformers.</p>
Component | Version | Notes
-- | -- | --
Python | 3.9 – 3.11 | Use a recent Python 3 version supported by MLX.
MLX | 0.2.0 | Installed via brew install mlx or pip install mlx.
PyTorch | 2.1.0 | Stable version tested with MLX. Later versions may work but require caution.
Transformers | 4.35.0 | Matches PyTorch 2.1.0 and includes fixes for quantization.
NumPy | 1.26.0 | Needed for proper dtype handling.
SentenceTransformers | 2.2.2 | If using encoder-only models (e.g., BERT).
Hugging Face Hub | 0.17.3 | For downloading models from the Hub.

<h3>Notes</h3><ul><li>The <strong>requirements-stable.txt</strong> file pins these versions; use it to avoid unexpected breaking changes.</li><li>If you encounter errors with the latest <code>requirements.txt</code> versions, downgrade to the stable matrix.</li><li>Some older Mac chips (e.g., M1) may require an older MLX version; refer to the MLX release notes.</li><li>For GPU acceleration (Metal), ensure your macOS is up to date.</li></ul>