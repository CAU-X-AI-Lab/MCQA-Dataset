# MCQA | Multi-Constraint Question Answering

MCQA is a benchmark for evaluating retrieval-augmented generation (RAG) on factual questions with explicit conditions. It pairs questions and reference answers with structured evidence so that researchers can inspect which conditions are supported when a system returns an answer.

For example, after replacing a retriever, a team can check whether the same answer is still supported by evidence for every requested condition.

[Download](#download-the-data) · [Quickstart](#quickstart) · [Data layout](#data-layout-and-evidence) · [Evaluation](#evaluation-protocol) · [Results](#results) · [Construction](#construction-and-generation-code) · [License](#license-and-sources)

## Dataset overview

MCQA contains **283,289 question–answer pairs across 20 domains**. Each query is written in either Chinese or English.

| Subset | Knowledge source | Language | QA rows | GraphML files | TXT files |
| --- | --- | --- | ---: | ---: | ---: |
| FB | FB15K-237 | English | 176,972 | 90,972 | 90,972 |
| CM | CPubMed-KG | Chinese | 93,871 | 33,871 | 30,000 |
| UD | UD-KG, derived from UltraDomain | English | 12,446 | 13,322 | 13,322 |
| **Total** | | | **283,289** | **138,165** | **134,294** |

The file columns count physical assets. Multiple questions can reference the same file. An audit of the three reference ZIPs resolved GraphML paths for all **283,289** rows and TXT paths for **279,418** rows. The **3,871** remaining rows are CM complementary-structure questions with GraphML and no packaged TXT, even though their CSV rows contain text filenames.

### Subset and domain distribution

![Question counts for the FB, CM, and UD subsets and for the domains within UD](docs/assets/mcqa_domain_distribution.png)

*(a) Total questions in each of the three subsets. (b) Question counts for the 18 domains within UD.*

### Structural patterns

| Pattern | QA rows | What it represents |
| --- | ---: | --- |
| `bridge_star` | 270,304 | Shared conditions support plausible competing entities. Target-specific conditions distinguish the reference entity. |
| `single_edge` | 2,972 | One factual relation, used as an atomic retrieval case. |
| `path_4` | 3,000 | An ordered chain of relations. |
| `star_1hop` | 3,000 | Several direct conditions around a common center. |
| `star_2hop` | 2,094 | Conditions on branches that reach beyond the center's immediate neighbors. |
| `cycle` | 1,919 | Conditions expressed as a closed relational chain. |

![Six structures: single edge, path, one-hop star, two-hop star, cycle, and Bridge Star](docs/assets/mcqa_structure_examples.png)

*Red arrows mark the target nodes. Green nodes represent context. The other blue core in the Bridge Star panel represents the competing entity.*

![Illustrative Bridge Star graph with shared and core-specific neighbors](docs/assets/bridge_star_example.png)

*Bridge Star construction illustration. The quickstart uses a separate example from the released FB subset.*

## Download the data

Download the complete dataset from GitHub Releases using the versioned archives below.

| Subset | Versioned asset | Approximate size |
| --- | --- | ---: |
| CM | [mcqa-cm.zip](https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases/download/v1.0.0/mcqa-cm.zip) | 66.97 MiB |
| FB | [mcqa-fb.zip](https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases/download/v1.0.0/mcqa-fb.zip) | 162.87 MiB |
| UD | [mcqa-ud.zip](https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases/download/v1.0.0/mcqa-ud.zip) | 95.54 MiB |

See [all releases](https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases) and the separate [source-data release entry](https://github.com/CAU-X-AI-Lab/MCQA/releases/tag/resource-data-v1). The source collection is used to build retrieval indexes. The QA archives contain per-question reference evidence for inspection and scoring.

Extract the ZIPs into a common parent directory. Each ZIP already includes `MCQA-Dataset/data/`. On Windows, use PowerShell to extract them.

```powershell
Expand-Archive mcqa-cm.zip -DestinationPath .
Expand-Archive mcqa-fb.zip -DestinationPath .
Expand-Archive mcqa-ud.zip -DestinationPath .
```

On Linux or macOS, run `unzip mcqa-cm.zip`, `unzip mcqa-fb.zip`, and `unzip mcqa-ud.zip` from the same directory.

<details>
<summary>SHA-256 checksums of the archive copies used in the coverage audit</summary>

```text
d96205703bf491d2a9891ba9c86c4e62ad5c1f9678adf897e3d00b80cc4389c9  mcqa-cm.zip
895e7e8f50d14233ab1d8cd4a4a7f752ecaf195e2239736e0ced0d734b1830c5  mcqa-fb.zip
3816dda03603eacc66b2a9b2dcf17d5fd39470e23c2cb64c0e8347936363f448  mcqa-ud.zip
```

Compare your download using `Get-FileHash` in PowerShell or `shasum -a 256` on Linux/macOS. A matching checksum identifies the same archive copy.

</details>

## Quickstart

**Try a real example before downloading the full archives.** The [FB Bridge Star sample CSV](samples/FB/bridge_star/sample_queries.csv) contains `FB_bridge_star_000001`. It asks for a country that is a republic and a member of the United Nations, participated in the 2008 Summer Olympics, and won medals in the 2012 Summer Olympics. The reference answer is **Dominican Republic**.

Run this Python example from the repository root to read the sample. It uses only the standard library.

```python
import csv
from pathlib import Path

sample = Path("samples/FB/bridge_star/sample_queries.csv")
with sample.open(encoding="utf-8-sig", newline="") as stream:
    row = next(row for row in csv.DictReader(stream) if row["id"] == "FB_bridge_star_000001")

print(row["query"])
print("Reference answer:", row["answer"])
print("GraphML reference:", row["evidence_graphml"])
```

In the FB archive, this row is in `MCQA-Dataset/data/FB/bridge_star/queries/queries.csv`. Its reference graph is under `MCQA-Dataset/data/FB/bridge_star/evidence/evidence/subgraphs_batch_001_textual_subgraph_0013.graphml`. The graph links the reference country to the requested government form, UN membership, and the two Olympic events. It also contains contextual relations. The sample CSV can be read independently, and the full ZIP supplies the GraphML and text referenced by the row.

## Data layout and evidence

```text
MCQA-Dataset/data/<CM|FB|UD>/<structure>/
  queries/queries.csv
  evidence/
  metadata.json
```

The normalized CSV fields are `id`, `dataset`, `domain`, `structure`, `query`, `answer`, `evidence_graphml`, `evidence_text`, and `source_file`. `answer` is the designated reference answer. A GraphML file stores entities and relations supporting the query.

Evidence references are basenames or relative suffixes scoped to the corresponding source and structure. In the complementary subsets, graphs generally live under `evidence/graphml/`, and packaged text under `evidence/text/`. In CM and FB Bridge Star, paths can include a second `evidence/` directory. In UD Bridge Star, use the domain and batch in `source_file` to distinguish repeated basenames. For example, `ultradomain/agriculture/query-1/output_queries_part_1.csv` corresponds to `evidence/ultradomain/agriculture/evidence-1/`. The UD archive uses both `evidence-N` and `evidenc-N` directory names.

## Evaluation protocol

1. Give each system the natural-language question and let it retrieve from the full knowledge source for that subset.
2. Keep the reference answer, per-query evidence, construction label, and query-to-evidence mapping on the evaluation side. Use these artifacts to diagnose misses after inference.
3. Report the tested sources, matching rule, generator, retrieval unit and budget, and sampled IDs. The top-k baselines in the reported protocol use five results in their respective retrieval units. MC-RAG retrieves structurally compatible subgraphs using its own matching procedure.
4. Report answer matching and explanation scores separately. The paper reports Hit@1 against the designated reference and Emp.S, a composite of explanation coherence and constraint coverage.

MCQA has no official training or development split. Bridge Star accounts for **95.42%** of the questions, and MC-RAG's representation aligns with the graph construction. All CM questions are Chinese and the FB and UD questions are English. Differences across these subsets reflect multiple factors, including source and language.

A stratified human audit of **2,000** questions reported **98.2%** answerability from the provided evidence and **98.2%** constraint correctness. These are separate measurements on the audited sample. Some questions admit alternative answers, and automatically generated wording may be awkward or redundant. MCQA supports controlled research evaluation. The medical subset is unsuitable for clinical decision-making.

## Results

### Main benchmark

The current resource-track manuscript reports the following Hit@1 scores for the retrieval systems in its main comparison. Each column uses its own source subset.

| Method | FB | CM | UD |
| --- | ---: | ---: | ---: |
| NaiveRAG | 14.8% | 14.2% | 14.4% |
| RAPTOR | 61.1% | 9.5% | 10.7% |
| GraphRAG | 61.8% | 20.2% | 18.8% |
| KAG | 40.8% | 30.2% | 24.8% |
| LightRAG | 20.3% | 14.1% | 17.6% |
| MC-RAG | 82.5% | 61.1% | 61.8% |

Answer matching and explanation scoring can distinguish different behaviors. On FB, RAPTOR and GraphRAG reach 61.1% and 61.8% Hit@1, with Emp.S scores of 0.13 and 1.43, respectively. Emp.S combines logical coherence (0–2) and the fraction of correctly covered constraints (0–1). Its Spearman correlation with human explanation ratings was **0.91** on a sample of **1,000** queries.

<details>
<summary>Human validation and answer uniqueness</summary>

The 2,000-query audit also reports 4.65/5 fluency, 1.8% ambiguity, and Fleiss' κ of 0.81. Answer uniqueness ratio (AUR) is measured separately against the source graph. The resource-track manuscript reports these rates by explicit constraint group.

| Constraints | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: |
| AUR | 96.3% | 97.5% | 97.9% | 98.8% | 99.7% |

</details>

### Candidate-controlled evaluation

The paper uses **500 additional CM Bridge Star queries**, with 100 at each constraint level. Each query has one target-specific condition and the remaining conditions are shared. A candidate is a same-type entity that satisfies the applied conditions in the full source graph. The candidate-count row uses all conditions in the question. All method rows show Hit@1.

| Measurement | 2C | 3C | 4C | 5C | 6C |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mean candidates | 1.07 | 1.08 | 1.03 | 1.02 | 1.02 |
| NaiveRAG | 26% | 20% | 17% | 16% | 13% |
| RAPTOR | 31% | 31% | 30% | 30% | 29% |
| GraphRAG | 33% | 33% | 32% | 28% | 26% |
| KAG | 36% | 37% | 34% | 31% | 30% |
| LightRAG | 35% | 34% | 29% | 21% | 22% |
| MC-RAG | 70% | 67% | 68% | 63% | 63% |

<details>
<summary>Candidate counts under partial constraints (NeurIPS 2026 author response)</summary>

For each question, the authors averaged candidate counts across all subsets of a given size, then averaged over the 100 questions in the group. The rightmost populated cell in each row recovers the full-condition count above.

| Total conditions | Apply 1 | Apply 2 | Apply 3 | Apply 4 | Apply 5 | Apply 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2 | 1,760.55 | 1.07 | — | — | — | — |
| 3 | 1,593.41 | 80.25 | 1.08 | — | — | — |
| 4 | 1,295.73 | 100.25 | 23.55 | 1.03 | — | — |
| 5 | 1,241.16 | 93.34 | 19.95 | 2.26 | 1.02 | — |
| 6 | 1,826.33 | 109.37 | 26.38 | 5.23 | 1.17 | 1.02 |

</details>

### Supplementary results from the NeurIPS 2026 author responses

These tables retain their original settings. The author responses used the method name SgM-RAG. The comparisons below refer to their named samples, model configurations, and tasks.

<details>
<summary>Generator and retrieval-budget sensitivity on sampled MCQA queries</summary>

On a 1,000-query MCQA sample, the authors froze each method's retrieved evidence and prompt and varied the generator. Entries report Hit@1.

| Method | GPT-5.1 | GPT-4o-mini | GLM-4-Flash | Gemini-2.5 | Qwen-3 |
| --- | ---: | ---: | ---: | ---: | ---: |
| NaiveRAG | 15.0% | 15.5% | 14.5% | 15.1% | 14.5% |
| GraphRAG | 35.6% | 36.3% | 33.2% | 34.7% | 33.8% |
| LightRAG | 25.2% | 26.8% | 25.7% | 24.5% | 25.0% |
| SgM-RAG | 77.1% | 76.2% | 75.9% | 76.6% | 75.3% |

On the same sample with GPT-5.1, the authors varied the retrieval budget for top-k systems. Entries report Hit@1.

| Method | k=1 | k=3 | k=5 | k=10 |
| --- | ---: | ---: | ---: | ---: |
| NaiveRAG | 10.2% | 13.2% | 15.0% | 15.4% |
| RAPTOR | 10.1% | 10.5% | 10.5% | 10.7% |
| GraphRAG | 31.6% | 34.9% | 35.6% | 35.8% |
| KAG | 30.1% | 32.1% | 33.4% | 34.1% |
| LightRAG | 24.9% | 25.3% | 25.2% | 25.7% |

</details>

<details>
<summary>Structural perturbations and structure-aware baselines</summary>

On a 1,000-query sample, the authors applied graph-structure perturbations at three graph edit distances (GED). The table reports Hit@1 in the resulting conditions. The comparison measures robustness under perturbation.

| Method | GED 1 | GED 2 | GED 3 |
| --- | ---: | ---: | ---: |
| GraphRAG | 25.9% | 23.6% | 23.2% |
| LightRAG | 15.2% | 14.0% | 13.3% |
| SubgraphRAG | 33.1% | 31.9% | 31.6% |
| HyperGraphRAG | 29.1% | 27.5% | 26.3% |
| SgM-RAG | 80.0% | 79.2% | 43.3% |

</details>

<details>
<summary>Low-frequency domains</summary>

The author response reported Hit@1 on the following five low-frequency domains. Counts in parentheses are from that analysis.

| Method | Cooking (129) | Biology (161) | Art (223) | Music (285) | Law (307) |
| --- | ---: | ---: | ---: | ---: | ---: |
| NaiveRAG | 14.4% | 15.1% | 14.8% | 14.3% | 15.1% |
| RAPTOR | 12.5% | 12.2% | 10.8% | 13.1% | 11.6% |
| GraphRAG | 20.0% | 19.2% | 19.1% | 18.8% | 17.9% |
| KAG | 26.9% | 26.0% | 29.4% | 29.8% | 27.5% |
| LightRAG | 21.8% | 18.4% | 24.3% | 19.3% | 21.6% |
| SgM-RAG | 63.1% | 64.9% | 64.0% | 62.7% | 64.5% |

</details>

<details>
<summary>Online latency, offline indexing, and an external benchmark</summary>

The author response's online times cover query parsing, retrieval, any subgraph assembly, and answer generation. The values reflect that run's environment.

| Method | 4C (s) | 5C (s) | 6C (s) |
| --- | ---: | ---: | ---: |
| NaiveRAG | 10.56 | 10.59 | 10.41 |
| RAPTOR | 4.20 | 4.18 | 4.52 |
| GraphRAG | 16.95 | 17.77 | 17.65 |
| LightRAG | 8.94 | 9.48 | 9.56 |
| SubgraphRAG | 17.42 | 17.95 | 18.21 |
| HyperGraphRAG | 17.93 | 18.10 | 18.54 |
| LinearRAG | 7.36 | 7.74 | 7.92 |
| DyPRAG | 11.86 | 11.34 | 11.71 |
| KAG | 13.15 | 13.92 | 14.38 |
| SgM-RAG | 10.31 | 11.00 | 10.99 |

The corresponding offline indexing measurements are in hours.

| Source | GraphRAG | LightRAG | SgM-RAG |
| --- | ---: | ---: | ---: |
| FB | 10 | 13 | 14 |
| UltraDomain | 21 | 23 | 28 |
| CM | 8 | 10 | 11 |

The author response also evaluated Natural Questions using its own external-task setup. This comparison concerns behavior outside MCQA.

| Method | Hit@1 |
| --- | ---: |
| NaiveRAG | 79.51% |
| GraphRAG | 85.92% |
| LightRAG | 88.41% |
| SgM-RAG | 89.33% |

</details>

## Construction and generation code

The pipeline selects a source subgraph, hides a target entity, derives visible conditions from graph relations, and generates a natural-language question grounded in the selected evidence. In Bridge Star examples, shared conditions support more than one plausible core entity before the target-specific conditions are applied.

The repository provides existing generation scripts for [CM](scripts/generation/generate_cm_multi_structure_qa.py), [FB](scripts/generation/generate_fb_multi_structure_qa.py), and [UD](scripts/generation/generate_ud_multi_structure_qa.py). They are a starting point for inspecting the implementation and its prompt logic.

## Further resources

- [Dataset card](dataset_card.md) and [schema](docs/schema.md)
- [Overall counts](statistics/overall_statistics.csv) and [structure counts](statistics/structure_statistics.csv)
- [Domain distribution figure](docs/assets/mcqa_domain_distribution.png)
- [Croissant metadata](mcqa-croissant.json)

## License and sources

The repository declares **CC BY 4.0** in its [LICENSE](LICENSE). MCQA derives from FB15K-237, CPubMed-KG, and UltraDomain. Consult the applicable upstream terms when using or redistributing source materials and derived assets.
