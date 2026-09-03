## Software

- JDK 21
- Maven 3.9+
- Python 3.10+
- Node.js / npm (for the ImageSpace Vue build in `bin/imagecat setup`)
- Mnemosyne 1.11.0 installed (`mvn install` from a Mnemosyne checkout, or on Maven Central)

## Python env

`bin/imagecat setup` (same as `bin/imagecat-setup`) creates `$IMAGECAT_HOME/.venv` and installs `requirements.txt`:

- Solr client: pysolr
- OCR (default): `rapidocr>=3`, `onnxruntime>=1.17` — Paddle PP-OCR detect-then-recognize
- OCR (optional): `transformers>=4.40,<5`, sentencepiece, torch — TrOCR `microsoft/trocr-base-printed`, Donut `naver-clova-ix/donut-base`
- ImageSpace API: FastAPI, uvicorn, numpy, faiss-cpu
- Lens: Keras 3 on the **Torch** backend (same torch as CLIP — not TensorFlow)

It also installs CLIP extras from `imagespace/requirements-embed.txt`, tries `rembg` + `onnxruntime` for fg/bg, and runs `npm ci && npm run build` in `imagespace/web`.

Tesseract, Python 2.7, `xmlrpclib`, and `solrpy` are not used.

## Shell

`/bin/bash` is enough. tcsh is not required.
