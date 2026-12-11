<h1 align="center">MCQA | Multi-Constraint Question Answering</h1>

MCQA is a benchmark for evaluating retrieval-augmented generation (RAG) on factual questions with explicit conditions. It pairs questions and reference answers with structured evidence so that researchers can inspect which conditions are supported when a system returns an answer.
For example, after replacing a retriever, a team can check whether the same answer is still supported by evidence for every requested condition.

<p align="center"><a href="#download-the-data">Download</a> · <a href="#quickstart">Quickstart</a> · <a href="#dataset-overview">Dataset</a> · <a href="#evaluation-protocol">Evaluation</a> · <a href="#results">Results</a> · <a href="#construction-and-generation-code">Construction &amp; prompts</a> · <a href="#license-and-sources">License</a></p>

## Download the data

Download the complete dataset from GitHub Releases using the versioned archives below.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Subset</th><th align="center">Versioned asset</th><th align="center">Approximate size</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">CM</td><td align="center"><a href="https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases/download/v1.0.0/mcqa-cm.zip">mcqa-cm.zip</a></td><td align="center">66.97 MiB</td></tr>
    <tr><td align="left">FB</td><td align="center"><a href="https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases/download/v1.0.0/mcqa-fb.zip">mcqa-fb.zip</a></td><td align="center">162.87 MiB</td></tr>
    <tr><td align="left">UD</td><td align="center"><a href="https://github.com/CAU-X-AI-Lab/MCQA-Dataset/releases/download/v1.0.0/mcqa-ud.zip">mcqa-ud.zip</a></td><td align="center">95.54 MiB</td></tr>
  </tbody>
</table>
</div>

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

## Dataset overview

MCQA contains **283,289 question–answer pairs across 20 domains**. Each query is written in either Chinese or English.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Subset</th><th align="left">Knowledge source</th><th align="center">Language</th><th align="center">QA rows</th><th align="center">GraphML files</th><th align="center">TXT files</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">FB</td><td align="left">FB15K-237</td><td align="center">English</td><td align="center">176,972</td><td align="center">90,972</td><td align="center">90,972</td></tr>
    <tr><td align="left">CM</td><td align="left">CPubMed-KG</td><td align="center">Chinese</td><td align="center">93,871</td><td align="center">33,871</td><td align="center">30,000</td></tr>
    <tr><td align="left">UD</td><td align="left">UD-KG, derived from UltraDomain</td><td align="center">English</td><td align="center">12,446</td><td align="center">13,322</td><td align="center">13,322</td></tr>
    <tr><td align="left"><strong>Total</strong></td><td align="left"></td><td align="center"></td><td align="center"><strong>283,289</strong></td><td align="center"><strong>138,165</strong></td><td align="center"><strong>134,294</strong></td></tr>
  </tbody>
</table>
</div>

The file columns count physical assets. Multiple questions can reference the same file. An audit of the three reference ZIPs resolved GraphML paths for all **283,289** rows and TXT paths for **279,418** rows. The **3,871** remaining rows are CM complementary-structure questions with GraphML and no packaged TXT, even though their CSV rows contain text filenames.

<details>
<summary>Show subset and domain counts</summary>

<p align="center">
  <a href="docs/assets/mcqa_domain_distribution.png"><img src="docs/assets/mcqa_domain_distribution.png" alt="Question counts for the FB, CM, and UD subsets and for the domains within UD" width="500"></a>
  <br><em>The upper panel compares FB, CM, and UD. The lower panel breaks down the 18 domains within UD.</em>
</p>

</details>

### Structural patterns

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Pattern</th><th align="center">QA rows</th><th align="left">What it represents</th></tr>
  </thead>
  <tbody>
    <tr><td align="left"><code>bridge_star</code></td><td align="center">270,304</td><td align="left">Shared conditions support plausible competing entities. Target-specific conditions distinguish the reference entity.</td></tr>
    <tr><td align="left"><code>single_edge</code></td><td align="center">2,972</td><td align="left">One factual relation, used as an atomic retrieval case.</td></tr>
    <tr><td align="left"><code>path_4</code></td><td align="center">3,000</td><td align="left">An ordered chain of relations.</td></tr>
    <tr><td align="left"><code>star_1hop</code></td><td align="center">3,000</td><td align="left">Several direct conditions around a common center.</td></tr>
    <tr><td align="left"><code>star_2hop</code></td><td align="center">2,094</td><td align="left">Conditions on branches that reach beyond the center's immediate neighbors.</td></tr>
    <tr><td align="left"><code>cycle</code></td><td align="center">1,919</td><td align="left">Conditions expressed as a closed relational chain.</td></tr>
  </tbody>
</table>
</div>

<details>
<summary>Show the six graph patterns</summary>

<p align="center">
  <a href="docs/assets/mcqa_structure_examples.png"><img src="docs/assets/mcqa_structure_examples.png" alt="Six structures: single edge, path, one-hop star, two-hop star, cycle, and Bridge Star" width="490"></a>
  <br><em>Red arrows mark the answer targets. The Bridge Star panel shows two cores that share neighbors.</em>
</p>

</details>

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
3. Report the tested sources, answer-matching rule, generator, retrieval units and budgets, and sampled IDs. The main comparison sets k=5 for top-k systems using their respective retrieval units. MC-RAG uses structural subgraph matching.
4. Report answer matching and explanation scores separately. Hit@1 compares the returned answer against the designated reference. Emp.S combines explanation coherence and constraint coverage.

MCQA has no official training or development split. Bridge Star accounts for **95.42%** of the questions, and MC-RAG's representation aligns with the graph construction. All CM questions are Chinese and the FB and UD questions are English. Differences across these subsets reflect multiple factors, including source and language.

A stratified human audit of **2,000** questions reported **98.2%** answerability from the provided evidence and **98.2%** constraint correctness. These are separate measurements on the audited sample. Some questions admit alternative answers, and automatically generated wording may be awkward or redundant. MCQA supports controlled research evaluation. The medical subset is unsuitable for clinical decision-making.

## Results

### Main benchmark

Hit@1 is reported separately for the FB, CM, and UD subsets. Each system retrieves from the knowledge source associated with the subset.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">FB</th><th align="center">CM</th><th align="center">UD</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">NaiveRAG</td><td align="center">14.8%</td><td align="center">14.2%</td><td align="center">14.4%</td></tr>
    <tr><td align="left">RAPTOR</td><td align="center">61.1%</td><td align="center">9.5%</td><td align="center">10.7%</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">61.8%</td><td align="center">20.2%</td><td align="center">18.8%</td></tr>
    <tr><td align="left">KAG</td><td align="center">40.8%</td><td align="center">30.2%</td><td align="center">24.8%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">20.3%</td><td align="center">14.1%</td><td align="center">17.6%</td></tr>
    <tr><td align="left">MC-RAG</td><td align="center">82.5%</td><td align="center">61.1%</td><td align="center">61.8%</td></tr>
  </tbody>
</table>
</div>

Answer matching and explanation scoring can distinguish different behaviors. On FB, RAPTOR and GraphRAG reach 61.1% and 61.8% Hit@1, with Emp.S scores of 0.13 and 1.43, respectively. Emp.S combines logical coherence (0–2) and the fraction of correctly covered constraints (0–1). Its Spearman correlation with human explanation ratings was **0.91** on a sample of **1,000** queries.

<details>
<summary>Human validation and answer uniqueness</summary>

The 2,000-query audit also reports 4.65/5 fluency, 1.8% ambiguity, and Fleiss' κ of 0.81. Answer uniqueness ratio (AUR) is measured separately against the source graph. The table groups samples by the number of explicit constraints in the question.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Constraints</th><th align="center">2</th><th align="center">3</th><th align="center">4</th><th align="center">5</th><th align="center">6</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">AUR</td><td align="center">96.3%</td><td align="center">97.5%</td><td align="center">97.9%</td><td align="center">98.8%</td><td align="center">99.7%</td></tr>
  </tbody>
</table>
</div>

</details>

### Candidate-controlled evaluation

This evaluation uses **500 additional CM Bridge Star queries**, with 100 at each constraint level. Each query has one target-specific condition and the remaining conditions are shared. A candidate is a same-type entity that satisfies the applied conditions in the full source graph. The candidate-count row uses all conditions in the question. All method rows show Hit@1.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Measurement</th><th align="center">2C</th><th align="center">3C</th><th align="center">4C</th><th align="center">5C</th><th align="center">6C</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">Mean candidates</td><td align="center">1.07</td><td align="center">1.08</td><td align="center">1.03</td><td align="center">1.02</td><td align="center">1.02</td></tr>
    <tr><td align="left">NaiveRAG</td><td align="center">26%</td><td align="center">20%</td><td align="center">17%</td><td align="center">16%</td><td align="center">13%</td></tr>
    <tr><td align="left">RAPTOR</td><td align="center">31%</td><td align="center">31%</td><td align="center">30%</td><td align="center">30%</td><td align="center">29%</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">33%</td><td align="center">33%</td><td align="center">32%</td><td align="center">28%</td><td align="center">26%</td></tr>
    <tr><td align="left">KAG</td><td align="center">36%</td><td align="center">37%</td><td align="center">34%</td><td align="center">31%</td><td align="center">30%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">35%</td><td align="center">34%</td><td align="center">29%</td><td align="center">21%</td><td align="center">22%</td></tr>
    <tr><td align="left">MC-RAG</td><td align="center">70%</td><td align="center">67%</td><td align="center">68%</td><td align="center">63%</td><td align="center">63%</td></tr>
  </tbody>
</table>
</div>

<details>
<summary>Candidate counts under partial constraints</summary>

For each question, average the candidate counts across all condition subsets of a given size, then average over the 100 questions in the group. The rightmost populated cell of each row gives the count after applying all conditions.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Total conditions</th><th align="center">Apply 1</th><th align="center">Apply 2</th><th align="center">Apply 3</th><th align="center">Apply 4</th><th align="center">Apply 5</th><th align="center">Apply 6</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">2</td><td align="center">1,760.55</td><td align="center">1.07</td><td align="center">—</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr>
    <tr><td align="left">3</td><td align="center">1,593.41</td><td align="center">80.25</td><td align="center">1.08</td><td align="center">—</td><td align="center">—</td><td align="center">—</td></tr>
    <tr><td align="left">4</td><td align="center">1,295.73</td><td align="center">100.25</td><td align="center">23.55</td><td align="center">1.03</td><td align="center">—</td><td align="center">—</td></tr>
    <tr><td align="left">5</td><td align="center">1,241.16</td><td align="center">93.34</td><td align="center">19.95</td><td align="center">2.26</td><td align="center">1.02</td><td align="center">—</td></tr>
    <tr><td align="left">6</td><td align="center">1,826.33</td><td align="center">109.37</td><td align="center">26.38</td><td align="center">5.23</td><td align="center">1.17</td><td align="center">1.02</td></tr>
  </tbody>
</table>
</div>

</details>

### Robustness, efficiency, and external evaluation

Each comparison uses the sample and settings described in its section. SgM-RAG is the method label used in these runs.

<details>
<summary>Generator and retrieval-budget sensitivity on sampled MCQA queries</summary>

This evaluation holds each method's retrieved evidence and prompt fixed on 1,000 MCQA queries and varies the generator. Entries report Hit@1.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">GPT-5.1</th><th align="center">GPT-4o-mini</th><th align="center">GLM-4-Flash</th><th align="center">Gemini-2.5</th><th align="center">Qwen-3</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">NaiveRAG</td><td align="center">15.0%</td><td align="center">15.5%</td><td align="center">14.5%</td><td align="center">15.1%</td><td align="center">14.5%</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">35.6%</td><td align="center">36.3%</td><td align="center">33.2%</td><td align="center">34.7%</td><td align="center">33.8%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">25.2%</td><td align="center">26.8%</td><td align="center">25.7%</td><td align="center">24.5%</td><td align="center">25.0%</td></tr>
    <tr><td align="left">SgM-RAG</td><td align="center">77.1%</td><td align="center">76.2%</td><td align="center">75.9%</td><td align="center">76.6%</td><td align="center">75.3%</td></tr>
  </tbody>
</table>
</div>

A second comparison varies k for top-k systems on the same 1,000 queries with GPT-5.1. Entries report Hit@1.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">k=1</th><th align="center">k=3</th><th align="center">k=5</th><th align="center">k=10</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">NaiveRAG</td><td align="center">10.2%</td><td align="center">13.2%</td><td align="center">15.0%</td><td align="center">15.4%</td></tr>
    <tr><td align="left">RAPTOR</td><td align="center">10.1%</td><td align="center">10.5%</td><td align="center">10.5%</td><td align="center">10.7%</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">31.6%</td><td align="center">34.9%</td><td align="center">35.6%</td><td align="center">35.8%</td></tr>
    <tr><td align="left">KAG</td><td align="center">30.1%</td><td align="center">32.1%</td><td align="center">33.4%</td><td align="center">34.1%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">24.9%</td><td align="center">25.3%</td><td align="center">25.2%</td><td align="center">25.7%</td></tr>
  </tbody>
</table>
</div>

</details>

<details>
<summary>Structural perturbations and structure-aware baselines</summary>

This test perturbs graph structures on 1,000 queries at three graph edit distances (GED). Hit@1 measures answer matching under each perturbation level.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">GED 1</th><th align="center">GED 2</th><th align="center">GED 3</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">GraphRAG</td><td align="center">25.9%</td><td align="center">23.6%</td><td align="center">23.2%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">15.2%</td><td align="center">14.0%</td><td align="center">13.3%</td></tr>
    <tr><td align="left">SubgraphRAG</td><td align="center">33.1%</td><td align="center">31.9%</td><td align="center">31.6%</td></tr>
    <tr><td align="left">HyperGraphRAG</td><td align="center">29.1%</td><td align="center">27.5%</td><td align="center">26.3%</td></tr>
    <tr><td align="left">SgM-RAG</td><td align="center">80.0%</td><td align="center">79.2%</td><td align="center">43.3%</td></tr>
  </tbody>
</table>
</div>

</details>

<details>
<summary>Low-frequency domains</summary>

This comparison reports Hit@1 on five low-frequency domains. Parentheses give the number of questions evaluated for each domain.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">Cooking (129)</th><th align="center">Biology (161)</th><th align="center">Art (223)</th><th align="center">Music (285)</th><th align="center">Law (307)</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">NaiveRAG</td><td align="center">14.4%</td><td align="center">15.1%</td><td align="center">14.8%</td><td align="center">14.3%</td><td align="center">15.1%</td></tr>
    <tr><td align="left">RAPTOR</td><td align="center">12.5%</td><td align="center">12.2%</td><td align="center">10.8%</td><td align="center">13.1%</td><td align="center">11.6%</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">20.0%</td><td align="center">19.2%</td><td align="center">19.1%</td><td align="center">18.8%</td><td align="center">17.9%</td></tr>
    <tr><td align="left">KAG</td><td align="center">26.9%</td><td align="center">26.0%</td><td align="center">29.4%</td><td align="center">29.8%</td><td align="center">27.5%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">21.8%</td><td align="center">18.4%</td><td align="center">24.3%</td><td align="center">19.3%</td><td align="center">21.6%</td></tr>
    <tr><td align="left">SgM-RAG</td><td align="center">63.1%</td><td align="center">64.9%</td><td align="center">64.0%</td><td align="center">62.7%</td><td align="center">64.5%</td></tr>
  </tbody>
</table>
</div>

</details>

<details>
<summary>Online latency, offline indexing, and an external benchmark</summary>

Online latency includes query parsing, retrieval, any subgraph assembly, and answer generation. Times depend on the environment and method configuration.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">4C (s)</th><th align="center">5C (s)</th><th align="center">6C (s)</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">NaiveRAG</td><td align="center">10.56</td><td align="center">10.59</td><td align="center">10.41</td></tr>
    <tr><td align="left">RAPTOR</td><td align="center">4.20</td><td align="center">4.18</td><td align="center">4.52</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">16.95</td><td align="center">17.77</td><td align="center">17.65</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">8.94</td><td align="center">9.48</td><td align="center">9.56</td></tr>
    <tr><td align="left">SubgraphRAG</td><td align="center">17.42</td><td align="center">17.95</td><td align="center">18.21</td></tr>
    <tr><td align="left">HyperGraphRAG</td><td align="center">17.93</td><td align="center">18.10</td><td align="center">18.54</td></tr>
    <tr><td align="left">LinearRAG</td><td align="center">7.36</td><td align="center">7.74</td><td align="center">7.92</td></tr>
    <tr><td align="left">DyPRAG</td><td align="center">11.86</td><td align="center">11.34</td><td align="center">11.71</td></tr>
    <tr><td align="left">KAG</td><td align="center">13.15</td><td align="center">13.92</td><td align="center">14.38</td></tr>
    <tr><td align="left">SgM-RAG</td><td align="center">10.31</td><td align="center">11.00</td><td align="center">10.99</td></tr>
  </tbody>
</table>
</div>

The corresponding offline indexing measurements are in hours.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Source</th><th align="center">GraphRAG</th><th align="center">LightRAG</th><th align="center">SgM-RAG</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">FB</td><td align="center">10</td><td align="center">13</td><td align="center">14</td></tr>
    <tr><td align="left">UltraDomain</td><td align="center">21</td><td align="center">23</td><td align="center">28</td></tr>
    <tr><td align="left">CM</td><td align="center">8</td><td align="center">10</td><td align="center">11</td></tr>
  </tbody>
</table>
</div>

The Natural Questions comparison uses an external dataset and its own evaluation setup.

<div align="center">
<table align="center">
  <thead>
    <tr><th align="left">Method</th><th align="center">Hit@1</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">NaiveRAG</td><td align="center">79.51%</td></tr>
    <tr><td align="left">GraphRAG</td><td align="center">85.92%</td></tr>
    <tr><td align="left">LightRAG</td><td align="center">88.41%</td></tr>
    <tr><td align="left">SgM-RAG</td><td align="center">89.33%</td></tr>
  </tbody>
</table>
</div>

</details>

## Construction and generation code

The pipeline selects a source subgraph, hides a target entity, derives visible conditions from graph relations, and generates a natural-language question grounded in the selected evidence. In Bridge Star examples, shared conditions support more than one plausible core entity before the target-specific conditions are applied.

<p align="center">
  <a href="docs/assets/bridge_star_example.png"><img src="docs/assets/bridge_star_example.png" alt="Illustrative Bridge Star graph with shared and core-specific neighbors" width="365"></a>
  <br><em>Shared neighbors make both cores plausible. Core-specific neighbors help distinguish them.</em>
</p>

The repository provides existing generation scripts for [CM](scripts/generation/generate_cm_multi_structure_qa.py), [FB](scripts/generation/generate_fb_multi_structure_qa.py), and [UD](scripts/generation/generate_ud_multi_structure_qa.py). They are a starting point for inspecting the implementation and its prompt logic.

### Query construction prompts

Start with the subgraph extraction prompt to select evidence and a target entity. Use the general question template for any pattern or the specialized template for Bridge Star. Replace the placeholders with the example's data. Supply the reference answer during construction and keep it out of the generated question. Answer uniqueness is a construction objective.

<details>
<summary>Extract a structure-grounded evidence subgraph</summary>

```text
Graph: G = (V, E)
Node fields: node_id, label, type, optional_description
Edge fields: source, target, relation_label, optional_relation_description
Candidate structure type: {STRUCTURE_TYPE}
Target sample count: {N}
Minimum constraints: {MIN_CONSTRAINTS}
Maximum constraints: {MAX_CONSTRAINTS}

You are constructing structure-grounded evidence subgraphs for a multi-constraint QA benchmark.

Given a knowledge graph and a requested structure type, extract compact subgraphs that satisfy all requirements below.

Structure types:
1. single_edge:
   Select one factual edge (u, r, v). The answer is one endpoint, and the other endpoint plus the relation is the visible constraint.

2. path_4:
   Select a four-node simple path v1 - v2 - v3 - v4. The answer must be an internal node whose identity can be determined only by combining the ordered path constraints. Preserve edge order.

3. star_1hop:
   Select a center node c and at least two one-hop neighbors. The answer is c. Each neighbor-relation pair must act as an independent constraint on c.

4. star_2hop:
   Select a center node c and at least two two-hop branches c - b_i - l_i. The answer is c. Each branch must contribute a hierarchical constraint through both b_i and l_i.

5. cycle:
   Select a simple cycle with 4 to 6 nodes. Hide one node as the answer. The remaining nodes and edge relations must form a closed relational dependency that determines the missing node.

6. bridge_star:
   Select two or more same-type core candidates that share bridge neighbors, then choose one target core c*. The evidence subgraph must include:
   - target core c*
   - shared bridge neighbors that also connect to competing same-type cores
   - unique neighbors or relations that distinguish c* from the competing cores
   The answer is c*. Shared bridge neighbors create ambiguity; unique neighbors resolve it.

Hard constraints:
1. The extracted subgraph must be connected.
2. The answer node must be unique within the original graph under the visible constraints.
3. Use 2 to 6 explicit semantic constraints whenever possible.
4. Keep the evidence compact: include only nodes and edges needed for answer uniqueness, plus minimal bridge evidence for ambiguity checking.
5. Do not include the answer label in any field intended to be visible to the question-generation model.
6. Avoid degenerate samples where one constraint alone identifies the answer unless the requested type is single_edge.
7. Prefer relation descriptions that are understandable as natural-language constraints.
8. Remove duplicate, near-identical, self-loop, noisy, or type-only edges.
9. Preserve all node labels and relation labels exactly as they appear in the source graph.
10. For bridge_star, include at least one shared bridge constraint and at least one target-specific distinguishing constraint.

For each accepted subgraph, return JSON only:
{
  "structure_type": "{STRUCTURE_TYPE}",
  "answer_node_id": "...",
  "answer_label": "...",
  "visible_nodes": [
    {"node_id": "...", "label": "...", "type": "...", "role": "constraint|bridge|competitor|intermediate"}
  ],
  "hidden_nodes": [
    {"node_id": "...", "label": "...", "type": "...", "role": "answer"}
  ],
  "edges": [
    {"source": "...", "target": "...", "relation": "...", "description": "..."}
  ],
  "constraints": [
    {"text": "natural-language constraint without revealing the answer", "supporting_edge_ids": ["..."]}
  ],
  "uniqueness_check": {
    "candidate_answer_type": "...",
    "num_matching_candidates": 1,
    "rejected_competitors": ["..."],
    "reason": "why the visible constraints uniquely identify the answer"
  }
}
```

</details>

<details>
<summary>Generate a natural-language question</summary>

```text
You are a natural-language QA construction assistant.
Your task is not to translate graph triples mechanically. Your task is to rewrite the provided structure-grounded evidence into one fluent human question.

Input:
Domain: {DOMAIN}
Language: {LANGUAGE}
Structure type: {STRUCTURE_TYPE}
Gold answer: {ANSWER}
Entities that must appear verbatim in the question: {REQUIRED_ENTITIES}
Structure-specific requirement: {STRUCTURE_GUIDANCE}
Readable relation constraints: {RELATION_CONSTRAINTS}
Evidence triples: {TRIPLES}

Hard rules:
1. Return JSON only.
2. Generate exactly one natural-language question.
3. The question must have exactly one entity answer, and that answer must be {ANSWER}.
4. The question must not contain {ANSWER}.
5. Every entity in {REQUIRED_ENTITIES} must appear verbatim in the question.
6. Express all relation constraints needed to identify the answer; do not omit a main constraint.
7. Do not add facts, background knowledge, synonyms, dates, types, or relations that are not supported by the evidence.
8. Do not ask for a list, multiple answers, comparison, explanation, advice, or a yes/no judgment.
9. Do not use graph-construction terms such as path, star, center node, two-hop, cycle, loop, graph, triple, evidence, subgraph, entity, constraint set, or shared bridge.
10. Avoid vague wording such as "associated with", "related to", "connected to", "linked to", "corresponds to", "what does this indicate", "the answer", or "the entity"; verbalize the concrete relation meaning instead.
11. Prefer a plain, answer-directed question over stylistic variety.
12. The question should read like a person asking about a real fact, clinical case, domain fact, or knowledge lookup, not like a database query.

Structure-specific rules:
1. single_edge:
   Ask for one endpoint using the other endpoint and the relation as the visible clue.
2. path_4:
   Preserve the ordered dependency among path nodes. The question must make the intermediate relational chain clear.
3. star_1hop:
   Use every branch as a parallel condition that jointly identifies the hidden center answer.
4. star_2hop:
   Use every two-hop branch as a hierarchical condition; do not ask about an intermediate or leaf node.
5. cycle:
   Use a stable chain style that states each visible cycle relation in order, then asks for the missing/shared answer entity.
6. bridge_star:
   Mention both target-specific distinguishing constraints and shared bridge context. The shared bridge context alone must not be enough to answer the question; the distinguishing constraints must resolve ambiguity.

Output format:
{
  "query": "...",
  "answer": "{ANSWER}",
  "used_evidence_indices": [1, 2, 3]
}
```

</details>

<details>
<summary>Generate a Bridge Star question</summary>

```text
Generate one fluent question from a Bridge-Star evidence subgraph.

Gold answer: {ANSWER}
Answer type: {CORE_TYPE}
Required visible entities: {REQUIRED_ENTITIES}
Target-specific distinguishing constraints:
{UNIQUE_DESC}
Shared bridge context:
{COMMON_DESC}
Readable evidence triples:
{TRIPLES}

Requirements:
1. The question must ask for exactly one {CORE_TYPE}.
2. The answer must be {ANSWER}, but {ANSWER} must not appear in the question.
3. Include every required visible entity verbatim.
4. Express both the target-specific distinguishing constraints and the shared bridge context.
5. The shared bridge context should create the natural setting or ambiguity, while the distinguishing constraints should identify the answer.
6. Do not use graph terms such as bridge, core node, shared neighbor, unique neighbor, subgraph, edge, triple, or evidence.
7. Do not ask for a list, explanation, comparison, or yes/no answer.
8. Return only JSON.

Output:
{
  "query": "...",
  "answer": "{ANSWER}",
  "used_evidence_indices": [1, 2, 3]
}
```

</details>

## Further resources

- [Dataset card](dataset_card.md) and [schema](docs/schema.md)
- [Overall counts](statistics/overall_statistics.csv) and [structure counts](statistics/structure_statistics.csv)
- [Domain distribution figure](docs/assets/mcqa_domain_distribution.png)
- [Croissant metadata](mcqa-croissant.json)

## License and sources

The repository declares **CC BY 4.0** in its [LICENSE](LICENSE). MCQA derives from FB15K-237, CPubMed-KG, and UltraDomain. Consult the applicable upstream terms when using or redistributing source materials and derived assets.
