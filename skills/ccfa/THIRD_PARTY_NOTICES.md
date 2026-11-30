# Third-Party Notices — ccfa

## Upstream

- Repository: <https://github.com/mikubaka88/CCFA-Skills>
- Commit: `1789695887b62e2a04226e26ff5e127ec6212625` (2026-11-28)
- License: MIT
- Copyright: Copyright (c) 2026 Chaoyue Li
- Full license text: [`UPSTREAM_LICENSE`](UPSTREAM_LICENSE)
- Snapshot metadata: [`UPSTREAM_VERSION`](UPSTREAM_VERSION)

## Vendored sub-skills (verbatim)

The following directories are copied verbatim from the upstream repository, with no content changes:

- `ccf-common/`
- `ccf-humanization/`
- `ccf-idea-reviewer/`
- `ccf-paper-reviewer/`
- `ccf-integrity-auditor/`
- `ccf-submission-checker/`
- `ccf-rebuttal-writer/`

## Partial vendoring (shared references only)

These directories contain only the files referenced by the seven bundled sub-skills. They are not complete copies of the upstream skills.

- `ccf-paper-writer/`
  - `ccf-paper-writer/references/` root reference files, `ccf-paper-writer/references/venue-guides/` (100+ venues), `ccf-paper-writer/references/custom-format/`, `ccf-paper-writer/references/exemplars/` cards, index, manifests and READMEs
  - `ccf-paper-writer/scripts/check_prose_quality.py`
  - Not included: the full writing workflow, the remaining scripts, and exemplar PDFs
- `ccf-pipeline-orchestrator/`
  - `ccf-pipeline-orchestrator/references/autonomous-research.md`, `ccf-pipeline-orchestrator/references/evidence-design.md`, `ccf-pipeline-orchestrator/scripts/research_loop.py`
- `ccf-skill-forger/`
  - `ccf-skill-forger/references/local-commands.md`, `ccf-skill-forger/references/design-checklist.md`
- `tools/build_ccfa_diagrams.py`

## Intentionally omitted

To keep this repository small and the skill focused on review and submission:

- `ccf-paper-writer/references/exemplars/papers/**/*.pdf` (about 56 MB)
- `ccf-latex-templates/` (about 70 MB)
- `ccf-conference-skills/`
- the remaining CCFA sub-skills: experiment designer, literature searcher/monitor, idea optimizer, paper-to-exemplar, pipeline orchestrator (full), project scaffolder, research engineer, skill forger (full), visual composer
- upstream docs, demos, evaluation data, and the preference UI

Links inside the bundled markdown to these omitted paths remain exactly as upstream wrote them. They are navigation aids, not runtime dependencies of the seven bundled sub-skills.

## Local changes

- Added `SKILL.md` router, `UPSTREAM_VERSION`, `UPSTREAM_LICENSE`, and this notice.
- No upstream text or code was modified.
- Files were selected and placed under `skills/ccfa/` so that the upstream relative paths continue to resolve.

## Refresh

To update the snapshot:

1. Check out the desired upstream commit.
2. Re-copy the seven sub-skills and the shared references listed above.
3. Update `UPSTREAM_VERSION` with the new commit and sync time.
4. Re-run the relative-link validation over `skills/ccfa/`.
