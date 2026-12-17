<div align="center">

# A Survey on Query Processing in Vector Databases

[![ACM CSUR](https://img.shields.io/badge/ACM%20CSUR-Under%20Revision-blue)](#our-paper)
[![Supplemental Material](https://img.shields.io/badge/Supplemental%20Material-PDF-brightgreen)](./supplement.pdf)
[![VLDB 2026 Tutorial](https://img.shields.io/badge/VLDB%202026-Tutorial%20%26%20Slides-purple)](https://vdb-query-processing.github.io/)
[![Reading List](https://img.shields.io/badge/Reading%20List-155%20Papers-orange)](#reading-list)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](./LICENSE)

[**Jiadong Xie**](https://xiejiadong.github.io/)<sup>1</sup>, [**Yingfan Liu**](https://web.xidian.edu.cn/liuyingfan/en/index.html)<sup>2</sup>, [**Jeffrey Xu Yu**](https://facultyprofiles.hkust-gz.edu.cn/faculty-personal-page/YU-JEFFREYXU/jeffreyxuyu)<sup>3</sup>   
<sup>1</sup>The Chinese University of Hong Kong   
<sup>2</sup>Xidian University   
<sup>3</sup>The Hong Kong University of Science and Technology (Guangzhou)

*High-dimensional vectors have become a fundamental data representation for modern AI, RAG, and agentic systems. Beyond classical approximate nearest neighbor (ANN) search, real-world vector databases increasingly process filtered similarity search, multi-vector similarity search, and similarity join. This repository accompanies our ACM Computing Surveys manuscript and VLDB 2026 tutorial, hosting the **Online Supplemental Material (`supplement.pdf`)**, tutorial slides, unified taxonomy, curated reading list with direct DOI/paper links, and benchmark references.*

[Supplemental Material](#online-supplemental-material) · [VLDB 2026 Tutorial](#vldb-2026-tutorial) · [Four Query Types](#four-core-query-types-in-vector-databases) · [Taxonomy](#overview-taxonomy) · [Reading List](#reading-list) · [Benchmarks](#benchmark--system-index) · [Future Directions](#open-challenges--future-directions) · [Contributing](#contributing) · [Contact](#contact) · [Citation](#citation)

</div>

---

<a id="online-supplemental-material"></a>
## 📄 Online Supplemental Material

- **PDF**: [`supplement.pdf`](./supplement.pdf)

| Supp. Section | Main Paper Section | Contents |
| :--- | :--- | :--- |
| **Section S1** | Section 3.1.2 | Detailed method-by-method review of classical proximity graph construction (KNNG, RNG, NSWG, and Partition-based families) |
| **Section S2** | Section 3.1.3 | Comprehensive review of storage-, GPU-, CPU-, algorithm-, and learning-based PG scalability methods + **Table S1** (30-method comparison table) |
| **Section S3** | Section 3.1.4 | Detailed review of out-of-place and in-place dynamic index maintenance methods for proximity graphs |
| **Section S4** | Section 3.1.5 | Detailed discussions of hyperparameter tuning methods for proximity graphs (Grid/Random, VDTuner, PGTuner, FastPGT) |
| **Section S5** | Section 3.2 | Extended method-by-method review of classical product quantization (PQ) variants (Vanilla PQ, Learned PQ, Additive/Tree PQ) |
| **Section S6** | Section 3.3 | Detailed method descriptions and unified asymptotic Big-$O$ time/space complexity analyses for distance computation acceleration |
| **Section S7** | Section 3.4 | Formal mathematical definitions of query hardness metrics (LID, QE, LRC, Steiner-hardness, Escape Hardness) and OOD algorithms |
| **Section S8** | Section 3.6 | Comprehensive taxonomy of privacy-preserving ANN search (PP-ANNS) and federated secure similarity search |

---

<a id="vldb-2026-tutorial"></a>
## 🎓 VLDB 2026 Tutorial & Materials

This survey is accompanied by our **VLDB 2026 Tutorial**, ***Advances of Query Processing in Vector Databases*** (3 September 2026, Boston):

- **Tutorial Website**: [https://vdb-query-processing.github.io/](https://vdb-query-processing.github.io/)
- **Tutorial Paper (PDF)**: [vector_tutorial_vldb2026.pdf](https://vdb-query-processing.github.io/static/pdfs/vector_tutorial_vldb2026.pdf)
- **Tutorial Slides (PDF)**: [VLDB2026tutorial_slides.pdf](https://vdb-query-processing.github.io/static/pdfs/VLDB2026tutorial_slides.pdf)
- **Survey Preprint (PDF)**: [vector_survey.pdf](https://xiejiadong.github.io/files/paper/vector_survey.pdf) · [engrXiv DOI: 10.31224/7009](https://doi.org/10.31224/7009)

| Part | Topic | Highlights |
| :---: | :--- | :--- |
| **01** | Background & Motivation | Universal vector representations and why modern AI/RAG/agentic workloads require vector databases |
| **02** | Similarity Search | Proximity graphs, quantization, dynamic maintenance, distance computation, hardware acceleration, OOD & secure search |
| **03** | Multi-Similarity Search | Multi-dense (1-to-1, 1-to-many MaxSim, all/any) and dense-sparse combined retrieval |
| **04** | Filtered Similarity Search | Universal and dedicated indexes for categorical, numerical range, interval, and timestamp filters |
| **05** | Similarity Join | Exact (tree & EGO family) and approximate (selection-based, reuse-aware, storage-aware) similarity joins |
| **06** | Open Challenges | Bridging theoretical guarantees and practicality; toward unified query processing frameworks |

---

<a id="four-core-query-types-in-vector-databases"></a>
## 🍀 Four Core Query Types in Vector Databases

Rather than treating vector workloads as isolated problems, our survey organizes the landscape around four query types that build upon shared retrieval primitives while introducing distinct semantics and execution challenges:

| Query Type | Input & Semantics | Reusable ANN Primitives | Query-Specific Challenges | Key Trade-offs |
| :--- | :--- | :--- | :--- | :--- |
| **1. Similarity Search** (Sec. 3) | Single query vector $q$; top-$k$ nearest neighbors ($k$-NN / $k$-ANN) | Proximity graphs (PG), quantization (SQ/PQ), beam search, lower-bound pruning | High-dim distance bottleneck, build/storage scalability, dynamic updates, OOD shift, learned/secure/distributed search | Recall vs. QPS vs. memory footprint vs. build & maintenance cost |
| **2. Filtered Similarity Search** (Sec. 4) | Query vector $q$ + structured predicate $p_q$ (categorical, range, interval, timestamp) | Base PG/IVF indexes, quantized distance checks, incremental maintenance | Predicate selectivity swings (pre- vs. post- vs. integrated filtering), broken graph connectivity under sparse filters | Index generality vs. predicate-specific speed & index space |
| **3. Multi-Vector Similarity Search** (Sec. 5) | Multiple dense/sparse vectors per object or query (1-to-1, 1-to-many MaxSim, all/any, dense-sparse) | Single-vector PG/IVF indexes, residual compression, top-$k$ candidate pruning | Multi-index coordination, non-linear set scoring (e.g., MaxSim), heterogeneous dense-sparse fusion | Index reuse vs. representation storage & scoring overhead |
| **4. Similarity Join** (Sec. 6) | Two vector collections $X, Y$; all pairs $\delta(x,y)\le \epsilon$ or all-$k$-NN pairs | ANN indexes for candidate generation, distance & triangle pruning | Massive candidate-pair space, cross-query overlap & traversal-state reuse, SSD bucket scheduling | Independent query execution vs. work sharing & cache/state overhead |


<a id="overview-taxonomy"></a>
### 🗺️ Interactive Taxonomy of Query Processing in Vector Databases

> 💡 **Interactive Navigation**: Click any **category** or **method chip** below to jump directly to its entry (with DOI / paper link) in the [Reading List](#reading-list).

<table>
  <thead>
    <tr>
      <th>Query Type</th>
      <th>Category</th>
      <th>Sub-Category</th>
      <th>Representative Methods <em>(click to jump to Reading List)</em></th>
    </tr>
  </thead>
  <tbody>
    <!-- 1. SIMILARITY SEARCH (15 rows) -->
    <tr>
      <td rowspan="15" align="center"><b>🟢 Similarity Search</b><br/>(§ 3)<br/><a href="#similarity-search">↓ List</a></td>
      <td rowspan="4"><b>Proximity Graph</b><br/>(§ 3.1)</td>
      <td><a href="#rl-pg-design">Index Design &amp; Construction</a><br/><sub>§ 3.1.1–3.1.2 · Supp. S1</sub></td>
      <td><a href="#paper-nn-descent"><code>NN-Descent</code></a> · <a href="#paper-kgraph"><code>KGraph</code></a> · <a href="#paper-efanna"><code>EFANNA</code></a> · <a href="#paper-sptag"><code>SPTAG</code></a> · <a href="#paper-dpg"><code>DPG</code></a> · <a href="#paper-hnsw"><code>HNSW</code></a> · <a href="#paper-fanng"><code>FANNG</code></a> · <a href="#paper-mrng-nsg"><code>MRNG / NSG</code></a> · <a href="#paper-ssg-nssg"><code>SSG / NSSG</code></a> · <a href="#paper-vamana-diskann"><code>Vamana / DiskANN</code></a> · <a href="#paper-ieh"><code>IEH</code></a> · <a href="#paper-tau-mg-tau-mng"><code>τ-MG / τ-MNG</code></a> · <a href="#paper-nsw"><code>NSW</code></a> · <a href="#paper-alpha-cg-alpha-cng"><code>α-CG / α-CNG</code></a> · <a href="#paper-lmg-almg"><code>LMG / ALMG</code></a> · <a href="#paper-fastpg-fasthnsw"><code>FastHNSW</code></a> · <a href="#paper-ngt"><code>NGT</code></a> · <a href="#paper-hcnng"><code>HCNNG</code></a> · <a href="#paper-cspg"><code>CSPG</code></a></td>
    </tr>
    <tr>
      <td><a href="#rl-pg-scalability">Reducing Indexing &amp; Search Cost</a><br/><sub>§ 3.1.3 · Supp. S2 &amp; Table S1</sub></td>
      <td><a href="#paper-vamana-diskann"><code>DiskANN</code></a> · <a href="#paper-freshdiskann"><code>FreshDiskANN</code></a> · <a href="#paper-starling"><code>Starling</code></a> · <a href="#paper-pageann"><code>PageANN</code></a> · <a href="#paper-gorgeous"><code>Gorgeous</code></a> · <a href="#paper-pipeann"><code>PipeANN</code></a> · <a href="#paper-veloann"><code>VeloANN</code></a> · <a href="#paper-cxl-anns"><code>CXL-ANNS</code></a> · <a href="#paper-song"><code>SONG</code></a> · <a href="#paper-dgai"><code>DGAI</code></a> · <a href="#paper-second-tier-memory-anns"><code>Second-Tier Memory ANNS</code></a> · <a href="#paper-ggnn"><code>GGNN</code></a> · <a href="#paper-ganns"><code>GANNS</code></a> · <a href="#paper-cagra"><code>CAGRA</code></a> · <a href="#paper-tagore"><code>Tagore</code></a> · <a href="#paper-fastpg-fasthnsw"><code>FastPG</code></a> · <a href="#paper-parlayann"><code>ParlayANN</code></a> · <a href="#paper-flash"><code>Flash</code></a> · <a href="#paper-rnn-descent"><code>RNN-Descent</code></a> · <a href="#paper-lsh-apg"><code>LSH-APG</code></a> · <a href="#paper-dst"><code>DST</code></a> · <a href="#paper-probabilistic-routing"><code>Probabilistic Routing</code></a> · <a href="#paper-aisaq"><code>AiSAQ</code></a> · <a href="#paper-laet"><code>LAET</code></a> · <a href="#paper-darth"><code>DARTH</code></a> · <a href="#paper-flowann"><code>FlowANN</code></a> · <a href="#paper-smartanns"><code>SmartANNS</code></a></td>
    </tr>
    <tr>
      <td><a href="#rl-pg-maintenance-tuning">Index Maintenance</a><br/><sub>§ 3.1.4 · Supp. S3</sub></td>
      <td><a href="#paper-adbv"><code>ADBV</code></a> · <a href="#paper-milvus"><code>Milvus</code></a> · <a href="#paper-simjoin"><code>SimJoin</code></a> · <a href="#paper-nsw"><code>NSW</code></a> · <a href="#paper-hnsw"><code>HNSW</code></a> · <a href="#paper-freshdiskann"><code>FreshDiskANN</code></a> · <a href="#paper-ip-diskann"><code>IP-DiskANN</code></a> · <a href="#paper-wolverineplusplus"><code>Wolverine++</code></a> · <a href="#paper-pro-hnsw"><code>PRO-HNSW</code></a> · <a href="#paper-odinann"><code>OdinANN</code></a></td>
    </tr>
    <tr>
      <td><a href="#rl-pg-maintenance-tuning">Parameter Tuning</a><br/><sub>§ 3.1.5 · Supp. S4</sub></td>
      <td><a href="#rl-pg-maintenance-tuning"><code>Grid / Random Search</code></a> · <a href="#paper-vdtuner"><code>VDTuner</code></a> · <a href="#paper-pgtuner"><code>PGTuner</code></a> · <a href="#paper-fastpgt"><code>FastPGT</code></a></td>
    </tr>
    <tr>
      <td rowspan="3"><a href="#rl-quantization"><b>Quantization</b></a><br/>(§ 3.2)</td>
      <td>Scalar Quantization</td>
      <td><a href="#paper-faiss-sq4-sq8"><code>SQ4 / SQ8</code></a> · <a href="#paper-lvq-svs"><code>LVQ</code></a> · <a href="#paper-rabitq"><code>RaBitQ</code></a> · <a href="#paper-rabitqplus"><code>RaBitQ+</code></a> · <a href="#paper-turboquant"><code>TurboQuant</code></a> · <a href="#paper-turbovec"><code>TurboVec</code></a> · <a href="#paper-saq"><code>SAQ</code></a></td>
    </tr>
    <tr>
      <td>Product Quantization<br/><sub>Supp. S5</sub></td>
      <td><a href="#paper-pq-ivfpq"><code>PQ</code></a> · <a href="#paper-fastscan"><code>FastScan</code></a> · <a href="#paper-opq"><code>OPQ</code></a> · <a href="#paper-lopq"><code>LOPQ</code></a> · <a href="#paper-deltapq"><code>DeltaPQ</code></a> · <a href="#paper-scann"><code>ScaNN</code></a> · <a href="#paper-jpq"><code>JPQ</code></a> · <a href="#paper-unq"><code>UNQ</code></a> · <a href="#paper-lsq"><code>LSQ</code></a> · <a href="#paper-aq"><code>AQ</code></a> · <a href="#paper-tq"><code>TQ</code></a></td>
    </tr>
    <tr>
      <td>Combinations with Indexes</td>
      <td><a href="#paper-pq-ivfpq"><code>IVFPQ</code></a> · <a href="#paper-imi"><code>IMI</code></a> · <a href="#paper-ivf-hnsw"><code>IVF-HNSW</code></a> · <a href="#paper-spann"><code>SPANN</code></a> · <a href="#paper-fusionanns"><code>FusionANNS</code></a> · <a href="#paper-vamana-diskann"><code>DiskANN</code></a> · <a href="#paper-symphonyqg"><code>SymphonyQG</code></a> · <a href="#paper-slb"><code>SLB</code></a> · <a href="#paper-lvq-svs"><code>SVS</code></a> · <a href="#paper-ivf-rabitq"><code>IVF-RaBitQ</code></a></td>
    </tr>
    <tr>
      <td rowspan="2"><a href="#rl-dist-ood-neural-sec-dist"><b>Distance Computation</b></a><br/>(§ 3.3 · Supp. S6)</td>
      <td>Approximate Computation</td>
      <td><a href="#paper-pq-ivfpq"><code>PQ</code></a> · <a href="#paper-scann"><code>ScaNN</code></a> · <a href="#paper-fastscan"><code>FastScan / Quicker ADC</code></a> · <a href="#rl-dist-ood-neural-sec-dist"><code>Hashing-Based</code></a></td>
    </tr>
    <tr>
      <td>Pruning-Based Computation</td>
      <td><a href="#paper-slb"><code>Lower-Bound (SLB)</code></a> · <a href="#paper-adsampling"><code>ADSampling</code></a> · <a href="#paper-dade"><code>DADE</code></a> · <a href="#paper-bsa"><code>BSA</code></a> · <a href="#paper-tribase"><code>Tribase</code></a> · <a href="#paper-trim"><code>TRIM</code></a></td>
    </tr>
    <tr>
      <td rowspan="2"><a href="#rl-dist-ood-neural-sec-dist"><b>Hard &amp; OOD Queries</b></a><br/>(§ 3.4 · Supp. S7)</td>
      <td>Query Hardness</td>
      <td><a href="#paper-lid-qe-lrc"><code>LID / QE / LRC</code></a> · <a href="#paper-steiner-hardness"><code>Steiner-Hardness</code></a> · <a href="#paper-ngfix-escape-hardness"><code>Escape Hardness</code></a></td>
    </tr>
    <tr>
      <td>Query Processing</td>
      <td><a href="#paper-robustvamana"><code>RobustVamana</code></a> · <a href="#paper-roargraph"><code>RoarGraph</code></a> · <a href="#paper-ngfix-escape-hardness"><code>NGFix</code></a> · <a href="#paper-pfindex"><code>PFIndex</code></a></td>
    </tr>
    <tr>
      <td colspan="2"><a href="#rl-dist-ood-neural-sec-dist"><b>Learned Neural Similarity Functions</b></a> (§ 3.5)</td>
      <td><a href="#paper-sl2g"><code>SL2G</code></a> · <a href="#paper-begin"><code>BEGIN</code></a> · <a href="#paper-nann"><code>NANN</code></a> · <a href="#paper-guitar"><code>GUITAR</code></a> · <a href="#paper-mol"><code>MoL</code></a></td>
    </tr>
    <tr>
      <td rowspan="2"><a href="#rl-dist-ood-neural-sec-dist"><b>Secure Search</b></a><br/>(§ 3.6 · Supp. S8)</td>
      <td>Privacy-Preserving</td>
      <td><a href="#paper-private-lsh"><code>Private LSH</code></a> · <a href="#paper-dce"><code>DCE</code></a> · <a href="#paper-pacmann"><code>PACMANN</code></a> · <a href="#rl-dist-ood-neural-sec-dist"><code>AES/HE/AME/ASPE/DCPE (Supp. S8)</code></a></td>
    </tr>
    <tr>
      <td>Federated Secure</td>
      <td><a href="#paper-fedknn"><code>FedKNN</code></a> · <a href="#paper-fedsq"><code>FedSQ</code></a> · <a href="#paper-fedvse"><code>FedVSE</code></a> · <a href="#paper-fedvs"><code>FedVS</code></a></td>
    </tr>
    <tr>
      <td colspan="2"><a href="#rl-dist-ood-neural-sec-dist"><b>Distributed Similarity Search</b></a> (§ 3.7)</td>
      <td><a href="#paper-balanced-graph-sharding"><code>Balanced Graph Sharding</code></a> · <a href="#paper-cotra"><code>CoTra</code></a> · <a href="#paper-harmony"><code>HARMONY</code></a> · <a href="#paper-dsann"><code>DSANN</code></a></td>
    </tr>
    <!-- 2. FILTERED SIMILARITY SEARCH (5 rows) -->
    <tr>
      <td rowspan="5" align="center"><b>🟡 Filtered Similarity Search</b><br/>(§ 4)<br/><a href="#filtered-similarity-search">↓ List</a></td>
      <td colspan="2"><a href="#rl-filtered-universal"><b>Universal Index Approaches</b></a> (§ 4.1)</td>
      <td><a href="#paper-milvus"><code>Milvus</code></a> · <a href="#paper-adbv"><code>ADBV</code></a> · <a href="#paper-vbase"><code>VBASE</code></a> · <a href="#paper-acorn"><code>ACORN</code></a> · <a href="#paper-navix"><code>NaviX</code></a> · <a href="#paper-nhq"><code>NHQ</code></a> · <a href="#paper-jag"><code>JAG</code></a> · <a href="#paper-unifilter"><code>UniFilter</code></a> · <a href="#paper-sieve"><code>SIEVE</code></a></td>
    </tr>
    <tr>
      <td rowspan="4"><a href="#rl-filtered-dedicated"><b>Dedicated Index</b></a><br/>(§ 4.2)</td>
      <td>Categorical Filter</td>
      <td><a href="#paper-filtered-diskann"><code>Filtered-DiskANN</code></a> · <a href="#paper-ung"><code>UNG</code></a> · <a href="#paper-eli"><code>ELI</code></a> · <a href="#paper-vecflow"><code>VecFlow</code></a></td>
    </tr>
    <tr>
      <td>Numerical — Range</td>
      <td><a href="#paper-serf"><code>SeRF</code></a> · <a href="#paper-irangegraph"><code>iRangeGraph</code></a> · <a href="#paper-digra"><code>DIGRA</code></a> · <a href="#paper-wow"><code>WoW</code></a> · <a href="#paper-rangepq"><code>RangePQ</code></a> · <a href="#paper-unify"><code>UNIFY</code></a> · <a href="#paper-superpostfiltering"><code>SuperPostfiltering</code></a> · <a href="#paper-dynamic-range-filtering-anns"><code>Dynamic Range-Filtering ANNS</code></a> · <a href="#paper-mstg"><code>MSTG</code></a></td>
    </tr>
    <tr>
      <td>Numerical — Interval</td>
      <td><a href="#paper-hi-png"><code>Hi-PNG</code></a> · <a href="#paper-mstg"><code>MSTG</code></a></td>
    </tr>
    <tr>
      <td>Numerical — Timestamp</td>
      <td><a href="#paper-tsann"><code>TSANN</code></a> · <a href="#paper-mstg"><code>MSTG</code></a></td>
    </tr>
    <!-- 3. MULTI-VECTOR SIMILARITY SEARCH (4 rows) -->
    <tr>
      <td rowspan="4" align="center"><b>🔴 Multi-Vector Similarity Search</b><br/>(§ 5)<br/><a href="#multi-vector-similarity-search">↓ List</a></td>
      <td rowspan="3"><a href="#rl-multi-dense"><b>Multi-Dense</b></a><br/>(§ 5.1)</td>
      <td>One-to-One</td>
      <td><a href="#paper-milvus"><code>Milvus</code></a> · <a href="#paper-vbase"><code>VBASE</code></a> · <a href="#paper-deg"><code>DEG</code></a> · <a href="#paper-fcvi"><code>FCVI</code></a></td>
    </tr>
    <tr>
      <td>One-to-Many</td>
      <td><a href="#paper-muvera"><code>MUVERA</code></a> · <a href="#paper-plaid"><code>PLAID</code></a> · <a href="#paper-colbertv2"><code>ColBERTv2</code></a> · <a href="#paper-emvb"><code>EMVB</code></a> · <a href="#paper-igp"><code>IGP</code></a> · <a href="#paper-gem"><code>GEM</code></a></td>
    </tr>
    <tr>
      <td>One-Modality Multi-Vector</td>
      <td><a href="#paper-radiussearch-radiussearchplus"><code>RadiusSearch / RadiusSearch+</code></a></td>
    </tr>
    <tr>
      <td colspan="2"><a href="#rl-dense-sparse"><b>Dense-Sparse Combined</b></a> (§ 5.2)</td>
      <td><a href="#paper-adaptivesearch"><code>AdaptiveSearch</code></a> · <a href="#paper-allan-poe"><code>Allan-Poe</code></a> · <a href="#paper-onesparse"><code>OneSparse</code></a></td>
    </tr>
    <!-- 4. SIMILARITY JOIN (4 rows) -->
    <tr>
      <td rowspan="4" align="center"><b>🟣 Similarity Join</b><br/>(§ 6)<br/><a href="#similarity-join">↓ List</a></td>
      <td colspan="2"><a href="#rl-exact-join"><b>Exact Similarity Join</b></a> (§ 6.1)</td>
      <td><a href="#paper-r-tree-spatial-join"><code>R-tree Spatial Join</code></a> · <a href="#paper-metric-space-join"><code>Metric-Space Join</code></a> · <a href="#paper-hdr-tree-hdr-forest"><code>HDR-Tree / HDR-Forest</code></a> · <a href="#paper-hdr-tree-batch-update"><code>HDR-Tree Batch Update</code></a> · <a href="#paper-ego"><code>EGO</code></a> · <a href="#paper-super-ego"><code>Super-EGO</code></a> · <a href="#paper-fgf-hilbert"><code>FGF-Hilbert</code></a></td>
    </tr>
    <tr>
      <td rowspan="3"><a href="#rl-approx-join"><b>Approximate Similarity Join</b></a><br/>(§ 6.2)</td>
      <td>Selection-Based</td>
      <td><a href="#paper-lsh-similarity-join"><code>LSH Similarity Join</code></a> · <a href="#paper-c2net"><code>C2Net</code></a> · <a href="#paper-mrs-join"><code>MRS-join</code></a> · <a href="#paper-aumuller-ceccarello"><code>Aumüller &amp; Ceccarello</code></a> · <a href="#paper-hsj"><code>HSJ</code></a> · <a href="#paper-vbase"><code>VBASE</code></a> · <a href="#paper-xling"><code>Xling</code></a></td>
    </tr>
    <tr>
      <td>Reuse-Aware</td>
      <td><a href="#paper-simjoin"><code>SimJoin</code></a> · <a href="#paper-esplusmiplusadapt"><code>ES+MI+Adapt</code></a></td>
    </tr>
    <tr>
      <td>Storage-Aware</td>
      <td><a href="#paper-diskjoin"><code>DiskJoin</code></a></td>
    </tr>
  </tbody>
</table>

---

<a id="reading-list"></a>
## 📚 Reading List

[Similarity Search](#similarity-search) · [Filtered Similarity Search](#filtered-similarity-search) · [Multi-Vector Similarity Search](#multi-vector-similarity-search) · [Similarity Join](#similarity-join)

> Click any sub-category header below to collapse or expand its curated paper list (expanded by default so taxonomy links jump smoothly in every browser). Venue badge colors follow: ![Conference/Journal](https://img.shields.io/badge/Conference%20%2F%20Journal-blue) ![arXiv](https://img.shields.io/badge/arXiv-red) ![System](https://img.shields.io/badge/System-lightgrey)

### Similarity Search

<a id="rl-pg-design"></a>
<details open>
<summary><strong>Proximity Graph: Index Design & Construction (Sec. 3.1.1–3.1.2, Supp. S1)</strong> (19 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-nn-descent"></a>**NN-Descent**: [NNDES: A Library for Efficient K-NN Graph Construction](https://code.google.com/archive/p/nndes/) [![System 2011](https://img.shields.io/badge/System%202011-lightgrey)](https://code.google.com/archive/p/nndes/) — KNNG
- <a id="paper-kgraph"></a>**KGraph**: [Efficient k-nearest neighbor graph construction for generic similarity measures](https://doi.org/10.1145/1963405.1963487) [![WWW 2011](https://img.shields.io/badge/WWW%202011-blue)](https://doi.org/10.1145/1963405.1963487) — KNNG
- <a id="paper-efanna"></a>**EFANNA**: [EFANNA : An Extremely Fast Approximate Nearest Neighbor Search Algorithm Based on kNN Graph](https://arxiv.org/abs/1609.07228) [![arXiv 2016](https://img.shields.io/badge/arXiv%202016-red)](https://arxiv.org/abs/1609.07228) — KNNG
- <a id="paper-sptag"></a>**SPTAG**: [SPTAG: A library for fast approximate nearest neighbor search](https://github.com/Microsoft/SPTAG) [![System 2018](https://img.shields.io/badge/System%202018-lightgrey)](https://github.com/Microsoft/SPTAG) — KNNG
- <a id="paper-ieh"></a>**IEH**: [Fast and Accurate Hashing Via Iterative Nearest Neighbors Expansion](https://doi.org/10.1109/tcyb.2014.2302018) [![IEEE TCYB 2014](https://img.shields.io/badge/IEEE%20TCYB%202014-blue)](https://doi.org/10.1109/tcyb.2014.2302018) — KNNG
- <a id="paper-dpg"></a>**DPG**: [Approximate Nearest Neighbor Search on High Dimensional Data - Experiments, Analyses, and Improvement](https://doi.org/10.1109/tkde.2019.2909204) [![TKDE 2020](https://img.shields.io/badge/TKDE%202020-blue)](https://doi.org/10.1109/tkde.2019.2909204) — KNNG / Distribution-Aware Pruning
- <a id="paper-mrng-nsg"></a>**MRNG / NSG**: [Fast Approximate Nearest Neighbor Search With The Navigating Spreading-out Graph](https://arxiv.org/abs/1707.00143v10) [![PVLDB 2019](https://img.shields.io/badge/PVLDB%202019-blue)](https://arxiv.org/abs/1707.00143v10) — RNG
- <a id="paper-fanng"></a>**FANNG**: [FANNG: Fast Approximate Nearest Neighbour Graphs](https://doi.org/10.1109/cvpr.2016.616) [![CVPR 2016](https://img.shields.io/badge/CVPR%202016-blue)](https://doi.org/10.1109/cvpr.2016.616) — RNG
- <a id="paper-ssg-nssg"></a>**SSG / NSSG**: [High Dimensional Similarity Search With Satellite System Graph: Efficiency, Scalability, and Unindexed Query Compatibility](https://doi.org/10.1109/tpami.2021.3067706) [![TPAMI 2022](https://img.shields.io/badge/TPAMI%202022-blue)](https://doi.org/10.1109/tpami.2021.3067706) — RNG / Distribution-Aware Pruning
- <a id="paper-vamana-diskann"></a>**Vamana / DiskANN**: [DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node](https://papers.nips.cc/paper/9527-rand-nsg-fast-accurate-billion-point-nearest-neighbor-search-on-a-single-node) [![NeurIPS 2019](https://img.shields.io/badge/NeurIPS%202019-blue)](https://papers.nips.cc/paper/9527-rand-nsg-fast-accurate-billion-point-nearest-neighbor-search-on-a-single-node) — RNG / RobustPrune
- <a id="paper-tau-mg-tau-mng"></a>**τ-MG / τ-MNG**: [Efficient Approximate Nearest Neighbor Search in Multi-dimensional Databases](https://doi.org/10.1145/3588908) [![SIGMOD 2023](https://img.shields.io/badge/SIGMOD%202023-blue)](https://doi.org/10.1145/3588908) — RNG / Query-Aware Pruning
- <a id="paper-alpha-cg-alpha-cng"></a>**α-CG / α-CNG**: [Fast-Convergent Proximity Graphs for Approximate Nearest Neighbor Search](https://doi.org/10.1145/3786650) [![SIGMOD 2026](https://img.shields.io/badge/SIGMOD%202026-blue)](https://doi.org/10.1145/3786650) — RNG
- <a id="paper-lmg-almg"></a>**LMG / ALMG**: [Graph Based K-Nearest Neighbor Search Revisited](https://doi.org/10.1145/3736716) [![ACM TODS 2025](https://img.shields.io/badge/ACM%20TODS%202025-blue)](https://doi.org/10.1145/3736716) — RNG / Labeled Pruning
- <a id="paper-nsw"></a>**NSW**: [Approximate nearest neighbor algorithm based on navigable small world graphs](https://doi.org/10.1016/j.is.2013.10.006) [![Inf. Syst. 2014](https://img.shields.io/badge/Inf.%20Syst.%202014-blue)](https://doi.org/10.1016/j.is.2013.10.006) — NSWG
- <a id="paper-hnsw"></a>**HNSW**: [Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs](https://doi.org/10.1109/tpami.2018.2889473) [![TPAMI 2020](https://img.shields.io/badge/TPAMI%202020-blue)](https://doi.org/10.1109/tpami.2018.2889473) — NSWG
- <a id="paper-fastpg-fasthnsw"></a>**FastPG / FastHNSW**: [Revisiting the Index Construction of Proximity Graph-Based Approximate Nearest Neighbor Search](https://doi.org/10.14778/3725688.3725709) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3725688.3725709) — NSWG / α-Pruning
- <a id="paper-ngt"></a>**NGT**: [Optimization of Indexing Based on k-Nearest Neighbor Graph for Proximity Search in High-dimensional Data](https://arxiv.org/abs/1810.07355) [![arXiv 2018](https://img.shields.io/badge/arXiv%202018-red)](https://arxiv.org/abs/1810.07355) — Partition-Based
- <a id="paper-hcnng"></a>**HCNNG**: [Hierarchical Clustering-Based Graphs for Large Scale Approximate Nearest Neighbor Search](https://doi.org/10.1016/j.patcog.2019.106970) [![Pattern Recognit. 2019](https://img.shields.io/badge/Pattern%20Recognit.%202019-blue)](https://doi.org/10.1016/j.patcog.2019.106970) — Partition-Based
- <a id="paper-cspg"></a>**CSPG**: [CSPG: Crossing Sparse Proximity Graphs for Approximate Nearest Neighbor Search](https://doi.org/10.52202/079017-3275) [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS%202024-blue)](https://doi.org/10.52202/079017-3275) — Partition-Based

</details>

<a id="rl-pg-scalability"></a>
<details open>
<summary><strong>Proximity Graph: Scalability & Acceleration (Sec. 3.1.3, Supp. S2 & Table S1)</strong> (24 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-starling"></a>**Starling**: [Starling: An I/O-Efficient Disk-Resident Graph Index Framework for High-Dimensional Vector Similarity Search on Data Segment](https://arxiv.org/abs/2401.02116v3) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://arxiv.org/abs/2401.02116v3) — Disk-resident layout & block search
- <a id="paper-pageann"></a>**PageANN**: [Scalable Disk-Based Approximate Nearest Neighbor Search with Page-Aligned Graph](https://arxiv.org/abs/2509.25487) [![arXiv 2025](https://img.shields.io/badge/arXiv%202025-red)](https://arxiv.org/abs/2509.25487) — Page-aligned SSD graph
- <a id="paper-gorgeous"></a>**Gorgeous**: [GPS: Revisiting the Data Layout for Disk-based High-Dimensional Vector Search](https://doi.org/10.1145/3802069) [![SIGMOD 2026](https://img.shields.io/badge/SIGMOD%202026-blue)](https://doi.org/10.1145/3802069) — Topology-cached disk graph
- <a id="paper-pipeann"></a>**PipeANN**: [Achieving Low-Latency Graph-Based Vector Search via Aligning Best-First Search Algorithm with SSD](https://doi.org/10.1145/3793926) [![OSDI 2025](https://img.shields.io/badge/OSDI%202025-blue)](https://doi.org/10.1145/3793926) — Pipelined SSD I/O & computation
- <a id="paper-veloann"></a>**VeloANN**: [Optimizing SSD-Resident Graph Indexing for High-Throughput Vector Search](https://arxiv.org/abs/2602.22805) [![arXiv 2026](https://img.shields.io/badge/arXiv%202026-red)](https://arxiv.org/abs/2602.22805) — Async prefetch & buffer-pool SSD engine
- <a id="paper-aisaq"></a>**AiSAQ**: [AiSAQ: All-in-Storage ANNS with Product Quantization for DRAM-free Information Retrieval](https://arxiv.org/abs/2404.06004) [![arXiv 2024](https://img.shields.io/badge/arXiv%202024-red)](https://arxiv.org/abs/2404.06004) — All-in-storage DRAM-free search
- <a id="paper-dgai"></a>**DGAI**: [DGAI: Decoupled On-Disk Graph-Based ANN Index for Efficient Updates and Queries](https://arxiv.org/abs/2510.25401) [![arXiv 2025](https://img.shields.io/badge/arXiv%202025-red)](https://arxiv.org/abs/2510.25401) — Decoupled on-disk graph & vector layout
- <a id="paper-cxl-anns"></a>**CXL-ANNS**: [Bridging Software-Hardware for CXL Memory Disaggregation in Billion-Scale Nearest Neighbor Search](https://doi.org/10.1145/3639471) [![ACM Trans. Storage 2024](https://img.shields.io/badge/ACM%20Trans.%20Storage%202024-blue)](https://doi.org/10.1145/3639471) — CXL memory-disaggregated PG
- <a id="paper-second-tier-memory-anns"></a>**Second-Tier Memory ANNS**: [Characterizing the Dilemma of Performance and Index Size in Billion-Scale Vector Search and Breaking It with Second-Tier Memory](https://arxiv.org/abs/2405.03267) [![arXiv 2024](https://img.shields.io/badge/arXiv%202024-red)](https://arxiv.org/abs/2405.03267) — RDMA/CXL remote memory
- <a id="paper-smartanns"></a>**SmartANNS**: [Scalable Billion-point Approximate Nearest Neighbor Search Using SmartSSDs](https://www.usenix.org/conference/atc24/presentation/tian) [![USENIX ATC 2024](https://img.shields.io/badge/USENIX%20ATC%202024-blue)](https://www.usenix.org/conference/atc24/presentation/tian) — SmartSSD host-CPU/FPGA near-data processing
- <a id="paper-song"></a>**SONG**: [SONG: Approximate nearest neighbor search on gpu](https://doi.org/10.1109/icde48307.2020.00094) [![ICDE 2020](https://img.shields.io/badge/ICDE%202020-blue)](https://doi.org/10.1109/icde48307.2020.00094) — GPU graph search
- <a id="paper-ggnn"></a>**GGNN**: [GGNN: Graph-based gpu nearest neighbor search](https://doi.org/10.1109/tbdata.2022.3161156) [![IEEE TBD 2022](https://img.shields.io/badge/IEEE%20TBD%202022-blue)](https://doi.org/10.1109/tbdata.2022.3161156) — GPU hierarchical PG construction & search
- <a id="paper-ganns"></a>**GANNS**: [GPU-accelerated proximity graph approximate nearest Neighbor search and construction](https://doi.org/10.1109/icde53745.2022.00046) [![ICDE 2022](https://img.shields.io/badge/ICDE%202022-blue)](https://doi.org/10.1109/icde53745.2022.00046) — GPU parallel NSWG/KNNG
- <a id="paper-cagra"></a>**CAGRA**: [CAGRA: Highly Parallel Graph Construction and Approximate Nearest Neighbor Search for GPUs](https://doi.org/10.1109/icde60146.2024.00323) [![ICDE 2024](https://img.shields.io/badge/ICDE%202024-blue)](https://doi.org/10.1109/icde60146.2024.00323) — GPU-native PG framework
- <a id="paper-tagore"></a>**Tagore**: [Scalable Graph Indexing using GPUs for Approximate Nearest Neighbor Search](https://doi.org/10.1145/3769825) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769825) — GPU/out-of-memory RNG pipeline
- <a id="paper-flowann"></a>**FlowANN**: [Disentangling Graph Dependencies for Efficient Billion-Scale GPU Vector Search](https://www.usenix.org/conference/osdi26/presentation/zhao) [![OSDI 2026](https://img.shields.io/badge/OSDI%202026-blue)](https://www.usenix.org/conference/osdi26/presentation/zhao) — Single-GPU billion-scale tiered graph
- <a id="paper-parlayann"></a>**ParlayANN**: [ParlayANN: Scalable and Deterministic Parallel Graph-Based Approximate Nearest Neighbor Search Algorithms](https://doi.org/10.1145/3627535.3638475) [![PPoPP 2024](https://img.shields.io/badge/PPoPP%202024-blue)](https://doi.org/10.1145/3627535.3638475) — Multi-core CPU batch-parallel construction
- <a id="paper-flash"></a>**Flash**: [Accelerating Graph Indexing for ANNS on Modern CPUs](https://doi.org/10.1145/3725260) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3725260) — SIMD in-register compact-code CPU indexing
- <a id="paper-rnn-descent"></a>**RNN-Descent**: [Relative NN-Descent: A Fast Index Construction for Graph-Based Approximate Nearest Neighbor Search](https://doi.org/10.1145/3581783.3612290) [![ACM MM 2023](https://img.shields.io/badge/ACM%20MM%202023-blue)](https://doi.org/10.1145/3581783.3612290) — Unified NN-Descent + RNG pruning
- <a id="paper-lsh-apg"></a>**LSH-APG**: [Towards Efficient Index Construction and Approximate Nearest Neighbor Search in High-Dimensional Spaces](https://doi.org/10.14778/3594512.3594527) [![PVLDB 2023](https://img.shields.io/badge/PVLDB%202023-blue)](https://doi.org/10.14778/3594512.3594527) — LSH-assisted PG entry & pruning
- <a id="paper-probabilistic-routing"></a>**Probabilistic Routing**: [Probabilistic Routing for Graph-Based Approximate Nearest Neighbor Search](https://proceedings.mlr.press/v235/lu24l.html) [![ICML 2024](https://img.shields.io/badge/ICML%202024-blue)](https://proceedings.mlr.press/v235/lu24l.html) — PEO probabilistic neighbor pruning
- <a id="paper-dst"></a>**DST**: [Fast Graph Vector Search via Hardware Acceleration and Delayed-Synchronization Traversal](https://doi.org/10.14778/3749646.3749655) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3749646.3749655) — Delayed-synchronization traversal
- <a id="paper-laet"></a>**LAET**: [Improving Approximate Nearest Neighbor Search through Learned Adaptive Early Termination](https://doi.org/10.1145/3318464.3380600) [![SIGMOD 2020](https://img.shields.io/badge/SIGMOD%202020-blue)](https://doi.org/10.1145/3318464.3380600) — GBDT-based early termination
- <a id="paper-darth"></a>**DARTH**: [DARTH: Declarative Recall Through Early Termination for Approximate Nearest Neighbor Search](https://doi.org/10.1145/3749160) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3749160) — Declarative recall early termination

</details>

<a id="rl-pg-maintenance-tuning"></a>
<details open>
<summary><strong>Proximity Graph: Dynamic Maintenance & Parameter Tuning (Sec. 3.1.4–3.1.5, Supp. S3–S4)</strong> (8 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-freshdiskann"></a>**FreshDiskANN**: [FreshDiskANN: A Fast and Accurate Graph-Based ANN Index for Streaming Similarity Search](https://arxiv.org/abs/2105.09613) [![arXiv 2021](https://img.shields.io/badge/arXiv%202021-red)](https://arxiv.org/abs/2105.09613) — In-place deletion repair
- <a id="paper-ip-diskann"></a>**IP-DiskANN**: [In-Place Updates of a Graph Index for Streaming Approximate Nearest Neighbor Search](https://openreview.net/forum?id=MfNWNa1U0v) [![VecDB@VLDB 2026](https://img.shields.io/badge/VecDB%40VLDB%202026-blue)](https://openreview.net/forum?id=MfNWNa1U0v) — Approximate in-neighbor deletion repair
- <a id="paper-wolverineplusplus"></a>**Wolverine++**: [Wolverine: Highly Efficient Monotonic Search Path Repair for Graph-based ANN Index Updates](https://doi.org/10.14778/3734839.3734860) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3734839.3734860) — 2-hop deletion candidate repair
- <a id="paper-pro-hnsw"></a>**PRO-HNSW**: [PRO-HNSW: Proactive Repair and Optimization for High-Performance Dynamic HNSW Indexes](https://doi.org/10.1109/icde65706.2026.00037) [![ICDE 2026](https://img.shields.io/badge/ICDE%202026-blue)](https://doi.org/10.1109/icde65706.2026.00037) — Lightweight HNSW repair modules
- <a id="paper-odinann"></a>**OdinANN**: [OdinANN: Direct Insert for Consistently Stable Performance in Billion-Scale Graph-Based Vector Search](https://www.usenix.org/conference/fast26/presentation/guo) [![FAST 2026](https://img.shields.io/badge/FAST%202026-blue)](https://www.usenix.org/conference/fast26/presentation/guo) — GC-free on-disk in-place updates & delta pruning
- <a id="paper-vdtuner"></a>**VDTuner**: [Vdtuner: Automated performance tuning for vector data management systems](https://doi.org/10.1109/icde60146.2024.00332) [![ICDE 2024](https://img.shields.io/badge/ICDE%202024-blue)](https://doi.org/10.1109/icde60146.2024.00332) — Constrained Bayesian parameter tuning
- <a id="paper-pgtuner"></a>**PGTuner**: [PGTuner: An Efficient Framework for Automatic and Transferable Configuration Tuning of Proximity Graphs](https://doi.org/10.1145/3749179) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3749179) — Transferable DRL + OOD active tuning
- <a id="paper-fastpgt"></a>**FastPGT**: [Fast Tuning the Index Construction Parameters of Proximity Graphs in Vector Databases](https://arxiv.org/abs/2602.11573) [![arXiv 2026](https://img.shields.io/badge/arXiv%202026-red)](https://arxiv.org/abs/2602.11573) — Shared multi-graph concurrent tuning

</details>

<a id="rl-quantization"></a>
<details open>
<summary><strong>Quantization & Index Hybrids (Sec. 3.2, Supp. S5)</strong> (25 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-faiss-sq4-sq8"></a>**FAISS (SQ4 / SQ8)**: [The faiss library](https://arxiv.org/abs/2401.08281v4) [![IEEE TBD 2025](https://img.shields.io/badge/IEEE%20TBD%202025-blue)](https://arxiv.org/abs/2401.08281v4) — Uniform SQ
- <a id="paper-lvq-svs"></a>**LVQ / SVS**: [Similarity search in the blink of an eye with compressed indices](https://arxiv.org/abs/2304.04759v2) [![PVLDB 2023](https://img.shields.io/badge/PVLDB%202023-blue)](https://arxiv.org/abs/2304.04759v2) — Locally-adaptive SQ + Vamana
- <a id="paper-rabitq"></a>**RaBitQ**: [RaBitQ: Quantizing High-Dimensional Vectors with a Theoretical Error Bound for Approximate Nearest Neighbor Search](https://doi.org/10.1145/3654970) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://doi.org/10.1145/3654970) — 1-bit SQ with O(1/√d) error bound
- <a id="paper-rabitqplus"></a>**RaBitQ+**: [Practical and Asymptotically Optimal Quantization of High-Dimensional Vectors in Euclidean Space for Approximate Nearest Neighbor Search](https://doi.org/10.1145/3725413) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3725413) — Multi-bit shifted-grid SQ
- <a id="paper-turboquant"></a>**TurboQuant**: [TurboQuant: Online Vector Quantization with Near-optimal Distortion Rate](https://openreview.net/forum?id=tO3ASKZlok) [![ICLR 2026](https://img.shields.io/badge/ICLR%202026-blue)](https://openreview.net/forum?id=tO3ASKZlok) — Data-oblivious near-optimal SQ + QJL
- <a id="paper-turbovec"></a>**TurboVec**: [TurboVec: A Case Study in Cost-Efficient Private Retrieval for Enterprise RAG via Codebook-Oblivious Quantization](https://arxiv.org/abs/2607.16973) [![arXiv 2026](https://img.shields.io/badge/arXiv%202026-red)](https://arxiv.org/abs/2607.16973) — TurboQuant for privacy-aware enterprise RAG
- <a id="paper-saq"></a>**SAQ**: [SAQ: Pushing the Limits of Vector Quantization through Code Adjustment and Dimension Segmentation](https://doi.org/10.1145/3769824) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769824) — Variable-bit PCA-segmented SQ
- <a id="paper-pq-ivfpq"></a>**PQ / IVFPQ**: [Product Quantization for Nearest Neighbor Search](https://doi.org/10.1109/tpami.2010.57) [![TPAMI 2011](https://img.shields.io/badge/TPAMI%202011-blue)](https://doi.org/10.1109/tpami.2010.57) — Vanilla PQ & IVF+PQ
- <a id="paper-opq"></a>**OPQ**: [Optimized product quantization](https://doi.org/10.1109/icdm50108.2020.00045) [![TPAMI 2013](https://img.shields.io/badge/TPAMI%202013-blue)](https://doi.org/10.1109/icdm50108.2020.00045) — Optimized rotation PQ
- <a id="paper-lopq"></a>**LOPQ**: [Locally optimized product quantization for approximate nearest neighbor search](https://doi.org/10.1109/cvpr.2014.298) [![CVPR 2014](https://img.shields.io/badge/CVPR%202014-blue)](https://doi.org/10.1109/cvpr.2014.298) — Locally optimized IVF-cell PQ
- <a id="paper-fastscan"></a>**FastScan**: [Cache locality is not enough: High-performance nearest neighbor search with product quantization fast scan](https://www.vldb.org/pvldb/vol9/p288-andre.pdf) [![PVLDB 2016](https://img.shields.io/badge/PVLDB%202016-blue)](https://www.vldb.org/pvldb/vol9/p288-andre.pdf) — SIMD in-register PQ ADC
- <a id="paper-deltapq"></a>**DeltaPQ**: [DeltaPQ: Lossless Product Quantization Code Compression for High Dimensional Similarity Search](https://doi.org/10.14778/3424573.3424580) [![PVLDB 2020](https://img.shields.io/badge/PVLDB%202020-blue)](https://doi.org/10.14778/3424573.3424580) — Lossless DeltaTree PQ code compression
- <a id="paper-scann"></a>**ScaNN**: [Accelerating Large-Scale Inference with Anisotropic Vector Quantization](https://proceedings.mlr.press/v119/guo20h.html) [![ICML 2020](https://img.shields.io/badge/ICML%202020-blue)](https://proceedings.mlr.press/v119/guo20h.html) — Anisotropic learned PQ
- <a id="paper-jpq"></a>**JPQ**: [Jointly optimizing query encoder and product quantization to improve retrieval performance](https://doi.org/10.1145/3459637.3482358) [![CIKM 2021](https://img.shields.io/badge/CIKM%202021-blue)](https://doi.org/10.1145/3459637.3482358) — Joint encoder + PQ ranking training
- <a id="paper-unq"></a>**UNQ**: [Unsupervised neural quantization for compressed-domain similarity search](https://doi.org/10.1109/iccv.2019.00313) [![ICCV 2019](https://img.shields.io/badge/ICCV%202019-blue)](https://doi.org/10.1109/iccv.2019.00313) — Universal neural quantization
- <a id="paper-lsq"></a>**LSQ**: [Lsq++: Lower running time and higher recall in multi-codebook quantization](https://doi.org/10.1007/978-3-030-01270-0_30) [![ECCV 2018](https://img.shields.io/badge/ECCV%202018-blue)](https://doi.org/10.1007/978-3-030-01270-0_30) — Least-squares additive encoding
- <a id="paper-aq"></a>**AQ**: [Additive quantization for extreme vector compression](https://doi.org/10.1109/cvpr.2014.124) [![CVPR 2014](https://img.shields.io/badge/CVPR%202014-blue)](https://doi.org/10.1109/cvpr.2014.124) — Additive quantization
- <a id="paper-tq"></a>**TQ**: [Tree quantization for large-scale similarity search and classification](https://doi.org/10.1109/cvpr.2015.7299052) [![CVPR 2015](https://img.shields.io/badge/CVPR%202015-blue)](https://doi.org/10.1109/cvpr.2015.7299052) — Tree quantization
- <a id="paper-imi"></a>**IMI**: [The inverted multi-index](https://doi.org/10.1109/tpami.2014.2361319) [![TPAMI 2014](https://img.shields.io/badge/TPAMI%202014-blue)](https://doi.org/10.1109/tpami.2014.2361319) — Inverted multi-index
- <a id="paper-ivf-hnsw"></a>**IVF-HNSW**: [Revisiting the inverted indices for billion-scale approximate nearest neighbors](https://doi.org/10.1007/978-3-030-01258-8_13) [![ECCV 2018](https://img.shields.io/badge/ECCV%202018-blue)](https://doi.org/10.1007/978-3-030-01258-8_13) — Graph-assisted coarse IVF
- <a id="paper-spann"></a>**SPANN**: [SPANN: Highly-efficient Billion-scale Approximate Nearest Neighborhood Search](https://proceedings.neurips.cc/paper/2021/hash/299dc35e747eb77177d9cea10a802da2-Abstract.html) [![NeurIPS 2021](https://img.shields.io/badge/NeurIPS%202021-blue)](https://proceedings.neurips.cc/paper/2021/hash/299dc35e747eb77177d9cea10a802da2-Abstract.html) — In-memory IVF + SSD posting lists
- <a id="paper-fusionanns"></a>**FusionANNS**: [Towards High-throughput and Low-latency Billion-scale Vector Search via CPU/GPU Collaborative Filtering and Re-ranking](https://www.usenix.org/conference/fast25/presentation/tian-bing) [![FAST 2025](https://img.shields.io/badge/FAST%202025-blue)](https://www.usenix.org/conference/fast25/presentation/tian-bing) — CPU/GPU/SSD collaborative IVF+PQ
- <a id="paper-slb"></a>**SLB**: [Exploiting lower bounds to accelerate approximate nearest neighbor search on high-dimensional data](https://doi.org/10.1016/j.ins.2018.07.005) [![Inf. Sci. 2018](https://img.shields.io/badge/Inf.%20Sci.%202018-blue)](https://doi.org/10.1016/j.ins.2018.07.005) — Statistical lower-bound pruning
- <a id="paper-symphonyqg"></a>**SymphonyQG**: [SymphonyQG: towards symphonious integration of quantization and graph for approximate nearest neighbor search](https://doi.org/10.1145/3709730) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3709730) — Graph + RaBitQ SIMD co-design
- <a id="paper-ivf-rabitq"></a>**IVF-RaBitQ**: [GPU-Native Approximate Nearest Neighbor Search with IVF-RaBitQ: Fast Index Build and Search](https://doi.org/10.14778/3836663.3836701) [![PVLDB 2026](https://img.shields.io/badge/PVLDB%202026-blue)](https://doi.org/10.14778/3836663.3836701) — GPU IVF + RaBitQ pipeline

</details>

<a id="rl-dist-ood-neural-sec-dist"></a>
<details open>
<summary><strong>Distance Computation, Hard/OOD, Learned Neural, Secure & Distributed Search (Sec. 3.3–3.7, Supp. S6–S8)</strong> (27 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-adsampling"></a>**ADSampling**: [High-Dimensional Approximate Nearest Neighbor Search: with Reliable and Efficient Distance Comparison Operations](https://doi.org/10.1145/3589282) [![SIGMOD 2023](https://img.shields.io/badge/SIGMOD%202023-blue)](https://doi.org/10.1145/3589282) — Randomized dimension-sampling pruning
- <a id="paper-dade"></a>**DADE**: [Efficient Data-aware Distance Comparison Operations for High-Dimensional Approximate Nearest Neighbor Search](https://doi.org/10.14778/3712221.3712244) [![PVLDB 2024](https://img.shields.io/badge/PVLDB%202024-blue)](https://doi.org/10.14778/3712221.3712244) — Data-aware lower-dim distance estimation
- <a id="paper-bsa"></a>**BSA**: [Effective and General Distance Computation for Approximate Nearest Neighbor Search](https://doi.org/10.1109/icde65448.2025.00087) [![ICDE 2025](https://img.shields.io/badge/ICDE%202025-blue)](https://doi.org/10.1109/icde65448.2025.00087) — Data-aware orthogonal projection pruning
- <a id="paper-tribase"></a>**Tribase**: [Tribase: A Vector Data Query Engine for Reliable and Lossless Pruning Compression using Triangle Inequalities](https://doi.org/10.1145/3709743) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3709743) — Multi-level triangle pruning
- <a id="paper-trim"></a>**TRIM**: [TRIM: Accelerating High-Dimensional Vector Similarity Search with Enhanced Triangle-Inequality-Based Pruning](https://doi.org/10.1145/3769838) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769838) — Optimized landmark relaxed triangle bounds
- <a id="paper-lid-qe-lrc"></a>**LID / QE / LRC**: [The role of local dimensionality measures in benchmarking nearest neighbor search](https://doi.org/10.1016/j.is.2021.101807) [![Inf. Syst. 2021](https://img.shields.io/badge/Inf.%20Syst.%202021-blue)](https://doi.org/10.1016/j.is.2021.101807) — Distribution-based query hardness
- <a id="paper-steiner-hardness"></a>**Steiner-Hardness**: [Steiner-Hardness: A Query Hardness Measure for Graph-Based ANN Indexes](https://doi.org/10.14778/3704965.3704974) [![PVLDB 2024](https://img.shields.io/badge/PVLDB%202024-blue)](https://doi.org/10.14778/3704965.3704974) — Graph-connectivity hardness
- <a id="paper-robustvamana"></a>**RobustVamana**: [OOD-DiskANN: Efficient and Scalable Graph ANNS for Out-of-Distribution Queries](https://arxiv.org/abs/2211.12850) [![arXiv 2022](https://img.shields.io/badge/arXiv%202022-red)](https://arxiv.org/abs/2211.12850) — OOD query-node graph indexing
- <a id="paper-roargraph"></a>**RoarGraph**: [RoarGraph: A Projected Bipartite Graph for Efficient Cross-Modal Approximate Nearest Neighbor Search](https://doi.org/10.14778/3681954.3681959) [![PVLDB 2024](https://img.shields.io/badge/PVLDB%202024-blue)](https://doi.org/10.14778/3681954.3681959) — Bipartite projection OOD graph
- <a id="paper-ngfix-escape-hardness"></a>**NGFix / Escape Hardness**: [Dynamically Detect and Fix Hardness for Efficient Approximate Nearest Neighbor Search](https://doi.org/10.1145/3769783) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769783) — Reachability hardness & graph repair
- <a id="paper-pfindex"></a>**PFIndex**: [Prior-Free Indexing for Cross-Modal Vector Search](https://doi.org/10.14778/3860016.3860025) [![PVLDB 2026](https://img.shields.io/badge/PVLDB%202026-blue)](https://doi.org/10.14778/3860016.3860025) — Prior-free online ID/OOD graph augmentation
- <a id="paper-sl2g"></a>**SL2G**: [Fast Item Ranking under Neural Network based Measures](https://doi.org/10.1145/3336191.3371830) [![WSDM 2020](https://img.shields.io/badge/WSDM%202020-blue)](https://doi.org/10.1145/3336191.3371830) — Decoupled L2 graph + learned neural traversal
- <a id="paper-begin"></a>**BEGIN**: [Fast Neural Ranking on Bipartite Graph Indices](https://doi.org/10.14778/3503585.3503589) [![PVLDB 2021](https://img.shields.io/badge/PVLDB%202021-blue)](https://doi.org/10.14778/3503585.3503589) — Bipartite graph for neural ranking
- <a id="paper-nann"></a>**NANN**: [Approximate Nearest Neighbor Search under Neural Similarity Metric for Large-Scale Recommendation](https://doi.org/10.1145/3511808.3557098) [![CIKM 2022](https://img.shields.io/badge/CIKM%202022-blue)](https://doi.org/10.1145/3511808.3557098) — Adversarial item graph for neural matching
- <a id="paper-guitar"></a>**GUITAR**: [GUITAR: Gradient Pruning toward Fast Neural Ranking](https://doi.org/10.1145/3626772.3657728) [![SIGIR 2024](https://img.shields.io/badge/SIGIR%202024-blue)](https://doi.org/10.1145/3626772.3657728) — Gradient & angle pruning for neural ranking
- <a id="paper-mol"></a>**MoL**: [Retrieval with Learned Similarities](https://doi.org/10.1145/3696410.3714822) [![WWW 2025](https://img.shields.io/badge/WWW%202025-blue)](https://doi.org/10.1145/3696410.3714822) — Mixture-of-Logits learned similarity decomposition
- <a id="paper-private-lsh"></a>**Private LSH**: [Private approximate nearest neighbor search with sublinear communication](https://doi.org/10.1109/sp46214.2022.9833702) [![IEEE S&P 2022](https://img.shields.io/badge/IEEE%20S%26P%202022-blue)](https://doi.org/10.1109/sp46214.2022.9833702) — Privacy-preserving LSH search
- <a id="paper-pacmann"></a>**PACMANN**: [Pacmann: Efficient Private Approximate Nearest Neighbor Search](https://doi.org/10.1109/trustcom66490.2025.00140) [![CRYPTO 2024](https://img.shields.io/badge/CRYPTO%202024-blue)](https://doi.org/10.1109/trustcom66490.2025.00140) — Client-assisted PIR/ORAM graph search
- <a id="paper-dce"></a>**DCE**: [Privacy-preserving approximate nearest neighbor search on high-dimensional data](https://doi.org/10.1109/icde65448.2025.00226) [![ICDE 2025](https://img.shields.io/badge/ICDE%202025-blue)](https://doi.org/10.1109/icde65448.2025.00226) — Exact O(d) distance comparison encryption
- <a id="paper-fedknn"></a>**FedKNN**: [FedKNN: Secure Federated k-Nearest Neighbor Search](https://doi.org/10.1145/3639266) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://doi.org/10.1145/3639266) — TEE-based federated k-NN
- <a id="paper-fedsq"></a>**FedSQ**: [FedSQ: A Secure System for Federated Vector Similarity Queries](https://doi.org/10.14778/3685800.3685895) [![PVLDB 2024](https://img.shields.io/badge/PVLDB%202024-blue)](https://doi.org/10.14778/3685800.3685895) — Cost-aware selective federated search
- <a id="paper-fedvse"></a>**FedVSE**: [FedVSE: A Privacy-Preserving and Efficient Vector Search Engine for Federated Databases](https://doi.org/10.14778/3750601.3750674) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3750601.3750674) — TEE-based federated k-NN & hybrid search
- <a id="paper-fedvs"></a>**FedVS**: [FedVS: Towards Federated Vector Similarity Search with Filters](https://doi.org/10.1145/3711896.3736958) [![KDD 2025](https://img.shields.io/badge/KDD%202025-blue)](https://doi.org/10.1145/3711896.3736958) — Filtered federated vector search
- <a id="paper-balanced-graph-sharding"></a>**Balanced Graph Sharding**: [Unleashing Graph Partitioning for Large-Scale Nearest Neighbor Search](https://doi.org/10.14778/3725688.3725696) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3725688.3725696) — Distributed partitioning & modular routing
- <a id="paper-cotra"></a>**CoTra**: [CoTra: Towards Efficient and Scalable Distributed Vector Search with RDMA](https://doi.org/10.1145/3786634) [![SIGMOD 2026](https://img.shields.io/badge/SIGMOD%202026-blue)](https://doi.org/10.1145/3786634) — Collaborative distributed traversal
- <a id="paper-harmony"></a>**HARMONY**: [HARMONY: A Scalable Distributed Vector Database for High-Throughput Approximate Nearest Neighbor Search](https://doi.org/10.1145/3749167) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3749167) — Scalable distributed vector database
- <a id="paper-dsann"></a>**DSANN**: [Approximate Nearest Neighbor Search of Large Scale Vectors on Distributed Storage](https://arxiv.org/abs/2510.17326) [![arXiv 2025](https://img.shields.io/badge/arXiv%202025-red)](https://arxiv.org/abs/2510.17326) — Distributed storage-aware ANNS

</details>

### Filtered Similarity Search

<a id="rl-filtered-universal"></a>
<details open>
<summary><strong>Universal Index Approaches (Sec. 4.1)</strong> (9 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-milvus"></a>**Milvus**: [Milvus: A Purpose-Built Vector Data Management System](https://doi.org/10.1145/3448016.3457550) [![SIGMOD 2021](https://img.shields.io/badge/SIGMOD%202021-blue)](https://doi.org/10.1145/3448016.3457550) — Hybrid vector database system
- <a id="paper-adbv"></a>**ADBV**: [AnalyticDB-V: A Hybrid Analytical Engine Towards Query Fusion for Structured and Unstructured Data](https://doi.org/10.14778/3415478.3415541) [![PVLDB 2020](https://img.shields.io/badge/PVLDB%202020-blue)](https://doi.org/10.14778/3415478.3415541) — AnalyticDB-V hybrid query processing
- <a id="paper-vbase"></a>**VBASE**: [VBASE: Unifying Online Vector Similarity Search and Relational Queries via Relaxed Monotonicity](https://www.usenix.org/conference/osdi23/presentation/zhang-qianxi) [![OSDI 2023](https://img.shields.io/badge/OSDI%202023-blue)](https://www.usenix.org/conference/osdi23/presentation/zhang-qianxi) — Relaxed-monotonicity unified execution
- <a id="paper-acorn"></a>**ACORN**: [ACORN: Performant and Predicate-Agnostic Search Over Vector Embeddings and Structured Data](https://doi.org/10.1145/3654923) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://doi.org/10.1145/3654923) — Predicate-agnostic 2-hop graph augmentation
- <a id="paper-nhq"></a>**NHQ**: [An Efficient and Robust Framework for Approximate Nearest Neighbor Search with Attribute Constraint](https://proceedings.neurips.cc/paper_files/paper/2023/file/32e41d6b0a51a63a9a90697da19d235d-Paper-Conference.pdf) [![NeurIPS 2023](https://img.shields.io/badge/NeurIPS%202023-blue)](https://proceedings.neurips.cc/paper_files/paper/2023/file/32e41d6b0a51a63a9a90697da19d235d-Paper-Conference.pdf) — Native hybrid composite-distance graph
- <a id="paper-navix"></a>**NaviX**: [NaviX: A Native Vector Index Design for Graph DBMSs With Robust Predicate-Agnostic Search Performance](https://doi.org/10.14778/3749646.3749704) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3749646.3749704) — Adaptive selectivity-aware GDBMS vector search
- <a id="paper-jag"></a>**JAG**: [JAG: Joint Attribute Graphs for Filtered Nearest Neighbor Search](https://openreview.net/forum?id=k0KmpgMZoa) [![VecDB@VLDB 2026](https://img.shields.io/badge/VecDB%40VLDB%202026-blue)](https://openreview.net/forum?id=k0KmpgMZoa) — Joint attribute-vector graph
- <a id="paper-unifilter"></a>**UniFilter**: [Beyond Vector Search: Querying With and Without Predicates](https://doi.org/10.1145/3769765) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769765) — Unified filtered & unfiltered PG
- <a id="paper-sieve"></a>**SIEVE**: [SIEVE: Effective Filtered Vector Search with Collection of Indexes](https://doi.org/10.14778/3749646.3749725) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3749646.3749725) — Workload-aware index collection

</details>

<a id="rl-filtered-dedicated"></a>
<details open>
<summary><strong>Dedicated Index Approaches: Categorical & Numerical Filters (Sec. 4.2)</strong> (15 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-filtered-diskann"></a>**Filtered-DiskANN**: [Filtered-DiskANN: Graph Algorithms for Approximate Nearest Neighbor Search with Filters](https://doi.org/10.1145/3543507.3583552) [![WWW 2023](https://img.shields.io/badge/WWW%202023-blue)](https://doi.org/10.1145/3543507.3583552) — FilteredVamana / StitchedVamana
- <a id="paper-ung"></a>**UNG**: [Navigating Labels and Vectors: A Unified Approach to Filtered Approximate Nearest Neighbor Search](https://doi.org/10.1145/3698822) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://doi.org/10.1145/3698822) — Unified navigating graph for categorical filters
- <a id="paper-eli"></a>**ELI**: [Elastic Index Selection for Label-Hybrid AKNN Search](https://doi.org/10.14778/3785297.3785304) [![PVLDB 2026](https://img.shields.io/badge/PVLDB%202026-blue)](https://doi.org/10.14778/3785297.3785304) — Index-agnostic categorical index selection
- <a id="paper-vecflow"></a>**VecFlow**: [VecFlow: A High-Performance Vector Data Management System for Filtered-Search on GPUs](https://doi.org/10.1145/3749189) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3749189) — GPU-accelerated filtered vector search
- <a id="paper-serf"></a>**SeRF**: [SeRF: Segment Graph for Range-Filtering Approximate Nearest Neighbor Search](https://doi.org/10.1145/3639324) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://doi.org/10.1145/3639324) — Segment graph for range filtering
- <a id="paper-irangegraph"></a>**iRangeGraph**: [iRangeGraph: Improvising Range-dedicated Graphs for Range-filtering Nearest Neighbor Search](https://doi.org/10.1145/3698814) [![SIGMOD 2024](https://img.shields.io/badge/SIGMOD%202024-blue)](https://doi.org/10.1145/3698814) — Dynamic range-filtering graph
- <a id="paper-digra"></a>**DIGRA**: [DIGRA: A Dynamic Graph Indexing for Approximate Nearest Neighbor Search with Range Filter](https://doi.org/10.1145/3725399) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3725399) — Dynamic range-filtering HNSW
- <a id="paper-wow"></a>**WoW**: [WoW: A Window-to-Window Incremental Index for Range-Filtering Approximate Nearest Neighbor Search](https://doi.org/10.1145/3769843) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769843) — Window-on-window range filtering
- <a id="paper-rangepq"></a>**RangePQ**: [Efficient Dynamic Indexing for Range Filtered Approximate Nearest Neighbor Search](https://doi.org/10.1145/3725401) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3725401) — Range-aware quantization
- <a id="paper-unify"></a>**UNIFY**: [UNIFY: Unified Index for Range Filtered Approximate Nearest Neighbors Search](https://doi.org/10.14778/3717755.3717770) [![PVLDB 2024](https://img.shields.io/badge/PVLDB%202024-blue)](https://doi.org/10.14778/3717755.3717770) — HSIG unified pre/post/hybrid range graph
- <a id="paper-superpostfiltering"></a>**SuperPostfiltering**: [Approximate Nearest Neighbor Search with Window Filters](https://proceedings.mlr.press/v235/engels24a.html) [![ICML 2024](https://img.shields.io/badge/ICML%202024-blue)](https://proceedings.mlr.press/v235/engels24a.html) — Post-filtering with selectivity-aware expansion
- <a id="paper-dynamic-range-filtering-anns"></a>**Dynamic Range-Filtering ANNS**: [Dynamic Range-Filtering Approximate Nearest Neighbor Search](https://doi.org/10.14778/3748191.3748193) [![PVLDB 2025](https://img.shields.io/badge/PVLDB%202025-blue)](https://doi.org/10.14778/3748191.3748193) — Dynamic range index maintenance
- <a id="paper-hi-png"></a>**Hi-PNG**: [Hi-PNG: Efficient Interval-Filtering ANNS via Hierarchical Interval Partition Navigating Graph](https://doi.org/10.1145/3711896.3736997) [![KDD 2025](https://img.shields.io/badge/KDD%202025-blue)](https://doi.org/10.1145/3711896.3736997) — Interval-predicate filtered search
- <a id="paper-tsann"></a>**TSANN**: [Timestamp Approximate Nearest Neighbor Search over High-Dimensional Vector Data](https://doi.org/10.1109/icde65448.2025.00228) [![ICDE 2025](https://img.shields.io/badge/ICDE%202025-blue)](https://doi.org/10.1109/icde65448.2025.00228) — Timestamp-predicate filtered search
- <a id="paper-mstg"></a>**MSTG**: [Generalized Range Filtering Approximate Nearest Neighbor Search: Containment and Overlap](https://doi.org/10.1145/3770855.3817986) [![KDD 2026](https://img.shields.io/badge/KDD%202026-blue)](https://doi.org/10.1145/3770855.3817986) — Unified range, interval & timestamp filtering

</details>

### Multi-Vector Similarity Search

<a id="rl-multi-dense"></a>
<details open>
<summary><strong>Multi-Dense Vector Search (Sec. 5.1)</strong> (9 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-deg"></a>**DEG**: [DEG: Efficient Hybrid Vector Search Using the Dynamic Edge Navigation Graph](https://doi.org/10.1145/3709679) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3709679) — One-to-one weighted aggregate graph
- <a id="paper-fcvi"></a>**FCVI**: [Filter-Centric Vector Indexing: Geometric Transformation for Efficient Filtered Vector Search](https://arxiv.org/abs/2506.15987) [![aiDM@SIGMOD 2025](https://img.shields.io/badge/aiDM%40SIGMOD%202025-blue)](https://arxiv.org/abs/2506.15987) — One-to-one fused single-space index
- <a id="paper-muvera"></a>**MUVERA**: [MUVERA: Multi-Vector Retrieval via Fixed Dimensional Encoding](https://doi.org/10.52202/079017-3204) [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS%202024-blue)](https://doi.org/10.52202/079017-3204) — One-to-many fixed-dimensional encoding
- <a id="paper-colbertv2"></a>**ColBERTv2**: [ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction](https://doi.org/10.18653/v1/2022.naacl-main.272) [![ACL 2022](https://img.shields.io/badge/ACL%202022-blue)](https://doi.org/10.18653/v1/2022.naacl-main.272) — One-to-many residual-compressed late interaction
- <a id="paper-plaid"></a>**PLAID**: [PLAID: An Efficient Engine for Late Interaction Retrieval](https://doi.org/10.1145/3511808.3557325) [![CIKM 2022](https://img.shields.io/badge/CIKM%202022-blue)](https://doi.org/10.1145/3511808.3557325) — One-to-many centroid-pruned late interaction
- <a id="paper-emvb"></a>**EMVB**: [Efficient Multi-vector Dense Retrieval with Bit Vectors](https://doi.org/10.1007/978-3-031-56060-6_1) [![SIGIR 2024](https://img.shields.io/badge/SIGIR%202024-blue)](https://doi.org/10.1007/978-3-031-56060-6_1) — Bit-vector & PQ accelerated MaxSim
- <a id="paper-igp"></a>**IGP**: [IGP: Efficient Multi-Vector Retrieval via Proximity Graph Index](https://doi.org/10.1145/3726302.3730004) [![SIGIR 2025](https://img.shields.io/badge/SIGIR%202025-blue)](https://doi.org/10.1145/3726302.3730004) — Inverted-graph late-interaction search
- <a id="paper-gem"></a>**GEM**: [GEM: A Native Graph-based Index for Multi-Vector Retrieval](https://doi.org/10.1145/3802065) [![SIGMOD 2026](https://img.shields.io/badge/SIGMOD%202026-blue)](https://doi.org/10.1145/3802065) — Graph-based multi-vector retrieval
- <a id="paper-radiussearch-radiussearchplus"></a>**RadiusSearch / RadiusSearch+**: [Breaking the Single-Reference-Vector Barrier in Approximate Nearest Neighbor Search](https://doi.org/10.1145/3774904.3792208) [![WWW 2026](https://img.shields.io/badge/WWW%202026-blue)](https://doi.org/10.1145/3774904.3792208) — One-modality multi-vector (all/any) search

</details>

<a id="rl-dense-sparse"></a>
<details open>
<summary><strong>Dense-Sparse Combined Search (Sec. 5.2)</strong> (3 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-onesparse"></a>**OneSparse**: [OneSparse: A Unified System for Multi-index Vector Search](https://doi.org/10.1145/3589335.3648338) [![WWW 2024](https://img.shields.io/badge/WWW%202024-blue)](https://doi.org/10.1145/3589335.3648338) — Joint dense-sparse candidate processing
- <a id="paper-adaptivesearch"></a>**AdaptiveSearch**: [Efficient and Effective Retrieval of Dense-Sparse Hybrid Vectors using Graph-based Approximate Nearest Neighbor Search](https://arxiv.org/abs/2410.20381) [![arXiv 2024](https://img.shields.io/badge/arXiv%202024-red)](https://arxiv.org/abs/2410.20381) — Adaptive hybrid dense-sparse traversal
- <a id="paper-allan-poe"></a>**Allan-Poe**: [All-in-one Graph-based Indexing for Hybrid Search on GPUs](https://arxiv.org/abs/2511.00855) [![arXiv 2025](https://img.shields.io/badge/arXiv%202025-red)](https://arxiv.org/abs/2511.00855) — Unified GPU graph for dense-sparse retrieval

</details>

### Similarity Join

<a id="rl-exact-join"></a>
<details open>
<summary><strong>Exact Similarity Join (Sec. 6.1)</strong> (7 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-r-tree-spatial-join"></a>**R-tree Spatial Join**: [Efficient Processing of Spatial Joins Using R-Trees](https://doi.org/10.1145/170036.170075) [![SIGMOD 1993](https://img.shields.io/badge/SIGMOD%201993-blue)](https://doi.org/10.1145/170036.170075) — Spatial tree index join
- <a id="paper-metric-space-join"></a>**Metric-Space Join**: [Metric space similarity joins](https://doi.org/10.1145/1366102.1366104) [![ACM TODS 2008](https://img.shields.io/badge/ACM%20TODS%202008-blue)](https://doi.org/10.1145/1366102.1366104) — Metric-space exact join
- <a id="paper-hdr-tree-hdr-forest"></a>**HDR-Tree / HDR-Forest**: [Efficient continuous kNN join over dynamic high-dimensional data](https://doi.org/10.21203/rs.3.rs-2572561/v2) [![WWW 2023](https://img.shields.io/badge/WWW%202023-blue)](https://doi.org/10.21203/rs.3.rs-2572561/v2) — Exact k-NN join
- <a id="paper-hdr-tree-batch-update"></a>**HDR-Tree Batch Update**: [A Cluster-Based Approach to kNN Join Over Batch-Dynamic High-Dimensional Data](https://doi.org/10.1007/978-981-96-0814-0_6) [![ADMA 2024](https://img.shields.io/badge/ADMA%202024-blue)](https://doi.org/10.1007/978-981-96-0814-0_6) — Cluster-based batch k-NN join
- <a id="paper-ego"></a>**EGO**: [Epsilon Grid Order: An Algorithm for the Similarity Join on Massive High-Dimensional Data](https://doi.org/10.1145/375663.375714) [![SIGMOD 2001](https://img.shields.io/badge/SIGMOD%202001-blue)](https://doi.org/10.1145/375663.375714) — Epsilon Grid Order filter-and-refine
- <a id="paper-super-ego"></a>**Super-EGO**: [Super-EGO: fast multi-dimensional similarity join](https://doi.org/10.1007/s00778-012-0305-7) [![VLDBJ 2013](https://img.shields.io/badge/VLDBJ%202013-blue)](https://doi.org/10.1007/s00778-012-0305-7) — Reordered & parallel EGO
- <a id="paper-fgf-hilbert"></a>**FGF-Hilbert**: [Cache-oblivious High-performance Similarity Join](https://doi.org/10.1145/3299869.3319859) [![SIGMOD 2019](https://img.shields.io/badge/SIGMOD%202019-blue)](https://doi.org/10.1145/3299869.3319859) — Hilbert-curve cache-aware EGO

</details>

<a id="rl-approx-join"></a>
<details open>
<summary><strong>Approximate Similarity Join (Sec. 6.2)</strong> (9 papers) · <a href="#overview-taxonomy">↑ Taxonomy</a></summary>

- <a id="paper-lsh-similarity-join"></a>**LSH Similarity Join**: [A Generic Method for Accelerating LSH-Based Similarity Join Processing](https://doi.org/10.1109/icde.2017.21) [![TKDE 2017](https://img.shields.io/badge/TKDE%202017-blue)](https://doi.org/10.1109/icde.2017.21) — Selection-based LSH join
- <a id="paper-c2net"></a>**C2Net**: [C2Net: A Network-Efficient Approach to Collision Counting LSH Similarity Join](https://doi.org/10.1109/tkde.2018.2836464) [![TKDE 2019](https://img.shields.io/badge/TKDE%202019-blue)](https://doi.org/10.1109/tkde.2018.2836464) — LSH-based approximate join
- <a id="paper-mrs-join"></a>**MRS-join**: [A Scalable Similarity Join Algorithm Based on MapReduce and LSH](https://doi.org/10.1007/s10766-022-00733-6) [![IJPP 2022](https://img.shields.io/badge/IJPP%202022-blue)](https://doi.org/10.1007/s10766-022-00733-6) — Multi-round LSH similarity join
- <a id="paper-aumuller-ceccarello"></a>**Aumüller & Ceccarello**: [Implementing Distributed Similarity Joins using Locality Sensitive Hashing](https://doi.org/10.5441/002/edbt.2022.07) [![EDBT 2022](https://img.shields.io/badge/EDBT%202022-blue)](https://doi.org/10.5441/002/edbt.2022.07) — High-dim approximate join
- <a id="paper-hsj"></a>**HSJ**: [Approximate Similarity Joins over Dense Vector Embeddings](https://doi.org/10.5753/sbbd.2023.232512) [![SBBD 2023](https://img.shields.io/badge/SBBD%202023-blue)](https://doi.org/10.5753/sbbd.2023.232512) — Adaptive k-ANN HNSW similarity join
- <a id="paper-xling"></a>**Xling**: [Xling: A Learned Filter Framework for Accelerating High-Dimensional Approximate Similarity Join](https://arxiv.org/abs/2402.13397) [![arXiv 2024](https://img.shields.io/badge/arXiv%202024-red)](https://arxiv.org/abs/2402.13397) — Learned metric-space query filter
- <a id="paper-simjoin"></a>**SimJoin**: [Fast Approximate Similarity Join in Vector Databases](https://doi.org/10.1145/3725403) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3725403) — Reuse-aware join window sliding & ordering
- <a id="paper-esplusmiplusadapt"></a>**ES+MI+Adapt**: [Work Sharing and Offloading for Efficient Approximate Threshold-based Vector Join](https://arxiv.org/abs/2603.16360) [![arXiv 2026](https://img.shields.io/badge/arXiv%202026-red)](https://arxiv.org/abs/2603.16360) — Soft work sharing & adaptive OOD traversal
- <a id="paper-diskjoin"></a>**DiskJoin**: [DiskJoin: Large-scale Vector Similarity Join with SSD](https://doi.org/10.1145/3769780) [![SIGMOD 2025](https://img.shields.io/badge/SIGMOD%202025-blue)](https://doi.org/10.1145/3769780) — Storage-aware SSD bucket join with Belady cache

</details>


---

<a id="benchmark--system-index"></a>
## 🎯 Benchmark & System Index

Vector query processing currently lacks a single universally adopted benchmark spanning all four query types. Representative evaluation suites and practical systems discussed in Section 8-(2)-(iii) include:

| Benchmark / System | Evaluation Level | Covered Workloads | Core Metrics & Focus |
| :--- | :--- | :--- | :--- |
| **ANN-Benchmarks** (Aumüller et al., 2020) | Algorithm-level | Single-vector $k$-ANN search | Recall–QPS curves across in-memory ANN algorithms |
| **Big ANN Competition** (Simhadri et al., 2025) | Algorithm-level (Billion-scale) | Filtered, sparse, OOD, and streaming ANNS | Recall, throughput, build time under realistic large-scale tracks |
| **Filtered / Hybrid ANNS Studies** (Li et al. 2025; Zhu et al. 2025; Iff et al. 2026) | Workload-specific | Filtered & hybrid vector search (incl. transformer embeddings) | Selectivity sensitivity, predicate types, pre/post/integrated trade-offs |
| **VectorDBBench** (Zilliz) | System-level | End-to-end ingestion, ANN search, and filtered search | Practical VDBMS throughput, latency, recall, and loading speed |
| **NVIDIA cuVS / cuVS Bench** | Hardware/Library-level | GPU-accelerated graph (CAGRA) & IVF-based indexes | Reproducible GPU/CPU recall, latency, throughput, and build time |
| **Storage-Aware Cost Analysis** (Ren et al., 2025) | Infrastructure-level | Disk-resident & large-scale ANNS | Joint throughput, SSD I/O, DRAM/SSD capacity, and infra cost models |

---

<a id="open-challenges--future-directions"></a>
## 🔮 Open Challenges & Future Directions

As detailed in Section 8 of the survey, three major research directions stand out:

1. **Toward Unified Query Processing Frameworks**
   - *Cross-Query Unification*: Moving from siloed indexes per workload to modular frameworks with shared index backbones and reusable traversal/pruning operators across unfiltered, filtered, multi-vector, and join queries.
   - *Vectors as Native DBMS Data Types*: Integrating vector predicates and similarity joins directly into relational query engines with unified declarative interfaces and cost-based optimizers.
2. **Bridging the Gap between Theoretical Guarantees and Practical Performance**
   - *Guaranteed-yet-Fast Index Design*: Relaxing exact theoretical graph constructions to retain provable navigability/approximation bounds without prohibitive build costs.
   - *Theory-Driven & Cost-Aware Evaluation*: Complementing dataset-dependent benchmarks with structure-aware analytical predictors and a unified multi-workload benchmark accounting for DRAM, SSD, CPU/GPU, network, and maintenance costs.
3. **New Query Types and Workloads from LLMs, RAG, and Agentic Systems**
   - *Multi-Query Optimization (MQO) for Agentic Workflows*: Exploiting overlap across correlated agent-generated subqueries by generalizing reuse-aware traversal and state sharing from similarity join.
   - *Reliability, Privacy, and Security*: Supporting uncertainty detection, abstention/fallback execution, access-pattern protection, and filter-aware federated secure search in interactive LLM workflows.

---

<a id="contributing"></a>
## 🤝 Contributing

We welcome pull requests for newly published papers, open-source vector database implementations, benchmark updates, and corrections!

1. Fork this repository and create a feature branch.
2. Add the paper under the appropriate query type and sub-category in [`README.md`](./README.md) using the format below.
3. Submit a pull request with a brief summary and verified publication link.

### Paper Formatting Guidelines

```markdown
- **MethodName**: Full Paper Title [![SIGMOD 2026](https://img.shields.io/badge/SIGMOD%202026-blue)](https://doi.org/...) — Brief 3–8 word summary
```

**Badge Colors**:
- `blue` — Peer-reviewed conference or journal papers (e.g., SIGMOD, PVLDB, ICDE, NeurIPS, ICLR, SIGIR, FAST, OSDI)
- `red` — arXiv preprints
- `brightgreen` — Supplemental PDF / Official artifacts
- `lightgrey` — Code repositories, libraries, or benchmarks

---

## 📄 License

Original materials in this repository (including the README taxonomy, reading list, and online supplemental material) are licensed under the [MIT License](./LICENSE).

---

<a id="contact"></a>
## 📧 Contact

For questions about the survey, paper suggestions, or collaboration inquiries, please open an issue or contact:

- **Jiadong Xie** — `jdxie@se.cuhk.edu.hk` (The Chinese University of Hong Kong)
- **Yingfan Liu** — `liuyingfan@xidian.edu.cn` (Xidian University)
- **Jeffrey Xu Yu** — `jeffreyxuyu@hkust-gz.edu.cn` (The Hong Kong University of Science and Technology (Guangzhou))

---

<a id="our-paper"></a>
<a id="citation"></a>
## 📖 Our Paper & 📑 Citation

**A Survey on Query Processing in Vector Databases**  
*Jiadong Xie, Yingfan Liu, and Jeffrey Xu Yu*  
*ACM Computing Surveys (CSUR), Under Revision (2026)*  
- **Survey Preprint**: [engrXiv (DOI: 10.31224/7009)](https://doi.org/10.31224/7009) · [PDF](https://xiejiadong.github.io/files/paper/vector_survey.pdf)
- **Online Supplemental Material**: [`supplement.pdf`](./supplement.pdf)
- **VLDB 2026 Tutorial & Slides**: [vdb-query-processing.github.io](https://vdb-query-processing.github.io/)

If you find this survey or reading list helpful in your research, please consider citing:

```bibtex
@article{vector2026survey,
  title   = {A Survey on Query Processing in Vector Databases},
  author  = {Xie, Jiadong and Liu, Yingfan and Yu, Jeffrey Xu},
  journal = {engrXiv},
  year    = {2026},
  doi     = {10.31224/7009},
  url     = {https://doi.org/10.31224/7009}
}
```

<!-- Interactive HTML taxonomy table with 181 verified Reading List anchors -->

