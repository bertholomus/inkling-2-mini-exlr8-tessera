# Inkling 2 Mini recipes for Tessera

Recipes by Bertholomus AI for running Inkling 2 Mini with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
| Hardware | Recipe | KV tokens | Sessions | Needs tesserax |
|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [Inkling 2 Mini bit225](dgx-spark-1x/) | 5,242,880 fp8 | 8 | 0.8.20 or newer |

**1x DGX Spark, 128 GB: Inkling 2 Mini bit225**

```bash
tesserax --recipe git+https://github.com/bertholomus/inkling-2-mini-exlr8-tessera#8d440c5310c281c825b0868b4fdc3e384293dee7 serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 8 sessions ran for 44 minutes: 530 requests finished with no errors, and at least 13.4 GiB of memory stayed free.
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## More

- Weights: [kindlingai/inkling-2-mini-exlr8-bit225](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-bit225), with the drafter inside
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: Apache-2.0
