# AI Project Communities — Pattern Mining & Classification

A curated repository of **code communities** (each community in its own folder) used for **AI pattern mining** and **pattern classification** experiments.

This repo is intentionally organized as a *corpus*: each top-level directory represents a community/project, and many communities contain `cluster_*.py` scripts that can be used as labeled groups (clusters) for downstream tasks such as:

- pattern classification / clustering baselines
- representation learning over code communities
- weakly-supervised labeling / rule mining
- benchmarking retrieval or similarity across communities

## Repository structure

- Each **top-level folder** is a community (example: `AgentBench/`, `3DOD_thesis/`, `adaptive-classifier/`).
- Many communities include scripts like:
  - `cluster_0.py`, `cluster_1.py`, …
  - (sometimes additional files, configs, assets, or subfolders)

> Tip: Treat each folder as an independent unit. Dependencies and runnable entrypoints can differ per community.

## Getting started

### Prerequisites

- Python 3.10+ recommended
- Git

### Create a workspace environment (optional)

Because communities can have different dependency needs, there isn’t a single guaranteed `requirements.txt` for all folders.

If you’re building tooling on top of the corpus (e.g., feature extraction or a classifier pipeline), start with a minimal environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
```

Then install what your pipeline needs (examples):

```bash
pip install numpy pandas scikit-learn
```

## How to use this repo for pattern classification

Common workflows:

1. **Index communities**: scan folders and cluster files.
2. **Extract features**: AST-based, token-based, embeddings, metadata.
3. **Train/evaluate**: treat `cluster_k.py` as labels, or derive labels from folder/community names.

### Example: list all cluster scripts

```bash
find . -maxdepth 2 -type f -name "cluster_*.py" | sort
```

### Example: run a cluster script

Some communities contain executable scripts:

```bash
python adaptive-classifier/cluster_0.py
```

If a script fails due to missing dependencies, treat it as a signal that the community has its own environment needs.

## Adding a new community

1. Add a new top-level folder with a clear name.
2. Place cluster scripts as `cluster_<id>.py` (consistent naming helps automation).
3. If the community requires specific dependencies, include one of:
   - `requirements.txt`
   - `pyproject.toml`
   - `environment.yml`
4. Keep large datasets and model weights out of git (see `.gitignore`).

## Reproducibility notes

- Different communities may come from different sources and may not be runnable out-of-the-box.
- Prefer writing your experiments as separate tooling that *consumes* this corpus (indexing, feature extraction, training), rather than modifying each community.

## Contributing

Contributions are welcome:

- adding communities or cluster groupings
- improving naming consistency
- adding corpus tooling (indexers, dataset builders, evaluation scripts)

If you add external code, ensure licensing is compatible and clearly documented.

## License

This repository is licensed under the MIT License — see [LICENSE](LICENSE).

Important: individual community folders may include or be derived from third-party projects that can carry their own licenses/terms. When in doubt, check the relevant folder for license files or upstream references.
