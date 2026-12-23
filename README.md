# Inkling 2 Mini recipes for Tessera

Recipes by Bertholomus AI for running Inkling 2 Mini with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [Inkling 2 Mini bit225](#1x-dgx-spark-128-gb-inkling-2-mini-bit225) | **168.5** | **362.6** (8 sessions) | **3,912** (32K) | 1M | 5,242,880 fp8 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware below. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: Inkling 2 Mini bit225

[![Inkling 2 Mini bit225 on 1x DGX Spark, 128 GB: 168.5 tok/s for one session, 362.6 tok/s in total for 8 sessions, 3,912 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#8d440c5310c281c825b0868b4fdc3e384293dee7 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 8 sessions ran for 44 minutes: 530 requests finished with no errors, and at least 13.4 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x/)**
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- The engine: [kindlingai/tessera](https://github.com/kindlingai/tessera)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/inkling-2-mini-exlr8-bit225](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-bit225), with the drafter inside
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: Apache-2.0
