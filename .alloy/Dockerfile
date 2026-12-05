FROM python:3.11-slim-bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-eng libgl1 libglib2.0-0 \
 && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt pandas pillow jupyterlab

# The notebooks hardcode the Windows Tesseract path. Because that path contains no
# forward slash, subprocess resolves it via PATH, so a symlink with that exact name
# lets the notebooks run unmodified on Linux.
RUN ln -s /usr/bin/tesseract "/usr/local/bin/C:\\Program Files\\Tesseract-OCR\\tesseract.exe"

WORKDIR /workspace
