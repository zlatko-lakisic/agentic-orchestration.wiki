# Publishing docs on GitHub Pages

The documentation site is built with [Jekyll](https://jekyllrb.com/) and deployed by GitHub Actions from the main repo `docs/` folder.

**Live site:** [https://zlatko-lakisic.github.io/agentic-orchestration/](https://zlatko-lakisic.github.io/agentic-orchestration/)

## Source and workflow

- **Content:** `docs/` in [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration)
- **Workflow:** `.github/workflows/pages.yml`
- **This wiki** is the editing surface for technical reference pages; sync into `docs/` with:

```bash
cd docs
python scripts/sync_from_wiki.py
```

Then commit and push `main`. Product pages (`docs/index.md`, features, quick-start) are hand-maintained and not overwritten by sync.

## Related

- [[Home]] — wiki map
- [[Releases]] — versioning and release checklist
- [[GitLab-Wiki-publish]] — deprecated GitLab path
