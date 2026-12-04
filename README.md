<h1 align="center">Hi, I'm Nikita Alutis</h1>

<p align="center">
  <b>Foundation Models Lead at Tochka · Researcher at MSU Graphics &amp; Media Lab</b><br>
  Foundation Models | Video Restoration | Benchmarks &amp; Reproducibility | Real-Time Systems
</p>

<p align="center">
  LLMs · Speech Recognition · OCR · Motion Deblurring · Video Restoration · Quality Metrics · Super-Resolution · AI-Content Forensics
</p>

---

## About Me

- **Industry:** I lead foundation models at Tochka: large language models, automatic speech recognition and OCR.
- **Research:** motion deblurring and real-time video restoration, quality metrics for restored video, and honest
  benchmarking of restoration networks. Currently also working on forensics of AI-edited content in video.
- **Benchmarks:** [deblurring.io](https://deblurring.io), 105 deblurring methods run from their released weights under
  one protocol on 8 test sets with 10 metrics and measured latency. Earlier: the
  [MSU BASED Video Deblurring Benchmark](https://videoprocessing.ai/benchmarks/deblurring.html).
- **Model zoo:** 374 deblurring models re-implemented in plain PyTorch behind one call (`dbis`), plus faster versions
  (`dbisf`) within 0.05 dB of the original code, on [Hugging Face](https://huggingface.co/Illaitar/dbis).
- **Systems:** TSRN-RTVD, a real-time video deblurring system (ACM MM 2026).
- **Tools:** Python, PyTorch, `torch.compile` and CUDA kernels, safetensors, Hugging Face Hub, FFmpeg, Slurm on GPU
  clusters.

## Publications

- **TSRN-RTVD: Real-Time Video Deblurring System**<br>
  **Nikita Alutis**, Danila Evsyukov, Egor Chistov, Mikhail Voronin, Evgeney Bogatyrev, Dmitriy Vatolin<br>
  *ACM MM 2026* · [arXiv](https://arxiv.org/abs/2610.08230) · [DOI](https://doi.org/10.1145/3767308.3839003) · [Video](https://youtu.be/3alMwVrVALU)
- **Exploring Real-Time Super-Resolution: Benchmarking and Fine-Tuning for Streaming Content**<br>
  Evgeney Bogatyrev, Khaled Abud, Ivan Molodetskikh, **Nikita Alutis**, Dmitriy Vatolin<br>
  *ICLR 2026* · [arXiv](https://arxiv.org/abs/2602.11339)
- **BASED: Benchmarking, Analysis, and Structural Estimation of Deblurring**<br>
  **Nikita Alutis**, Egor Chistov, Mikhail Dremin, Dmitriy Vatolin<br>
  *IEEE VCIP 2023* · [arXiv](https://arxiv.org/abs/2305.17477) · [DOI](https://doi.org/10.1109/VCIP59821.2023.10402644) · [Code](https://github.com/illaitar/based)
- **Color Mismatches in Stereoscopic Video: Real-World Dataset and Deep Correction Method**<br>
  Egor Chistov, **Nikita Alutis**, Dmitriy Vatolin<br>
  *arXiv 2023* · [arXiv](https://arxiv.org/abs/2303.06657) · [Code](https://github.com/egorchistov/color-transfer)

## Projects

**At Tochka**

| Project | What it is |
|---|---|
| LLM | Foundation large language models |
| ASR | Automatic speech recognition |
| OCR | Optical character recognition |

**Research and open source**

| Project | What it is |
|---|---|
| [deblurring-is-solved](https://github.com/illaitar/deblurring-is-solved) · [site](https://deblurring.io) | Open benchmark and plain-PyTorch model zoo for motion deblurring: leaderboard, Pareto fronts, frame viewer, 374 models |
| [based](https://github.com/illaitar/based) | BASED dataset and reduced-reference metric for deblurring quality (VCIP 2023) |
| [TSRN-RTVD](https://youtu.be/3alMwVrVALU) | Real-time video deblurring system (ACM MM 2026), video |

## Open Source Contributions

- **Awesome-Deblurring-Resources:** added the deblurring is solved benchmark to the datasets and benchmarks catalog.
  [PR #13](https://github.com/kawchar85/Awesome-Deblurring-Resources/pull/13)

## Connect

<p align="center">
  <a href="https://deblurring.io">deblurring.io</a> ·
  <a href="https://huggingface.co/Illaitar">Hugging Face</a> ·
  <a href="https://www.kaggle.com/nikitaalutis">Kaggle</a> ·
  <a href="https://videoprocessing.ai">MSU Video Group</a>
</p>

## GitHub Stats

<p align="center">
  <img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=illaitar&theme=transparent" alt="GitHub stats">
  <img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=illaitar&theme=transparent" alt="Most used languages">
</p>
