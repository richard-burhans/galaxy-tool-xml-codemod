# Plan: galaxy-tool-xml-codemod

## Status

**Pre-alpha scaffold.** The full design lives in `docs/architecture.md`
(forked from `galaxy-tool-xml/docs/codemod-architecture.md`); this file
tracks the current milestone plan and the open questions, not the whole
vision.

## Foundation needed from galaxy-tool-xml

Per `docs/architecture.md` §"What galaxy-tool-xml should add":

1. **Macro file resolution** — given a `ToolDocument`, return every
   `Path` involved (tool + transitively-imported macros). Lets codemods
   touch the right files. **Not yet shipped.**
2. **Trivia contract documented** in `galaxy-tool-xml/README.md`
   (structure / attrs / order / comments / CDATA / text / encoding /
   `sourceline` survive; indentation / blank lines / quote style /
   empty-element shorthand / attribute spacing do not). **Partial.**
3. **Trivia contract pinned in tests** via
   `galaxy-tool-xml/scripts/corpus_check.py::check_roundtrip`. **Done.**
4. **Macro provenance per element** (which file / which macro defined
   it). Side table keyed by a stable locator. **Later — wait for a
   codemod that needs it.**

Items 1-2 are tracked in the parent repo. Until they land, this repo's
M1+ milestones use ad-hoc parent-repo internals.

## Milestone plan

### M0 — scaffold *(in flight)*

- `pyproject.toml`, `src/galaxy_tool_xml_codemod/`, `tests/`
- `galaxy-tool-xml` declared as a dependency (path-dep for dev,
  PyPI when published)
- ruff / mypy / pytest configured the same way as the parent repo
- Smoke test importing the package

### M1 — `Module` type and `parse_module`

- `Module` wraps a `ToolDocument` and exposes both the lxml tree and the
  typed model.
- `parse_module(source)` accepts a path, bytes, or an existing
  `ToolDocument` (signature TBD).
- Tests: parse one tool from the corpus and verify the wrapper carries
  both views and survives unchanged.

### M2 — Cursor primitives

- `Cursor` wraps an `lxml._Element` plus its typed-model class.
- Typed mutation primitives (see `docs/architecture.md` §Cursor API):
  - `set_attribute(name, value)` / `delete_attribute(name)`
  - `replace_with(other_cursor)`
  - `remove()` (mark element for deletion)
  - `add_child(other_cursor, *, index=None)`
- Mutations write the underlying lxml tree; the typed-model view
  regenerates on demand. The lxml tree remains the source of truth.

### M3 — Visitor base classes

- `Visitor` (read-only) and `Transformer` (mutating).
- Dispatch by typed-model class name: `visit_Param`, `visit_Conditional`, ...
- Watch the *per-XSD-type class names* issue (`docs/architecture.md`
  §Risks) — `When`-becomes-many-classes is intrinsic to the XSD.

### M4 — Matcher language

- Predicate combinators on cursors: `Attr(name="format", value="bam")`,
  `HasChild(...)`, `MatchesXPath(...)`, etc.
- LibCST-matcher-shaped but not a drop-in.

### M5 — Cheetah reference resolver

- **Long pole** (`docs/architecture.md` §Risks: "Most interesting
  refactors cross the XML→Cheetah boundary"). Treat as a first-class
  subsystem of this repo, not an afterthought.
- M5 is gated on M1-M4 being usable end-to-end; first ship of v1 can
  cover XML-only refactors and grow into Cheetah later.

## Open questions

- **`parse_module` signature.** Accepts path? bytes? both? An existing
  `ToolDocument`? All three?
- **Macro mode contract.** Each codemod must declare a mode
  (`expand` / `skip` / `strip` / `off`) and the harness enforces it.
  *How* is it declared — class attribute, decorator, registration call?
- **Cursor `with_changes`.** Keyword-args (LibCST style) or a delta
  object? The latter composes better with diff output.
- **Profile-bump policy.** Default `warn` mode (per
  `docs/architecture.md` §Risks) leaves the user to notice that a
  codemod ran cleanly but their tool no longer validates at the
  declared profile. Verify the warning is loud enough; surface in CLI
  help and codemod authoring guide.
- **Decisions log.** Create `docs/decisions.md` once the first
  decision lands. Mirror the parent's conventions (§-numbered with
  reproducible measurements where applicable).

## Verification (M0 acceptance)

1. `uv sync` succeeds with `galaxy-tool-xml` as a dev path-dep.
2. `uv run pytest` runs the smoke test green.
3. `uv run ruff check .` and `uv run ruff format --check .` are clean.
4. `uv run mypy src` reports no issues.
5. The package imports without side effects and `__init__.py` exposes
   nothing yet (no `__all__`, no re-exports).
