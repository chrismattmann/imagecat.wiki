## Software

- JDK 21
- Maven 3.9+
- Python 3.10+
- Node.js / npm (for the ImageSpace Vue build in `bin/imagecat-setup`)
- Mnemosyne 1.11.0 installed (`mvn install` from a Mnemosyne checkout, or on Maven Central)

## Python env

`bin/imagecat-setup` creates `$IMAGECAT_HOME/.venv` and installs `requirements.txt`:

- OCR: pysolr, `transformers>=4.40,<5`, sentencepiece, torch (TrOCR `microsoft/trocr-base-printed`, Donut `naver-clova-ix/donut-base`)
- ImageSpace API: FastAPI, uvicorn, numpy, faiss-cpu
- IQR: Keras 3 on the **Torch** backend (same torch as CLIP/TrOCR — not TensorFlow)

It also installs CLIP extras from `imagespace/requirements-embed.txt`, tries `rembg` + `onnxruntime` for fg/bg, and runs `npm ci && npm run build` in `imagespace/web`.

Tesseract, Python 2.7, `xmlrpclib`, and `solrpy` are not used.

## Shell

`/bin/bash` is enough. tcsh is not required.
