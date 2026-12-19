# Open Research Reciprocity License (ORRL-1.0)

**The "No Ladder-Pulling" License** — a Source-Available Reciprocal Research License (Non-OSI) for ML research, model weights, quantization recipes, datasets, and benchmarks.

- **Canonical URL:** https://aitherium.org/orrl-1.0
- **Short URL:** https://a30.link/orrl
- **Raw Plaintext:** https://aitherium.org/orrl-1.0.txt

> **Honest labeling:** Because excluding a named entity or restricting field-of-use fails the OSI Open Source Definition, ORRL-1.0 is explicitly a **Source-Available Reciprocal Research License** (same family as PolyForm / BUSL / RAIL). Developer CLIs, SDKs, and adoption bricks should stay Apache-2.0 / MIT; ORRL-1.0 is meant for ML research, model weights, quantization recipes, datasets, and benchmarks.

## Files

- [`ORRL-1.0.txt`](./ORRL-1.0.txt) — Drop-in canonical template (replace `[Author / Organization]` and commercial contact email).
- [`ORRL-1.0-AITHERIUM.txt`](./ORRL-1.0-AITHERIUM.txt) — Aitherium, LLC canonical license text used on Aitherium research repos and Hugging Face weights.
- [`ORRL-1.0-SHORT.txt`](./ORRL-1.0-SHORT.txt) — Compact 10-line summary for READMEs and model cards.

## Drop into a GitHub Repository

Copy `ORRL-1.0.txt` to `LICENSE` at your repository root and fill in your copyright holder line.

## Drop into a Hugging Face Model / Dataset Card

1. Copy `ORRL-1.0.txt` to `LICENSE` in the Hugging Face repo.
2. Add to your `README.md` YAML frontmatter:

```yaml
---
license: other
license_name: orrl-1.0
license_link: LICENSE
---
```

Where your weights are derived from permissive upstream base models (Apache-2.0 / MIT), ORRL-1.0 Section 5 explicitly preserves upstream notices and applies ORRL-1.0 to your modifications, quantization recipes, fine-tuned deltas, adapters, evaluations, and combined distribution.

## License of This Template Repository

The template files in `Aitherium/orrl` are dedicated under **CC0 1.0 Universal** (`LICENSE`) so anyone can freely copy and apply ORRL-1.0 to their own research.
