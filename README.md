# Browser Research Agent MetaArXiv Package

This package prepares a MetaArXiv-oriented preprint grounded in the `browser-research-agent` repository.

## Proposed Title

Citation Traceability for Web-Native AI Research Workflows

## Why This Fits MetaArXiv Better

MetaArXiv is currently described through OSF as an interdisciplinary preprint service focused on improving research transparency and reproducibility. This package therefore frames `browser-research-agent` as a small reproducibility artifact for citation-aware, inspectable web research workflows rather than as a general AI product paper.

## Repository Basis

- Source repo: `browser-research-agent`
- Package surface: CLI plus Python library
- Evidence in repo:
  - front matter source loading
  - citation-preserving Markdown brief generation
  - source quality guidance
  - regression test for citation output

## Files

- `paper.md` - full manuscript draft
- `abstract.txt` - platform-ready abstract
- `keywords.txt` - suggested keywords
- `author-bio.txt` - short author biography
- `cover-note.txt` - platform note
- `paper.bib` - lightweight bibliography
- `submission-metadata.json` - structured metadata
- `assets/workflow-figure.svg` - figure asset

## Suggested Platform Notes

- Primary platform target: MetaArXiv
- Framing: transparency, reproducibility, evidence traceability, research workflows
- Do not pitch this as a benchmark or model paper

## MetaArXiv Resubmission Status

Moderator feedback received on 2026-05-07:

> Please resubmit with a subject selected and provide an email and institutional affiliation of the author.

Resubmitted on 2026-05-07 with these values:

- Subject: Social and Behavioral Sciences
- Author email: mukunda.vjcs6@gmail.com
- Institutional affiliation: Independent Researcher
- Status: Pending MetaArXiv moderator review on OSF Preprints
## Repository Health
This repository includes a dependency-free health check for core documentation, metadata, and CI wiring. Run it locally before publishing changes:

```sh
python3 scripts/check_repository_health.py
```

The same check runs in GitHub Actions on pushes and pull requests.
