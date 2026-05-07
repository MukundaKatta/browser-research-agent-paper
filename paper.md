# Citation Traceability for Web-Native AI Research Workflows

Mukunda Rao Katta

## Abstract

Fast-moving AI topics are often summarized through workflows that are easy to run but difficult to audit. This paper presents Browser Research Agent, a small open-source software artifact for building cited Markdown briefs from explicit source inputs. The package loads local or remote sources, preserves publication metadata, ranks source relevance against a topic query, extracts candidate claims, and renders a brief with numbered references and an explicit confidence note. The contribution is modest by design. Rather than claiming a new retrieval model or a broad benchmark improvement, the artifact addresses a reproducibility gap in web-native AI research workflows: readers often cannot tell which sources supported a generated brief, how those sources were selected, or whether the resulting claims are inspectable without rerunning a larger stack. By constraining the workflow to supplied sources and visible citation output, Browser Research Agent offers a simple pattern for more transparent evidence synthesis in exploratory AI research and repository intelligence tasks.

## 1. Introduction

AI research workflows increasingly depend on fast-moving web sources. Trend analysis, repository intelligence, tool comparisons, and market scans are often assembled from product pages, changelogs, issue threads, technical blog posts, and release notes. These materials are useful, but they are also unstable. Claims change. Pages disappear. Secondary summaries smooth over uncertainty. Generated reports often read fluently while making it difficult for a reader to inspect where a claim came from or how strongly it was supported.

That tension makes web-native AI research an awkward fit for traditional reproducibility norms. The problem is not only that the sources are dynamic. It is also that many modern workflows collapse retrieval, ranking, summarization, and report writing into one opaque step. A reader may get a final brief without a transparent path back to the source set.

Browser Research Agent is a deliberately small counterexample. It does not promise autonomous discovery at scale. It takes explicit sources as inputs, loads their content and metadata, ranks them against a topic query, extracts a candidate sentence for each source, and emits a cited Markdown brief. The artifact is simple enough to inspect quickly and deterministic enough to support repeatable small-scale runs.

This framing is closer to a metascience contribution than a product claim. The paper argues that small software artifacts can improve research transparency even when they do not solve the full retrieval problem. In this case, the value lies in keeping source provenance visible throughout the generated brief.

## 2. Problem Setting

The project begins from a narrow but common workflow:

1. collect candidate sources
2. inspect their publication metadata
3. compare them against a topic
4. extract a small set of claims
5. write a short brief with visible references

Many existing agent and search systems aim at a broader goal. They retrieve from the open web, reason over multi-step tasks, and synthesize answers that may cite some sources but often do not expose their ranking logic or source-quality assumptions in a compact, inspectable form [@yao2023react; @mialon2023gaia]. Browser Research Agent instead optimizes for a smaller reproducibility problem: how to generate a brief from a bounded source set while preserving a visible evidence trail.

The repo explicitly includes a `docs/source-quality.md` note that asks users to rate sources by recency, organizational credibility, independent checkability, and disagreement across sources. That is a small design choice, but it matters. It signals that the software is not just summarizing text. It is encouraging a more explicit evidentiary posture.

## 3. Software Artifact

Browser Research Agent is distributed as a Python package with a CLI and a small library API. At the time of writing, the repository includes:

- a `ResearchAgent` class
- a CLI entrypoint
- examples and trend briefs
- a source-quality guidance note
- a regression test for citation output

The public README describes the workflow as:

`query -> search -> open sources -> extract claims -> compare -> cite -> brief`

The current implementation is narrower than that slogan. The shipped code loads sources from local files or URLs, normalizes source metadata, ranks sources by topic-term overlap, selects a relevant sentence from each source, and formats a Markdown brief with numbered references and a confidence note. That gap between roadmap and current artifact is worth stating directly because it is part of the reproducibility story. The paper describes the software that exists, not the larger autonomous workflow that may exist later.

## 4. Traceability Mechanisms

The artifact improves inspectability in several concrete ways.

### 4.1 Explicit source objects

Each source is represented with a title, URL, publication field, and text body. Local Markdown files can carry this metadata through front matter, and remote URLs are normalized into the same `Source` shape. This keeps provenance attached to the content all the way through report generation.

### 4.2 Stable citation rendering

The `brief` method outputs a Markdown structure with:

- a topic title
- generation date
- numbered key findings
- a source list with title, publication date, and URL
- a confidence statement

That output format is intentionally plain. It is easy to diff, easy to archive, and easy to inspect without special tooling.

### 4.3 Relevance scoring that can be read

Source ranking is done through topic-term overlap rather than a hidden embedding service. This is not the most sophisticated ranking approach, but it is legible. A researcher can understand why a source moved up or down and can reproduce that behavior locally.

### 4.4 Regression coverage for citation output

The repository test suite checks that a generated brief contains extracted claim text, numbered references, and the expected source URL. This is a modest test, but it directly validates the property the paper cares about: citation-preserving report generation.

![Workflow figure](assets/workflow-figure.svg)

*Figure 1. A lightweight traceable workflow for bounded-source AI research briefs.*

## 5. Why This Matters for Reproducibility

Reproducibility in AI research often gets framed around datasets, code release, and evaluation scripts. Those are important, but there is another layer that deserves attention: the reproducibility of exploratory research briefs and synthesis workflows used to reason about tools, repos, and trends before formal benchmarking begins.

In practice, many teams already rely on these briefs. They use them to select tools, compare frameworks, prioritize experiments, and summarize evolving technical landscapes. When those briefs are produced with weak provenance, downstream decisions inherit that weakness.

Browser Research Agent does not solve the full archival problem. It does not snapshot the entire web or produce immutable mirrors. What it does offer is a tighter chain between supplied sources and rendered claims. For small-scale AI research workflows, that is already a meaningful improvement over opaque summary generation.

## 6. Strengths and Limits

The strengths of the artifact are straightforward:

- small enough to audit in one sitting
- plain-text report output
- explicit source metadata
- visible citation rendering
- low operational overhead

Its limits are also important:

- ranking is lexical, not semantic
- claim extraction uses first relevant sentences rather than discourse-aware synthesis
- dynamic web pages may still change after retrieval
- confidence remains a human judgment rather than a validated statistical measure

These limits are not flaws to hide. They are part of what makes the artifact useful as a transparency object. A reader can see exactly where the simplifications live.

## 7. Discussion

There is a tendency in AI tooling to judge artifacts only by scale. More retrieval, more autonomy, more connected services, more model calls. That tendency can obscure a different kind of contribution: small tools that make a narrow workflow more inspectable and easier to reproduce.

Browser Research Agent fits that second category. It is not trying to win a benchmark. It is trying to tighten the evidentiary path between inputs and outputs in a workflow that many researchers and builders already perform informally. This makes it a plausible artifact for conversations about reproducibility, not because it is comprehensive, but because it is legible.

That legibility also makes the package pedagogically useful. Students and practitioners can inspect how topic terms affect ranking, how source metadata is preserved, and how cited briefs are assembled. For transparency-oriented research communities, that kind of inspectable artifact is often more valuable than a larger but opaque pipeline.

## 8. Conclusion

Browser Research Agent is a small contribution to transparent web-native AI research workflows. By constraining itself to explicit source inputs and citation-preserving output, it provides a reproducible pattern for bounded evidence synthesis. The broader claim of this paper is not that simple lexical ranking is enough for all research tasks. It is that transparent, inspectable software artifacts can improve the quality of exploratory AI research practices when they keep provenance visible and easy to review.

## References

The bundled bibliography covers the software artifact itself and the broader literature on agent workflows, evaluation, and prompt-sensitive research tooling.

