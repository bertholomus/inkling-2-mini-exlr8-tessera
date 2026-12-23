# Inkling 2 Mini bit225 on one DGX Spark

Runs Inkling 2 Mini EXLR8 bit225 with 5,242,880 tokens of FP8 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 25 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 19 GB. The drafter is part of the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

tesserax 0.8.20, 2026-12-23, thinking off. We ran the benchmark before and after the load test; these are the lower numbers.

| Test | Result |
|---|---|
| One session, code | 168.5 tok/s |
| One session, prose | 71.5 tok/s |
| One session, structured output | 202.3 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 108.6 / 185.1 / 266.2 / 362.6 tok/s |
| Reading an 8K / 32K / 128K prompt | 3,915 / 3,912 / 3,374 tok/s |

## Load test

8 sessions ran for 44 minutes with a mix of short, 8K, 32K and 128K prompts (up to 169K tokens) and pictures.

- 530 requests finished with no errors, after reading 20.2 million prompt tokens.
- The lowest free memory was 13.4 GiB, and it stayed level.
- The longest wait for an answer was about 39 minutes, and 2 requests took more than 30 minutes, with all 8 sessions busy.
- All 35 picture tests passed.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 154 of 170 right.

We then asked the same 48 questions (thinking off) one at a time and with 8 sessions at once:

| Prompt size | One at a time | 8 at once |
|---|---|---|
| Up to 42K tokens | 32 of 36 | 35 of 36 |
| About 169K tokens | 8 of 12 | 7 of 12 |

So the misses come mostly from very long lists, not from a busy server. If you need exact lookups in prompts that long, check the answers. Two of the one-at-a-time misses were the right number written twice, which the next section explains.

## Leave thinking on

Thinking is on by default. If you turn it off, the model sometimes thinks anyway on longer prompts and then gives its answer a second time, so "76" can come back as "7676". It also happens without the drafter, so the drafter is not the cause.

## Long agent sessions

This model is a poor fit for agent work on a long history. [RealMark](https://github.com/kindlingai/realmark) sends it tool calls on top of about 90K tokens of history, and it could not finish the test on tesserax 0.8.20 (2026-12-23), so it has no score:

- Thinking on: it used almost the whole 8,192-token reply limit on thinking.
- Thinking off: it got stuck repeating one word until it reached the same limit.

It is not specific to this recipe. On an older tesserax (0.6.6), bit225 finished the test but got only 34% to 49% of the answers right, and the larger bit325 build got stuck too.
