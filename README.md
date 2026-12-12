# Second Read

An offline proof of concept for collecting evidence from visible EPR documents
and helping a human abstract NICOR/NCHDA fields. It works from shared windows or
screenshots without requiring complete record exports. The reviewer decides.

**Synthetic material only.** This is an experimental second reader, not a
validated clinical tool or NICOR submission system. Working version: [VERSION](VERSION) (unreleased);
model quality and client demonstration readiness remain unverified.

## Try it

Open [ScreenRead.html](ScreenRead.html) directly in a desktop browser with
JavaScript and WebAssembly enabled. The 7.94 MB file embeds OCR and the dictionary;
normal collection/review needs no installation, account, server or runtime download.

1. Open a case for one fictional patient and target procedure.
2. Share the records window, check the proposed view and case, then choose
   **Start automatic reading**. Scroll with Second Read visible; use
   **Change document** before reading another document. Pasted/chosen images work too.
3. Choose **Continue to review** to pause collection and finish pending reads.
   Inspect each passage and source image, then **Approve**, **Change** or **Defer**.
   Preparing or selecting a value never approves it; new evidence requires reapproval.
4. Save the case to retain images and unfinished edits. Export CSV for reviewed
   values and manual transfer. Nothing writes to an EPR or audit database.

Start with the [fictional records viewer](tests/fixtures/records.html), or select
**Try fictional operation image** under **Use screenshots instead** in the app.
Only visible views are collected; fast scrolling can leave gaps. Large views may
be reduced for OCR, so check readability and revisit missed content.

## Capabilities and limits

- **Local OCR and retrieval:** Tesseract plus a provisional dictionary of
  648 rows across 32 fields. Retains images, OCR coordinates and document context.
- **Human review:** prepared weight/height, labelled device identifiers and NYHA
  values, plus source-wording drafts and manual corrections. Device sizes require
  manual checking/entry. Dictionary hints never establish submission codes.
- **Storage:** memory-only cases allow 80 views/160 MB serialized data. An explicitly selected
  local evidence file allows 1,000 views/1 GB, with 20 MB metadata. Reopened archives
  are read-only until a writable file is selected. **Save before closing:** only
  completed downloads/checkpoints retain your work. [Storage details](docs/source-storage.md).
- **Optional interpretation:** a separate Odin/curl command sends exported
  synthetic text through your configured SSH tunnel to Ollama. Import its
  evidence-linked temporal proposals in paused Review; approve each field yourself.
  The browser makes no model connections and bundles no model runtime or weights.
  [Ollama setup and workflow](docs/ollama-interpretation.md).

**Verification:** native tests, build/vet checks and automated Linux browser/OCR
checks pass. Live model probes exposed semantic errors and omissions despite valid
quotations. Real sharing, offline network inspection, memory, accessibility,
Windows/macOS support and reviewer benefit remain open. A lightweight 16 GB CPU-only laptop is the target;
server inference does not establish that target. [Evidence and open gates](docs/evaluation.md).

## Development

Odin owns domain logic and compiles to embedded, zero-host-import WASM. JavaScript
handles browser APIs, rendering and OCR promises. Edit source, then rebuild the
generated HTML. Use the compiler pinned in [odin-version.txt](odin-version.txt)
and `wasm-ld`; no Node/npm setup is required.

```sh
odin build tools -o:speed -out:second-read-tools
./second-read-tools build
odin test tests/odin -out:second-read-tests
odin test tools -out:second-read-tests
./second-read-tools check
```

See [architecture](docs/odin-architecture.md), [evaluation/browser checks](docs/evaluation.md),
[CI and required checks](docs/ci.md), and the [laptop checklist](docs/laptop-checklist.csv).
Original `references/` and local reports stay ignored; neither is needed for ordinary builds.

`VERSION` contains the sole working version as `MAJOR.MINOR.PATCH`. After changing it, rebuild the app
and use `git branch -m "$(./second-read-tools branch-name)"` to align a snapshot
branch. `check` detects mismatched snapshot names; `branch-check` verifies explicitly.
Historical versions in evaluation records stay fixed to their measured builds.

## Licence

[MIT](LICENSE). Embedded third-party notices retain their own terms;
[vendor provenance and hashes](src/vendor/manifest.json) accompany the OCR assets.
