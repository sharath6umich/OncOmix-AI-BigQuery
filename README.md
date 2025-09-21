>## **Problem Statement**

**Translational oncology** research aims to bridge the gap between molecular data and actionable clinical insights. The central challenge is to connect a patient’s **unique molecular profile** spanning genomics, transcriptomics, proteomics, copy number variation, methylation, and treatment history with the **vast body of biomedical literature** in order to predict treatment outcomes and identify new therapeutic strategies.

The root of the problem lies in data fragmentation. **Clinical and molecular datasets are highly structured** (e.g., RNA expression levels, mutation status, copy number changes), while scientific knowledge remains locked in **unstructured text from millions of PubMed abstracts** and full text articles describing mechanisms, drug trials, biomarkers, and case studies. Extracting and aligning relevant insights from this unstructured body of literature to structured patient data at scale remains an open challenge.

This problem is further compounded by the **dynamic nature of biomedical research**. New findings emerge daily, reshaping our understanding of biomarker relevance and therapeutic opportunities. What was considered emerging evidence last year may now be standard of care guidance, and what is considered established today may be challenged tomorrow. Without a scalable way to continuously contextualize molecular profiles against the evolving research landscape, clinicians and researchers risk working with static, incomplete, or outdated perspectives.

A major **barrier to AI adoption** in medicine is due to its black box nature. Clinicians are reluctant to trust models that generate recommendations without **transparent grounding in verifiable data or literature**. 

This hackathon challenges us to solve these intertwined problems: **making sense of messy, mixed format data to unlock insights through intelligent search and literature backed summarization**. The goal is to generate fast, actionable insights and hyper personalized AI recommendations, each grounded in both structured molecular data and verifiable evidence, thereby enabling **proved patient outcomes and accelerated research discovery.**

>## **Impact Statement**

**OncOmix AI** directly addresses this challenge by implementing a retrieval augmented generation (RAG) framework that creates a scalable, automated pipeline within **Google BigQuery**. The system unifies multimodal structured data (clinical, RNA, mutation, CNV, protein, methylation, and treatment from **The Cancer Genome Atlas [TCGA]**) with unstructured biomedical literature from **PubMed (maintained by the U.S. National Library of Medicine)**. By leveraging BigQuery’s native vector search, BigFrames data integration, and Gemini based generative AI, the pipeline achieves three core capabilities:

1. Unification of patient data into a comprehensive multimodal profile.

2. Transformation of this profile into semantic queries to retrieve the most relevant literature.

3. Evidence grounded summarization and scoring that distinguish established biomarkers from underexplored ones.

The pipeline begins by ingesting and cleaning thousands of PubMed breast cancer abstracts and aligning them with structured data for a 500 patient TCGA cohort. This fusion creates a rich, **queryable multimodal dataset using Bigframes**. Using **TextEmbeddingGenerator,** abstracts are converted into dense vector embeddings stored in BigQuery. From each patient’s molecular profile, dynamic queries are generated (e.g., “breast cancer, ER positive, HER2 negative, PIK3CA mutation”) and compared against the embedding table using **vector similarity search**. This ensures that the literature retrieved is not just keyword based, but semantically aligned to the molecular profile.

The retrieved literature is then evaluated through two complementary scoring systems:

**Similarity Percentage for Clinical Relevance:** For patient level AI assistance, retrieved abstracts are assigned similarity percentages. Articles with ≥75% similarity are deemed strongly relevant, while those between 60–74% are moderately relevant. This transparent scoring provides clinicians with a confidence scale for the supporting evidence.

**Literature Validation Score (LVS):** A metric that combines cohort biomarker signals (frequency, impact across patients) with literature footprint metrics (number and relevance of PubMed IDs retrieved). This allows researchers to rank biomarkers by both statistical and evidence based importance.

A key advantage of implementing this **RAG pipeline within BigQuery and BigFrame**s is scalability and trustworthiness. The ability to query millions of abstracts and structured patient records through familiar SQL like syntax lowers the barrier for adoption among researchers. Data cleaning, joins, and pivot operations that would otherwise require complex custom scripts are executed efficiently at scale. Moreover, automation reduces human error and ensures reproducibility, which are essential for both clinical and research applications.

The final stage uses **GeminiTextGenerator** within BigFrames to build detailed prompts that include both structured profiles and retrieved abstracts. The outputs are concise, **expert level summaries** highlighting key molecular signals, mechanistic rationale, and therapeutic implications, each grounded in verifiable references. At the cohort level, Gemini generates aggregated **insights and visualizations** that help researchers identify trends across demographics, such as age and gender distributions of mutations.

**The impact spans multiple dimensions:**

- Clinicians gain AI assistance that is transparent, verifiable, and tailored to patient specific molecular profiles.

- Researchers gain a systematic way to validate known biomarkers and uncover promising new signals supported by literature.

- Tumor boards receive evidence backed summaries that can inform discussions and help standardize decision making.

- Pharma and biotech teams can use the Literature Validation Score to prioritize targets for drug development pipelines.

- Educators and trainees gain transparent, literature cited AI summaries that serve as both teaching tools and decision support.


We successfully integrated all three of the hackathon's proposed approaches:

**Approach 1:** The AI Architect 🧠 — Used bigframes.ml.llm.GeminiTextGenerator to generate sophisticated, patient specific clinical summaries grounded in both multi omics data and relevant literature. Additionally, we generated cohort insights and visualizations for research use.

**Approach 2:** The Semantic Detective 🕵️‍♀️ — Implemented a robust literature retrieval system using TextEmbeddingGenerator ML.GENERATE_EMBEDDING and VECTOR_SEARCH to semantically link patient molecular profiles to PubMed abstracts.

**Approach 3:** The Multimodal Pioneer 🖼️ — Fused a complex, multimodal dataset of structured TCGA omics data (clinical, RNA, mutation, CNV, protein) with unstructured text data from PubMed, all managed within BigQuery and BigFrames Multimodal Dataframe.

Together, these three approaches demonstrate how multimodal integration, semantic retrieval, and AI summarization can be combined into a practical RAG powered workflow. The result is a pipeline that supports both **personalized patient care assistance and exploratory biomarker discovery**

>## **Workflow Overview - Dual Pipeline Application**

**1. Personalized Cancer Care AI Assistance**

**Multimodal Data Fusion:** Patient-level TCGA profiles are integrated with PubMed breast cancer abstracts using BigFrames, creating a single, unified dataset.

**Patient-Specific Literature Retrieval:** Clinical and multi-omic attributes (e.g., ER-positive, HER2-negative, PIK3CA mutation) are dynamically translated into queries. Through vector embeddings (TextEmbeddingGenerator + BigQuery vector search), the most relevant literature for each patient is retrieved.

**AI Summarization with Relevance Scoring:** Gemini models generate concise, expert-level narratives that highlight key molecular signals, mechanistic rationale, and potential therapeutic implications. Each summary is grounded in retrieved PubMed abstracts, and accompanied by a similarity percentage score that reflects the strength of evidence linkage:

≥ 75% → Strong relevance

60–74% → Moderate relevance
This allows clinicians and researchers to gauge confidence in the retrieved literature at a glance.

**Clinical Use Case Example:** For a 57 year old female patient with high ESR1 expression, Luminal B subtype, and a TP53 mutation, the AI summary highlights potential endocrine therapy sensitivity, HER2 targeted therapy considerations, and possible therapy resistance risks. Literature references are cited with similarity scores, giving tumor boards a clear, evidence backed basis for discussion.

**2. Research — Biomarker Validation & Discovery**

**Cohort Level Data Integration:** For 500 TCGA breast cancer patients, molecular and clinical data are aligned with PubMed abstracts. This creates a population scale dataset that enables the identification of biomarker patterns across diverse subgroups.

**Evidence Based Scoring:** Defined biomarker events (e.g., TP53_MUT, ERBB2_AMP, CASP10 expression) are evaluated in two dimensions: their observed impact in the patient cohort and their literature footprint. The resulting Literature Validation Score (LVS) distinguishes well established biomarkers from those underexplored but potentially important.

**Cohort Summarization and Exploratory Visualization:** Aggregated AI outputs provide insights into biomarker distributions and subgroup trends. For example, exploratory visualizations stratified by age, gender, and demographics reveal potential disparities in mutation prevalence. Younger patients may show higher TP53 mutation frequencies, while ERBB2 amplification rates may vary by ethnicity. These exploratory findings generate new hypotheses for validation, accelerating discovery pipelines.

**Research Use Case Example:** Using the LVS, researchers identified ERBB2 amplification as highly validated (frequent in cohort, strongly represented in literature), while CASP10 expression appeared underexplored despite recurrent signals in subgroup analyses. This type of output helps direct research attention to biomarkers that may otherwise be overlooked.

>## **Results Demonstration - TCGA Breast Cancer Dataset**

## **Patient-level findings (illustrative: Case 1 – TCGA-A8-A09N)**
![](https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F743757%2Fe61c8f88a65e681db9b97d207d4991d1%2FPatient_PersonalSummaryLiterautre.png?generation=1758482720658718&alt=media)

**Patient context** Female, ductal and lobular neoplasms; treated with surgery (survival not provided).

**Key multi-omic signals** → therapy links. Elevated ESR1 and ERBB2 RNA expression suggesting endocrine and anti-HER2 therapy relevance; TP53 alteration noted as a potential driver of aggressiveness and endocrine resistance.

**Mechanistic rationale** High ESR1 implies hormone-receptor positivity; ERBB2 supports anti-HER2 consideration; TP53 disruption is associated with adverse biology and may affect treatment response.

**Predicted therapeutic outlook** Mixed: endocrine/anti-HER2 opportunities are counterbalanced by TP53-linked resistance risk; CDK4/6 inhibition considered relevant.

**Suggested follow-ups** Confirm HER2 status (IHC/FISH or proteomics), assess PIK3CA mutations, evaluate DNA damage–related targets (e.g., HRD), and consider ctDNA monitoring.

**Evidence grounding** “Top referenced literature (verbatim)” includes PubMed excerpts with similarity ≥60–75%, providing transparent traceability for each claim.

Two additional patient summaries were produced with the same structure (context → signals → mechanism → predicted outlook → follow-ups → cited evidence). See /summaries.csv for the complete set.

**Evidence quality and safeguards**

Each summary cites retrieved PubMed excerpts with similarity thresholds (≥75% = strongly relevant; 60–74% = moderately relevant).

The interface clearly flags prototype status to avoid clinical misuse; outputs are intended for research and review only.

## **Cohort Insights and Literature Validation**

**Demographics:** Predominantly female; geography led by the United States, with additional representation (e.g., Poland, Russia, Ukraine, Vietnam).
![](https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F743757%2F77da5b57e18d88ae2d90f2ec0b05905b%2FDemographic_sunburt_worldmap.png?generation=1758483707349627&alt=media)

**Subtype × Age:**
![](https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F743757%2Ff5d52b65bb286865c0dd047024e4b6e3%2Fsubtype_age_Exploratory%20analysis.png?generation=1758483943009159&alt=media)

Luminal A / HR+ → older median age, narrower spread.

Basal-like/TNBC → younger, wider dispersion.

HER2-enriched → mid-range age, moderate spread.

Counts by Subtype: Female-dominant across all groups; male cases are rare.

**Literature Validation & Impact (triage view)**
![](https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F743757%2Fd842de3c040685e293062898ceec44f3%2FKPI_Biomarker_literature_Validation_leaderboard.png?generation=1758483609000702&alt=media)
![](https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F743757%2F9c6f24c5828899c8e76dd52b60292201%2FKPI_Biomarker_literature_Validation_bubblechart.png?generation=1758483773788418&alt=media)

High impact + high evidence (upper-right = “ready now”): ERBB2 (RNA high), ESR1 (RNA high), BRCA1/2 (mut).

High impact + moderate evidence (watch list): TP53, MAP3K1, PTEN.

High impact + leaner breast-specific literature (hypothesis-generating): immune checkpoints (CD274/PD-L1, LAG3, CTLA4).

**Takeaways**

The cohort reproduces expected breast cancer patterns while exposing heterogeneity.

LVS (RAG-grounded) prioritizes biomarkers supported by both cohort signal and PubMed evidence, reducing hallucination risk.

Immune axes warrant targeted review given strong cohort impact but shallower literature depth. This maybe due to limitation in the literature considered for this project and not necessarily a real gap in research, which requires further validation.

>## **Conclusions**

This end to end pipeline demonstrates how **BigQuery’s integrated AI** capabilities including **multimodal data fusion, native vector search, and Gemini based summarization** that can transform structured and unstructured biomedical data into actionable insights.

**OncOmix AI** provides **evidence cited summaries** that support personalized cancer care, helping tumor boards and clinicians interpret patient specific molecular profiles with transparent, verifiable literature grounding. At the same time, the system empowers researchers to conduct **biomarker validation, perform cohort analyses, and identify novel therapeutic hypotheses through exploratory visualization**.

The **dual design** of the pipeline including patient level assistance and cohort level discovery  ensures impact across the **clinical and research spectrum**. By combining multimodal molecular data with verifiable literature, OncOmix AI enhances both the trustworthiness of AI outputs and the efficiency of translational oncology workflows.

Beyond breast cancer, **the principles of OncOmix AI are generalizable**. The same architecture could be extended to other complex diseases such as lung cancer, glioblastoma, or ovarian cancer, each of which has rich molecular datasets but fragmented literature. There is also strong potential in non-oncology domains, including cardiology and immunology, where multiomic signals and trial data are increasingly available. 

In the longer term, extensions could include integration with clinical trials to test biomarker driven hypotheses in real time, collaborations with pharmaceutical partners to prioritize new therapeutic targets, and deployment as a decision support module within tumor board software. Beyond oncology, the same framework could be applied to other diseases where structured multiomic data exist but literature evidence remains diffuse, such as cardiology, immunology, and rare diseases.

Together, these contributions move us closer to a future where **AI is a transparent partner in precision medicine and research innovation**.

**Disclaimer:**This is a research prototype — not for clinical use.
