# hls-surrogate-lab

Train and evaluate HLS resource and timing surrogates from LLVM CDFGs, with optional hls4ml high-level inputs. Graph generation is provided by [hls-ir-graph](https://github.com/brendanrios/hls-ir-graph); [wa-hls4ml-ingest](https://github.com/brendanrios/wa-hls4ml-ingest) prepares the benchmark data. The Python package is named `ll_hls4ml`.

## Setup

Requires Python 3.10+, PyTorch and PyTorch Geometric. Install the package with the analysis dependencies used by the experiment scripts:

```bash
pip install -e ".[analysis]"
```

Start with labeled graph JSON under `<data-root>/graphs/<type>/archive_<n>/`. Training requires labeled non-exemplar graphs **and exemplar graphs**. For the wa-hls4ml workflow, ingest both the desired kernel families and the exemplar projects before tensorization. Each training graph needs the resource and latency labels listed in [the graph schema](src/ll_hls4ml/io/schema.py).

## Prepare and train

By default the data root is `../data` relative to this repository. Set it to the `data_dir` used during ingestion, then build a vocabulary and tensors:

```bash
export HLS_SURROGATE_DATA_ROOT=/path/to/data
python scripts/build_vocab.py --kernels 2layer exemplar
python scripts/build_tensors.py --kernel 2layer exemplar --workers 1
```

The vocabulary is written to `artifacts/vocab/vocab.json`; tensors and their `labels.json` index go under `<data-root>/tensors/`. Use `--help` to select archives and other options. Add kernel families to both commands as needed, and rebuild the vocabulary before tensorizing newly included graph types.

Copy `configs/train.example.json` to a new file **in `configs/`**, then edit its `tensor_dir`, `vocab_path`, and output paths. Training config paths are relative to that file; the data-root environment variable above applies to preprocessing, not these training paths.

```bash
cp configs/train.example.json configs/train.local.json
# Edit configs/train.local.json for your data and desired training settings.
python scripts/train.py --config configs/train.local.json
```

The training script uses the official train/validation/test membership when available for every sample; otherwise it uses a grouped, stratified split. To reuse a split, set `split_manifest_path` to a compatible tensor split manifest in the training config. Ingest's graph manifest is a different format. Runs write checkpoints, predictions, metrics, resolved configuration, and a split manifest under the configured artifact directories. Each experiment runner provides its own `--help` and may require specific, hash-checked inputs.

## Tests

```bash
python -m unittest discover -s tests -v
```

Tensors use `type_embedding_schema_version = 3`. Older tensors may encode AP and AC fixed-point modes differently. Regenerate affected tensors from graph JSON and retrain models that used them; loaders do not automatically migrate or reject older tensors.
