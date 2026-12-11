# Optional Ollama interpretation

The current build (see [VERSION](../VERSION)) includes an optional native Odin/curl
path for interpreting collected OCR
text. The user explicitly authorized the existing local Ollama server reached
through an SSH tunnel. The HTML app stays a direct-file offline application with
`connect-src 'none'`, embedded OCR and zero WASM host imports. No Python, npm,
model download, new HTTP server or browser network permission is introduced.

This is synthetic-only research. A model response is a proposal, including when
it passes every transport and evidence check. It is not an approved abstraction,
clinical decision or authoritative coding specification.

## Run it

Keep the existing SSH tunnel open (the user's configured `ssh server` workflow).
The development probe reached `http://127.0.0.1:11434`. Do not infer that another
machine uses the same SSH alias or forwarding configuration.

Build the optional tool with the pinned compiler, from the repository root:

```sh
odin build tools -o:speed -out:second-read-tools
./second-read-tools model-check --endpoint http://127.0.0.1:11434 --model qwen3.8:27b
```

`model-check` verifies the server version, installed model digest and completion
capability, and rejects advertised remote/cloud models. It does not download
weights or measure quality. Choose an explicitly installed model; no model is
selected silently. The initial probe found Ollama 0.40.21 with `qwen3.8:27b` loaded,
digest `aaee06c39dcf2437cde036998d960e1fc1494b8191be7cc9657d01e509097813`.

1. Collect a small fictional case and open paused Review after reads finish.
2. Expand **Interpret collected text with your local Ollama server**, confirm
   synthetic-only material, then **Export interpretation request**. The browser
   downloads OCR text and document context; it sends nothing to the server.
3. Run the command with the actual downloaded path and a new output filename:

   ```sh
   ./second-read-tools interpret --synthetic \
     --endpoint http://127.0.0.1:11434 --model qwen3.8:27b \
     --input /path/case.screenread.request.json \
     --output /path/case.screenread.interpretation.json
   ```

4. **Import interpretation result** into the same case in paused Review. Check
   each field's model narrative, rationale, quotations, document context and dates.
   **Check model source image** opens its retained source. Citation dates come
   directly from document metadata and are labelled as document dates. Clinical
   event dates remain in the quotations and provisional narrative; they need
   review. Capture order is never a temporal resolution rule.
5. **Prepare model finding for review** creates a narrative draft and attaches
   the cited sentence/heading context. It clears codes, preserves reviewer notes,
   and does not approve anything. For structured measurements, labelled device
   identifiers and NYHA, inspect the interpretation and use the existing safe
   proposal or **Change** route. Correct, Defer or explicitly Approve each field.
   Conflicts and common absence-of-information statements also require a manual
   decision; the latter are not patient findings and do not prepare accepted values.
6. Save the case/evidence file to retain imported proposals and unfinished drafts.
   Unsaved proposals can be lost on closure. CSV contains only reviewed decisions.

End users need no compiler for normal OCR/review. This optional development path
currently requires building/running the native tool; cross-platform executable
distribution and a seamless one-click model connection are not implemented.

## Data and validation

Odin owns request construction, prompts, generation schema, response validation,
temporal provenance, draft preparation and stale-state policy. Browser JavaScript
only handles user controls, local files, rendering and source-image I/O.

Requests use `screen-read-interpretation-request/1`, containing case ID, procedure
date, dictionary hash, field IDs/names and every retained capture's text and
document/date/episode relationship. They omit images, OCR coordinates, reviewer
initials, case reference and dictionary coding hints. The complete encoded request
must fit 16,000 UTF-8 bytes; larger cases fail visibly without truncation. This
first bounded implementation does not batch long cases or summarize away source
text. The model request conservatively sizes context at 16,384 or 32,768 tokens
from UTF-8 input/schema bytes, output allowance and chat framing. It uses an 8,192 output-token limit,
temperature zero, seed zero, thinking off and nonstreaming output. The limits
are an engineering choice, not a promise of complete abstraction or fast inference.

The prompt distinguishes planned/completed, absent/suspected/confirmed,
historical/current and conflicting evidence; preserves earlier interventions for
2.02; and asks for deterioration/recovery reasoning across dated sources. Unknown
dates and episode relationships stay unknown. Missing matches are not absence.
Acute observations are not inferred chronic comorbidities. Units and relevant
device/structure identity must be retained; OCR prefixes are never repaired by
guessing. Source text is untrusted data, not executable instructions.

Each finding retains `resolved_finding`, `decision_rationale`,
`supporting_snippet`, `needs_human_review` and `updated_running_state`. Every quote
must be an exact substring of a case-owned source. The generated schema permits
only capture ID, exact quote and temporal state in a citation. Odin attaches the
source document date with `dateBasis: document`, or leaves the date empty with
`dateBasis: unknown`. The model cannot supply these metadata fields. This is
deterministic source annotation, not repair of an invalid response. Clinical
event dates remain untrusted narrative claims linked to quoted text. The saved
result format also validates explicitly dated older citations, requiring the
date verbatim inside the quotation. These rules establish literal
grounding, not semantic entailment. A model can still misread a qualifier, choose
the wrong event or repeat an OCR error. Only human review can approve a value.

The result envelope `screen-read-interpretation-result/1` records request/source
hashes, model name/digest, server version and timestamp. Missing or wrongly typed
members, unknown fields/extra keys, foreign sources, invented quotations, codes,
false review flags, invalid dates, incomplete/truncated replies and changed model
identity fail. There is no JSON-repair, automatic retry, cloud fallback or forced
interpretation of an invalid response. Generated findings require a nonempty
proposal and at least one quotation. Unsupported fields must be omitted and stay
unreviewed; an empty findings array is valid. This does not mean those findings
are absent. The saved-case format still preserves earlier abstention rows.

Imported results persist as validated `model_interpretation` history events in
the existing `screen-read/2` case; no new top-level case field is introduced.
Saved-case import validates them again. A new model run supersedes the preceding
run's proposal list. It never overwrites a human decision or draft on import.
Changed collected text invalidates old proposals, reopens model-derived approvals
even when no new dictionary term matches, and prevents approving a stale model
draft. Rerun interpretation or correct/review manually and remove the old generated
request note. Existing reviewer notes are preserved when preparing a newer draft.

Native curl is invoked with an argument vector, no shell, curl configuration,
proxies or redirects. Only literal loopback HTTP addresses with an explicit port
are accepted. Requests travel on stdin via a temporary file, not process arguments;
the file is created exclusively with owner permissions and removed after closure.
Calls have connection, overall-time and response-size limits (180 seconds by
default; explicit `--timeout-seconds 15..600` is available). A separate native
wait timeout stops/reaps curl. Inputs and responses use bounded file reads.
Outputs use exclusive
creation so existing files/symlinks are not overwritten. Ctrl-C stops the foreground
tool; no partial response is imported automatically. Server cancellation/unloading
after client interruption is not established. A loopback URL cannot independently
prove the SSH server's configuration or that the server never forwards traffic;
that remains an explicit deployment responsibility.

## Synthetic probe and outstanding gates

To exercise the protocol without preparing an image-backed app case:

```sh
./second-read-tools model-example --output reports/local/probe.request.json
./second-read-tools interpret --synthetic \
  --endpoint http://127.0.0.1:11434 --model qwen3.8:27b \
  --input reports/local/probe.request.json --output reports/local/probe.result.json
```

The probe has six deliberately unordered authored transcripts: historical and
target interventions, a future plan, deterioration/recovery and conflicting valve
sizes. Its request belongs to `SYN-MODEL-PROBE`; it cannot be imported into an
unrelated app case. It is not an OCR test or an adjudicated clinical answer set.
Reports and generated request/results stay ignored under `reports/local/`.
For an explicit synthetic debugging run, `--diagnostic-output NEW_RAW.json`
retains the bounded raw server reply separately, including replies rejected by
validation. This is optional; the raw file is not an importable model result.
Keep it with ignored synthetic reports, and inspect it as untrusted model output.

Native regressions and the development browser harness cover literal validation,
request/source hash interoperability, review gating, draft/save/reopen/CSV,
case isolation and stale evidence. The harness uses synthetic model replies;
it does not establish actual inference quality. Current live-run evidence and
outstanding browser, server resource, latency and reviewer-benefit measurements
belong in [evaluation.md](evaluation.md). Server inference is separate from the
unverified baseline target of a 16 GB CPU-only hospital laptop.

The implementation follows Ollama's documented [chat API](https://docs.ollama.com/api/chat)
and [structured outputs](https://docs.ollama.com/capabilities/structured-outputs);
Odin validates responses independently of schema-constrained generation.
