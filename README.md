# NeuroRAG

**An experiment: can an AI explain a stress reading from brain signals, by comparing it with similar recordings?**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20677189.svg)](https://doi.org/10.5281/zenodo.20677189)

Most EEG stress detectors answer with one word: "stressed". NeuroRAG tries to say why. It measures known signs in the signal, finds the five most similar recordings and asks a language model to explain the result with them.

**Status: early research with a weak result.** The explanations read well, but the search for similar recordings is barely better than guessing. Details are below. This isn't a medical tool.

## How it works

```mermaid
flowchart LR
    E([EEG recording]) --> F[Clean the signal<br/>0.5 to 45 Hz]
    F --> B[Measure the signs<br/>TAR, FAA, engagement]
    B --> V[35 numbers per recording]
    V --> S[(SQLite)]
    S --> R[5 most similar recordings]
    R --> L{{Language model}}
    B --> L
    L --> X([Explanation])
```

| Sign | What it is | Usually read as |
|---|---|---|
| **TAR** | Theta power divided by alpha power | Tiredness, mental load |
| **FAA** | Difference in alpha between the left and right front | Mood, stress |
| **Engagement index** | Beta divided by alpha plus theta | Concentration |

The **stress score** is a formula I chose: 40% FAA, 30% TAR and 30% engagement. It isn't learned from data and no doctor has checked it.

## Results

112 recordings, 5 situations:

| Situation | Recordings | Mean stress score | High stress |
|---|---|---|---|
| Stroop test (name the ink colour) | 24 | 0.502 | 33.3% |
| Hard maths problems | 22 | 0.428 | 13.6% |
| Trier mental challenge | 24 | 0.418 | 12.5% |
| Relaxing music | 20 | 0.332 | 10.0% |
| Horror video | 22 | 0.302 | 9.1% |

**What looks promising:** the three thinking tasks score higher than music, as you would expect.

**What didn't work:** I checked how often the similar recordings come from the same situation, leaving out the recording itself. That was **24.1%**, and guessing would give about 20%. So the 35 numbers don't separate the situations well.

## What I learned

- **Check retrieval on its own.** The language model wrote confident explanations even when the similar cases were poor. Good text hid a weak search.
- **Leave the recording out of its own search.** My first small check gave 100%, because each recording found itself.
- **The features matter more than the model.** Raw band powers differ a lot between people, so the vectors mostly don't capture the situation.

## What I would do next

1. Compare each person with their own resting state, and scale the features
2. Keep all recordings of one person in either the training or the test part
3. Compare with a simple classifier on the same features
4. Check the stress score against questionnaires or a clinician

## Run it

You need Python, Jupyter and an [OpenRouter](https://openrouter.ai) key.

```bash
pip install mne numpy scipy pandas matplotlib tqdm requests chromadb
```

1. Open `neurorag_READY.ipynb` and set `DATASET_ROOT`, `DB_PATH` and your key at the places marked in the notebook. Run cells 1 to 13.
2. Open `neurorag_EDA.ipynb` for the charts and the retrieval check.

The recordings are in the five folders of this repository, as `.edf` files from the public "EEG Recordings Dataset for Mental Stress Detection".

## Cite

```bibtex
@misc{karthikeya2026neurorag,
  title  = {NeuroRAG: An Explainable EEG-Based Stress Detection System Using Retrieval-Augmented Generation},
  author = {Karthikeya},
  year   = {2026},
  doi    = {10.5281/zenodo.20677189}
}
```

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
