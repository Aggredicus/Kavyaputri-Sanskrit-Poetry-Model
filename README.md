# Kāvyaputrī — काव्यपुत्री
Daughter of Poetry · local-first Sanskrit poetry research.

[Demo (pending Pages deployment)](https://aggredicus.github.io/Kavyaputri-Sanskrit-Poetry-Model/) · [Actions](https://github.com/Aggredicus/Kavyaputri-Sanskrit-Poetry-Model/actions) · [Share poetry](https://github.com/Aggredicus/Kavyaputri-Sanskrit-Poetry-Model/discussions/new) · [Roadmap](ROADMAP.md)

Status: research foundation, not a trained Sanskrit model. The original [Daughter reconstruction](https://huggingface.co/vgel/eim1-daughter) has 491,520 parameters; its extracted weights have no specified redistribution license. Obtain authorized assets separately; do not redistribute them here.

## Local experiments
Clone this repository. Install Git, Python and uv. For the original control, follow the upstream model card in a separate local checkout; run its documented seed-2 example. Record upstream revision, asset hashes and environment. The Sanskrit training implementation is pending; see the roadmap and configs/local.json. No training or inference is claimed by the static demo.

## Poetry community
Use [Discussions](https://github.com/Aggredicus/Kavyaputri-Sanskrit-Poetry-Model/discussions) to share original poems, readings and critiques. Copy the [submission template](POETRY.md). Posting does not grant permission for model training; explicit opt-in and license review are required.

## Original studios
CITRA/VARṆA Verse Atelier 1.3.1 and Citrakavya Touch Studio are recovered historical baselines awaiting byte-preserving import. Their checks are educational approximations, not certified Sanskrit grammar.

## Deploy
In Settings → Pages select GitHub Actions. The workflow deploys the static research landing page on main. Review and merge the foundation PR first.
