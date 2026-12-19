<div align="center">
  <img src="./assets/banner.svg" alt="Flute CRNN banner" width="100%">
</div>

# Flute Sound Recognition and Teaching Kit Using CRNN

> A deep learning model that listens to a flute and names the note being played, built as the core of a teaching kit for new flute players.

![Keras](https://img.shields.io/badge/Keras-CRNN-35aadd?style=flat-square) ![Audio](https://img.shields.io/badge/Audio-classification-2b6fd6?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-0d1b3e?style=flat-square)

## The idea

A CRNN combines convolutional layers, which pick out patterns in the audio spectrum, with recurrent layers, which follow how the sound changes over time. Together they can recognise which flute note is being played from a short recording, and that feedback is what a learner needs from a teaching tool.

## What is in this repo

| Path | What it holds |
|---|---|
| `data/` | Notebooks for extracting audio features, understanding and verifying the recordings, and describing the notes, plus zipped processed and test data |
| `model/crnn.ipynb` | Model definition and training |
| `model/crnn_model_final.keras` | The trained model |
| `model/implimentation.ipynb` | Running the trained model on new audio |
| `model/test_1.wav` | A sample recording to try it on |

## Try it

```bash
git clone https://github.com/Rounaksondawale/Flute-Sound-Recognition-and-Teaching-Kit-Using-CRNN.git
cd Flute-Sound-Recognition-and-Teaching-Kit-Using-CRNN
pip install tensorflow keras librosa numpy jupyter
jupyter notebook model/implimentation.ipynb
```

Open `model/implimentation.ipynb`, load `crnn_model_final.keras` and run it on `test_1.wav` or your own recording.

## Author

[Rounak Sondawale](https://github.com/Rounaksondawale)
