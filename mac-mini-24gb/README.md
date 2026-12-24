# Inkling 2 Mini bit225 on a 24 GB Mac mini

Runs Inkling 2 Mini EXLR8 bit225 with 262,144 tokens of FP8 KV shared by up to 2 sessions, up to 262,144 tokens of context per session, and the DFlash2 speculative drafter. It reads pictures too.

## Run it

You need a Mac mini with an M4 and 24 GB of memory, about 25 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-mini-24gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads about 19 GB. The drafter is part of the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

Close other big apps first. The model fits in 24 GB, but not much is left over.

## Measured speed

Mac mini M4, tesserax 0.8.20, 2026-12-23, thinking off, with other apps open.

| Test | Result |
|---|---|
| One session, code | 48.7 tok/s |
| One session, prose | 25.2 tok/s |
| One session, structured output | 54.9 tok/s |
| 1 / 2 sessions, total | 36.0 / 51.4 tok/s |
| Reading an 8K / 32K prompt | 254 / 221 tok/s |

Reading long prompts takes time. The first answer to a new 8K prompt came after 32 seconds, and to a new 32K prompt after 2.5 minutes. Two prompts of 131K tokens sent together took 15 and 31 minutes. Follow-up messages are quick, because the server keeps what it has already read: the next answer after an 8K or 32K prompt started in under a second.

## Load test

We first filled all 262,144 tokens of KV memory with two long documents. Then 2 sessions ran at once for 40 minutes with short, 2K, 8K and 32K prompts and pictures.

- 103 requests finished with no errors, after reading 1.1 million prompt tokens.
- The lowest free memory was 7%. The Mac was already using 6.6 GB of swap for its other apps, and that rose by up to 1.8 GB.
- The longest wait for an answer was about 4 minutes.
- All 5 picture tests passed.
- During the 40 minutes the model found the right item in a list 36 times out of 38.
- It got one of the two long documents wrong: asked about one line in 131K tokens, it was right once and wrong once.

## Leave thinking on

Thinking is on by default. If you turn it off, the model sometimes thinks anyway on longer prompts and then gives its answer a second time. The [one-Spark page](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera/tree/main/dgx-spark-1x#leave-thinking-on) explains it, and also why this model is a poor fit for long agent sessions.
