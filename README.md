# Inkling 2 Mini recipes for Tessera

Recipes by Bertholomus AI for running Inkling 2 Mini with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## More

- Weights: [kindlingai/inkling-2-mini-exlr8-bit225](https://huggingface.co/kindlingai/inkling-2-mini-exlr8-bit225), with the drafter inside
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: Apache-2.0
