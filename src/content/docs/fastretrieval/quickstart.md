---
title: Quick start & HTTP server
description: "Install fastretrieval, run local ONNX/GGUF embeddings and reranking in Python, and serve shared models with fastretrieval-server"
---

`fastretrieval` runs local embeddings and reranking on ONNX Runtime or GGUF with no PyTorch dependency. This page covers the shortest path from install to working Python calls and the shared HTTP service.

## Install by workload

```sh
pip install fastretrieval            # text ONNX only
pip install "fastretrieval[gguf]"    # GGUF via llama-cpp-python
pip install "fastretrieval[image]"   # image and ColPali embeddings
pip install "fastretrieval[server]"  # shared /embed + /rerank HTTP server
pip install "fastretrieval[all]"     # everything above
```

Prebuilt package-manager shims are also available via `brew install n24q02m/tap/fastretrieval` or `scoop install fastretrieval`.

> **CLI entrypoint note:** Only the HTTP server command **`fastretrieval-server`** is shipped as a console script. There is currently no bare `fastretrieval` CLI alias.

## Python quick start

### Text embeddings & MRL truncation

```python
from fastretrieval import TextEmbedding

model = TextEmbedding()  # INT8 ONNX default
vectors = list(model.embed(["hybrid search without PyTorch", "local ONNX runtime"]))
# Each vector is L2-normalized

# Matryoshka (MRL) truncation to a smaller dimension
short = list(model.embed(["compact index entry"], dim=256))
```

### Reranking

```python
from fastretrieval import TextCrossEncoder

reranker = TextCrossEncoder()
scores = list(reranker.rerank(
    query="local embedding runtime",
    documents=[
        "fastretrieval uses ONNX Runtime with no PyTorch.",
        "How to bake sourdough bread.",
    ],
))
# scores: floats in [0, 1], higher is more relevant
```

### Bring your own model

Use `CustomModelSpec` with `TextEmbedding` or `CustomRerankerSpec` with `TextCrossEncoder` to load any compatible Hugging Face or local ONNX repo under the same contract. See the [fastretrieval README](https://github.com/n24q02m/fastretrieval#custom-models-bring-your-own) for full field definitions.

## Shared HTTP server (`fastretrieval-server`)

When multiple agents or services share a host, run one `fastretrieval-server` process so the ONNX/GGUF session is loaded once instead of per client:

```sh
pip install "fastretrieval[server]"
fastretrieval-server --version
fastretrieval-server            # default 127.0.0.1:9800
```

| Endpoint | Method | Purpose |
|---|---|---|
| `/embed` | `POST` | Embed `input` (list of strings) using a model alias or registered name |
| `/rerank` | `POST` | Score `documents` against `query` |
| `/health` | `GET` | Liveness probe returning `{status, version}` |
| `/models` | `GET` | Registered embed and rerank alias tables |

## Python 3.15 compatibility

CPython 3.11 through 3.15 are supported in CI. `onnxruntime` does not yet ship a `cp315` wheel on PyPI, so loading an ONNX model on Python 3.15 raises a clear `ImportError` explaining the missing wheel. Use Python 3.11-3.14 (or the GGUF extra where supported) for local ONNX inference.

## Next steps

- [fastretrieval Overview](/fastretrieval/overview/)
- [Source & full API reference](https://github.com/n24q02m/fastretrieval)
