# Odin application controller

The current architecture (versioned in [VERSION](../VERSION)) puts crop bounds,
source adjacency, optional model request/result
validation, temporal provenance and model-draft/staleness policy in Odin.
`src/engine/interpretation_policy.odin` owns prompts, generation schema and request
validation; `tools/interpretation.odin` owns native curl and the Ollama adapter.
The browser only exports/imports files and renders field proposals.
The [optional Ollama workflow](ollama-interpretation.md) uses the existing SSH
tunnel, preserving the core CSP and zero-import WASM boundary. Imported proposals
are validated history events, not approvals or a new top-level case format.
Changed evidence reopens model-derived approvals even without dictionary matches.

Build 0.8.0 moves review workflow and control eligibility into Odin while keeping
the application a standalone, offline HTML file. No runtime dependency, server,
browser framework or new saved-case format is introduced.

`src/engine/workflow.odin` owns the evidence-first queue, progress, proposal
prefill and selection, correction state, reviewer reuse, draft reconciliation,
defer/discard, source-wording preparation, manual attachment, approval validation
and navigation. `src/engine/controls.odin` derives control availability from the
browser's resource facts and the existing Odin collection state.

The browser sends explicit actions and form values. Odin returns transient state,
a view model, structured errors and requested focus/navigation. An action that
changes a draft or field also returns the updated case; queries return null for
the case. The view includes table rows and the selected field's evidence IDs,
proposals, warnings and decision. Evidence text is reused from the existing case.
It excludes capture images and OCR word arrays.
It is computed once per action and reused across the table and editor renderers.
The existing file-backed capture references still avoid retransferring unchanged
OCR metadata on subsequent requests.

The case ID binds transient controller state to its owner. A different case
clears carried initials, correction state and pending review navigation. Reopening
starts fresh transient state while preserving saved decisions and drafts. The
controller is not added to `screen-read/2` or evidence archive checkpoints.

Validation returns a message and a stable control identifier from one Odin
implementation. JavaScript no longer recognises English validation messages to
decide which editor to reveal or focus. Dynamic content still uses text nodes;
Odin never sends executable HTML, JavaScript or arbitrary DOM commands.

JavaScript retains the browser adapter: DOM construction and updates, focus and
selection APIs, permissions, streams, image decoding/canvas, OCR promises, file
handles, downloads and resource cleanup. Browser objects remain outside WASM.
The adapter also guards the identity of asynchronous operations. An approval
first validates in Odin, then verifies supporting file bytes, then explicitly
commits through Odin only if the case, selected field, record and controller
state are unchanged. Edits during verification are retained and invalidate that
pending approval. Source verification alone never approves a field.

The native semantic HTML/CSS shell is retained. Licence notices are preserved.
The WASM target remains `freestanding_wasm32` with zero host imports, and embedded
assets and restrictive CSP remain unchanged. The renderer supports the app's
existing elements; it is not a general-purpose UI toolkit.

Application ownership is the maintenance criterion. Routine review behavior
belongs in Odin; browser API, layout and accessibility work still needs the
corresponding browser knowledge. The vendored OCR implementation is not rewritten
to improve a language or line-count ratio.

Making Odin retain the canonical whole case, changing the JSON ABI to a binary
protocol, and group approval remain separate proposals. They are not required for
this controller and have not been implemented. Whole-case ownership needs its
own measured memory/lifetime and recovery design before changing the existing
storage contract.

Native controller tests and the browser harness exercise the same operations.
Hosted DOM substitutes check wiring but cannot establish browser accessibility,
actual permissions, OCR latency or OS memory. Current measurements and unrun
browser gates are recorded in [evaluation.md](evaluation.md).
