# Development roadmap
All checkpoints pending unless supported by committed evidence. Human approval before merge or model promotion.

| Gate | Owner (proposed) | Acceptance |
|---|---|---|
| P01 | Baseline | Pin upstream revision, hash authorized weights, reproduce documented seed-2 sample |
| P02 | Runtime | Audit licenses, detect CPU/CUDA, Windows/Debian installation and exact parameter counts |
| P03 | Corpus | Licensed Sanskrit sources, Vedic/classical separation, author/work-level holdouts before training, deduplication |
| P04 | Linguistics | Compare akshara, phoneme and subword tokenizers; contextual morphology, sandhi, articulation, matra and rasa descriptors |
| P05 | Evaluation | Independent grammar, chandas and geometric constraints; human literary review; explicit unknowns |
| P06 | Training | Approximately 1M parameters, auto device, eight-hour cap including resumed elapsed time, atomic checkpoints with optimizer/RNG/data cursor, evidence |
| P07 | Benchmark | Blind randomized A/B, shared task IDs, seeds, native-language and language-independent tasks, latency/memory, held-out tests |
| P08 | Evolution | Bounded candidates, immutable ancestry, matched-compute comparisons, reviewed promotion |
| P09 | Studio | Preserve both original HTML files byte-for-byte; integrate Chimera Sanskrit, Svara Lab and ConsciOS via reviewed interfaces |
| P10 | Release | Local installers, Android/browser inference feasibility, security/license audit, reproducibility and user testing |

## Experimental lineages
A frozen original 491,520; B Sanskrit adaptation at matched size; C ~1M scratch; D ~1M compatible inherited weights. Transfer feasibility unverified. Compare 4M/16M/64M only after evidence. Do not claim Sanskrit superiority proves architectural superiority. Original is a character continuation model, not an instruction model; use task-appropriate prompts and report unsupported tasks.

## Evaluation
Proposed weights: grammar 25, meter 25, coherence 20, beauty 15, originality 10, phonetic elegance 5 percent. Report unavailable metrics as unavailable, not zero; do not compute aggregate without complete comparable scores. Keep geometric constraints separate. Record raw outputs, hashes, seeds, decoding settings, split IDs, model revisions and reviewer judgments. Check memorization. No fabricated evidence.

## Agent workflow
Manual fixed roles: runtime/training, corpus/licensing, linguistics/evaluation, studio, independent reviewer. Each contributor owns only assigned paths; coordinate interface changes by PR. No independent agent execution is implied. Never upload private checkpoints or unauthorized weights. Preserve tests, record actual commands/results, and stop at failed gates. Use least privilege and human merge approval.
