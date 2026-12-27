# Special Topics in Speech Signal Processing

Lecture slides and tutorials for EEE9340 Special Topics in Speech Signal Processing at [Yonsei University](https://ee.yonsei.ac.kr/), Fall 2026.\
Instructor: Eunwoo Song ([SLAI Lab](https://slai.yonsei.ac.kr/)).

**[Course page →](https://slailab.github.io/course-special-topics-speech-signal-processing/)**

## Lecture slides

The [syllabus](syllabus.pdf) is also available.

| No. | Title |
|---|---|
| 00 | [Introduction](slides/00-introduction.pdf)<br><sub>Course overview</sub> |
| 01 | [Speech synthesis overview](slides/01-speech-synthesis-overview.pdf)<br><sub>TTS acoustic model · Zero-shot voice cloning</sub> |
| 02 | [Human speech production](slides/02-human-speech-production.pdf)<br><sub>Speech production model · Speech analysis</sub> |
| 03 | [Parametric vocoder](slides/03-parametric-vocoder.pdf)<br><sub>Source-filter model · Pulse or noise · Mixed excitation</sub> |
| 04 | [Neural vocoder](slides/04-neural-vocoder.pdf)<br><sub>WaveNet · Parallel WaveGAN · HiFi-GAN · BigVGAN</sub> |
| 05 | [Data preprocessing](slides/05-data-preprocessing.pdf)<br><sub>Audio preprocessing · Text preprocessing · Text-audio alignment</sub> |
| 06 | [Statistical parametric speech synthesis](slides/06-statistical-parametric-speech-synthesis.pdf)<br><sub>Duration and acoustic models · Linguistic features</sub> |
| 07 | [Neural acoustic models](slides/07-neural-acoustic-models.pdf)<br><sub>Tacotron 2 · FastSpeech 2 · Matcha-TTS</sub> |
| 08 | [Language models](slides/08-language-models.pdf)<br><sub>BERT · GPT · RLHF</sub> |
| 09 | [Large-scale text-to-speech](slides/09-large-scale-tts.pdf)<br><sub>Voicebox · CosyVoice</sub> |

## Tutorials

Each tutorial has its own README, setup script and requirements, and shares no code with the others. Data is kept in `tutorials/data/`, shared by all tutorials, so that a dataset is stored (or downloaded) only once and a tutorial can use the outputs of another:

```
tutorials/
  data/            see tutorials/data/README.md (datasets, manifest format)
    datasets/      download and manifest scripts per dataset
    raw/           given data (raw/example_dataset_16k/ is included; others are downloaded)
    preprocess/    outputs of the tutorials (not tracked by git)
  preprocess/
  spss/
```

| Tutorial | Content |
|---|---|
| [preprocess](tutorials/preprocess/) | Preparing TTS training data: audio preprocessing, text processing, forced alignment |
| [spss](tutorials/spss/) | Statistical parametric speech synthesis with DNNs (work in progress) |

More tutorials will be added during the semester.

## Getting a tutorial

To download only the tutorial you need (here: `preprocess`) together with the shared data folder:

```bash
git clone --depth 1 --filter=blob:none --sparse -b 2026-2 https://github.com/slailab/course-special-topics-speech-signal-processing.git course
cd course
git sparse-checkout set tutorials/preprocess tutorials/data
cd tutorials/preprocess
```

Then follow the README of the tutorial. On Google Colab, run the same commands in a cell, prefixing each line with `!` (use `%cd` instead of `cd`).

To download everything instead: `git clone --depth 1 -b 2026-2 https://github.com/slailab/course-special-topics-speech-signal-processing.git`.

## Code style

Only needed if you change the code. The Python code of all tutorials is formatted and checked with [ruff](https://docs.astral.sh/ruff/) (black-compatible formatter, line length 100; settings in `pyproject.toml`), and [pre-commit](https://pre-commit.com/) runs these checks on every commit (`.pre-commit-config.yaml`). Run the commands from the repository root:

```bash
pip install -r requirements-dev.txt   # ruff, pre-commit (pinned versions)
pre-commit install                    # once per clone: run the checks on every commit

ruff format .                         # format
ruff check .                          # lint (add --fix to fix what can be fixed automatically)
pre-commit run --all-files            # all checks on all files in the repository
```

## Archive

- [Fall 2026](https://github.com/slailab/course-special-topics-speech-signal-processing/tree/2026-2)

## License

- Lecture slides and syllabus: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
  Third-party content in the slides is not covered by this license.
- Code: [MIT](LICENSE)
- Tutorial documents: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Example data: see the README of each tutorial (e.g. LibriSpeech, CC BY 4.0)
