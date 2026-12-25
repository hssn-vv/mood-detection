# Mood Detection Lamp

A web page that reads your mood from the webcam and changes the colour of an on-screen lamp. It was built for a university AI lab.

## What it does

- Has a facial expression mode and a hand gesture mode
- Uses two models trained with Google Teachable Machine, run with TensorFlow.js
- Changes the lamp colour for happy, sad or neutral
- Suggests things to do and snacks for that mood

## Run it

You need a webcam and an internet connection, because the models and libraries are loaded online. In this folder run:

```
python -m http.server 8000
```

Then open http://localhost:8000 and allow camera access.
