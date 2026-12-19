# Muse Glimmer 1.5 local fit demo

A single self-contained `index.html` with two interactive panels: benchmark scores for three models, and a memory-fit check. It uses no CDN, no external assets and no APIs.

## Run

From this directory:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Sources

**Benchmarks:** published benchmark data from the Meta model card.

| Model | DeepSWE v1.1 | AutomationBench | Terminal-Bench 4.1 |
|---|---|---|---|
| Muse Glimmer 1.0 | 4.4 | 6.8 | 0.5 |
| Muse Glimmer 1.5 | 74.1 | 65.0 | 34.9 |
| Qwen4-35B-A3B | 63.0 | 57.9 | 21.2 |

**Memory:** published anchors.

- Weights + 1M KV cache: INT4 about 22.1 GiB, NVFP4 about 21.8 GiB.
- 24 GB fits 512K, or the full million with the vision encoder offloaded.
- 32 GB holds a million tokens.


## What is demo and what is published

- The scores and memory anchors are published figures. The demo does not run any model or benchmark.
- Hardware memory is a **demo input** that you pick. Nothing is detected from your machine.
- Verdicts are lookups against the anchors. There is no memory formula or estimate.
- 512K on 32 GB is marked as fitting because it is smaller than the published 1M figure.
- 48 GB has no published figure, so the demo says it exceeds the published 32 GB anchor.
- The 24 GB and 32 GB anchors are not stated per quant, so changing the quant changes only the quoted size.

## Screenshots

![Glimmer 1.5 selected, showing DeepSWE 74.1 and a 32 GB memory fit verdict](screenshots/glimmer-1-5-fit.png)

*Glimmer 1.5 preset. Published benchmark data. Hardware memory is a demo input.*

![Glimmer 1.0 selected, showing DeepSWE 4.4 and a conditional 24 GB verdict](screenshots/glimmer-1-0-24gb.png)

*Glimmer 1.0 preset with 24 GB demo input.*

## Source URLs

- https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4
- https://aifrontierpost.com/articles/meta-muse-glimmer-1-5-local-agentic-model-dec18/
