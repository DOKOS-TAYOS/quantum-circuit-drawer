# Changelog

## [Unreleased]

### Security

- Require Pillow 13.1.0 or later to avoid the ImageMath integer overflow advisory.
- Raise isolated build requirements to setuptools 84.1.0+ and wheel 0.46.2+, and the development pytest floor to 9.0.3+.

## [1.1.3] - 2026-12-06

### Fixed

- Fixed drawing CUDA-Q 0.17 decorated kernels by skipping compiler-generated
  `quake.evince` output markers that produce no results.

### Changed

- Raised the base Matplotlib requirement to `3.11.1+`.

## [1.1.2] - 2026-06-23

### Changed

- Configured Dependabot to avoid raising dependency floors when the existing
  version range already permits the latest available release.
- Updated GitHub Actions workflows to use `actions/checkout@v7`.
- Raised the base Matplotlib requirement to `3.11.0+` and removed the last
  synthetic-event test shim that manually assigned `MouseEvent.inaxes`, which
  now emits noisy errors on Matplotlib 3.11.

### Fixed

- Limited CI static-analysis steps to the Python 3.11 baseline job so `mypy`
  and `pyright` stay aligned with the configured typing target and no longer
  fail on newer dependency stubs that use Python 3.12-only syntax.
- Replaced Matplotlib `TextBox` resize wiring in managed circuit controls and
  interactive histograms so figure resizes no longer crash on Matplotlib 3.11
  when the resize event omits `event.inaxes`.
- Reduced managed-render setup work by reusing normalized 3D page-window scenes
  within one draw call and caching repeated control-label text measurements.
- Restored the README header logo with a raw GitHub image URL so it renders
  again on GitHub, PyPI, and typical local Markdown previews.

## [1.1.1] - 2026-05-18

### Changed

- Raised the supported dependency floors for this release: Matplotlib `3.10.9+`,
  NumPy `1.26+`, Qiskit `2.0+`, Qiskit OpenQASM 3 importer `0.6+`, Cirq Core
  `1.6+`, PennyLane `0.42+`, CUDA-Q `0.14+` on Linux, and ipympl `0.10+`.
- Aligned the development setup guide with the documented local checkout install
  path by including the `qasm3` extra in the editable adapter-work commands.
- Removed stale compatibility code for Python pre-3.11 `StrEnum` and Qiskit
  pre-2 instruction/backend shapes.
- Removed unused private layout helpers while keeping compatibility facades
  intact.
- Fixed Matplotlib path-code typing so `mypy` accepts continued control-flow
  frame rendering.

### Fixed

- Fixed the README header badges so they render as badges instead of plain
  text links.
- Avoided PennyLane's deprecated mid-measurement `id` attribute by preferring
  `meas_uid`, removing the warning raised by PennyLane `0.45+`.
- Kept three-qubit Qiskit `StatePreparation` boxes compact by estimating the
  needed width from the visible state-vector subtitle instead of over-padding
  for the label.
- Kept interactive histogram sliders in notebook widget backends from expanding
  to the full distribution when dragging the slider after a widget resize.
- Improved interactive histogram slider responsiveness by skipping static
  control-label refits and duplicate widget redraws during window-only moves.
- Moved interactive shortcut-help overlays to the far-right side of figures,
  while keeping their text left-aligned, to reduce notebook overlaps.
- Added `plot_histogram(..., reverse_bits=True)` and `HistogramDataOptions.reverse_bits`
  to reverse bitstrings before marginal selection, sorting, and decimal labels.
- Rendered controlled and multi-controlled SWAP operations with SWAP markers
  connected to their controls instead of a labeled gate box.
- Kept Qiskit matrix/unitary gates compact by using `M_custom` or the provided
  label while preserving small matrices in hover metadata.
- Kept expanded Qiskit matrix/unitary definitions decomposed to their standard
  gates, so `StatePreparation` expansions show `U` gates instead of `M_custom`.
- Preserved readable labels for inverse Qiskit QPE unitary powers when expanding
  `QPE_dg`, rendering labels such as `unitary^4_dg` instead of `M_custom`.
- Rendered Qiskit permutation gates as compact `PERMUT` boxes with wrapped
  permutation subtitles instead of letting long permutation text widen columns.
- Normalized compact Qiskit QFT instructions so single-QFT circuits keep a
  drawable `QFT` gate.
- Preserved nested Qiskit `if`/`else` control-flow groups so inner and outer
  branch frames are both visible in expanded layouts.
- Separated nested Qiskit control-flow branches into distinct columns and made
  outer frames wider and thicker than inner frames, keeping non-nested frames
  visually unchanged.
- Staggered nested control-flow condition labels above the classical register
  so repeated `if`, `else`, `for`, `while`, and `switch` conditions do not
  overlap.
- Split expanded control-flow frames across wrapped pages so `if`, `else`,
  `for`, `while`, and `switch` bodies visibly continue on following pages.
- Kept final-page control-flow frames centered by preserving their padding on
  sides that do not continue onto another wrapped page.
- Preserved those continued control-flow frames in fixed page-window rendering,
  including notebook pages mode, so later pages keep the visible loop or branch
  frame.
- Included controlled-operation control wires when collapsing Qiskit `switch`
  blocks, so the collapsed `SWITCH` box spans every qubit used by all cases.
- Restored pre-PyPI Security workflow compatibility by installing the project
  editably, freezing only non-editable packages, and auditing that pinned list
  with `pip-audit --strict`.
- Added the missing flat `reverse_bits` kwarg to `compare_histograms(...)`, matching
  the existing `HistogramCompareConfig.data.reverse_bits` behavior.
- Rejected empty histogram marginal selections such as `qubits=()` during
  configuration validation instead of letting them fail later during state sorting.
- Added `qcd histogram --reverse-bits` so CLI histogram exports can match the public
  bit-order correction available in `plot_histogram(...)`.
- Rejected infinite `figsize` values during shared output validation and CLI argument
  parsing before they reach Matplotlib.
- Rejected non-string histogram `data_key`, histogram comparison labels, and circuit
  comparison titles during public configuration validation instead of letting them
  reach result handling or Matplotlib later.
- Rejected non-string draw `framework` values and non-path or empty `output_path`
  values during public configuration validation instead of letting them fail deeper in
  rendering or saving.
- Rejected non-string `adapter_options` keys during draw configuration validation,
  preventing invalid keyword expansion during render preparation.
- Normalized explicit draw `framework` names by trimming surrounding whitespace and
  rejected blank framework names during public configuration validation.
- Rejected boolean logging levels in `configure_logging(...)` and `capture_logs(...)`
  instead of treating them as integer log levels.
- Normalized public `RenderDiagnostic` severity strings and rejected non-string
  diagnostic codes or messages before result serialization.
- Normalized public result enum strings in `LatexResult`, `DrawResult`,
  `CircuitAnalysisResult`, and histogram results before dictionary serialization.
- Rejected misaligned histogram result values during construction before they can
  produce inconsistent dictionaries or late CSV export failures.
- Normalized public IR enum strings in `WireIR`, `OperationIR`, and
  `SemanticOperationIR` so directly built `CircuitIR` objects render reliably.
- Rejected public `CircuitIR` and `SemanticCircuitIR` operations that reference
  unknown wire ids before layout can fail with a late `KeyError`.
- Rejected public `CircuitIR` and `SemanticCircuitIR` operations that use classical
  wires as quantum controls or quantum wires as classical conditions/destinations.
- Rejected public `CircuitIR` and `SemanticCircuitIR` wire groups that contain wires
  with the wrong `WireKind` before counts and rendering can drift apart.
- Included measurement `occupied_wire_dependencies` metadata in `MeasurementIR`
  occupancy so packing does not place dependent operations in the same layer.
- Rejected `MeasurementIR` objects that become measurements without target wires
  after construction-time kind normalization.
- Normalized non-string measurement `classical_target` values and rejected empty
  classical targets before wire validation.
- Rejected empty operation and classical-condition wire ids during public IR
  construction before they can reach packing or layout.
- Ignored empty string metadata wire dependencies consistently instead of treating
  them as a real blank wire id.

## [1.1.0] - 2026-05-16

### Changed

- Qiskit `StatePreparation` subtitles now wrap state-vector components by qubit count, keep
  one-qubit vectors on one line, and hide vectors with more than 32 components so the gate box
  stays compact and readable.
- `U` gate angles now use the same compact number formatting as `StatePreparation` amplitudes,
  using a fixed two-column box, and `RESET` now renders as a compact `|0>` ket box.
- One-qubit Qiskit `StatePreparation` boxes now use a tighter width heuristic, collapsed
  `if_else` blocks show `IF/ELSE` when an else branch exists, and Qiskit `switch_case` bodies now
  render as expanded per-case control-flow groups instead of a single compact box.
- Collapsing expanded Qiskit control-flow blocks now produces a single semantic box for the full
  block: `switch_case` collapses to `SWITCH`, and `if_else` collapses to `IF/ELSE` over the
  involved quantum wires while keeping the classical condition as a connector.
- Notebook rendering now suppresses result-object text for `draw_quantum_circuit(...)`,
  `plot_histogram(...)`, and histogram comparisons while still displaying the figure once when
  `show=True`.
- Added a `notebook` extra that installs `ipympl` so Jupyter users can enable `%matplotlib widget` for hover, managed controls, and interactive histograms.
- Added minimal flat public kwargs to `draw_quantum_circuit(...)`, `analyze_quantum_circuit(...)`, `circuit_to_latex(...)`, `plot_histogram(...)`, `compare_circuits(...)`, and `compare_histograms(...)` for common mode, framework, data selection, labels, and output options while keeping advanced appearance, hover, topology, and adapter settings under `config=`.
- Expanded public docstrings across the main API, configuration objects, result objects, logging helpers, topology helpers, histogram models, and public IR classes so arguments, accepted values, attributes, and return objects are discoverable from Python help, with installed-import `pydoc` coverage for the main public APIs.
- Histogram bars now show compact value labels above each bin, and dense x-axis state labels rotate and shrink to avoid overlapping adjacent ticks.
- Histogram value labels and hover values now use four significant digits, with compact
  scientific notation for very large or very small values.
- Histogram `mode="auto"` now resolves to static rendering when `show=False`, avoiding
  interactive widget setup for hidden script outputs, and static histograms now skip
  per-bin value labels when more than 64 bars are visible.
- Histogram comparisons now batch Matplotlib bar drawing by series, reducing render
  overhead for dense overlays without changing hover or legend behavior.
- Removed a redundant single-connection hover helper from the Matplotlib renderer,
  keeping the batched connection-hover path as the single implementation.
- Restored full `mypy` cleanliness across the source package after the flat public
  kwargs and histogram rendering updates.
- Notebook figure cleanup now logs best-effort Matplotlib close failures instead of
  silently continuing, keeping the security scan clean while preserving display behavior.
- Bundled demos now highlight the updated Qiskit control-flow frames, `switch_case` summaries, `StatePreparation`, dagger labels, and dense histogram labels.
- Qiskit `switch_case` boxes and CUDA-Q structured control-flow boxes now include static condition, case, region, and iteration summaries instead of requiring hover to see the relevant control information.
- Qiskit `if_else`, `for_loop`, and `while_loop` bodies now render expanded by default with labeled 2D control-flow frames, condition links for `if`/`while`, and visible `for` iteration counts.
- Dagger-style gate names now render with `†` instead of the textual `dg` suffix.

### Fixed

- Qiskit `initialize` instructions now render as `StatePreparation` with a smaller compact state-vector subtitle and a text-proportional gate width.
- Histogram inputs with equivalent state keys, such as `0` and `"0"`, now sum their values
  instead of letting the later normalized key overwrite the earlier one.
- Compact `U` gates now keep the `U` label at the normal gate-label size while rendering the
  fixed angle parameters in the smaller subtitle text.
- Notebook widget backends such as `%matplotlib widget` now inherit the rendered figure
  background around the Matplotlib widget, avoiding the white notebook chrome around dark
  circuit and histogram figures.
- Notebook widget backends now remove figures from the backend's pending auto-display
  queue after displaying their rich canvas so calls such as `draw_quantum_circuit(circuit)`
  render once while keeping the widget interactive.
- Interactive notebook `mode="full"` renders now cap automatically sized 2D widget
  figures to a notebook-friendly size while keeping the full continuous circuit in view,
  avoiding oversized horizontal widgets and accidental repaging after redraws.
- Interactive notebook paged figures without visible page controls now show all pages
  produced by block expansion, so expanded `StatePreparation` and similar blocks do not
  hide their continuation inside the widget.
- Interactive notebook paged figures now cap automatically sized 2D widget canvases
  before adaptive paging, avoiding oversized initial renders for wider circuits.
- Interactive histogram buttons now scale their label font to the available control
  box, keeping labels such as `Order: Binary ascending` inside compact notebook widgets.
- Interactive histogram plots now leave enough left margin for the Y-axis label in
  default-size notebook widgets.
- `show=False` now also suppresses automatic notebook display for returned circuit and histogram
  result objects.
- Notebook widget backends such as `%matplotlib widget` now display the Matplotlib
  canvas object for returned circuit figures, preserving `pages_controls` and other
  interactive controls instead of showing a static figure representation.
- Classical condition labels on circuit control connectors now render smaller to
  reduce overlap in dense expanded control-flow views.
- Control-flow and classically conditioned operation packing now respects adapter
  metadata dependencies on classical bits, preventing collapsed or expanded blocks
  from moving before measurements that feed their condition bits.
- Expanded control-flow blocks now compact independent body operations into the same
  drawable column through semantic packing and 2D layout normalization while keeping
  the full block boundary ordered against classical conditions and external gates.
- Bundled examples and first-contact docs now prefer the flat public kwargs for
  common circuit, histogram, and comparison options, keeping `config=` focused on
  advanced styling, hover, adapter, and per-side comparison settings.
- Removed unused legacy example helper modules that were superseded by the direct
  example scripts and catalog-based runners.

## [1.0.1] - 2026-05-15

### Added

- Added Dependabot version update configuration for Python dependencies and GitHub Actions, with weekly schedules in the Europe/Madrid timezone.
- Added security automation with dependency review on pull requests, `pip-audit`, Bandit, and CodeQL workflows for public GitHub use.
- Added a `security` optional dependency extra, `SECURITY.md`, and a tokenless PyPI publish workflow based on trusted publishing.

### Changed

- Hardened GitHub Actions by setting read-only default permissions for CI and updating first-party actions to their current major versions.
- Updated the third-party license inventory and development guide with the new security audit tooling.

### Fixed

- Removed the remaining legacy shared-helper imports from the direct `qiskit_random.py` and `cudaq_random.py` examples so the full test suite stays green for public CI.
- Removed the repository CodeQL advanced workflow so GitHub CodeQL default setup can process scans without conflicting SARIF uploads.
- Installed the package non-editably in the Security workflow so `pip-audit --skip-editable` no longer fails on the local project distribution.
- Fixed type-checking for optional IPython notebook display hooks and Qiskit register-size detection.
- Preserved custom Qiskit quantum register names in rendered wire labels, including multi-bit register indices.
- Kept long wire-label lanes compact and readable so named Qiskit registers no longer create excessive blank space at the left of 2D figures.
- Suppressed the verbose `DrawResult(...)` text representation when draw results are the last expression in IPython notebooks.

## [1.0.0] - 2026-04-29

Stable **1.0.0** release with PyPI trove classifier `Development Status :: 5 - Production/Stable`; public API versioning follows semantic versioning from this release onward.

### Added

- Added `circuit_to_latex(...)` with `quantikz` and basic `tikzpicture` export backends, returning typed `LatexResult` objects for full-circuit and paged 2D LaTeX snippets.
- Added a persistent circular `?` help button to the interactive histogram controls and managed circuit viewers so the same shortcut overlay opened by `?` is also reachable from the visible UI.
- Added `quantum_circuit_drawer.logging.configure_logging(...)` plus `LogFormat`, and introduced request-scoped structured logging across draw, analysis, LaTeX, histogram, and comparison public APIs.
- Added persistent structured logging for managed 2D/3D interactions and interactive histograms, with per-figure `session_id` correlation, `interaction_source` tagging, and normalized events for viewport, selection, topology, help, and histogram state changes.
- Added `LogProfile` plus profile-based filtering for `configure_logging(...)`, with `summary`, `detail`, and `interactive` presets, refreshed logging docs, and a runnable `examples/logging_showcase.py`.
- Added `capture_logs(...)`, `LogCapture`, and `CapturedLogEntry` for stable in-memory capture of structured logs, plus JSON-shape parity between programmatic capture and the JSON formatter.

### Changed

- Reduced redundant internal validation, path-resolution, and histogram-value formatting helpers by centralizing the shared implementations used across drawing, comparison, hover, and histogram modules.
- Clarified the examples documentation so `examples/README.md` now explains the difference between runner `demo_id` values and direct script filenames, highlights editable-install extra commands for local `.venv` workflows, and includes `logging_showcase.py` alongside the other copy-paste utility examples.
- Enlarged the default Matplotlib windows used by the demo scripts by about 20% so the examples open a bit roomier across circuit, histogram, and compare showcases.
- Added the `u` keyboard shortcut to interactive histograms so the uniform reference line can be shown or hidden without reopening the figure, and made the histogram reset action restore that line to its original config state.
- Tightened the managed 3D control layout by moving the topology menu closer to the action buttons, narrowing the panel, right-aligning it with the `Wires` control area, and bringing the `Page` label noticeably closer to the left page-navigation button in both 2D and 3D page-window modes.
- Rewrote the bundled demo scripts so the primary path is now direct, self-contained user code inside each `.py`: build the circuit or result inline, call the public API directly, and run the file without depending on the old shared helper flow.
- Repositioned `examples/run_demo.py`, `examples/run_histogram_demo.py`, and `examples/run_compare_demo.py` as lightweight catalog launchers that forward flags to the direct scripts instead of imposing a shared builder architecture.
- Refreshed the README, getting-started guide, user guide, and examples catalog so the quickest path now emphasizes normal scripts, clearer copy-paste workflows, and `circuit_to_latex(...)` as a first-class public capability.
- Changed the default circuit text behavior to `DrawStyle(use_mathtext="auto")`, keeping visible labels plain by default while still promoting symbolic parameter subtitles such as `theta`, `phi`, and `pi/2` to MathText when that improves notation.
- Extended `DrawStyle.use_mathtext` to accept `True`, `False`, or `"auto"`, preserving explicit legacy behavior while making the default managed 2D render path noticeably faster than the old always-MathText default on large synthetic circuits.
- Rebalanced the default exploration demos so `qiskit-2d-exploration-showcase` and `qiskit-3d-exploration-showcase` open with fewer visible wires by default and fit normal desktop screens better while still exercising the managed controls.
- Tuned the direct example figure sizes by demo family so the standard circuit showcases open smaller, the histogram demos open a bit larger, and the tall managed 3D QAOA view uses a more horizontal screen-friendly default.
- Fixed the direct myQLM circuit demos on native Windows by pinning their render config to the myQLM adapter path explicitly, and enlarged the myQLM histogram demo to match the other histogram examples.
- Clarified the PyPI install guidance for WSL2 so the user docs now explain that interactive Matplotlib windows may still require the Linux `python3-tk` system package even when the library itself is installed with `pip`.

### Fixed

- Fixed the CUDA-Q random example builder so it again accepts the shared `ExampleRequest` shape used by the example harness and Linux integration smoke test, while also tightening several internal type annotations that had been breaking the `mypy` job around hover normalization, structured logging, managed slider helpers, Matplotlib text caching, and LaTeX export helpers.
- Fixed managed keyboard navigation so the 2D slider, 2D/3D page-window modes, 3D slider, and interactive histogram now keep their `Left` / `Right` / `Home` shortcuts for circuit or histogram navigation without also triggering Matplotlib toolbar history actions, avoiding erratic back/forward jumps in interactive desktop windows.
- Fixed the managed 2D slider redraw cache so revisiting earlier windows in dense circuits no longer reuses a stale projected page with the same page metadata, which had made the slider show the wrong columns after mixed left/right navigation or dragging.
- Fixed the managed 2D exploration slider so dense Qiskit showcase circuits now snap the horizontal slider to distinct visible windows instead of walking every raw internal column, avoiding sticky-feeling regions where dragging appeared to move the wrong content.
- Fixed managed 2D page revisits so gate-label base font sizes now stay stable when returning from narrower windows, while matching gate families such as `P/RZ/RX/RY`, `RXY`-style multi-axis rotations, `H/X/Y/Z/T/S`, and `SX/SY/SZ` now share one per-page fitted font size based on the tightest member of the group.
- Fixed managed menu controls so page-window, 2D/3D slider, and topology-menu button labels now scale with the final figure size, keep one stable font per button across its label states by fitting against the longest message, tighten the page/visible navigation geometry, narrow the topology panel to reduce right-side dead space, and enlarge compare-summary table text for easier reading.
- Reduced repeated text-resolution work across the Matplotlib circuit render path by caching resolved visible-label and gate-label text before artist creation, improving default 2D rendering performance without changing circuit layout geometry.
- Reduced repeated 2D managed paging work by reusing adaptive paging inputs and metrics across `pages_controls`, plus cached horizontal subscenes in `slider`, cutting redraw recomputation without changing the public API.
- Reduced 2D Matplotlib artist overhead by batching gate boxes, measurement boxes, and decomposition highlights into patch collections where styles match, while keeping the visible geometry and public API unchanged.
- Replaced the linear 2D hover hit-test scan with a spatially indexed data-grid lookup and batched hover-target preparation for gates, measurements, controls, swaps, and connections, improving dense interactive hover responsiveness without simplifying tooltip fidelity.
- Reduced managed 2D adaptive paging search work by adding conservative early exits for obvious viewport-fit cases and shrinking the fallback search budget, preserving page-window behavior while avoiding unnecessary width probes on large circuits.
- Fixed the managed 2D vertical slider window geometry so row-window subscenes now keep a stable viewport height across scroll positions, avoiding inconsistent vertical movement when mixed quantum/classical row spacing is present.
- Fixed managed 2D slider selection styling so moving the window now clears a selected operation as soon as it leaves the visible slider viewport, avoiding fully dimmed scenes with no visible highlighted gate.
- Fixed `show=True` diagnostics for circuits and histograms so non-interactive Matplotlib backends now report a clear warning, including WSL2 guidance that points users to `python3-tk` instead of leaving the missing GUI dependency implicit.
- Fixed `examples/qiskit_random.py` so it again accepts and applies the documented shared render flags, including `--hover-matrix`, instead of failing with `argparse` errors before the demo starts.
- Fixed `quantikz` LaTeX export for parametric gate labels so multi-line subtitles are emitted with a safe stacked label form instead of a raw `\\` inside `\gate{...}`, which could break downstream LaTeX compilation in snippets exported by `circuit_to_latex(...)` and `examples/public_api_utilities_showcase.py`.
- Fixed exported `quantikz` snippets so they no longer rely on the unsupported `\barrier` command, avoid a trailing `\\` on the last matrix row when slices are present, and now default to a width-scaled `adjustbox` wrapper at `\linewidth` for easier copy-paste resizing in user LaTeX documents.


## [0.6.0] - 2026-04-28

### Added

- Added multi-input `compare_circuits(...)` and `compare_histograms(...)` support, including multi-circuit summary columns, multi-series histogram overlays, and new multi-compare demos.
- Added `docs/extended_guide.md` as a long-form user manual covering install choices, public configs, draw modes, managed controls, 3D topology workflows, CLI usage, framework notes, histograms, comparisons, examples, and troubleshooting paths.
- Added focused user demos for OpenQASM, public API utilities, caller-managed axes, accessible styling, diagnostics, CLI exports, and Qiskit backend topology workflows.
- Added `analyze_quantum_circuit(...)` and `CircuitAnalysisResult` for non-rendering circuit analysis before opening windows or saving figures.
- Added result export helpers: `save(...)`, `to_dict()`, circuit `save_all_pages(...)`, and histogram `to_csv(...)` methods on public result objects.
- Added internally generated framework capability support tables to keep framework documentation aligned with the release support contract.
- Added a small `qcd` command-line interface for saving circuit and histogram images from `.qasm` / `.qasm3` and JSON inputs without writing a script.
- Added `HardwareTopology.from_qiskit_backend(...)` for Qiskit backend topologies built from BackendV2 coupling maps, targets, or legacy backend configurations.
- Added Python 3.13 as a declared and core-CI-tested runtime alongside Python 3.11 and 3.12.
- Added `saved_path` to `HistogramResult` and `HistogramCompareResult`, matching `DrawResult` for scripts that save figures through `OutputOptions(output_path=...)`.
- Added the shared `accessible` style preset and `accessible` theme with high-contrast, colorblind-friendlier colors for circuit and histogram rendering.
- Added direct OpenQASM 2 file input for `draw_quantum_circuit(...)`, accepting `Path("circuit.qasm")` and string `.qasm` paths through the existing Qiskit parser path.
- Added OpenQASM 3 text and `.qasm3` file input through Qiskit's `qasm3.loads(...)` parser, plus a separate `qasm3` extra for `qiskit-qasm3-import`.
- Added `CircuitRenderOptions.keyboard_shortcuts` and `double_click_toggle` for managed `pages_controls` and `slider` figures, enabling arrow-key navigation plus keyboard and double-click block expand/collapse by default while still allowing callers to disable them.
- Extended managed `keyboard_shortcuts` so `pages_controls` and `slider` also support `Home` / `End`, `PageUp` / `PageDown`, `Tab` / `Shift+Tab`, `Esc`, and `+/-` where each 2D or 3D mode supports them.
- Added 3D managed shortcuts for `t` to cycle the active topology and `w` to toggle between `Wires: All` and `Wires: Active`.
- Added `scripts/clean.py` as a cross-platform cleanup command for Windows, Linux, and WSL development environments.
- Added direct Cirq `FrozenCircuit` input support and direct MyQLM `Program` and `QRoutine` inputs, reusing the existing Cirq and MyQLM semantic adapter paths without adding dependencies.
- Added README gallery screenshots and refreshed user documentation so OpenQASM 2/3 text, `.qasm` / `.qasm3` files, 2D/3D circuit rendering, histograms, comparison workflows, and current API anchors are easier to find.
- Expanded the visual documentation gallery with pages, `pages_controls`, slider, hover, selected-gate, expanded-block, and no-label 3D screenshots, using README image URLs that render on both GitHub and PyPI.
- Added `CircuitRenderOptions.adapter_options` so public draw configs can pass adapter-specific values such as CUDA-Q `cudaq_args`.
- Added CUDA-Q support for scalar runtime arguments on Linux/WSL, including dynamic qvector sizes and parametrized gates resolved from `adapter_options={"cudaq_args": (...)}`.
- Added interactive histogram keyboard shortcuts for `Left` / `Right`, `s`, `b`, `q`, `m`, `0`, and `?`, plus managed circuit-view `0` resets that restore the original exploration state in 2D and 3D `pages_controls` and `slider` modes; managed `pages_controls` now also use `Up` to add one visible page, `Down` to remove one, `Tab` / `Shift+Tab` to move column by column across page boundaries, and `?` to toggle shortcut help.
- Added `Ctrl+Tab` / `Ctrl+Shift+Tab` managed shortcuts in paged 2D and 3D circuit views so users can jump directly between visible columns while `Tab` / `Shift+Tab` keep the finer per-operation traversal.

### Changed

- Refreshed the README header with project status badges matching the companion Tensor Network Editor style.
- Updated the 2D, 3D, and backend-topology showcase demos so the new topology-aware hover details are easier to discover, including clearer long-range multi-qubit motifs and example copy that points users toward the SWAP estimates.
- Reused prepared 2D gate label text during Matplotlib rendering, reducing repeated label formatting and text-fit work without changing the rendered appearance.
- Made Cirq and PennyLane adapter autodetection use narrow optional imports (`cirq.circuits` and `pennylane.tape`) so native Windows users avoid loading the heavier top-level packages during framework detection.
- Removed unused private wrappers, unreachable compare-rendering code, and duplicated page-window clamping helpers while preserving public compatibility facades.
- Made the real CUDA-Q Linux integration job run on normal CI events instead of only manual and scheduled runs.

### Fixed

- Fixed strict `mypy` checks for Matplotlib hover helpers, managed synthetic key dispatch, 3D layout protocol signatures, compare-histogram hover state typing, and CI environments without Cirq submodule stubs.
- Fixed 2D `pages_controls` `Tab` traversal so visible measurement columns are selected before the view advances to the next page.
- Fixed managed `Tab` / `Shift+Tab` traversal in paged 2D and 3D views so it now exhausts visible operations within the current column before moving to the next or previous column.
- Fixed managed wire-filter shortcuts so `w` now toggles `Wires: All` / `Wires: Active` in 2D `pages_controls` and `slider` views too, and added `Shift+T` to move to the previous topology in managed 3D views.
- Fixed `pages` mode so each rendered page figure now keeps managed selection and keyboard shortcuts enabled by default, without showing the `pages_controls` navigation widgets.
- Fixed managed `Tab` / `Shift+Tab` traversal so interactive circuit views keep keyboard focus more reliably after changing the selected gate, and normalized Tk `Shift+Tab` handling for Windows and Linux backends that report it as `ISO_Left_Tab`.
- Fixed the managed 3D page-slider keyboard navigation so `Left` and `Right` keep the visible slider control in sync with the current start column.
- Fixed interactive histogram shortcuts so `c` now changes the ordering and `d` switches counts/quasi, avoiding conflicts with common Matplotlib backend save and close shortcuts on interactive desktops.
- Added interactive histogram shortcut `o` to toggle the slider viewport on and off wherever that slider mode is available.
- Fixed histogram hover cards so they now use the same viewport-aware edge rebounding as circuit hovers, and changed interactive compare-histogram legends from exclusive focus to stable-position checkbox-style toggles that can hide any combination of series, including all of them.
- Fixed the last remaining histogram help-hover path so the marginal-usage tooltip now stays inside the figure under edge cases too, and added regression coverage for lower-left as well as top-right hover placement bounds.
- Fixed multi-circuit comparison summary tables so examples with three or more columns reserve enough width and horizontal spacing for titles such as `Opt level 0` through `Opt level 3`, both in owned summary figures and caller-managed summary axes.
- Fixed Matplotlib circuit hovers so tooltips now flip below or to the left of the cursor near window edges, with a final clamp that keeps both 2D and 3D hover cards inside the visible figure.
- Fixed 3D hover cards so they now use the same rich gate details as 2D hovers, including qubits, matrix dimensions, control-state details, and topology-based round-trip SWAP counts for multi-qubit operations; 2D hovers now also show that SWAP estimate when a topology is requested.
- Fixed the CLI export showcase default run so it writes a persistent PNG under `examples/output/cli-export-showcase.png` instead of saving to a temporary folder that disappears after the demo exits.
- Fixed obsolete CLI `type: ignore` comments so strict `mypy` checks stay clean.
- Fixed compact Cirq `CircuitOperation` demos so the visible `CircuitOp` box no longer shows a redundant tiny native annotation and can be expanded/collapsed from managed 2D controls.
- Fixed managed exploration expand/collapse button labels so parameter-heavy block names use the same rounded numeric text as their collapsed circuit boxes.

## [0.5.0] - 2026-04-24

### Changed

- Made owned `compare_circuits(...)` renders open two normal circuit figures plus a compact summary table figure for every circuit mode, including explicit `mode="full"`; caller-owned `axes` still use the provided side-by-side figure
- Moved comparison side names out of the plotted axes and into figure/window labels where the Matplotlib backend supports them, keeping circuit plots untitled inside the graph area
- Let collapsed composite labels and other named gates grow to the width their visible text needs, including `circuit N` labels in managed page windows, instead of shrinking text to fit a forced one-column box
- Display Qiskit/CUDA-Q control-flow boxes as compact lowercase labels (`if`, `if/else`, `switch`, `for`, `while`, `loop`), shorten visible Cirq `CircuitOperation` boxes to `CircuitOp`, and keep numbered `Circuit - N` style labels compact as `circuit N`
- Reworked the flexible `honeycomb` topology into a deterministic IBM-inspired hexagonal patch that closes compact cells early, keeps degree-three-compatible connectivity for larger chips, and reads less like a straight line in 3D demos
- Gave long visible gate labels proportional column width instead of forcing names such as `switch`, `while`, `if/else`, and `circuit N` into a single shrunken column
- Made flexible `grid` topologies keep a square core for small remainders, so counts such as 10 render as a compact `3 x 3` patch plus one centered extra node instead of widening to sparse rows
- Made circuit-compare demos default to managed `pages_controls` mode and expose `--mode auto|pages|pages_controls|slider|full`, with every circuit mode opening the left circuit, right circuit, and summary windows when the example owns the figures
- Made PennyLane terminal result boxes more compact, with `EXPVAL` and `COUNTS` now displayed as `ExpVal` and `Counts` while preserving native uppercase names internally
- Made circuit comparison summaries narrower and slightly taller, removed the diff-column count row, and allowed `compare_circuits(...)` to use managed `pages`, `pages_controls`, and `slider` modes by rendering each side as its own normal circuit figure plus a compact summary figure
- Reworked 3D topology handling around typed static, functional, 1D periodic, and 2D periodic definitions; built-in `line`, `grid`, `star`, `star_tree`, and `honeycomb` topologies now resize through functional builders, and new render options control full-topology versus used-node display and resize-on-fit behavior
- Polished managed 2D exploration controls so `Wires`, `Ancillas`, and block actions only appear when they can actually change the current view, and moved the horizontal slider onto its own row above the lower button strip
- Made compare-mode difference bands subtler and theme-aware, kept hover and zoom-responsive text behavior on compare axes, and applied theme text colors to the shared summary for dark-mode readability
- Tightened 2D exploration emphasis so the selected operation stands out more clearly than related neighbors, added low-alpha grouped highlight boxes around expanded decomposition members, and kept collapsed synthetic blocks compact even with long labels
- Normalized probability-style visible gate labels such as `PROBABILITY`, `PROB`, and `PROBS` to `Prob` while preserving the native result kind in hover details
- Shrunk the managed 3D topology selector panel slightly by reducing its bounds, marker size, and label size together
- Extended managed 3D exploration so slider and pages-controls views now support operation selection, shared semantic highlighting, active-wire and ancilla toggles, and contextual block expand/collapse actions just like managed 2D exploration
- Added shared canonical semantic decompositions for `RXX`, `RYY`, `RZZ`, and `RZX`, so Qiskit and PennyLane can expand these fundamental gates through the same composite-expansion flow while preserving parameters, provenance, and hover details
- Improved managed 3D scene readability by carrying semantic operation IDs into rendered artists, preserving selection across topology changes, tinting grouped decomposition members, and making selected and related operations visually clearer in the 3D view
- Added a dedicated `qiskit-3d-exploration-showcase` demo and refreshed the examples catalog, README, and user docs so managed 3D exploration is now the recommended first-stop workflow instead of being hidden behind the broader QAOA demo
- Refined managed exploration so expanded decomposition-group highlights remain visible even without an active selection, `Block` is ordered before `Wires` and `Ancillas`, and collapsing a block that originally started collapsed restores its original width and label geometry instead of forcing the compact synthetic shape
- Reworked `compare_circuits(...)` so the shared summary now renders as a compact top card, per-column differences use thin theme-aware markers instead of tinted background bands, and compare-mode hover remains available on interactive backends
- Added `histogram-quasi-nonnegative` and updated compare-histogram docs to call out clickable legend toggles on interactive backends

### Fixed

- Fixed OpenQASM 3 parsing on Linux/WSL environments where `qiskit.qasm3` is available as a submodule but is not attached to the root `qiskit` module until explicitly imported.
- Core CI now skips the Qiskit compare-demo builder smoke test when the optional Qiskit dependency is not installed, and measures Qiskit helper modules in the optional adapter jobs instead of the core job.
- Fixed strict `mypy` issues in topology options, 3D wire construction, managed 3D selection, and comparison summary cleanup so CI type checks pass cleanly.
- Managed exploration now expands/collapses blocks with per-wire range scheduling, so expanded composites such as `circuit 42` cannot jump ahead of earlier CNOTs while independent wires keep their existing columns; terminal result boxes still stay at the logical end.
- Managed exploration now preserves the expanded semantic encounter order when filtering wires, toggling ancillas, or expanding/collapsing blocks, so terminal outputs such as PennyLane `Prob` no longer jump ahead of the gates they summarize
- Collapsing multi-wire measurement blocks now anchors the collapsed block at the original top-level operation position instead of the first packed measurement column, preventing myQLM measure collapses from permuting earlier gates on deeper wires
- Synthetic collapsed block labels now round embedded numeric parameter text to three decimal places, keeping long parameterized names readable without changing hover details or native provenance
- Fundamental two-qubit decomposition blocks such as repeated `RZZ` gates now start in the correct collapsed state for managed exploration, so expanding one block in 3D no longer expands every matching gate in the figure
- Circuit-compare demos now enable hover explicitly, so interactive backends expose the same hover details there as the core `compare_circuits(...)` API
- The circuit-compare summary card now uses a taller layout with larger row spacing so all metrics stay readable instead of overlapping vertically
- Circuit comparison now defers the Matplotlib `show()` call until the left circuit, right circuit, and summary table figures have all been created, so demos open the three windows together
- Managed 2D hovers now stay visually above the slider row, and the slider row no longer overlaps the lower managed buttons
- Interactive histogram hovers now cover the uniform reference guide line with an explanation of the uniform baseline and how its value is derived
- Quasi-probability histograms now keep a counts-like zero lower bound whenever all currently visible values are non-negative, while still preserving full support for genuinely negative quasi-distributions
- Interactive compare histograms for counts now let you click legend entries to hide or restore each series, update hover and axis limits from only the visible series, and keep a stable empty state if all series are temporarily hidden
- Managed 3D exploration now keeps the current selection while you rotate or drag the scene, clearing it only on a clean background click

## [0.4.0] - 2026-04-22

### Added

- Added `qiskit-2d-exploration-showcase`, a dedicated Qiskit demo for managed 2D exploration with active-wire filtering, ancilla toggles, folded-wire markers, and contextual block controls
- Added contextual managed-2D circuit exploration for `slider` and `pages_controls`, including click selection, related-operation highlighting, semantic block collapse/expand, `Wires: All/Active`, `Ancillas: Show/Hide`, and folded-wire markers for hidden wire ranges
- Added project-managed `pyright` support in the `dev` extra and CI so static type checking no longer depends on a globally installed tool
- Added Windows-safe Cirq adapter contract tests based on stubbed circuits so optional adapter coverage still runs even when the real dependency is unavailable
- Added Windows-safe PennyLane adapter contract tests for tape wrappers, safe prebuilt `._tape` inputs, conditional operations, and composite expansion coverage
- Added a public semantic IR layer under `quantum_circuit_drawer.ir`, plus an explicit lowerer back into `CircuitIR`, so richer adapters can preserve native grouping and provenance before rendering
- Added `plot_histogram` with public `HistogramConfig`, `HistogramKind`, and `HistogramResult` types for counts, quasi-probabilities, and joint marginals on selected qubits
- Added support for histogram inputs from plain mappings and Qiskit 2.x result objects, including `Counts`, `QuasiDistribution`, `SamplerResult`, `PrimitiveResult`, `SamplerPubResult`, `BitArray`, and `DataBin`
- Added support for histogram inputs from Cirq `Result` / `ResultDict`, PennyLane probability vectors and sample arrays, MyQLM `qat.core.Result.raw_data`, CUDA-Q `SampleResult`-style containers, and direct mapping-like count objects
- Added histogram ordering, top-k filtering, theme-aware styling, alternative bar styles, and a uniform-reference guide line based on the full state space size
- Added interactive histogram mode with managed slider navigation, per-bin hover, cyclic sort controls, slider toggling, and a marginal-qubits text box
- Added the public `HistogramMode` enum and the `HistogramSort.STATE_DESC` ordering mode
- Added a large 7-bit histogram demo that visibly exercises the interactive controls on dense state spaces
- Added the public `HistogramStateLabelMode` enum so histograms can display binary or decimal state labels, including decimal conversion per space-separated register
- Added a multi-register histogram demo that shows decimal labels for several classical-register groups
- Added framework-specific histogram demos for Qiskit, Cirq, PennyLane, myQLM, and CUDA-Q result payloads

### Changed

- Refreshed the README, examples catalog, and core user docs so the nested public config API, showcase recommendations, and managed-2D exploration workflow are described consistently
- Reworked the public configuration surface into nested typed blocks ordered by responsibility: `DrawConfig(side, output)`, `CircuitCompareConfig(shared, compare, output, per-side overrides)`, `HistogramConfig(data, view, appearance, output)`, and `HistogramCompareConfig(data, compare, output)`
- Removed the old flat public config constructor style from docs, examples, and tests, and made `compare_circuits(...)` use one shared `config=` object without `left_config` / `right_config`
- Unified public output handling around shared `OutputOptions(show, output_path, figsize)` across circuit drawing, circuit comparison, histogram plotting, and histogram comparison
- Tightened internal typing around shared example helpers, benchmark request normalization, and 2D/3D benchmark execution so `pyright` can validate the intended render flow
- Clarified the production support matrix across the README and core docs, keeping IR and Qiskit as the strong paths, Cirq and PennyLane as best-effort on native Windows, MyQLM as scoped adapter support, and CUDA-Q as Linux/WSL2-only
- Migrated the Qiskit adapter onto the shared semantic path as well, keeping simple `if_test(...)` expansion while rendering `if_else` with `else`, `switch_case`, `for_loop`, and `while_loop` as compact native boxes with preserved hover details instead of flattening or simulating their control flow
- Extended public-parity coverage for Cirq and PennyLane with Windows-safe mixed-framework compare tests and broader contract coverage for compact/expanded composite behavior
- Reworked the Cirq and PennyLane adapter internals around a native-first semantic path, so comparison, hover, annotations, and diagnostics can preserve framework-specific meaning instead of flattening everything directly into the legacy render IR
- Consolidated the shared adapter pipeline so richer semantic adapters and legacy `to_ir(...)` adapters coexist cleanly, then migrated MyQLM and CUDA-Q onto that same native semantic route without changing the public draw API
- Managed 2D draw preparation now keeps a separate expanded semantic source and stable per-operation scene identifiers internally, so exploration controls can restyle or rebuild the visible viewport without changing the public drawing API
- MyQLM now preserves gate provenance, composite provenance, decomposition origin, resets, and supported classical-control expressions before lowering back to the shared render IR
- CUDA-Q now preserves Quake provenance, measurement basis, value-form wire flow, and supported `reset` operations before lowering back to the shared render IR, while still rejecting constructs without a clean shared equivalent
- PennyLane terminal results now render as compact output boxes with preserved result kind, observable summaries, and wire-scope hover details instead of being flattened into fake per-wire projective measurements
- Controlled-gate rendering now preserves explicit binary control states through semantic IR and render IR, so Qiskit, Cirq, and PennyLane can draw open controls faithfully in both 2D and 3D instead of treating every control as closed-on-`1`
- Marked `quantum_circuit_drawer.drawing`, `managed`, and `plots` as compatibility facades that remain importable but are outside the stable public extension contract
- Updated the README, API reference, and recipes with examples for counts histograms, quasi-probability plots, joint marginals, and interactive histogram exploration
- Extended the framework guide and histogram docs so they spell out which result payloads can be passed directly from each supported framework, plus when to use `result_index`
- Refreshed the example catalog and public docs around a more user-facing showcase flow, adding new framework demos for Qiskit control flow, Cirq native controls, PennyLane terminal outputs, MyQLM structure, and the supported CUDA-Q kernel subset
- Applied a transversal compatibility polish pass so MyQLM qubit-targeted resets keep drawing even with extra classical metadata, PennyLane obscure observables prefer deterministic fallback labels over a vague generic box name, and the docs/showcase descriptions track the real supported subset more closely
- Expanded the histogram demos so they cover larger state spaces and visibly exercise sorting, draw styles, uniform-reference guides, and the new interactive controls
- Histogram plots now default to `HistogramMode.AUTO`, so large histograms open with managed controls in normal scripts and widget notebooks while inline notebook backends keep the static fallback
- Histogram bin hover is now enabled by default in interactive mode and can be disabled explicitly with `hover=False`
- Histogram interactive controls now include a label-mode button for switching between binary and decimal labels without changing the normalized result data
- Histogram interactive controls now include a counts/quasi toggle for count-based inputs, while quasi-only inputs keep the simpler control set
- Reduced 2D interactive redraw overhead by caching runtime notebook detection, reusing Matplotlib page projections across repeated renders, and keeping text-fit caches alive through page-window and slider redraws
- Improved the synthetic `16 wires / 120 layers / 2 repeats` benchmark in this Windows environment from about `full_draw_seconds=0.2673` to `0.1328`, with `layout_seconds` dropping from about `0.0287` to `0.0127`
- Reorganized the internal package into domain-focused subpackages: `drawing` for orchestration, `managed` for interactive Matplotlib state, `plots` for histogram implementation, and `export` for shared figure saving, while keeping the public imports stable
- Split the heaviest managed and 3D internals into smaller helpers, including dedicated modules for shared managed controls, 2D slider windowing, 3D slider orchestration, 3D page-range balancing, and focused 3D layout and renderer support code
- Split the remaining 2D hot spots into focused helpers, including dedicated modules for 2D Matplotlib primitives, 2D slider orchestration, 2D page-window controls/rendering/windowing, and smaller domain-aligned managed-rendering and renderer test files
- Moved internal matrix helpers under `quantum_circuit_drawer.utils.matrix_support` and updated internal code and tests to target the new structure directly
- Replaced the remaining reflective compatibility-facade exports with explicit `__all__` surfaces and direct reexports, keeping the observable import contract while making internal ownership clearer for tooling and maintenance

### Fixed

- Restored `mypy` cleanliness for the public config wrappers, histogram config properties, managed 2D visual-state helpers, Matplotlib gate grouping helpers, and best-effort figure cleanup for `SubFigure` inputs
- Managed 2D exploration no longer duplicates collapsed composite blocks after expand/collapse or wire-visibility toggles, and the `pages_controls` row now gives `Page` / `Visible` inputs less dead space while keeping longer block-action buttons readable
- Hardened custom topology validation and draw-style replacement typing so invalid graph-like inputs and optional style overrides fail more predictably under static and runtime checks
- Explicit `framework="cudaq"` requests now fail with a platform-aware message that points native Windows users to Linux or WSL2 instead of a generic framework-mismatch error
- PennyLane wrapper detection now prefers already-materialized `._tape` inputs and avoids touching lazy `.qtape` / `.tape` properties or calling `construct()` implicitly
- `compare_circuits(...)` no longer treats visually similar but semantically different native adapter paths as identical once semantic provenance is available
- Hover matrix inference for simple controlled single-qubit gates now respects open-control states, so control-on-`0` no longer shows the wrong compact matrix in tooltips
- Example and benchmark helpers now validate builder callability earlier and clean up rendered Matplotlib figures more defensively after demo execution
- Histogram and compare example helpers now share the same figure-title and cleanup support as the main example runner, so they close rendered Matplotlib figures reliably and only ignore benign destroyed-window title errors
- Tightened public config validation so boolean values are no longer accepted where positive numeric `figsize`, `top_k`, `result_index`, qubit-index, or hover matrix limits are required
- `HoverOptions` now validates direct construction the same way as mapping-based hover input, preventing invalid booleans and unsupported `show_matrix` values from slipping through
- Unified circuit and histogram output saving behind one shared export helper so directory creation, Matplotlib save handling, and wrapped `RenderingError` behavior stay consistent
- Refined histogram managed-control layout so the slider no longer overlaps the ordering controls or state labels, and hiding the slider no longer drops the plot into the control row
- Removed the redundant histogram status banner, moved the active ordering label into the order button itself, and added hover help to the marginal-qubits text box
- Histogram status messages such as marginal-input validation errors are now centered horizontally above the figure controls for easier reading
- Narrowed 2D hover hit areas for connected multi-artist gates such as `CNOT`, `CZ`, and `SWAP`, including connection-line hitboxes, so hovering no longer claims the full rectangle between separated markers or nearby empty columns
- Rebalanced managed 3D page-window ranges for visually dense circuits so example demos like `qiskit-random` stop packing so many routed columns into one page
- Example scripts now close rendered Matplotlib figures and trigger prompt cleanup after the window closes, which reduces the lingering shutdown lag seen most often with Cirq and PennyLane demos
- Restored core coverage after the internal package split by exercising the root compatibility facades and lazy package exports in the modularization test suite
- Managed 2D paged saves now log best-effort figure-cleanup failures instead of silently swallowing them, so odd shutdown issues remain diagnosable without breaking successful renders

## [0.3.0] - 2026-04-20

### Changed

- Reworked the public drawing API around `DrawConfig`, `DrawMode`, and `DrawResult`, replacing the old flag-heavy call shape with a single ordered configuration object and a stable normalized return object
- Added the public draw modes `auto`, `pages`, `pages_controls`, `slider`, and `full`, with context-sensitive `auto` defaults for notebooks and scripts
- Added managed 3D support for `pages`, `pages_controls`, and `full`, including vertically stacked visible pages and shared-view preservation in the 3D page viewer
- Clean paged saving now follows the selected public mode and keeps widget chrome out of saved output
- Expanded public style and theme coverage so color and stroke customization now includes managed UI colors, hover colors, controls, control connections, topology colors, and explicit stroke families
- Updated the README, API reference, user guide, recipes, and examples to use the new `DrawConfig` / `DrawMode` API
- Removed dynamic 2D layout recomposition on window resize; 2D figures now choose their base layout when rendered and keep it fixed until an explicit navigation action or rerender
- Simplified managed 2D rendering by dropping the old resize-driven auto-paging state and callbacks, which reduces post-render work while keeping zoom-based text fitting
- Visible circuit labels now use Matplotlib MathText by default through `DrawStyle(use_mathtext=True)`, giving paper-friendly gate names and parameters while keeping hover text plain
- Refreshed the default dark theme and managed interactive controls with a softer IDE-like night palette, elevated control surfaces, clearer button states, and a more consistent 3D topology selector
- Refined managed paging controls with reversed vertical scrolling, compact increment/decrement steppers on numeric inputs, cleaner horizontal slider labeling, and more polished page-navigation buttons
- Managed 3D slider navigation now preserves the current camera view and stable object sizing across steps, hides residual axes chrome, and prioritizes gate hover over qubit and bit lines
- Internal managed 3D redraw state now uses a typed shared camera container, which removes stale `dict`-based plumbing and keeps the view-restoration path explicit for static type checking
- Removed the remaining `Rows` chrome from the vertical managed slider and halved 3D temporal column spacing so layouts read much more compactly
- Removed an unused stacked gate-text layout helper from the Matplotlib primitives module

## [0.2.1] - 2026-04-18

### Changed

- Improved library performance
- Improved compatibility across environments and optional framework adapters

### Fixed

- Several visualization issues in circuit rendering and layout

## [0.2.0] - 2026-04-17

### Added

- Native MyQLM adapter support for `qat.core.Circuit` inputs, including common gates, measurements, reset, simple single-bit classical control, and composite gate expansion through `gateDic`
- Optional `myqlm` package extra and three runnable MyQLM demos in the shared example catalog
- Public `HoverOptions` support for interactive 2D inspection, including gate name, matrix dimensions, qubits, optional visual size, and configurable matrix display rules
- Matrix-enrichment helpers for hover tooltips, with framework extraction where available (`qiskit`, `cirq`, `pennylane`) plus canonical fallbacks for supported small gates
- Richer 2D hover coverage for gate boxes, controls, `X` targets, swaps, and other shared gate artists so the same operation can be inspected from the full drawing

### Changed

- Improved circuit visualization and homogenized gate appearance across the drawer
- Improved slider behavior
- Adjusted font sizes and color palette for clearer typography and contrast
- Reduced rendering and layout computation time
- Managed Matplotlib rendering now keeps hover alive for notebook-interactive backends when `show=False`, avoiding duplicate notebook output while preserving interactivity on the returned figure
- The default 2D hover content now prioritizes matrix dimensions and qubit labels, while the full matrix appears automatically only when it is small enough or explicitly requested
- Shared example scripts and `examples/run_demo.py` now expose hover controls and use the newer hover defaults so the demos match the current library behavior
- Updated README and user docs to cover MyQLM installation, usage, and current support limits
- Updated API, user-guide, recipes, troubleshooting, and examples documentation to cover hover configuration, notebook behavior, and the new example flags

### Fixed

- Restored reliable 2D hover tooltips on interactive figures, including controlled-gate markers and other non-box artists that previously stopped triggering hover details
- Fixed managed-figure hover cleanup during automatic redraws so resizing a window with hover enabled no longer raises `NotImplementedError: cannot remove artist`

## [0.1.1] - 2026-04-05

### Added

- Project URLs in package metadata for the public GitHub repository, issue tracker, and changelog
- Import-laziness regression tests for the package root and `quantum_circuit_drawer.api`
- Deterministic performance guard tests for renderer page transforms and layout metric reuse
- Wheel smoke-test step in CI after building distribution artifacts

### Changed

- Switched package version metadata to a single internal source in `quantum_circuit_drawer._version`
- Deferred the public `draw_quantum_circuit` import path so importing the package no longer eagerly loads Matplotlib
- Expanded `mypy` coverage to the full `src/quantum_circuit_drawer` package and aligned pytest coverage enforcement between local runs and CI
- Refactored `LayoutEngine` into smaller helpers with cached per-operation metrics to avoid repeated width computation
- Refactored `MatplotlibRenderer` to precompute per-page scene elements instead of re-transforming gates and measurements multiple times
- Split the CUDA-Q Quake/MLIR parser into a dedicated private module to keep `CudaqAdapter` focused
- Extended optional-adapter CI coverage to Windows in addition to Linux
- Refreshed the README development guidance to match the stricter verification baseline

### Fixed

- CUDA-Q Quake parser compatibility with IR from current CUDA-Q builds (`alloca !quake.veq` without a colon, kernel tail `dealloc`, `null_wire`, `discriminate`)
- CI reliability: `mypy` overrides for optional framework imports, coverage scope for dev-only installs, `--no-cov` on adapter-only pytest jobs, and Matplotlib `add_axes` typing

## [0.1.0] - 2026-04-04

### Added

- Public package version export through `quantum_circuit_drawer.__version__`
- `RenderingError` for output and render-write failures
- Logging hooks for debug-level diagnostics without configuring logging globally
- CI workflow for lint, type checking, tests, and package builds
- Initial CUDA-Q adapter support for closed kernels through Quake/MLIR, including visible `MZ` / `MX` / `MY` measurement labels

### Changed

- Narrowed optional dependency import handling so unexpected import errors are no longer swallowed
- Removed the custom pytest `tmp_path` override and switched back to pytest's built-in temporary directory handling
- Refined package typing with a layout protocol, explicit render result typing, and `py.typed`
- Reworked README and example documentation to match the real v0.1.0 surface
- Added a Linux/WSL-first optional `cudaq` extra and a dedicated Linux CI job for real CUDA-Q integration coverage

### Removed

- Unused autodetection helper from `utils`
- Generated artifacts and cache directories from the intended versioned repo surface

[Unreleased]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v1.1.3...HEAD
[1.1.3]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.6.0...v1.0.0
[0.6.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/DOKOS-TAYOS/quantum-circuit-drawer/releases/tag/v0.1.0
