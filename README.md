# AI Image Caption Generator

> Upload a photo and get a one-sentence description of it.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

This web app describes pictures in plain English. A React page sends your image to a FastAPI server, and the server writes the caption with BLIP, an image captioning model from Hugging Face. The model runs on your own computer, so you don't need an API key.

For the sample picture `samples/dog.jpg`, it writes: *"A brown dog with a ball in its mouth"*.

## Key features

- Captions for PNG and JPG images, up to 10 MB
- Runs locally after the first download, with no account and no usage fees
- A simple web page with a preview and a button to copy the caption
- A REST API with interactive docs, so other apps can request captions too
- Training code for a second model, a CNN-LSTM built on VGG16 (trained weights not included)

## Screenshot

![The web page with a photo of a clock and an owl-shaped candle holder, and the caption "A clock sitting on top of a table next to a candle"](docs/screenshot.jpg)

Photo: [COCO dataset](https://cocodataset.org)

## Quick start

**You need:** [Python](https://www.python.org/downloads/) 3.10 or 3.11, [Node.js](https://nodejs.org) 18 or newer, [Git](https://git-scm.com) and about 5 GB of free disk space. Newer Python versions can't install the TensorFlow version this project uses.

**On Windows,** run these commands in Command Prompt. PowerShell blocks `npm` by default.

**No D: drive on your Windows computer?** After step 1, open `utils/external_captioner.py` and change `D:/` to `C:/` on lines 9 to 11. That is where the app stores the model.

1. Get the code:

   ```bash
   git clone https://github.com/PIYUSHYUZTA/AI-Context-Aware-Image-Caption-Generator.git caption-generator
   cd caption-generator
   ```

2. Install the server. This downloads about 670 MB (more on Linux), so the time depends on your connection. Replace `3.11` if you have 3.10.

   Windows:

   ```bat
   py -3.11 -m venv venv
   venv\Scripts\python -m pip install -r requirements.txt
   ```

   macOS or Linux:

   ```bash
   python3.11 -m venv venv
   venv/bin/python -m pip install -r requirements.txt
   ```

3. Start the server and leave it running. Press Ctrl+C when you want to stop it.

   Windows:

   ```bat
   venv\Scripts\python api.py
   ```

   macOS or Linux:

   ```bash
   venv/bin/python api.py
   ```

4. Open a second terminal in the `caption-generator` folder and start the web page:

   ```bash
   cd frontend
   npm install
   npm start
   ```

5. Open <http://localhost:3000> in your browser.

## How to use it

1. Drop an image on the page, or click the box and choose one. The `samples` folder has three to try.
2. Click **Generate Caption**.
3. Click **Copy to Clipboard** to use the caption somewhere else.

The first caption takes longer, because the app downloads the BLIP model (about 1 GB). After that, a caption takes a few seconds.

You can also call the API directly:

```bash
curl -F "file=@samples/dog.jpg" http://localhost:8000/api/v1/caption
```

All requests are listed at <http://localhost:8000/api/docs>.

## Tech stack

- **Captioning model:** BLIP (`Salesforce/blip-image-captioning-base`) with Hugging Face Transformers and PyTorch
- **Second model:** CNN-LSTM with VGG16, in TensorFlow and Keras
- **Backend:** Python, FastAPI, Uvicorn, Pillow
- **Frontend:** React 18, Create React App

## Tests

From the `caption-generator` folder:

```bash
venv/bin/python -m pytest tests
```

On Windows, start the command with `venv\Scripts\python` instead. The first run downloads the VGG16 model (about 550 MB). GitHub runs the same tests after every change, with Python 3.10 and 3.11.

## Troubleshooting

- **"No matching distribution found for tensorflow==2.15.0":** your Python is too new. Install Python 3.11 and repeat step 2.
- **"The system cannot find the path specified: 'D:\\'":** follow the note about the D: drive at the start of the quick start.
- **"Failed to generate caption. Make sure the backend is running on port 8000":** check the terminal from step 3. The server has to stay open, and the first caption needs time to download the model.
- **"Local models not available" in the server log:** that's expected. It refers to the optional CNN-LSTM model, and BLIP works without it.

## Known limits

The model sometimes writes a broken word. In a test with 20 photos, this happened in three captions, such as "frgg" for a frisbee and "broccole" for broccoli.

## What's next

- Publish trained weights for the CNN-LSTM model, so the two models can be compared

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to start.

## License

[MIT](LICENSE). You can use, change and share the code, as long as you keep the license text with it.

## Author

Piyush Nawani · [GitHub](https://github.com/PIYUSHYUZTA) · [LinkedIn](https://www.linkedin.com/in/piyush-nawani-b60030249)
