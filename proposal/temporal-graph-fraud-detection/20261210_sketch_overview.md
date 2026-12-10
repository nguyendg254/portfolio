---
type: proposal
source: "[[20261206_sketch_draft]]"
created: 2026-12-10
---

# Overview

## Temporal Graph Models for Early Detection of Network-Based and Individual-Based Fraud

Short overview of a research direction sketch, for a new reader.

## 1. Context

**Two fraud groups.** The sketch splits fraud into network-based (money laundering, gambling: many accounts act together over several hops) and individual-based (account takeover, scams: one account's behaviour changes) (personal inference).

**Why temporal graphs look promising.** A temporal graph keeps each transaction as a timed edge between accounts. A model such as TGN then reads both an account's own history and its recent neighbours (Rossi et al., 2020), which are the two signals the fraud groups differ on (personal inference).

- On 2.6M real payment events, the typed TGN variant HetMem-TGN reports PR-AUC 0.742 against 0.394 for XGBoost (Saldaña-Ulloa and De Ita Luna, 2026; preprint).
- On Alipay banned transactions, TGN has the highest AUC (84.01) of the four continuous-time models compared (Wang et al., 2021).

**The evidence is thin for each group and missing for both together.**

- **Labels and data:** the reviewed results use injected anomalies (the two finance graphs in BAG), or one untyped label on unreleased data (APAN, HetMem-TGN), so none is split by fraud type (Hua et al., 2026; Wang et al., 2021; Saldaña-Ulloa and De Ita Luna, 2026).
- **Both groups:** no reviewed paper tests one model on both fraud groups.
- **Newer models:** the link-prediction leaders TPNet and HyperEvent, and training-free heuristics, have no fraud-label results in the reviewed papers (Lu et al., 2024; Gao et al., 2025; Cornell et al., 2025).
- **Timing:** BAG, TGN, APAN and HetMem-TGN report no time-to-detection (Hua et al., 2026; Rossi et al., 2020; Wang et al., 2021; Saldaña-Ulloa and De Ita Luna, 2026).

**Early detection, and why big models may not fit.** APAN's authors give an Alipay example: if a fraudulent transaction is not banned at once, the fraudster may withdraw the money first (Wang et al., 2021). The cost evidence points the other way:

- **Memory:** TGN ran out of GPU memory on two of four TGB 2.0 heterogeneous sets (Gastinger et al., 2024), most models ran out of memory on DGraphFin (Feng et al., 2024), and Kim et al. (2024) removed TGN's memory module to run on DGraph.
- **Latency:** APAN's 8.7x speed-up over TGN leaves out its own propagation time (Wang et al., 2021), AnomalyLLM runs a 7B LLM per scored edge and reports no latency (Liu et al., 2024), and no reviewed paper reports end-to-end latency on a fraud graph.

So a bigger model may not be realistic for scoring every transaction in time (personal inference).

## 2. Research aim

Find which temporal graph models or add-ons lift detection on both fraud groups, how early in a fraud episode, and at what end-to-end latency cost (personal inference).

**Why TGN is the focus.** The evidence against snapshot models is positive but mixed, so snapshot models stay as a baseline:

- BAG names TGN among the three strongest continuous-time models, and reports that continuous-time models "consistently outperform" snapshot models on real anomaly labels (Wikipedia, Reddit, MOOC). On injected anomalies the two families average about the same (Hua et al., 2026).
- Feng et al. (2024) report continuous-time models (TGN, APAN, CAW, DyRep) as consistently top on link prediction, with lower accuracy for the snapshot models DySAT and EvolveGCN. On node classification they report no substantial gap between the two families.

**How TGN works** (Rossi et al., 2020):

```text
New event: account i pays account j at time t (amount, channel)
                          |
        +-----------------+------------------+
        v                                    v
[1] MEMORY (own history)          [2] ATTENTION (neighbourhood)
    one vector per account            over each account's most recent
    s_i, s_j, as stored               neighbours: their memory,
    just before t                     edge features, time gap
        |                                    |
        +-----------------+------------------+
                          v
              embeddings z_i(t), z_j(t)
                          v
        [3] DECODER (MLP) -> score for this event
                          v
[4] UPDATE after scoring: message (s_i, s_j, time gap, edge
    features) -> GRU -> new s_i and s_j
```

Memory is a compressed history of the account; attention over recent neighbours corrects memory that has gone stale. Each update also takes the other account's memory, so the two parts are not fully separate (Rossi et al., 2020; the last point is personal inference).

## 3. Research questions

- **RQ1 (what works per group).** Which model family detects each fraud group best (memory, neighbour attention, walks, pair structure or snapshot), against non-graph and heuristic baselines?
- **RQ2 (what lifts both).** Which add-ons to TGN raise detection on both groups, and does one shared encoder with a head per fraud type match separate models?
- **RQ3 (how early, at what cost).** How early in an episode is fraud caught, and at what latency once graph updates are counted? Can lighter models match heavier ones?

**Hypothesis (personal inference).** Individual-based fraud depends mainly on memory, network-based fraud mainly on multi-hop attention or walks, and scams are mixed (victim side individual, mule side network).

## 4. Baseline models

| Group | Models | Why included |
|---|---|---|
| Non-graph | GBDT on hand-made features; GRU per account | Practical bar: XGBoost beats plain TGN on payment fraud, PR-AUC 0.394 vs 0.042 (Saldaña-Ulloa and De Ita Luna, 2026) |
| Training-free | EdgeBank; recency and popularity heuristics | The heuristics beat TGN on TGB wiki, coin and flight link prediction (Cornell et al., 2025) |
| Snapshot | EvolveGCN or DySAT | Same events, labels and splits; snapshot size tuned per dataset, as BAG advises (Hua et al., 2026) |
| Continuous-time | TGN (main), JODIE (memory only), TGAT (attention only), APAN (mailbox), CAWN (walks) | JODIE and TGAT are special cases of TGN (Rossi et al., 2020), so each isolates one part |
| Pair structure | TPNet, HyperEvent | TPNet is first on three TGB link sets (TGB leaderboard, read 2026-12-08) |
| Typed | Edge-type TGN, HetMem-TGN | Closest prior work; HetMem-TGN code is withheld, so it must be rebuilt (Saldaña-Ulloa and De Ita Luna, 2026) |

## 5. Candidate improvements

No lever below was tested inside TGN on fraud data. The grouping and the fraud group each may help are personal inference. Levers that use an LLM say so; the others use none.

| Group | Lever | Why it may help (evidence) |
|---|---|---|
| **A. Structure across accounts** (mainly network-based) | Node and edge types | Edge types lift TGN by 0.100 and 0.080 MRR on two TGB 2.0 sets (Gastinger et al., 2024). In HetMem-TGN, shared and per-type memory tie (PR-AUC 0.711 vs 0.710); typing mainly shrinks the state (Saldaña-Ulloa and De Ita Luna, 2026) |
| | Walk and pair features fed to TGN | TPNet AP on MOOC falls from 96.39 to 83.21 without its walk features (Lu et al., 2024) |
| | Role-aware aggregation | RPATGN beats its baselines by about 0.7 to 2.9 AUC on four link-prediction sets; poster only, no TGN baseline (Liu et al., 2026) |
| **B. Account history and content** (mainly individual-based) | Sequence or foundation-model embeddings (a small Llama-style model trained on transaction sequences, not text) | NVIDIA blueprint on TabFormer: AP 0.1238 to 0.1755 when the embeddings are added (NVIDIA, n.d.; vendor blog) |
| | Offline LLM text features (LLM run once offline, not at scoring) | MS-FFSD adds LLM-written user and merchant descriptions; no results read (AI4Risk MS-FFSD README) |
| **C. Labels and scarce supervision** (both) | Past labels as input; unlabelled events kept in the graph | GTAN (static) on FFSD: AUC 0.7616 vs 0.6795 for PC-GNN, trained with 1,645,121 unlabelled nodes (Xiang et al., 2023) |
| | Pretrain, then a light head | GPCF trains only prompts and a 2-layer MLP on 100 labels and is best on all 12 AUC and F1 cells; static graphs (Cheng et al., 2025) |
| | Few-shot head for new fraud types | CGNN on T-Finance with 1 label: macro-F1 86.36 vs 80.10 for ConsisGAD (Li et al., 2025) |
| **D. Shared design and cost** (both) | Shared encoder, one head per fraud type (no LLM needed) | Q-Anchor tunes 6 soft-prompt tokens per scenario on a frozen small-LLM encoder, without a graph (Yuan et al., 2026) |
| | Asynchronous mailbox | APAN scores from a local mailbox read: Alipay AUC 83.37 vs 84.01 for TGN (Wang et al., 2021) |
| | LLM in training only (a frozen LLM weights hard negatives in the loss) | MH-LGC inference takes 0.39 s per batch vs 0.32 s for TGAT, with no LLM calls at scoring (Ou et al., 2026) |

## 6. Data and evaluation

- **Network-based datasets:** IBM AML, SAML-D, Elliptic2, TransXion, Ethereum gambling labels.
- **Individual-based datasets:** IEEE-CIS, PaySim, MoMTSim, RBA login data, Ethereum phishing and scam labels (IEEE DataPort, XBlock).
- **Shared model (RQ2):** no public dataset found has both fraud groups on one graph, so one encoder is trained across datasets and results are reported per dataset (personal inference).
- **Metrics (personal inference):** AUPRC and Rec@K per fraud type; recall within the first k transactions of a fraud episode and time to first alert; latency per event, counting graph updates.

## References

- Cheng, Z., et al. (2025). Neighbor-enhanced Graph Pre-training and Prompt Learning Framework for Fraud Detection. CIKM 2025. https://doi.org/10.1145/3746252.3761588
- Cornell, F., et al. (2025). On the Power of Heuristics in Temporal Graphs. PMLR 296. https://proceedings.mlr.press/v296/cornell25a.html
- Feng, Z., et al. (2024). A Comprehensive Survey of Dynamic Graph Neural Networks. arXiv. https://arxiv.org/abs/2405.00476
- Gao, J., Wu, J., and Ding, J. (2025). HyperEvent. arXiv. https://arxiv.org/abs/2507.11836
- Gastinger, J., et al. (2024). TGB 2.0. NeurIPS 2024 Datasets and Benchmarks. https://arxiv.org/abs/2406.09639
- Hua, F., et al. (2026). BAG: Benchmarking Anomaly Detection on Dynamic Graphs. AAAI-26. https://ojs.aaai.org/index.php/AAAI/article/view/38510
- Kim, Y., et al. (2024). Temporal Graph Networks for Graph Anomaly Detection in Financial Networks. arXiv. https://arxiv.org/abs/2404.00060
- Li, P., et al. (2025). Context-aware Graph Neural Network for Graph-based Fraud Detection with Extremely Limited Labels (CGNN). AAAI-25. Link unconfirmed (unconfirmed provenance).
- Liu, S., et al. (2024). AnomalyLLM. arXiv. https://arxiv.org/abs/2405.07626
- Liu, X., et al. (2026). RPATGN. AAAI-26 (poster read, paper not ingested). https://ojs.aaai.org/index.php/AAAI/article/view/41240
- Lu, X., et al. (2024). Improving Temporal Link Prediction via Temporal Walk Matrix Projection (TPNet). NeurIPS 2024. https://proceedings.neurips.cc/paper_files/paper/2024/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf
- NVIDIA (n.d.). Build Your Own Transaction Foundation Model for Financial Intelligence. https://developer.nvidia.com/blog/build-your-own-transaction-foundation-model-for-financial-intelligence/
- AI4Risk MS-FFSD README. https://github.com/AI4Risk/MS-FFSD
- Ou, R., et al. (2026). Targeting Borderline Fraudsters (MH-LGC). AAAI-26. https://ojs.aaai.org/index.php/AAAI/article/view/38588
- Rossi, E., et al. (2020). Temporal Graph Networks for Deep Learning on Dynamic Graphs. arXiv. https://arxiv.org/abs/2006.10637
- Saldaña-Ulloa, D., and De Ita Luna, G. (2026). Heterogeneous-Memory Temporal Graph Network for Event-Based Payment Fraud Detection. SSRN preprint. https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6908636
- TGB link property prediction leaderboard, read 2026-12-08. https://tgb.complexdatalab.com/docs/leader_linkprop/
- Wang, X., et al. (2021). APAN. SIGMOD 2021. https://doi.org/10.1145/3448016.3457564
- Xiang, S., et al. (2023). Semi-Supervised Credit Card Fraud Detection via Attribute-Driven Graph Representation. AAAI-23. https://doi.org/10.1609/aaai.v37i12.26702
- Yuan, J., et al. (2026). Query as Anchor. KDD 2026. https://doi.org/10.1145/3770855.3818464
