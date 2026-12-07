# Upstream maintenance for this fork

Recorded 9 November 2026. The scheduled task **Maintain Open WebUI fork** returns to the review chat on **Monday and Thursday at 10:00 Europe/London**. It is a local desktop task: keep the computer on, this checkout available and the app running. The schedule is configured in the app, not by this document.

## Identity and initial checkpoint

- Fork: [mrkpvk/open-webui](https://github.com/mrkpvk/open-webui), branch `main`.
- Confirmed GitHub parent/source: [open-webui/open-webui](https://github.com/open-webui/open-webui).
- Local reviewed fork head: `57c440271`, with pre-existing uncommitted installation/startup edits.
- Original upstream base: `ecd48e2f718220a6400ecf49eafd4867a38feb10` (0.10.2).
- Upstream inspected head: `b0e6098e940942281d9c83f3529ea117287a3a22`, [v0.13.3](https://github.com/open-webui/open-webui/releases/tag/v0.13.3).
- [Base-to-upstream comparison](https://github.com/open-webui/open-webui/compare/ecd48e2f718220a6400ecf49eafd4867a38feb10...b0e6098e940942281d9c83f3529ea117287a3a22) reported 3,397 upstream commits. This is not a claim that every commit merits integration.

## Why twice weekly

The latest 100 upstream commits inspected on 9 November span 7 November 15:26 to 8 November 23:48 UTC (about 32 hours). Their titles include 27 fixes, four features and one performance change; title classification is a useful activity proxy, not a full review of all 32 diffs. Ten published releases from 10 October to 8 November have a median inter-release gap of about 3.8 days. A Monday/Thursday check catches useful fixes without merging every refactor. Reassess the last month's substantive patches and releases monthly; use stable releases and applicable fixes as integration candidates.

## Behaviors every integration must preserve

1. CPU inference remains available through Ollama `num_gpu: 0`. Explicit zero seed and temperature values survive defaults, per-message overrides and provider conversion. Never switch an experiment to GPU for speed. CPU execution must be observed, not inferred from a control label.
2. Raw-context changes preserve other conversation branches, message metadata and attachments, and respect read-only conversations. An edited path becomes a separate branch rather than erasing the original.
3. Per-message generation controls affect the intended request, persist across regeneration/continuation, and preview the effective merge of chat and message settings.
4. N-gram diagnostics are post-generation warnings, not decoding enforcement. Frontend-only diagnostics must not be sent as unsupported Ollama options.
5. Existing secrets, settings, user data and unfinished work stay intact. Do not read or include secret files in patches or reports.
6. Preserve the separate `/benchmarks` mode, frozen manifests, owner-scoped checkpoints, CPU enforcement, pinned model/backend identity, exact scoring and cancellation/recovery behavior. Run the benchmark regressions with every relevant integration. Benchmark storage remains separate from chat storage.
7. Preserve public, integrity-verified npm tarball URLs and the fork's opt-in release guards. Ordinary maintenance pushes must not automatically publish packages/images or notify upstream projects.

CPU support is one feature among these requirements. Repeated identical output is a measured result under a recorded runtime/model/setup; no universal determinism claim follows from CPU use.

## Procedure on each scheduled run

Inspect current instructions, remotes, fork head and dirty state first. Compare upstream changes with this checkpoint and the maintenance log. Choose improvements for an actual defect or capability in this fork; inspect their dependencies and affected paths. Do not import the complete current upstream simply because a version number is newer.

Use an isolated `codex/upstream-*` branch/worktree based on the current fork. Leave a dirty user's checkout in place; do not stash it or commit their work implicitly. When needed, make a separate non-destructive snapshot for validation. Resolve overlaps by preserving the required behavior and regression tests, never by blanket replacement of custom files.

Run `npm run test:fork` and the backend regression command in `project-review.md`, plus relevant builds and affected upstream tests. Full checks already have baseline failures: compare those in an untouched fork snapshot under the same dependency environment and do not introduce new failures. Run live CPU checks for inference/runtime changes; unit tests prove request handling, not the device used by a model server. Build/dependency changes need a reproducible install check. A failed, unavailable or skipped relevant check is not a pass.

The user authorized useful merges. Integrate and push narrowly scoped, validated, low-risk changes to this user's fork when the destination is clean, the tested head remains current and the required checks pass. Use ordinary merges/fast-forwards, never force pushes. Do not change upstream settings or post upstream comments. Keep large upgrades, unresolved conflicts, data migrations and changes lacking adequate validation on a reviewable integration branch, with the remaining work explained. Do not pretend an untested update is safe.

Record candidate upstream SHAs, chosen/deferred changes, reasons, exact validation results, device/runtime evidence when relevant, integration head and next checkpoint. Report useful changes or action needed; keep unchanged checks brief.

## Initial integration log

9 November 2026: reviewed [upstream fix 842cd1f](https://github.com/open-webui/open-webui/commit/842cd1fa95894cde28d8d732357004b0d2b60119) and ported its `command -v ollama` build guard into this fork's Dockerfile. This makes the bundled-Ollama build fail when installation produces no executable. The change is in the working tree; it is not a full upstream merge or a published release. No Docker image build has yet validated it. The recent tool-call serialization fix `227287b3` targets a helper absent from this older fork, so it was not blindly transplanted.

The quality fixes and benchmark implementation validation are documented in [project-review.md](project-review.md). The implemented mode is covered in [benchmarking.md](benchmarking.md); the original research/design brief remains in [benchmarking-investigation.md](benchmarking-investigation.md). The tested pre-benchmark checkpoint was published at `527250fa9283e29056ab63aadb082eb066525312` on `backup/pre-benchmarks-2026-11-09`, and the original fork head is preserved on `backup/pre-review-2026-11-09`.

## 19 November 2026 maintenance

Reviewed the clean fork at `fc742255a19bd358447204b7eaa7d09bc4c660fe` against upstream `0666e59d26a4d056e0bacee41742486badd71cf8`, release [v0.13.4](https://github.com/open-webui/open-webui/releases/tag/v0.13.4), published 17 November. The comparison contains 330 commits since `b0e6098e940942281d9c83f3529ea117287a3a22`; paginated commit titles and release changes were triaged, with the selected fixes inspected at patch level. This is not an exhaustive audit of all 330 patches. The 12 and 16 November checks found no changes; their quiet check records are retained under the ignored `.codex-runtime-check/upstream-maintenance-*.json` paths.

Selected two dependency-free backports on isolated branch `codex/upstream-2026-11-19`:

- [a121ac4d0127082e0995af3df841ecc7ac0addab](https://github.com/open-webui/open-webui/commit/a121ac4d0127082e0995af3df841ecc7ac0addab): stop `createMessagesList` after the first repeated message ID. A malformed saved parent cycle previously froze the page. Valid selected branches retain their order, message references, attachments and parameter metadata; saved histories are not rewritten. Four regressions exercise the actual helper, including self/longer cycles, missing parents, frozen branches and zero CPU/seed/temperature overrides. Cyclic test fixtures have a read bound so a broken guard fails without hanging CI.
- [29b4af6b98a62cbc70c56c780b52854bb6cedea7](https://github.com/open-webui/open-webui/commit/29b4af6b98a62cbc70c56c780b52854bb6cedea7): move ten result/metadata logging calls across eight retrieval modules from INFO or stdout to lazy DEBUG logging. Search responses, filtering and error handling are unchanged. This reduces exposure of search results and file metadata in normal server logs; deliberately enabled DEBUG logs can still contain them.

Validation uses the existing dependency environment, Node 22.21.1 and Python 3.12.13:

- `npm run test:fork`: **23 passed**, including all original fork and benchmark frontend regressions. A bounded comparison with the original helper reproduced nontermination on a self-cycle and verified unchanged acyclic branch references/order after the patch.
- Backend pytest command from `project-review.md`, using a separate scratch temporary directory: **47 passed** on Windows, including actual normal-chat provider normalization and CPU-zero option checks.
- All eight edited Python modules compiled. AST comparison with the fork baseline confirmed that only the ten enumerated logging expressions changed. Synthetic captures verified result text is suppressed at INFO/stdout and retained at DEBUG, without changing input data. Full provider search functions and live search services were not exercised. Evidence is in the isolated worktree's ignored `.codex-runtime-check/logging-verification-result.json`.
- Targeted Prettier checks and `git diff --check` passed. Ruff was unavailable in the existing environment; no tool or dependency was installed for this level-only Python patch.
- Production Vite/adapter-static build: **passed in 2m 57s**, retaining inherited accessibility and bundle warnings. The first attempt hit a sandbox `EPERM` creating generated output; the repeat with the required output access passed on the same source. This compilation used the existing dependencies without rerunning optional Pyodide downloads or a fresh installation; package manifests and locks are unchanged.
- The inherited full-project type-check baseline of 9,521 errors / 282 warnings was not rerun or claimed fixed. No dependency, decoding option, provider route, benchmark manifest/storage, chat schema or CPU/GPU default changed. No fresh live-device observation is claimed for these changes; existing live CPU evidence remains in `project-review.md`.

The full 0.13.4 upgrade remains deferred: it changes terminal/direct-connection contracts and image configuration with migrations, requiring separate compatibility work. The rich-text highlighting fix `b4a88505e11764388655945e97ecfa556c434ab8` and image zoom fix `e48c15d87975a420dd8d191de773b9b1495911e3` remain possible follow-ups, with their own component behavior checks; neither is included here.

Next upstream comparison starts at `0666e59d26a4d056e0bacee41742486badd71cf8`. Keep the Monday/Thursday cadence; the monthly activity reassessment is due 9 December. Integration hashes, remote check results and any outstanding validation are recorded in `.codex-runtime-check/upstream-maintenance-2026-11-19.json` after publication.

Publication checks passed the fork regressions on Windows/Linux and Ruff formatting/logic checks on Python 3.11/3.12. Both full frontend jobs instead failed during dependency installation: the optional ONNX Runtime 1.21.0 CUDA archive returned 404. Their install inputs (`package.json`, npm lock, `.npmrc` and the workflow) were identical to the pre-maintenance checkpoint; no patched app code had run at the point of failure.

Applied the frontend-workflow portion of upstream [d67c707027ade0b86813c85d19449c787a9fd6a4](https://github.com/open-webui/open-webui/commit/d67c707027ade0b86813c85d19449c787a9fd6a4), setting `ONNXRUNTIME_NODE_INSTALL_CUDA=skip` only in that CI workflow. It skips an unused optional CUDA download; npm's bundled CPU binaries and the app's inference settings/defaults are unchanged. Docker and Python package build paths from that upstream patch are deferred because they need separate install/build validation. The subsequent GitHub workflow results are retained in the local check record above.

## 23 November 2026 maintenance

Upstream stable `main` remains at `0666e59d26a4d056e0bacee41742486badd71cf8` (v0.13.4). The development branch at `8f6f1d022c205505f3d9c6bd51173678c0a7e7f5` has diverged from stable. Reviewed the titles of 150 dev-side commits and inspected selected patches for applicability to fork head `7d7e1edd5762bbc008ba669a3da2b94b5a9279a6`.

Selected the spinner fix [01aae7268de156d440897a1d2a654252091f4d1f](https://github.com/open-webui/open-webui/commit/01aae7268de156d440897a1d2a654252091f4d1f) on `codex/upstream-2026-11-23`. It rotates the whole SVG at the same speed and size. In a headless Chrome 157 comparison using both versions of the fork component and a synthetic long chat with the existing shimmer animation, the old component caused 119 and 120 layout recalculations in two-second windows. The revised component caused zero in both windows. The fixture also confirmed matching dimensions, animation timing, paths and `aria-hidden` attributes. This measures browser layout for that fixture. It does not measure model inference or performance across browsers.

All 23 frontend and 47 backend fork regressions passed. The scoped patch affects browser presentation only. Production build and integration evidence are retained in the local `.codex-runtime-check/upstream-maintenance-2026-11-23.json` record.

Deferred the separate shimmer stylesheet changes and the math clipboard fix for browser compatibility checks. The context-usage optimisation targets an absent helper. The Chroma diagnostics and Qdrant connection changes need separate retrieval checks. The next stable checkpoint remains `0666e59d26a4d056e0bacee41742486badd71cf8`. The monthly schedule review remains due 9 December.

## 26 November 2026 maintenance

Upstream released [v0.13.5](https://github.com/open-webui/open-webui/releases/tag/v0.13.5) at `926f826eaef6179c092a936eede6c7363e425975`. Reviewed the release notes and titles of 358 commits since `0666e59d26a4d056e0bacee41742486badd71cf8`. The spinner fix is already in the fork. The full upgrade changes how chat messages are stored and requires separate migration and compatibility testing. The Windows startup fix `4cf955b95cf71152ec5d9bd261df4b6ab05f4174` addresses the newer managed machines module, which this fork does not include.

Backported the [MDX loader fix](https://github.com/open-webui/open-webui/commit/d8212c6865c988fc1182b6ef477cc5fbf4c14e44) on `codex/upstream-2026-11-26`. Adding `mdx` to the recognised text extensions lets Docling and Tika configurations read those uploads locally even when the browser gives them a generic MIME type. The default loader already read MDX as text on this fork.

The isolated comparison used both versions of the actual loader methods with the same installed LangChain text loader. Twelve MDX checks covered Docling, Tika, uppercase extensions and missing or generic MIME values. Ten control checks covered Markdown, PDF routing and the default loader. The synthetic content included Unicode and JSX. Remote extractor constructors were stubbed. All 23 frontend and 47 backend regressions passed in the isolated worktree. The patch touches document loader classification. The inference route and CPU request settings use their existing code paths.

The next stable checkpoint is `926f826eaef6179c092a936eede6c7363e425975`. Additional evidence and deferred candidates are recorded in `.codex-runtime-check/upstream-maintenance-2026-11-26.json`. The monthly schedule review is due 9 December.

## 30 November 2026 maintenance

Upstream stable remains v0.13.5 at `926f826eaef6179c092a936eede6c7363e425975`. Reviewed the titles of 76 development commits from `2d4a3f622fd9303db5557801e000b3636e92c64d` to `2a01914ff0febe0fcbd8018b12da046a92f7fdec` and inspected selected diffs against the clean fork at `c5ab69daebe2f458dd265c6ffa1457075ef77dd8`.

- The version counter now rounds decimal inputs before selecting a chat branch or a grouped model response. Direct checks of the two actual handlers reproduced the failure on the previous source and passed 13 navigation cases after the backport. Branches, attachments and zero-valued overrides were preserved in the synthetic histories. UI callbacks were stubbed. [Upstream fix](https://github.com/open-webui/open-webui/commit/28583a40a0b150a7656d647c7b1e88221d4b396b)
- Batch and legacy embedding handlers now log their request bodies at DEBUG. Eight checks with a stubbed provider verified INFO suppression, DEBUG diagnostics, access checks, explicit and automatic backend selection, and unchanged payloads with zero CPU, seed and temperature options. The source comparison found only the two log calls changed. [Upstream fix](https://github.com/open-webui/open-webui/commit/9f7c08ff7f92188b792fcc179d08a20d3ef6c6c0)

The backports were prepared on `codex/upstream-2026-11-30`. All 23 frontend and 47 backend fork regressions passed. The embedding probe verified forwarding with no live model or device measurement. Build and integration results are recorded in `.codex-runtime-check/upstream-maintenance-2026-11-30.json`.

Deferred the shared connection cache and multi-block prompt changes for separate worker routing and inference compatibility checks. The next comparison starts at the same stable SHA and development SHA `2a01914ff0febe0fcbd8018b12da046a92f7fdec`. The monthly schedule review is due 9 December.

## 7 December 2026 maintenance

Stable remains v0.13.5 at `926f826eaef6179c092a936eede6c7363e425975`. Reviewed development commit titles from `2a01914ff0febe0fcbd8018b12da046a92f7fdec` through the 3 December check at `10bcc26d5b196e9170169d9d0e202ad003b396e1` (212 commits) and through `c4588285fd167c4b9fc0a42b56d3beeed2388b0a` (224 more). Resumed the two selected backports in `codex/upstream-2026-12-03`.

- If Continue cannot find the reply's model, it now reports the problem before changing the reply's state. Seven focused comparisons of the chat handler used synthetic histories and a mocked send. The available-model cases dispatched the same selected model, branch, attachments and zero CPU, seed and temperature overrides. [Upstream fix](https://github.com/open-webui/open-webui/commit/bc40f60f6f13c679da5d1551eeccd0f4b92a9caa)
- Failed uploads with a non-JSON response now include the HTTP status. Mocked responses verified HTML 413 and empty 503 errors, along with existing JSON errors, successful multipart uploads and status events. [Upstream fix](https://github.com/open-webui/open-webui/commit/e3651761a47cb4ea7aa26b73577303aa9733657a)

All 23 frontend and 47 backend fork regressions passed. The focused frontend comparisons used Node fixtures with mocked browser or network events. The successful continuation comparison covers the handoff to inference, with no live model run for these frontend changes. Build results, exact hashes and separate API review evidence are in `.codex-runtime-check/upstream-maintenance-2026-12-07.json`.

The Ollama compatibility converter drops several top-level sampling fields from chat-completions requests. It already passes the nested options used by the fork UI, and Benchmarks builds its own Ollama requests. Review the separate converter backport with live CPU API calls and check how saved model presets interact with explicit request options before integrating it. [Upstream API fix](https://github.com/open-webui/open-webui/commit/a4d385fff9f1cb35b45de73b75ef7104609d48e1)

The next stable comparison starts at `926f826eaef6179c092a936eede6c7363e425975` and the next development comparison starts at `c4588285fd167c4b9fc0a42b56d3beeed2388b0a`. The monthly schedule review is due 9 December.
