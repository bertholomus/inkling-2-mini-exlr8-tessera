# Inkling 2 Mini recipes for Tessera

<!-- banner:start -->
![Inkling 2 Mini recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Inkling 2 Mini with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | Many sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x&nbsp;DGX&nbsp;Spark, 128&nbsp;GB | [bit225](#1x-dgx-spark-128-gb-inkling-2-mini-bit225) | **168.5** | **362.6**&nbsp;(8&nbsp;sessions) | **3,912** | 1M | 5,242,880&nbsp;fp8 |
| Mac&nbsp;mini&nbsp;M4, 24&nbsp;GB | [bit225](#mac-mini-m4-24-gb-inkling-2-mini-bit225) | **48.7** | **51.4**&nbsp;(2&nbsp;sessions) | **221** | 262,144 | 262,144&nbsp;fp8 |
| Mac&nbsp;Studio, 256&nbsp;GB | [bit325](#mac-studio-256-gb-inkling-2-mini-bit325) | **225.1** | **327.6**&nbsp;(8&nbsp;sessions) | **3,427** | 1M | 4,194,304&nbsp;bf16 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: Inkling 2 Mini bit225

[![Inkling 2 Mini bit225 on 1x DGX Spark, 128 GB: 168.5 tok/s for one session, 362.6 tok/s in total for 8 sessions, 3,912 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#95d2b63417f3c19fcb5e2d41bd57ed3b355b4a1c serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 8 sessions ran for 44 minutes: 530 requests finished with no errors, and at least 13.4 GiB of memory stayed free.

**[Recipe and full results](dgx-spark-1x/)**

### Mac mini M4, 24 GB: Inkling 2 Mini bit225

[![Inkling 2 Mini bit225 on Mac mini M4, 24 GB: 48.7 tok/s for one session, 51.4 tok/s in total for 2 sessions, 221 tok/s prefill, 262,144 tokens of context](docs/cards/mac-mini-24gb.svg)](mac-mini-24gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#1085da3991d1543c406243ff24426be2a9d7cd2a serve
```

Tested: 2026-12-23 on an M4 with tesserax 0.8.20. We filled all of the KV memory, then 2 sessions ran for 40 minutes: 103 requests finished with no errors, and at least 7% of memory stayed free.

**[Recipe and full results](mac-mini-24gb/)**

### Mac Studio, 256 GB: Inkling 2 Mini bit325

[![Inkling 2 Mini bit325 on Mac Studio, 256 GB: 225.1 tok/s for one session, 327.6 tok/s in total for 8 sessions, 3,427 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#7c2b697c6c46a3590f30f57f29f3ac9042bb4335 serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 8 sessions ran for 51 minutes: 298 requests finished with no errors. In a second test the KV memory grew to its full size with 8 chats of 272K tokens, and at least 35% of memory stayed free.

**[Recipe and full results](mac-studio-256gb/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `inkling-2-mini` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "inkling-2-mini", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. This is our own run with this repo's recipe, with thinking on and a temperature of 0.6. In 4 of the 72 tries the model kept thinking until it hit the limit of 32,768 tokens, three times in a row, so those tries failed. In long jobs like these, set a token limit in your app and retry when an answer comes back empty. The original model has no BusinessMark score yet, so we cannot say how much the smaller weights matter here.
<!-- quality:end -->

<!-- weights:start -->
## The weights

![How close these weights stay to the original](docs/weights.svg)

| Weights | Used on | Bits per expert weight | KL divergence | Same next word as the original |
|---|---|---|---|---|
| **EXLR8 bit225** | DGX Spark, Mac mini | 2.25 | 0.031 | 93.7% |
| **EXLR8 bit325** | Mac Studio | 3.25 | 0.015 | 96.0% |
| EXLR8 k4 | not used here | 4.00 | 0.010 | 96.9% |

These are our own numbers, from the weights pages ([bit225](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-bit225), [bit325 and k4](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-k2-k3-k4)). [QuantMark](https://github.com/kindlingai/quantmark), a benchmark for quantized weights, has not scored this model yet.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. bit225 means 2.25 bits per expert weight on average, and bit325 means 3.25.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights, with the drafter inside: [bit225](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-bit225) and [bit325](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-k2-k3-k4)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: Apache-2.0
