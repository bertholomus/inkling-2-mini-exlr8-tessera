# Inkling 2 Mini bit325 on a 256 GB Mac Studio

Runs Inkling 2 Mini EXLR8 bit325 with 4,194,304 tokens of BF16 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need a Mac Studio with 256 GB of memory, about 40 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads about 31 GB. The drafter is part of the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.20, 2026-12-23, thinking off. We ran the benchmark before and after the load test; these are the lower numbers.

| Test | Result |
|---|---|
| One session, code | 225.1 tok/s |
| One session, prose | 100.4 tok/s |
| One session, structured output | 258.2 tok/s |
| 1 / 2 / 4 / 8 sessions, total | 174.0 / 237.0 / 299.2 / 327.6 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,147 / 3,427 / 1,720 tok/s |

## Load test

8 sessions ran for 51 minutes with a mix of short, 8K, 32K and 128K prompts (up to 169K tokens) and pictures.

- 298 requests finished with no errors, after reading 11.7 million prompt tokens.
- At least 60% of memory stayed free, and it stayed level after the first 20 minutes. The KV memory grew to 2,098,176 tokens in this test.
- The longest wait for an answer was about 36 minutes, and 2 requests took more than 30 minutes, with all 8 sessions busy.
- All 13 picture tests passed.

In a second test, 8 chats of 272K tokens each were open and writing at the same time. The KV memory grew to its full 4,194,304 tokens, at least 35% of memory stayed free, and there were no errors.

## Very long prompts

The server reads very long prompts one after another. A 262K prompt took a little over 4 minutes to read. When we sent 8 prompts of 272K at once, the first chat started to answer after 5 minutes and the last after 79 minutes.

With several chats this long, a follow-up can also make the server read the whole chat again.

## Lookups in long prompts

The load test also asks the model to find one item in a long list of near-identical lines. It got 93 of 102 right. On one DGX Spark, most misses came from lists of about 169K tokens. If you need exact lookups in prompts that long, check the answers.

## Leave thinking on

Thinking is on by default. In our tests of the bit225 version on one DGX Spark, turning it off sometimes made the model give its answer twice, so "76" came back as "7676".
