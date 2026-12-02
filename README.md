# Raquel (Kely) Norel, PhD
### Principal Applied Scientist | AI/ML Research | NLP & LLM Systems | Healthcare AI

I build intelligent AI systems that reason over data, validate their decisions 
statistically, and operate reliably at scale. 15+ years at IBM Research, now 
applying that expertise to new challenges.

---

## Projects

### AI/ML Systems

| Project | Description | Stack |
|---|---|---|
| [legal-rlhf](https://github.com/KelyNorel/legal-rlhf) | End-to-end RLHF pipeline for legal document relevance: reward model (98.7% accuracy) + GRPO policy (64.5% selection acc) + LLM-as-a-Judge validation | PyTorch, HuggingFace, TRL, Claude API |
| [oncology-rwe-agent](https://github.com/KelyNorel/oncology-rwe-agent) | Agentic RWE pipeline for oncology: LangGraph, tool use, clinical reasoning | LangGraph, Claude API |
| [esm-variant-agent](https://github.com/KelyNorel/esm-variant-agent) | Zero-shot protein variant effect prediction: ESM2 embeddings + log-likelihood ratio scoring (Spearman ρ=0.364 on ProteinGym), LangGraph agent with UniProt annotation and real-time clinical evidence search (ClinVar, PubMed) | PyTorch, HuggingFace, LangGraph, Claude API, Streamlit |
| [tp53-captum-esm2](https://github.com/KelyNorel/tp53-captum-esm2) | Linear probe on frozen ESM2 embeddings predicts TP53 variant pathogenicity (ClinVar, AUC 0.806); Captum's attribution locked onto a never-mutated residue in 99.7% of variants until the artifact was diagnosed and independently confirmed with SHAP | PyTorch, HuggingFace, Captum, SHAP, scikit-learn, Streamlit |
| [gnn-molecular-solubility](https://github.com/KelyNorel/gnn-molecular-solubility) | Graph Convolutional Network for molecular solubility prediction (ESOL/Delaney, 1,128 molecules): RDKit featurization, from-scratch numpy GCN (backprop derived and gradient-checked by hand) plus a PyTorch Geometric production version, benchmarked honestly against classical ML (Random Forest test R²=0.851 vs. GNN R²=0.785) | PyTorch, PyTorch Geometric, RDKit, scikit-learn, NumPy |

### Causal Data Science

| Project | Description | Stack |
|---|---|---|
| [data-confessions](https://github.com/KelyNorel/data-confessions) | Multi-agent causal analysis system: 5 LangGraph agents investigate whether rain reduces crime in Chicago using 1.4M records. Finds temperature is the real driver; rain effect only visible after controlling for confounders. Inspired by *The Book of Why* and *Everybody Lies* | LangGraph, Claude API, statsmodels, Streamlit |

### Women's Health / Time-Series

| Project | Description | Stack |
|---|---|---|
| [cycle-signal](https://github.com/KelyNorel/cycle-signal) | End-to-end time-series analysis of menstrual cycle dynamics: ovulation timing prediction across 1,665 cycles from 159 subjects (MAE=1.79 days); data leakage detection; linear model outperforms Random Forest and XGBoost | pandas, scikit-learn, matplotlib |

### Oncology / Real-World Evidence

| Project | Description | Stack |
|---|---|---|
| [cfdna-methylation-atlas](https://github.com/KelyNorel/cfdna-methylation-atlas) | Reproduced a published cfDNA methylation deconvolution method (Moss et al. 2018) from public GEO/TCGA data; traced a systematic tissue-of-origin misclassification to a single undersampled reference cell type (n=2), confirmed across 4 independent methods: real cancer patients, CpG hyperparameter sweep, synthetic TCGA admixture cohort, and bootstrap confidence intervals | Python, pandas, scipy (NNLS), GEOparse, GDC API |
| [tcga-luad-rwe](https://github.com/KelyNorel/tcga-luad-rwe) | Multi-modal survival analysis of lung adenocarcinoma: KM, Cox PH, KRAS subtypes, RNA-seq integration | lifelines, scikit-learn, pandas |
| [metabric-survival](https://github.com/KelyNorel/metabric-survival) | Breast cancer survival analysis: NPI validation, competing risks, causal inference | lifelines, scikit-survival |

### Speech Processing / Audio ML

| Project | Description | Stack |
|---|---|---|
| [fluency-from-alignment](https://github.com/KelyNorel/fluency-from-alignment) | Predicted spoken fluency from pause structure: forced alignment + energy-based VAD on 2,500 utterances. Found forced alignment fails systematically on disfluent speech (the population that matters most); switched to VAD-based pause detection. Speech rate alone captures 98% of the full 9-feature model's signal (test ρ=0.621 vs 0.630) | Qwen3-ForcedAligner, HuggingFace Transformers, PyTorch, scikit-learn, SHAP |

### Behavioral Data Science / A/B Testing

| Project | Description | Stack |
|---|---|---|
| [beats-and-focus](https://github.com/KelyNorel/beats-and-focus) | Does high-BPM music drive focus? A/B test on 2,016 Spotify tracks: sequential design, pilot study, frequentist + Bayesian analysis. The data agreed with the hypothesis, until SHAP revealed instrumentalness, not tempo, drives the effect. | scipy, scikit-learn, SHAP |
| [clinical-trial-nudges](https://github.com/KelyNorel/clinical-trial-nudges) | Do behavioral nudges increase trial enrollment? A/B test on 18,644 ClinicalTrials.gov trials: nudges show 2x enrollment advantage, until SHAP reveals it's largely mediated by trial design confounders. | scipy, statsmodels, scikit-learn, SHAP |

### Payment Integrity / Fraud Detection

| Project | Description | Stack |
|---|---|---|
| [partd-fraud-detection](https://github.com/KelyNorel/partd-fraud-detection) | Audit prioritization for 1.4M Medicare Part D prescribers, using OIG exclusions (LEIE) as leakage-safe labels and an out-of-time test (2024 prescribing, 2025-2026 exclusions). Auditing the top 1% finds 17x more future exclusions than random (95% CI 13.7-22.1x), versus 4x for unsupervised anomaly detection; peer comparison within specialty and SHAP explanations for every flag | LightGBM, scikit-learn (Isolation Forest), SHAP, DuckDB, pandas, pytest |

### Healthcare Data & SQL

| Project | Description | Stack |
|---|---|---|
| [provider-quality-sql](https://github.com/KelyNorel/provider-quality-sql) | SQL-first analysis of 5,400+ U.S. hospitals using real CMS data: weighted composite mortality scoring across 5 conditions (heart attack, stroke, pneumonia, heart failure, COPD), state and ownership type rankings, volume-quality relationship, and a provider recommendation engine returning top-5 hospitals by state and condition. VA hospitals outperform all ownership types nationally; Mississippi worst-performing state; NYU Langone #1 overall. Includes a published interactive Hex dashboard with live state/condition filtering.  | DuckDB, Python, pandas, matplotlib, Hex |

### Real-World Data / EMR

| Project | Description | Stack |
|---|---|---|
| [emr-cohort-phenotyping](https://github.com/KelyNorel/emr-cohort-phenotyping) | How much does a cohort depend on its definition? Type 2 diabetes in MIMIC-IV under three definitions (codes only 34, codes + evidence 27, evidence without a code 5), every disagreement read by hand; a feasibility funnel with CKD-EPI 2021 eGFR (40 → 10 patients); LLM normalization of drug strings and ICD-10 descriptions scored against RxNav ATC and AHRQ CCSR (80.9% vs 38.7% for TF-IDF on diagnosis groups, on par with keywords on drug names) | DuckDB SQL, pandas, RxNav API, Claude API, scikit-learn, pytest |
| [fhir-retrieval-system](https://github.com/KelyNorel/fhir-retrieval-system) | Clinical question answering over MIMIC-IV EHR records in FHIR format (928K resources, 100 patients), benchmarked on FHIR-AgentBench's 2,931 questions: patient-filtered retrieval reaches recall 0.821, matching the agentic paper SOTA (0.810) with no LLM in the retrieval loop; BM25, vector, hybrid and router strategies compared | SQLite, FHIR, BM25, ChromaDB, OpenAI embeddings, Streamlit |

### Healthcare AI

| Project | Description | Stack |
|---|---|---|
| [llm-narrative-pain](https://github.com/KelyNorel/llm-narrative-pain) | Analysis code for *LLM-derived narrative metrics in chronic pain* (npj Digital Medicine, 2026). Whisper transcription + Llama-3-405B scoring of patient interviews on 9 clinical constructs (131 subjects: chronic low back pain, depression, healthy controls), validated against clinical questionnaires. All metrics remain FDR-significant after age and sex adjustment; test-retest reliability across 100 LLM runs; robustness to transcription error (WER) | Llama-3 (watsonx), Whisper, litellm, scikit-learn, pingouin, jiwer |
| [health-insights-agent](https://github.com/KelyNorel/health-insights-agent) | Who should explain a patient's labs: a small local model, an API model, or code? FHIR lab agent with memory, evaluated on 300 questions over 100 MIMIC-IV patients with programmatic checks and a validated LLM judge. Qwen2.5-0.5B called out-of-range values "within range" in 21% of answers; DPO and SFT (LoRA) changed style, not facts; code-written facts reached judge accuracy 4.75/5 with zero range errors, on par with Claude, while adding a small model's explanation lowered it. Served with FastAPI, Streamlit, Docker and CI | PyTorch, TRL (DPO, SFT), PEFT, FHIR, Claude API, FastAPI, Streamlit, Docker, pytest |
| [clinical-summary-metrics](https://github.com/KelyNorel/clinical-summary-metrics) | When do summary metrics mislead? BLEU, ROUGE, BERTScore and LLM-as-a-Judge stress-tested on clinical notes (MTS-Dialog) with controlled edits and 400 human-scored model summaries. Given a harmful edit (flipped negation, wrong dose, swapped side, invented finding) and a harmless rewrite of the same note, ROUGE-L preferred the wrong note 82% of the time, BERTScore 67%, an LLM judge 3%; on real summaries no metric reliably flagged hallucinations (AUROC 0.66 at best) | sacrebleu, rouge-score, BERTScore, Claude API, pandas, pytest |
| [ncci-policy-assistant](https://github.com/KelyNorel/ncci-policy-assistant) | RAG-powered Medicare NCCI policy assistant: 85% accuracy, zero hallucinations, CPT conflict detection | ChromaDB, Claude API, Streamlit |

---

## Expertise
```
Large Language Models • Agentic AI • LLM-as-a-Judge • Reinforcement Learning • Reward Modeling • GRPO
Summarization Evaluation (BLEU, ROUGE, BERTScore) • Clinical NLP • Semantic Search • RAG
Preference Optimization (DPO) • SFT / LoRA • LLM Evaluation Pipelines • FHIR • FastAPI • Docker • CI (GitHub Actions)
NLP • Transformer Models • Deep Learning • Machine Learning • Explainable AI (SHAP, Captum) • Synthetic Data Generation
Real-World Evidence • Clinical AI • Digital Biomarkers • Survival Analysis
EMR Phenotyping • Cohort Definition • Feasibility Analysis • ICD-9/10, ATC, CCSR Vocabularies
cfDNA / Liquid Biopsy • DNA Methylation • Reference-Atlas Deconvolution (NNLS) • Bootstrap / Uncertainty Quantification
Python • PyTorch • HuggingFace • scikit-learn • Pandas • SQL • DuckDB • Interactive Dashboards (Hex)
Experimental Design • Statistical Modeling • Benchmarking & Evaluation • Cross-Functional Collaboration
Causal Inference • Confounder Analysis • Multi-Agent Systems • LangGraph
Fraud & Anomaly Detection • Imbalanced Classification • Medicare Part D Prescribing Data
Protein Language Models • Variant Effect Prediction • Computational Biology
Graph Neural Networks • Cheminformatics (RDKit)

```
---

## Research Impact
- 80+ peer-reviewed publications, h-index 37, 7,300+ citations
- 14 U.S. patents
- IEEE ICDH Best Paper Award (2023)
- IBM Outstanding Research Accomplishment Award (2021)

---

## Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-raquel--norel-blue)](https://www.linkedin.com/in/raquel-norel)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Raquel%20Norel-green)](https://scholar.google.com/citations?user=_7vMqI4AAAAJ&hl=en)
