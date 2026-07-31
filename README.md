# String Quartet OMR Benchmark

> 🚧 **DRAFT** — This README is a work-in-progress umbrella page for a not-yet-published release. Authors, venue, year, all links (paper PDF, arXiv, Zenodo DOI, Hugging Face dataset), exact dataset counts, and every result number are **placeholders** marked `<!-- TODO -->` until the paper is finalized. Do not cite or rely on anything here yet.

<!--
TODO: badges -- uncomment once the paper PDF, arXiv, Zenodo, and Hugging Face links exist.
Left commented out (rather than removed) so they can be restored by just deleting this wrapper.

[![Paper PDF](https://img.shields.io/badge/paper-PDF-red)](TODO: paper PDF URL)
[![arXiv](https://img.shields.io/badge/arXiv-TODO-b31b1b)](TODO: arXiv URL)
[![Zenodo](https://img.shields.io/badge/Zenodo-DOI--TODO-blue)](TODO: Zenodo DOI URL)
[![Hugging Face Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-TODO-yellow)](TODO: Hugging Face dataset URL)
-->

**A Dataset and Benchmark for Optical Music Recognition of String Quartet Scores**
<!-- TODO: authors -->
<!-- TODO: venue -->
<!-- TODO: year -->
MALer Lab, Sogang University

This release introduces **OSSQ** (Open Score String Quartets), a dataset of string quartet movement scores with paired synthetic and scanned images and multiple symbolic-music target formats, together with a benchmark suite that evaluates several optical music recognition (OMR) architectures — including a hybrid SMT/Zeus encoder-decoder family and the LEGATO baseline — on transcribing these scores, measured with the OMR-NED metric. This repository is the entry point that explains what was released and links out to the four component repositories that hold the actual code and data history.

## What's in this release

| Repo | Role | Release ref | License |
|---|---|---|---|
| [MALerLab/open-score-string-quartets](https://github.com/MALerLab/open-score-string-quartets) | OSSQ dataset: auditable MuseScore annotation history in git; bulk derived artifacts distributed via Zenodo + Hugging Face | branch `ossq-v2.4.0` (dataset build v2.4.1) | CC0 1.0 (data) |
| [MALerLab/omr-data-preprocessor](https://github.com/MALerLab/omr-data-preprocessor) | `omrdp` preprocessing pipeline: MuseScore → MusicXML → LMXE/PLMXE/RLMXE/KRN/EKRN/ABC/EABC, alignment, segmentation, rendering | branch `ossq-v2.4.0` | MIT |
| [MALerLab/sqomr](https://github.com/MALerLab/sqomr) | Model training + evaluation experiments (the benchmark itself) | branch `omr-dev` | MIT |
| [MALerLab/lmxe](https://github.com/MALerLab/lmxe) | LMXE symbolic format library (derived from [OMR-Research/lmx](https://github.com/OMR-Research/lmx), © 2024 Jiří Mayer) | branch `v0.2.0` | MIT |

Also relevant: the [LEGATO](https://github.com/guang-yng/legato) baseline (`guang-yng/legato` @ `179c228`, MIT, [arXiv:2506.19065](https://arxiv.org/abs/2506.19065)) is included as a submodule inside `sqomr`; its comparative-study history lives on `sqomr` branch `ossq-v2.4.0-legato`.

## How the pieces fit together

```mermaid
flowchart LR
    subgraph Sources
        A["open-score-string-quartets\n(OSSQ dataset repo)\nMuseScore annotation history"]
    end

    subgraph Pipeline
        B["omr-data-preprocessor\n(omrdp)"]
        L["lmxe\n(LMXE format library)"]
    end

    subgraph Derived["Derived formats"]
        D["MusicXML / LMXE / PLMXE / RLMXE\nKRN / EKRN / ABC / EABC\n(aligned, segmented, rendered images)"]
    end

    subgraph Bulk["Bulk artifact channels"]
        Z["Zenodo (DOI)"]
        H["Hugging Face"]
    end

    subgraph Benchmark
        S["sqomr\ntraining / evaluation"]
        LG["LEGATO baseline\n(submodule)"]
    end

    R["Results\n(OMR-NED)"]

    A -- "raw scores" --> B
    L -. "format spec/lib" .-> B
    B --> D
    D --> Z
    D --> H
    Z --> S
    H --> S
    S --> LG
    S --> R
```

Plain-text summary: the **dataset repo** holds the source-of-truth MuseScore edit history; the **omrdp** pipeline (using the **lmxe** library) converts that into derived symbolic formats and rendered/scanned images, which are distributed in bulk via **Zenodo** and **Hugging Face**; **sqomr** consumes those bulk artifacts (plus the LEGATO baseline as a submodule) to train and evaluate OMR models and produce the benchmark results.

## Getting started

Pick the path that matches what you want to do.

### (a) I just want the data

Download the pre-built dataset from Zenodo (versioned, DOI'd) or Hugging Face (convenient for streaming/`datasets` loading):

- Zenodo: <!-- TODO: Zenodo DOI URL --> *(not yet published)*
- Hugging Face: <!-- TODO: Hugging Face dataset URL --> *(not yet published)*

If you also want the full, auditable per-score annotation history (not just the bulk export), see [open-score-string-quartets](https://github.com/MALerLab/open-score-string-quartets).

### (b) I want to reproduce the benchmark

1. Clone `sqomr` **recursively** (it includes the LEGATO baseline as a submodule):
   ```bash
   git clone --recursive -b omr-dev https://github.com/MALerLab/sqomr.git
   ```
2. Obtain the dataset via Zenodo/Hugging Face (see (a) above).
3. Follow the training/evaluation instructions in the [`sqomr` README](https://github.com/MALerLab/sqomr#readme) — command-level details live there rather than being duplicated in this umbrella README.

### (c) I want to rebuild the dataset from source

1. Clone [open-score-string-quartets](https://github.com/MALerLab/open-score-string-quartets) (branch `ossq-v2.4.0`) to get the raw MuseScore annotation history.
2. Clone [omr-data-preprocessor](https://github.com/MALerLab/omr-data-preprocessor) (branch `ossq-v2.4.0`) and follow its pipeline steps to convert MuseScore → MusicXML → LMXE/PLMXE/RLMXE/KRN/EKRN/ABC/EABC, then align, segment, and render.
3. `omrdp` depends on [lmxe](https://github.com/MALerLab/lmxe) (branch `v0.2.0`) for the LMXE format; install/reference it as instructed in the `omrdp` README.

## Dataset at a glance

OSSQ (Open Score String Quartets) consists of string quartet movements with:

- Both **synthetic (rendered)** and **scanned** score images.
- Scores **segmented** both **systemwise** and **partwise**.
- Symbolic transcription targets in several families: **LMXE** (LMXE / PLMXE parametrized / RLMXE relative), **KRN** (KRN / EKRN), and **ABC** (ABC / EABC).
- <!-- TODO: number of pieces/movements -->
- <!-- TODO: number of pages / systems / measures -->
- <!-- TODO: number of scanned vs. synthetic images -->
- <!-- TODO: train/val/test split sizes -->

**v2.4.0 vs. v2.4.1:** OSSQ v2.4.1 exists only as a **derived build**, not as its own git branch or tag — the dataset repo ref for this release remains branch `ossq-v2.4.0`. v2.4.1 is produced by running the `omrdp` pipeline (commits `07d1732` "add: lmxe to lmxe variants (plmxe, rlmxe)" and `3c088a8` "fix: ossq_excluded_segments stats for ossq v2.4.1") against that `ossq-v2.4.0` branch. The v2.4.1 build adds 24,546 PLMXE and 122,718 RLMXE files on top of v2.4.0 and changes nothing else.

## Benchmark at a glance

Architectures evaluated:

- **SMT**
- **Zeus**
- Hybrid **smt-zeus** and **zeus-smt** encoder-decoder combinations
- **LEGATO** baseline ([arXiv:2506.19065](https://arxiv.org/abs/2506.19065))

Evaluation metric: **OMR-NED** (OMR Normalized Edit Distance).

<!-- TODO: result tables — withheld until the paper is final. Do not fill in numbers until they are confirmed. -->

## Repository versions

This release pins each component repo to the following branch-level refs:

| Repo | Release ref |
|---|---|
| open-score-string-quartets | branch `ossq-v2.4.0` (dataset build v2.4.1) |
| omr-data-preprocessor | branch `ossq-v2.4.0` |
| sqomr | branch `omr-dev` |
| lmxe | branch `v0.2.0` |

> Note: these are **branch-level** references, not commit pins. A future tagged release of this umbrella repo will pin exact commits (and add git submodules for the component repos) so the release is fully reproducible byte-for-byte.

## License summary

| Repo / component | License |
|---|---|
| open-score-string-quartets (data) | CC0 1.0 |
| omr-data-preprocessor | MIT |
| sqomr | MIT |
| lmxe | MIT |
| LEGATO baseline (submodule in `sqomr`) | MIT |
| — `abc2xml.py` within LEGATO | LGPL-3.0 |

## Citation

<!-- TODO: replace with final citation once the paper is published -->

```bibtex
@inproceedings{TODO_ourpaper,
  title     = {A Dataset and Benchmark for Optical Music Recognition of String Quartet Scores},
  author    = {TODO},
  booktitle = {TODO},
  year      = {TODO},
  note      = {TODO: arXiv/DOI/URL}
}
```

LEGATO baseline:

```bibtex
@misc{yang2025legatolargescaleendtoendgeneralizable,
      title={LEGATO: Large-scale End-to-end Generalizable Approach to Typeset OMR},
      author={Guang Yang and Victoria Ebert and Nazif Tamer and Brian Siyuan Zheng and Luiza Pozzobon and Noah A. Smith},
      year={2025},
      eprint={2506.19065},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2506.19065},
}
```

Upstream LMX format (ICDAR 2024):

```bibtex
@inproceedings{mayer2024lmx,
  author    = {Mayer, Ji{\v{r}}{\'\i} and Straka, Milan and Haji{\v{c}} jr., Jan and Pecina, Pavel},
  title     = {Practical End-to-End Optical Music Recognition for Pianoform Music},
  booktitle = {18th International Conference on Document Analysis and Recognition (ICDAR 2024)},
  year      = {2024},
  pages     = {55--73},
  doi       = {10.1007/978-3-031-70552-6_4},
}
```

## Acknowledgements

- [OMR-Research/lmx](https://github.com/OMR-Research/lmx) — the LMX symbolic format that `lmxe` derives from, © 2024 Jiří Mayer.
- [LEGATO](https://github.com/guang-yng/legato) — the baseline OMR model used for comparison in this benchmark.
- MuseScore / OpenScore-style score sources that the OSSQ dataset's annotation history builds upon. <!-- TODO: specific source acknowledgements once finalized -->
