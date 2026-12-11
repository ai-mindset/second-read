# Source storage for long sessions

Source-image storage, introduced in build 0.7.0, retains complete images separately from the
active case metadata. It does not drop images because OCR text repeats. The
operator must explicitly choose a local evidence file; there is no IndexedDB,
OPFS, automatic cloud storage or clinical database connector.

The single HTML and existing JSON workflow remain available. File-backed mode
uses the browser's File System Access API. Its availability, secure-context and
permission requirements vary; runtime capability and permission failures leave
memory-only collection available. See [Chrome's official runtime documentation](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access)
and [MDN's compatibility/permission notes](https://developer.mozilla.org/en-US/docs/Web/API/Window/showSaveFilePicker).
Real managed-device and direct-file behavior still needs a target-browser check.

## Retention and boundaries

- Memory-only: 80 captured views, 160 MB saved-case budget. Source payloads are
  shared in the host; WASM now retains validated descriptors rather than copies.
- File-backed: 1,000 captured views, 20 MB serialized metadata budget, 1 GB evidence file.
  An 8 MB pending-image target triggers checkpoints; a single larger source can
  temporarily exceed that target. Queued/active OCR images, DOM previews, the
  OCR worker, metadata and browser internals are separate from this buffer.
- File-backed updates reference immutable case-owned captures by ID. Their text,
  coordinates and byte counts are cached once after validation. Neither cache
  fields nor registry trust can be imported from JSON. Full metadata is still
  materialized for checkpoints and strict file reopening. The 20 MB metadata
  limit leaves room for the higher temporary memory needed during that validation.
- Exact encoded images share one source payload, even when several document
  identities reference them. Shifted or changed views remain distinct sources.
  This preserves pixel evidence without assuming identical OCR means identical
  clinical information.
- A source is registered only after native type/encoding validation and SHA-256.
  Imported files also decode every unique image sequentially and compare its
  dimensions with all referencing views before installing the case.
- The captured-view list initially renders 50 entries. Older views remain in the
  case and can be shown in further batches or through adjacent-source navigation.
- Closing a case aborts pending file writes and clears source references; the
  next patient uses a different case. A reopened archive is read-only until the
  operator explicitly chooses a writable file.

Choosing a nonempty output file requires a valid archive for the same case.
ScreenRead appends to it and verifies reused sources. It does not truncate a
source file that it may still need to read, overwrite another patient's archive,
or silently replace a malformed file. Size/last-modified checks detect ordinary
external edits before appending and again before committing an open writer.

## Checkpoints and approval

Image bytes are appended through a transactional writable stream. Successful
checkpoints close/commit it before releasing pending source strings. Buffer
thresholds can commit provisional evidence automatically after file opt-in;
field decisions and newer evidence still require Save case to guarantee they are
included in the latest checkpoint. The unsaved-work warning remains active.

On write/commit failure, the preceding committed file remains and pending source
strings remain available in the page. Selecting another writable file, or an
intact matching archive, can recover those sources. Closing/reloading can lose
uncommitted work. File operations never approve a field or insert database rows.
Before explicit approval or CSV export, file-backed supporting images are loaded
and checked against their registered hashes. Failed source reads block the action.

## File format

A `.screenread.evidence` file uses the `screen-read-evidence/1` envelope:

1. One UTF-8 JSON header line with `schema` and the immutable `caseId`.
2. Source payloads: the exact ASCII data URLs, each stored once by SHA-256.
3. Checkpoint JSON: `schema`, `caseId`, `record` and `sources`. The record retains
   `screen-read/2` fields and provenance but its capture `image` values refer to
   the source hashes. Source entries have `id`, absolute byte `offset` and `bytes`.
4. A newline, then a JSON footer line with `screenReadCheckpoint: 1`, checkpoint
   `offset`, `bytes` and `sha256`, followed by a final newline.

Later appends can leave earlier checkpoints in place. The final footer identifies
exactly one completed checkpoint. Checksums detect corruption; they are not a
signature or clinical authenticity claim. Odin validates integer/size bounds,
nonoverlapping source ranges, case ownership, source membership, metadata shape,
word offsets, coordinates, evidence and review rules. Source bytes are checked
against registered hashes when loaded. Internal registry trust fields cannot be
imported from JSON. Existing inline-image JSON cases continue to open normally.

## Verification evidence and remaining work

A temporary host reproduced the 0.6.1 issue: 80 valid one-pixel-shifted screenshots
produced one text finding, and capture 81 hit the old cap. Separately, five shared
images could appear under 75 captured-view identities; view count did not equal
physical image-payload count.

The 0.7.0 host exercise retained 600 views across 15 document identities, reopened
sources byte-for-byte, preserved drafts, rejected read-only writes and recovered
from failed writes/commits. One 90-unique-source run peaked at 7,993,442 pending
source bytes and 8,126,464 WASM linear bytes. It used actual packaged WASM and the
file adapter with simulated file I/O and PNG decoding. These are component
measurements, not total browser memory, OCR speed or a one-hour soak result.

The final app's [600-distinct-image component run](../reports/local/source-storage-0.7.0.json)
peaked at 7,941,828 pending-source bytes and 7,667,712 WASM linear bytes, with a
244,061,449-byte evidence file. Its report pins the app SHA-256. This image-focused
run had empty OCR word arrays and is complemented by the richer workload below.

A separate 300-word-per-view transport workload exposed repeated parsing of
unchanged OCR metadata: at 600 views, a case-size request took 2,547 ms and WASM
memory reached 470 MB. With immutable capture references and cached byte counts,
the 600-view request took 14.5 ms and collection used 22.6 MB of WASM linear
memory. All 180,000 synthetic words survived checkpoint/reopening. Strict bulk
reopening peaked higher, at 568 MB of WASM memory; this is distinct from the
collection measurement and motivates the metadata cap. These temporary-host
measurements use simulated file I/O/image decoding, not browser OCR or OS RAM.

The permanent browser checks use native File/Blob, image decoding and canvases
with simulated disk handles. They cover 600 views, sharing of source payloads,
reopen, corruption/truncation, pending-data recovery, external edits and patient
isolation. A UI scenario checks explicit file enablement, source corruption
blocking approval, explicit approval and checkpoint reopening. Real file-picker
permissions, interrupted native disk writes and full-process memory through an
hour-long mixed document/patient workflow remain manual gates.
