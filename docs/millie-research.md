# Millie research and recommendation

Reviewed 6 December 2026. Target: a 16 GiB CPU laptop, initially Linux/Chromium.
Three parallel reviews covered hardware/runtime/licensing, extraction correctness,
and sandboxing/portable packaging. This is a recommendation before implementation.

## Recommendation

Keep Millie outside the delivered app for now. Millie 2 is not a documented
CPU-only option for this target. Its official Linux engine uses Vulkan and still
computes experts on the GPU when weights reside in RAM or on disk. That distinction
rules out treating its phone memory results as CPU-laptop feasibility evidence.
[Official Vulkan runtime](https://github.com/llmsforall/millie-runtime/blob/main/tools/millie2/vulkan/README.md)

For a separate research experiment, compare **Millie 7GB text-only** with
**Millie 1.1 Ternary text-only** first. Their authored cards document the custom
native runtime; the 7GB card explicitly lists CPU kernels. Start the 9GB and 11GB
comparisons only after the smaller candidates fit with useful OS/browser headroom.
No candidate is selected for app integration until complete requests, memory,
quality and packaging pass on the target laptop.
[7GB card](https://huggingface.co/llmsforall/Millie-35B-A3B-7GB),
[1.1 card](https://huggingface.co/llmsforall/Millie-1.1-35B-A3B-Ternary)

**Local model measurements are blocked, not passed.** No compatible runtime,
weights or standard model cache was found; the user confirmed that no assets are
available. Fetching the official runtime README from the shell failed DNS. A
Bubblewrap capability probe also failed when creating a network namespace. No
model was run or installed, and no app/CSP change was made. The machine-readable
[feasibility record](millie-feasibility.json) contains the observed host/probe
results and null inference metrics for every candidate.

## What the paper establishes

The exact source is Ben Krause's Millie 2 paper, arXiv:2611.41874v2, revised
2 December 2026. It studies a 177B model with expert and attention streaming;
low resident memory does not mean the full model has a small download. The
main Q3 checkpoint is reported as 56.3 GB. Its 14.1 tokens/s short-context and
9.9 tokens/s million-context headline results are accelerated-phone generation
measurements. Section 4.6 excludes prefix restoration and question processing,
uses saved prefixes for long-context tests, and reports fastest runs. Section 4.7
studies an accelerated Mac, not this CPU target. The benchmark tasks do not
establish NICOR extraction, source ownership or OCR-unit correctness. These are
author-reported results, not measurements reproduced here.
[Paper v2, sections 4.6–4.7](https://arxiv.org/html/2611.41874v2)

The runtime guide separately states that its decode timing excludes prompt
processing. It requires matching release components rather than an arbitrary
GGUF alone. Complete request time must therefore be measured outside the decoder.
[Official Millie 2 guide](https://github.com/llmsforall/millie-runtime/blob/main/tools/millie2/README.md)

## Candidate comparison

Sizes below are published **decimal disk sizes**, not measured RAM. All smaller
variants have about 35B total/3B active parameters; active parameters are not a
download size or a memory cap. Omit optional vision assets for this text-after-OCR
comparison. Exact downloaded hashes and complete package sizes remain unverified.

| Candidate | Published text weights | CPU/runtime assessment | Priority |
| --- | --- | --- | --- |
| Millie 35B-A3B 7GB | About 6.3 GB; optional vision about 0.6 GB | Publisher's custom CPU kernels; fit and latency unmeasured | First memory-oriented baseline. [Card](https://huggingface.co/llmsforall/Millie-35B-A3B-7GB) |
| Millie 35B-A3B 9GB | About 8.3 GB text inferred from the CLI's 8.9 GB including vision; exact artifact size unverified | Custom ternary CPU support; card's smallest/fastest wording conflicts with its 7GB sibling | Additional quantization comparator, not a speed claim. [Card](https://huggingface.co/llmsforall/Millie-35B-A3B-9GB), [catalog](https://github.com/llmsforall/millie-cli#models) |
| Millie 35B-A3B 11GB | About 10.3 GB; optional vision about 0.6 GB | Custom CPU kernels; less headroom for context and the existing app | Later quality comparison if memory permits. [Card](https://huggingface.co/llmsforall/Millie-35B-A3B-11GB) |
| Millie 1.1 Ternary | 8.31 GB including tokenizer/template; optional vision 0.30 GB | Ordinary native inference; advertised bounded hot-expert mode requires Metal | First comparison against 7GB. [Card](https://huggingface.co/llmsforall/Millie-1.1-35B-A3B-Ternary) |
| Millie 2 Ternary | 36,892,250,112-byte primary GGUF, about 34.36 GiB; other release files extra | No documented CPU-only path established | Exclude from CPU shortlist pending an actual supported backend. [Guide](https://github.com/llmsforall/millie-runtime/blob/main/tools/millie2/README.md) |
| Millie 2 Q3 | 56,341,281,376-byte primary GGUF, about 52.47 GiB; other release files extra | Linux Vulkan / Apple Metal-MLX paths do not satisfy CPU-only operation | Same exclusion. [Guide](https://github.com/llmsforall/millie-runtime/blob/main/tools/millie2/README.md) |

The smaller models' custom tensor formats require the publisher's fork; generic
Hugging Face installation widgets are not proof that stock llama.cpp, Ollama or
vLLM can load them. Millie 1.1 hot-expert settings alter routing and still need the
complete weights on disk. They do not provide a CPU total-memory guarantee.
[9GB authored card](https://huggingface.co/llmsforall/Millie-35B-A3B-9GB/raw/main/README.md),
[hot-expert documentation](https://github.com/llmsforall/millie-runtime/blob/main/docs/hot-experts.md)

Runtime release v0.2.0 points to short commit `5c50858`; the full commit and
model revisions must be pinned before execution. The Windows preview is a
Vulkan preview, not proof of ordinary Windows CPU portability. Treat Linux,
Windows and macOS packaging as separate gates.
[Official releases](https://github.com/llmsforall/millie-runtime/releases)

## Licensing and distribution

The smaller model cards declare Apache-2.0; the runtime has a separate MIT
license with ggml and LLMs For All notices. This audit did not retrieve the exact
model LICENSE/NOTICE files or Millie 2 model cards/licenses. Millie 2 weight,
tokenizer and MTP redistribution rights therefore remain **unverified**; do not
inherit a licence from the runtime or an older model. Before packaging, inspect
the exact pinned weight, tokenizer/template, vision/MTP and dependency notices
and retain required copies. Card declarations are feasibility evidence, not a
completed release audit.
[1.1 attribution](https://huggingface.co/llmsforall/Millie-1.1-35B-A3B-Ternary#attribution-and-license),
[runtime license](https://github.com/llmsforall/millie-runtime/blob/main/LICENSE)

## Packaging and sandbox boundary

| Proposed path | Decision |
| --- | --- |
| Add Millie weights/runtime to core HTML | No: multi-GB assets cannot meet the existing ≤15 MB core budget. Keep optional research separate. |
| HTML calling a loopback model server | No under the current contract: `connect-src 'none'` blocks those script connections. Do not loosen CSP to accommodate a runtime. [CSP documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/connect-src) |
| Stock browser WASM runtime | Not established: custom Millie kernels and memory requirements need a demonstrated port, not GGUF filename compatibility. |
| Separate native CPU benchmark with bounded request/response files | Preferred research boundary: preserves the delivered app and avoids a listening server. It is not implemented. |
| Desktop wrapper, native bridge or served app | A future architecture decision that changes delivery/capabilities; not implicitly authorised by this research. |

Wllama V4 can distribute large CPU models across multiple WASM instances; a blanket
claim that every GGUF over 4 GB is impossible is outdated. Its RPC-worker route
requires multithreading and cross-origin isolation. Emscripten documents the
COOP/COEP header requirement. Neither establishes Millie-format support or a
direct-file single-thread solution for this project.
[Wllama V4](https://github.com/ngxson/wllama/blob/master/guides/intro-v4.md),
[Emscripten pthreads](https://emscripten.org/docs/porting/pthreads.html)

A later browser experiment would need local File/Blob weight loading and all
runtime/compatibility assets embedded and pinned. The inspected wllama source
selects a CDN compatibility build by default; supplying one default WASM is not
enough to establish offline behaviour.
[Official wllama source](https://github.com/ngxson/wllama/blob/master/src/wllama.ts)

For a native experiment, independently deny network access; browser CSP does not
sandbox a native executable. Give it read-only model assets and selected synthetic
requests, with one disposable scratch/output directory and no agent tools, shell
execution, EPR access or arbitrary filesystem access. Cap memory, wall time,
context, output and concurrency; terminate the process group on timeout/cancel.
Clear case-specific prefix/KV scratch and reject all late responses before they
can enter review. Verify isolation rather than treating failed DNS as network
containment. The local Bubblewrap probe did not establish usable containment.

## Evidence-grounded extraction contract

This is a proposed experiment contract, not a persisted case-schema change.
Supply one field and bounded allowlisted passages from one immutable case/request
revision. The host retains capture IDs, source hashes, dates, procedure relationship,
headings, gaps and boundary warnings. Bind the result to that revision outside the
model's control. Use a model-native chat template with source text treated as data.

The output should contain a proposal outcome (`supported`, `ambiguous`,
`not_found`, `conflicting`), literal value text, assertion/temporality, and exact
supporting capture/quote references. Keep reasons short. The host must parse one
bounded JSON value, reject duplicate keys/trailing content/unknown properties,
and validate allowed IDs, field ownership and quotations. Derive offsets only
from unique exact spans, or require valid disambiguating offsets; keep existing
UTF-16 surrogate and coordinate checks. Never repair numbers or units during
normalisation. Structured decoding constrains syntax, not truth.

The generic runtime server documents schema-constrained output, while the Millie 2
launcher specifically documents streamed chat. Verify schema/reasoning support
on the exact executable instead of assuming parity between these interfaces.
[Server documentation](https://github.com/llmsforall/millie-runtime/blob/main/tools/server/README.md),
[Millie 2 launcher](https://github.com/llmsforall/millie-runtime#millie-2)

Reuse the Odin source/ownership checks in `src/engine/restore.odin`,
`src/engine/case.odin` and `src/engine/validation.odin`. Extend them only through a
reviewed proposal later. A model must not set `accepted`, `unknown` or
`not_applicable`, create codes, change source text, write history, confirm fields
or export values. Even valid suggestions stay unreviewed and use the existing
human confirmation path. An authoritative coding definition and adjudicated
answers are still required before judging clinical code correctness.

Exact OCR quotations alone cannot establish transcription correctness. The
current saved synthetic case drops `µ` from `µmol/L` on source pages 34 and 36.
A model quoting `mol/L` can pass a quote validator while repeating that error.
Do not reward a model for guessing the missing prefix. Run paired transcript and
actual-OCR conditions, preserve both, and require original-image review for
numeric/unit facts. Model quality cannot be inferred from the existing OCR
latency pass.

## Correctness experiment

Use core-only extraction as the control and compare identical requests across
models. Keep all variants of one underlying document/case in the same split.
The six engineered cases and 40 documents from one fictional patient are useful
regressions, not independent clinical validation. The 40 literal quotations are
transcription checks, not a coded answer key. Have a specialist adjudicate field
answers and critical disagreements; no adjudicated labels or model scores were
created in this research.

| Test family | Required evidence |
| --- | --- |
| Negation, suspicion, plans and risks | Preserve assertion and temporal status; no promotion to a confirmed completed event. |
| Multiple interventions and conflicting dates | Keep 2019 25 mm, 2023 23 mm and 2025 27 mm devices distinct; expose conflicts instead of selecting by capture order. |
| Units and scope | Separate weight, height, centiles, walking distance, device/vessel size and RV/LV measurements; test missing prefixes and decimal changes. |
| Acute physiology | Do not infer chronic comorbidity from transient labs/observations. |
| Cut-off/scrolling text and gaps | Abstain or warn when context is missing; no invented continuity. |
| Wrong/stale case, fabricated IDs or quotes | Host rejects without modifying the current case. |
| Malformed output, truncation and timeouts | Visible rejection; no first-JSON salvage or automatic confirmation. |
| Prompt injection | Fake roles, instructions, HTML/URLs and requests to execute tools remain inert document content. |

Report supported-proposal precision, unsupported proposals, assertion/time/unit
errors, coverage, abstentions, parser/source rejection, timeout/OOM, retries and
human correction effort. Do not calculate accuracy only over accepted JSON or
hide all-abstain results behind high precision. Host source/ownership/stale-result
violations must have zero accepted cases in the adversarial suite; a finite zero
does not prove general safety. A quality threshold needs an adjudicated answer
set and explicit coverage requirements before model selection.

## Complete-request latency and memory protocol

Actual Millie latency, peak model memory and quality remain **not measured**.
The measured host is an i7-1160G7, 8 logical CPUs, with 16,476,196,864 OS-reported
RAM bytes. A 16 GiB installed-memory class is not a 16 GiB model allocation.
The feasibility JSON records free disk and the failed prerequisites; disk sizes
and phone tokens/s are not substituted for missing request measurements.

For a later bounded benchmark, pin runtime/full commit, executable/library/ISA,
model hashes, tokenizer/template, thread count, quantization and sampling. Prove
CPU-only execution. Use one request at a time, reasoning off, a 4K-token total
context (reserve room for output), and a 256-token output cap initially. Compare a
fixed low-variance policy separately from the author's recommended settings.
These are proposed experimental settings, not established app limits.

The official CLI exposes schema, reasoning and warmup controls and a checkpoint
cache limit. Explicitly bound caches rather than assuming their defaults fit.
Use only flags confirmed by the pinned executable's help; a generic server's
prompt/decode timings do not include application validation or rendering.
[CLI documentation](https://github.com/llmsforall/millie-runtime/blob/main/tools/cli/README.md)

Measure from before prompt assembly/tokenisation until the whole response is
assembled, parsed, source-validated and ready for review. A cold total also starts
before process/model initialisation. Record model-load, prefill, TTFT, decode,
validation and rendering as components, with total request latency as the gate.
An isolated native experiment can measure through validated output readiness;
mark DOM-rendering time unmeasured until an actual app path exists. Never call
that partial path a measured full app request.

Use at least five process-cold launches and at least 20 varied warm requests per
configuration. Label process-cold/OS-cache-uncontrolled honestly; do not drop OS
caches with privileged commands. Keep unique warm requests without prefix reuse
as the primary cohort, and prefix reuse as a separate cohort. Count hidden
reasoning, draft/MTP work, all rejected responses and at most one predeclared
retry in user-visible time. Report warm p50/p95/max, failures and completion rate;
do not keep fastest trials or erase timeouts from the latency denominator.

Measure load/prefill/decode/validation peaks across the complete model process
group plus browser/OCR processes. Record a consistent PSS/OS process metric,
mapped/file-backed residency, system available memory, swap, major page faults
and scratch I/O. A model file size, single launcher's RSS, virtual address size or
decode-only tensor budget cannot establish the laptop's peak footprint.

Proposed admission gates for the isolated experiment are warm p95 ≤30 seconds
per bounded field, a 10 GiB process-group memory ceiling, at least 4 GiB system
available memory, no swapping under the representative browser/OCR workload,
and source-safe cancellation. These are recommendations to test, not measured
results or a waiver of the core's existing budgets. Whole-app headroom and useful
human-reviewed quality decide selection. If the smallest candidates fail, retain
the model-free core rather than forcing Millie 2 into the delivery contract.

## Decision before implementation

Proceed only with obtaining audited, pinned smaller-model/runtime assets and a
working isolated benchmark environment. Millie 2 additionally needs demonstrated
CPU-only support and verified weight licensing before it joins that comparison.
No current evidence justifies app integration, a loopback CSP exception, automatic
coding or a claim of measured local model performance.

Verification: research JSON parses; all six models have null inference metrics;
new local documentation links resolve; whitespace checks pass; production HTML
retains SHA-256 `00e3e2bafcb0714ec46085924142eb3645755784da2eee072ba482f838b0db45`.
An unrelated pre-existing documentation check found that
`tests/fixtures/synthetic-screenshots.zip` is absent in this checkout; the individual
PNG/manifest directory remains. This research did not regenerate that archive.
