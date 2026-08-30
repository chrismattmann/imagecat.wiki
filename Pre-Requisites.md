## Software

- JDK 21
- Maven 3.9+
- Python 3.10+
- Mnemosyne 1.11.0 installed (`mvn install` from a Mnemosyne checkout, or on Maven Central)

## Python OCR env

`bin/imagecat-setup` creates `$IMAGECAT_HOME/.venv` and installs `requirements.txt` (pysolr, `transformers>=4.40,<5`, sentencepiece, torch). TrOCR is `microsoft/trocr-base-printed`; Donut is `naver-clova-ix/donut-base`.

Tesseract, Python 2.7, `xmlrpclib`, and `solrpy` are not used.

## Shell

`/bin/bash` is enough. tcsh is not required.
