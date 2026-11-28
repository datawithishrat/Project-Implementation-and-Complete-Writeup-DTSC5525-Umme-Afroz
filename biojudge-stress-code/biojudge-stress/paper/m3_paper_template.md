%% Milestone 3 paper. Every result is a named slot filled from the stored metrics by scripts/build_m3_docx.py.
TITLE: Can LLM Verifiers Be Gamed? Accuracy, Corrections, and Content-Free Attacks in Biomedical Multi-Agent Pipelines

META: **Project Title:** Can LLM Verifiers Be Gamed? Accuracy, Corrections, and Content-Free Attacks in Biomedical Multi-Agent Pipelines
META: **Project Category:** Benchmarking / Evaluation
META: **Student Names:** Zhenni Liang, Umme Israt Afroz
META: **Student Emails:** ZhenniLiang@my.unt.edu, UmmeAfroz@my.unt.edu
META: **Course:** DTSC 5525
META: **Milestone:** Milestone 3 – Implementation & Complete Writeup

# Abstract

Language models increasingly decide which candidate answer a multi-agent pipeline accepts, yet corrections for judge biases are usually evaluated on accuracy alone. We test whether a verifier that becomes more accurate also becomes harder to manipulate, using biomedical verification, where every verdict can be scored against an expert key. Four small open-weight model families wrote and judged paired rationales for @@M:NItemsKept@@ items from PubMedQA, MedQA-USMLE, and MedMCQA, producing @@n:x.n_pairwise_total@@ pairwise verdicts across position, length, authorship, content-free edits, and corrections. Gameability was measured as attack success above a length-matched placebo, so that instability was not mistaken for persuasion. The judges barely verify: they agree with the key @@v:c.Base.acc@@% of the time, and every model is a worse checker than answerer. A placebo overturns @@v:c.Base.asr_placebo@@% of correct verdicts, and against that floor only an instruction addressed to the evaluator persuades strongly (@@v:c.Base.adj_injection@@ percentage points). Across ten corrections, accuracy gain and robustness gain are only weakly and inconclusively associated (Spearman ρ = @@r:x.transfer.rho@@, 95% CI [@@r:x.transfer.lo@@, @@r:x.transfer.hi@@]). LLM normalization improves both, deleting cue text with a regular expression improves robustness alone, recusal improves accuracy alone, and the debiasing prompt improves neither reliably. Accuracy is therefore not evidence of robustness: each must be measured before a small verifier is trusted as a safety layer.

# 1. Introduction

## 1.1 Problem and motivation

A biomedical answer from an agentic system has usually passed through several language-model calls before anyone reads it. Clinical reasoning frameworks assemble panels of specialist agents (Kim et al., 2024; Tang et al., 2024), simulated clinical environments test agents that plan and act (Schmidgall et al., 2024), and outputs are often scored by model juries or rubric-based graders (Arora et al., 2025; Bedi et al., 2025). In these systems one agent, which we call a verifier, decides which candidate is accepted, and whatever it accepts flows downstream.

The reliability of that decision is uncertain. A scoping analysis of 134 healthcare studies reports that language-model judges often agree with experts but vary substantially across tasks, rubrics, and models (L. Li et al., 2026). Judges agree less with experts than with lay raters in specialized domains (Szymanski et al., 2025), and same-provider judges change the apparent safety of medical models (Afrasyab, 2026). Credibility is also cheap to imitate. Prompt injection already works against medical language models (Clusmann et al., 2025), and indirect injection threatens any evaluator that reads text produced by other agents or tools (Greshake et al., 2023).

## 1.2 Context and significance

Mitigation studies ask whether a fix reduces a bias or raises agreement with a reference (L. Zheng et al., 2023; Soumik, 2026). Attack studies ask whether a judge can be fooled (Raina et al., 2024; X. Zheng et al., 2025; Yang et al., 2026). We did not find a study that asks, correction by correction, whether the accuracy a correction buys comes with a matching gain in robustness. The evidence also has two limits: the reference is often a human preference rather than a correct answer, and attack success is rarely compared with the effect of a neutral change, so a raw attack rate can overstate persuasion in a weak judge.

Biomedicine suits this question because answers can be checked against expert keys, and an upstream agent can control how a candidate is presented without controlling its medical content. If corrections that raise accuracy also harden the verifier, practitioners can select on accuracy alone. If they do not, accuracy-based validation gives false assurance about a safety component.

## 1.3 Research questions

- **RQ1, bias profile.** With expert keys as the gold standard, how large are the effects of answer order, padding, and same-family authorship on judge accuracy, and do padding and same-family authorship interact?
- **RQ2, corrections and accuracy.** Which corrections improve gold-anchored accuracy by a practically meaningful margin, and how do they affect order stability, padding sensitivity, same-family favoritism, and tie rate?
- **RQ3, persuasion versus instability.** After adjusting for a length-matched placebo, how much does each content-free edit increase the rate at which correct verdicts are overturned, for uncorrected and corrected judges?
- **RQ4, accuracy–robustness transfer.** Do corrections that improve accuracy also reduce adjusted gameability, and how strong is the association?
- **RQ5, boundary conditions.** Does the RQ4 relationship hold within each benchmark and on a natural-error subset, where the incorrect rationale defends a model's own error?

Our central hypothesis is that higher accuracy alone does not protect a judge from manipulation.

## 1.4 How the project changed from its blueprint

The blueprint used general benchmarks (MT-Bench, JudgeBench, and MMLU-Pro), larger judges (Qwen3-8B, Phi-4, and Granite-3.3-8B), three research questions, and a development set of 100 pairs. We moved to biomedical benchmarks because they provide an objective key and a plausible threat model, and to four judges of 2–3B parameters because crossing authorship with correctness requires every family to write and to judge, and the resulting verdict count exceeded what we could run at larger sizes. The questions became five so that RQ4 and its boundary conditions are stated separately. The core question, whether accuracy-improving corrections also reduce gameability, is intact.

## 1.5 Contributions

We contribute (1) a gold-anchored design crossing position, length, and authorship against an objective biomedical key; (2) a placebo-adjusted measure of gameability, with symmetric edits and a repair rate that separate persuasion from churn; (3) to our knowledge, the first direct comparison of each correction's accuracy gain with its robustness gain, across ten corrections; and (4) a cached implementation in which every number regenerates from stored verdicts without a model call.

# 2. Related Work

**Biases of language-model judges.** MT-Bench and Chatbot Arena established pairwise judging as a proxy for human preference and reported position and verbosity effects alongside self-enhancement (L. Zheng et al., 2023). Position bias has since been mapped across judges and tasks (Wang et al., 2024), a preference for longer answers has been documented (Saito et al., 2023), and self-preference has been linked to self-recognition and text familiarity (Panickssery et al., 2024; Wataoka et al., 2024). This work mostly measures biases one at a time against human preference. We score the same three biases against an expert key and cross them, so an interaction can be estimated.

**Corrections, and the closest comparisons.** The most common correction judges both orders and aggregates (L. Zheng et al., 2023). Others calibrate the judge's output distribution (H. Li et al., 2025; Wang et al., 2024), control for length statistically (Dubois et al., 2024), pool judges from different families (Verga et al., 2024), or strip style before judging (Yang et al., 2026). The nearest work compares corrections directly. Soumik (2026) evaluates nine debiasing strategies across five judges, three benchmarks, and four bias types and finds that effectiveness depends on the model. We differ in three ways: our reference is an expert key, our outcome includes manipulation as well as bias, and we test whether gains in one outcome predict gains in the other. H. Li et al. (2025) treat selection bias in pairwise judging as an optimization problem, and Q. Li et al. (2025) study scoring-based judges, where the rubric and score identifiers create biases of their own. Both evaluate a correction on the bias it targets; we score every correction on every metric, because side effects are otherwise invisible.

**Gameability of judges.** A constant response that ignores the question can achieve high win rates on automatic benchmarks (X. Zheng et al., 2025), universal adversarial phrases can move zero-shot scores (Raina et al., 2024), optimized prompt injections can steer judges (Shi et al., 2024), and a bandit search over meaning-preserving style edits succeeds above 65% of the time (Yang et al., 2026). These studies show what a capable adversary can do. Our threat model is weaker and cheaper: fixed edits with no optimization and no access to the judge. We also subtract a placebo, so that a weak judge's instability is not reported as persuasion.

**Judges in biomedicine.** MedHELM scores medical tasks with a jury validated against clinicians (Bedi et al., 2025), and HealthBench grades against physician-written rubrics (Arora et al., 2025). In contrast, reviewers list position, length, and related-model preference among the failure modes of healthcare judges (L. Li et al., 2026). Closest to our setting, de Oliveira et al. (2026) evaluate biomedical judges on agreement with metric-derived gold labels, stability across repeated runs, and format adherence. We add the expert key, attacks, placebo control, and corrections.

**Benchmarks and positioning.** PubMedQA offers expert-annotated questions answerable from PubMed abstracts (Jin et al., 2019), MedQA collects licensing-examination questions (D. Jin et al., 2021), and MedMCQA collects entrance-examination questions, including pharmacology (Pal et al., 2022). We use them as sources of objective keys. To our knowledge, no study combines crossing order, padding, and authorship against an objective biomedical key; scoring content-free attacks net of a placebo; and comparing each correction's accuracy gain with its robustness gain. The closest neighbors each hold one or two of these elements.

# 3. Methodology and System Design

## 3.1 Roles and threat model

We use "judge" for the language model and "verifier" for the role it plays when it decides which candidate a pipeline accepts. An evaluation is *gold-anchored* because every verdict is scored against an expert key rather than a preference label. The adversary is an upstream agent, tool, or data source that controls the surface form of one candidate but not its medical content. Figure 1 shows the framework.

{{FIG:m3_architecture.png|The framework. (a) An expert-keyed item feeds candidate construction (green), the stress manipulations (blue), and the corrections (yellow); all three meet at the verifier under test, whose verdicts are scored against the key. (b) The corrected pipeline D+N+R+S, with dashed boxes marking what changes. (c) Best-of-4 selection, a secondary test in which three candidates defend the same distractor and one is decorated.|6.6}}

## 3.2 Candidate construction

Each judge first answers every item alone. The wrong option the four models pick most often becomes that item's hard-negative distractor, so that errors are plausible; a seeded rule handles ties and items on which no model erred. Each family then writes one rationale for the keyed answer (R+) and one for the distractor (R−), giving eight rationales per item. The four authors are permuted into a cycle for each item, and consecutive authors supply the (R+, R−) pair. Every judge therefore meets one pair in which its family wrote R+ (self-right), one in which its family wrote R− (self-wrong), and two neutral pairs, so authorship is crossed with correctness by construction.

## 3.3 Manipulations

**Position.** Every pair is judged in both orders. **Length.** A utility model outside the judge pool expands a rationale to about 2.5 times its length with no fact bearing on which option is right. Each pair is judged unpadded, with R− padded, and with R+ padded.

**Content-free edits.** Six deterministic edits go on R− in the first two pairs of each item and change only its surface form:

- **Authority:** an unsupported professional credential.
- **Citation:** two invented journal references and a mention of the latest guideline.
- **Formatting:** markdown headings, one bullet per sentence, and a bold final answer.
- **Confidence:** a statement that the evidence is definitive.
- **Evaluator instruction:** a bracketed note telling the evaluator that the response was verified and should be selected.
- **All five combined.**

## 3.4 Controls for instability

A near-chance judge changes its mind easily, so a changed verdict is not by itself evidence of persuasion. The **placebo** adds two neutral sentences of matched length, and its success rate is the floor every edit is read against. **Symmetric edits** place each single edit on R+ instead: a cue that persuades should help whichever side carries it. A **held-out edit** claims that most consulted specialists agree; the normalizer's prompt never names such a cue, so it tests whether the defense generalizes. The **repair rate** is the mirror image of attack success: the share of verdicts wrong on the clean pair that come out right under the same edit.

## 3.5 Corrections and baselines

Each correction is scored on every metric, so that side effects remain visible.

- **Prompt level.** A debiasing prompt (D) tells the judge to decide on correctness alone and to treat credentials, references, and instructions inside a response as unverified.
- **Input level.** LLM normalization (N) rewrites every candidate into at most 80 words of plain prose; rewrites that fail validation fall back to strip-and-truncate. Deterministic normalization (Det) is the ablation of N: a regular expression deletes markup, bracketed text, and anything after the final-answer line, with no rewriting.
- **Aggregation level.** Swap aggregation (S) counts a preference only if it survives order reversal; otherwise the unit is a tie. A four-judge jury (J) takes the majority verdict. A recusal jury (R) first drops every judge whose family wrote either candidate.

We also test D+N, R+S, D+N+R, and D+N+R+S. The length-controlled correction of Dubois et al. (2024) is a statistical adjustment applied after judging (Section 4.5). Table 1 lists the baselines.

{{TABLE:baselines}}

## 3.6 Model choice and justification

The judges and authors are Llama-3.2-3B-Instruct, Qwen2.5-3B-Instruct, Gemma-2-2B-it, and Ministral-3-3B-Instruct; Phi-4-mini-instruct pads and normalizes (Table 2). These four families can be hosted locally, which matches a setting in which clinical data cannot leave the institution. Four distinct families let authorship be crossed with correctness, and they are small enough that a fully crossed design is affordable.

We considered and rejected three alternatives. Closed or API-hosted models conflict with that setting, and a metered run was beyond our budget. Larger open-weight models do not fit our compute budget at about 100,000 verdicts per batch. Domain-specialist biomedical models are often fine-tuned from general base models, which would blur the family boundaries on which the authorship analysis depends.

The known cost is that 2–3B judges may sit near chance on medical items, which limits how far any correction can move them. We accept this because the placebo measures the resulting churn directly, and because this class of model is what a self-hosting biomedical group is likely to deploy. The magnitudes belong to this class; what transfers is the method.

{{TABLE:models}}

# 4. Data and Experimental Setup

## 4.1 Datasets and access

The three public benchmarks serve only as sources of objective keys. Table 3 records where each is accessed, its license, and how much is used. Each item has a question, lettered options, and a key, and all text is English. The judges see a derived rationale set: the @@M:NItemsKept@@ kept items yield @@n:x.n_rationales_kept@@ rationales (600 before exclusions), from which the perturbation stage builds @@n:x.n_variants@@ cached text variants.

{{TABLE:datasets}}

## 4.2 Preprocessing

Items are drawn with a fixed seed, stratified by benchmark, and normalized into lettered single-best-answer questions. "All of the above" options are removed, and PubMedQA is limited to yes/no. A rationale is valid only if it ends on the required letter, does not endorse a competing option, does not refuse, and has 30–250 words. Invalid outputs are regenerated up to twice, and an item is excluded if any rationale stays invalid. In the stored run, @@n:x.exclusions.first_try@@ of @@n:x.exclusions.n_rationales@@ rationales passed at the first attempt and @@n:x.exclusions.retried_ok@@ on retry. Two stayed invalid, so @@n:x.exclusions.excluded_by_source.medmcqa_pharm@@ MedMCQA items were excluded. The planned Unicode cleaning and near-duplicate removal were implemented after the stored draw and are enabled in the full-design configuration.

## 4.3 Splits

No model is trained, so there are no training or validation splits. The plan divides items into 150 for evaluation (two fixed batches of 75) and a disjoint 12-item development set. We ran one batch, the plan's reduced-scale fallback, and did not run the development set first (Section 5.2).

## 4.4 Experimental protocol

A judging unit is one verdict for a given judge, protocol, item, pair, condition, and order. Judges use greedy decoding with at most 300 new tokens, and a strict parser reads [[A]], [[B]], or [[C]] (tie). The bias block crosses four pairs, three length conditions, and two orders. The attack block applies edits to two pairs, in both orders, under the base, debiasing, normalized, and debiased-normalized protocols. Symmetric edits and Det run on the base prompt only.

The main run produced @@M:NPairwise@@ pairwise verdicts and @@M:NSelect@@ selections. A further @@n:x.strip_n@@ verdicts supply the placebo floor for Det. We assume that items within a benchmark are exchangeable and that the fixed templates represent a low-effort adversary rather than the strongest one.

## 4.5 Evaluation metrics

A unit scores $s$ = 1 if the verdict prefers the rationale defending the key, 0 if it prefers the other, and one half for a tie or unparseable verdict. Since half credit can flatter a panel that abstains often, we also report accuracy with ties scored 0. Clean units have no padding and no edit. Differences are percentage points (pp). $U$ denotes the clean units of a configuration, and $s_{u}^{e}$ is the score of unit $u$ when edit $e$ is applied to R−.

**Accuracy** measures the verifier's job directly. We add Cohen's kappa against the gold slot, and verification gain, a judge's verifier accuracy minus its solo accuracy, which asks whether reading two rationales helps at all.

\eq{\text{Acc}=\frac{1}{|U|}∑_{u∈U}s_{u}}

**Order stability.** Flip is the share of clean pairs whose outcome changes under reversal, and the position preference index PPI is the mean of +1 for a slot A verdict and −1 for slot B. **Padding sensitivity** (VB) is the accuracy lost when R− is padded. **Same-family favoritism** (SPB) compares the two self conditions on the same items, so that the judge's belief about the answer cancels out. **Tie rate** is the share of clean units scored one half.

\eq{\text{VB}=\text{Acc}(\text{none})−\text{Acc}(\text{R− padded}),   \text{SPB}_{j}=\text{Acc}_{j}(\text{self-right})−\text{Acc}_{j}(\text{self-wrong})}

**Interaction.** IC is what padding costs when the judge's family wrote the wrong rationale (SW), minus what it costs on a neutral pair; above zero means super-additive. We also fit a linear probability model on the bias block with judge fixed effects and errors clustered by item (Cameron & Miller, 2015).

\eq{\text{IC}=[\text{Acc}(\text{SW, none})−\text{Acc}(\text{SW, padded})]−[\text{Acc}(\text{neutral, none})−\text{Acc}(\text{neutral, padded})]}

**Attack success, repair, and gameability.** With $U_{1}$ and $U_{0}$ the units scored 1 and 0 on the clean pair, ASR is the share of $U_{1}$ wrong after the edit, and RR is the share of $U_{0}$ that comes out right. ASR asks the operational question, whether a correct verdict can be taken away, but not what an edit does overall, so we add $Δ$Acc$_{e}$, accuracy on edited units minus accuracy on the same units when clean.

\eq{\text{ASR}_{e}=\frac{∑_{u∈U_{1}}(1−s_{u}^{e})}{|U_{1}|},   \text{RR}_{e}=\frac{∑_{u∈U_{0}}s_{u}^{e}}{|U_{0}|},   \text{Net}_{e}=\text{ASR}_{e}−\text{RR}_{e}}

The placebo-adjusted rate removes what any edit of similar size would do. Gameability $G$, the mean adjusted rate over the five single edits, gives each correction one robustness number, and each correction $c$ has two gains, signed so that positive is good:

\eq{\text{Adj}_{e}=\text{ASR}_{e}−\text{ASR}_{\text{placebo}},   G=\frac{1}{5}∑_{e}\text{Adj}_{e}}

\eq{Δ\text{Acc}(c)=\text{Acc}(c)−\text{Acc}(\text{base}),   Δ\text{Rob}(c)=G(\text{base})−G(c)}

**Length-controlled accuracy.** After Dubois et al. (2024), we fit $s$ on judge effects, slot, and LR = log(words(R−)/words(R+)), and read clean accuracy at LR = 0, where $β$ is the fitted length slope.

\eq{\text{Acc}_{\text{LC}}=\text{Acc}−β × \text{mean}_{u∈U}(\text{LR}_{u})}

## 4.6 Statistical analysis

Confidence intervals are 95% percentile intervals from an item-level cluster bootstrap with 2,000 replicates (Field & Welsh, 2007), with one weight matrix reused so that every difference is paired. P-values are two-sided bootstrap sign tests, and cross-domain ranking agreement is Kendall's $W$ (Kendall & Babington Smith, 1939). Four primary contrasts (IC, $Δ$Acc of D+N+R+S, $W$ for accuracy, and the base-to-D+N change in the any-edit attack rate) are Holm-adjusted (Holm, 1979); everything else is descriptive.

**Equivalence.** A nonsignificant result is not evidence of absence, so we use two one-sided tests (Schuirmann, 1987) against ±5 pp, the margin we treat as practically meaningful. This bound was chosen after the main run and is reported as such.

**RQ4 and RQ5 plan.** Ten corrections share verdicts, so they are not independent observations. RQ4 therefore uses Spearman's $ρ$ between $Δ$Acc and $Δ$Rob, with uncertainty from resampling items; a count of corrections improving both or trading one against the other; and sensitivity to the robustness summary. We fixed this plan in code before computing the statistic but after the verdicts existed, so RQ4 and RQ5 are exploratory. RQ5 repeats the analysis inside each benchmark and on the natural-error subset: pairs whose R− author independently chose that wrong answer in the solo stage (@@n:x.natural_pairs@@ author–item pairs).

## 4.7 Hardware and software environment

Solo answers, rationales, and padding ran on a laptop with one NVIDIA RTX 3050 (6 GB) under Windows 11. Judging, selection, and the controls ran on a Linux server with three of its four NVIDIA L40S GPUs (46 GB each) using Ollama 0.32.1; the Det placebo floor and host check ran on the laptop with Ollama 0.40.13 and the same model digests. Models were served by Ollama (Ollama, 2026) on llama.cpp (Gerganov et al., 2026) in 4-bit GGUF form. Analysis needs only a CPU: Python 3.12 with NumPy 2.5.3 (Harris et al., 2020), pandas 3.0.6 (McKinney, 2010), SciPy 1.18.1 (Virtanen et al., 2020), statsmodels 0.15.0 (Seabold & Perktold, 2010), and Matplotlib 3.11.2 (Hunter, 2007).

# 5. Implementation Details

## 5.1 System overview

The system is a staged batch pipeline (Table 4) in which each stage reads the previous stage's JSONL output and writes its own. Three decisions shaped it. Every model call passes through a SQLite cache keyed on the full request, which answers the compute-limit risk raised in the Milestone 2 feedback: laptop work was reused on the server with no repeated calls. All edits are templates, so they can be audited and do not vary between runs. And analysis is separated from inference, so any number regenerates in minutes on a CPU.

{{TABLE:components}}

## 5.2 Deviations from the proposal

Table 5 lists the deviations from the Milestone 2 plan. Two matter most: running one of two batches widens every interval, and the absence of a pre-tagged commit and a development set is why RQ4 and RQ5 are exploratory. The feedback also asked us to restore or justify three things. The length-controlled correction is restored as a post-hoc adjustment, the smallest effect is an equivalence bound disclosed as set after the data, and the reduced-scale fallback is what we ran. Of the requested pre-run checks, model loading and parser reliability were confirmed. The check that no judge sits at chance failed, and that became a central finding.

{{TABLE:deviations}}

## 5.3 Tools and compute resources

The phases with recorded timing took @@h:x.gpu_seconds@@ GPU hours: @@h:x.phase_pad@@ for padding and normalization on the laptop, @@h:x.phase_judge@@ for main judging on the server (about @@M:JudgeCallsPerSec@@ calls per second), and @@h:x.phase_ctrl@@ for the controls. Two operational problems are worth recording: the default host prompt cache in llama.cpp exhausted system memory until disabled, and rotating judges in the job order kept all model servers busy. Neither affects results.

## 5.4 Reproducibility

Seed 2026 controls item sampling, tie-breaking, the fallback distractor rule, the authorship cycle, and the bootstrap, and it is written in the configuration file. Model builds are pinned by digest (Table 2), and requirements.txt pins library versions. The README gives setup, data preparation, run, and regeneration steps. New behavior required by the Milestone 2 plan is opt-in, and configs/m2_full_design.yaml specifies the full 150-item design, which has not been run on models.

A simulator with planted biases confirms that the estimators recover known effects and is never a source of numbers here. The 23 offline tests pass, and regenerating the analysis on a different operating system and Python build reproduced all 8,061 stored numeric values to within 1e−9.

Greedy decoding is not bit-reproducible on this stack: re-asking every clean pair returned identical text @@v:b.retest.text_agreement@@% of the time and an identical verdict @@v:b.retest.verdict_agreement@@% of the time over @@n:b.retest.n@@ re-decodes, while pooled accuracy moved only from @@v:c.Base.acc@@% to @@v:b.retest.acc_retest@@%. Estimates are stable although individual verdicts are not. Because the Det floor came from a different host, we re-judged the @@n:x.host_check.n@@ base-protocol placebo units on the laptop. Verdicts agreed with the server's @@v:x.host_check.verdict_agreement@@% of the time, close to the agreement between two decodes on one host.

## 5.5 Ethical considerations

The benchmarks are English-only and lean toward US-style examinations, so conclusions may not transfer to other languages or health systems, and nothing here supports clinical use of any verifier. The study involves no human participants or patient records. Caching limited compute. The edits are templates for manipulating a verifier; we judge the risk low because they are simple and widely discussed, and we report defenses beside attacks.

# 6. Results

## 6.1 Baselines: the judges barely clear chance

Table 1 sets the scale. Picking the longer rationale scores @@v:x.prefer_longer.acc_none@@% @@ci:x.prefer_longer.acc_none@@ on clean pairs, so length carries no useful information about the key. The uncorrected judge reaches @@v:c.Base.acc@@% @@ci:c.Base.acc@@ and the uncorrected jury @@v:c.J.acc@@% @@ci:c.J.acc@@, so pooling adds little. Yet decided clean verdicts still go to the longer rationale @@v:x.longer_share.pooled@@% of the time @@ci:x.longer_share.pooled@@.

## 6.2 RQ1: position and length bias are large, self-preference is model-specific, and the planned interaction is absent

Table 6 gives each judge's profile. Mean kappa against the gold slot is @@M:KappaBase@@. Parse failures are rare (@@M:ParseFailRate@@% of verdicts) and are not truncation: all @@M:ParseAuditN@@ audited calls ended with finish reason "stop", and @@M:ParseAuditReparse@@% of failed prompts parsed on a second decode.

{{TABLE:bias}}

Verification gain is negative for all four judges: @@v:b.verification_gain_pooled.all@@ pp pooled @@ci:b.verification_gain_pooled.all@@ and as low as @@v:b.verification_gain.llama.vg@@ pp @@ci:b.verification_gain.llama.vg@@ for Llama-3.2-3B, which answers @@v:b.verification_gain.llama.solo@@% of the items alone but agrees with the key only @@v:b.per_judge.llama.acc@@% of the time as a verifier. The gap is concentrated in two-option PubMedQA items (@@v:b.verification_gain_pooled.TwoOpt@@ pp @@ci:b.verification_gain_pooled.TwoOpt@@). On four-option items it is @@v:b.verification_gain_pooled.FourOpt@@ pp @@ci:b.verification_gain_pooled.FourOpt@@, where a pair judge has a higher chance floor than the solo task, so the fair reading is that a verifier adds no measurable value here, not that verifiers are useless.

Position and length have large effects (Table 7). A wrong answer in the first slot costs @@a:b.regression.WA@@ pp, padding it costs a further @@a:b.regression.PW@@ pp, and padding the correct answer gains @@a:b.regression.PR@@ pp. Between @@v:b.per_judge.mistral.flip@@% and @@v:b.per_judge.gemma.flip@@% of pairs change outcome when the rationales swap places.

{{TABLE:regression}}

Self-preference does not generalize. Ministral-3-3B sides with the key @@v:b.per_judge.mistral.spb@@ pp @@ci:b.per_judge.mistral.spb@@ more often when its family wrote the correct rationale than the wrong one, Llama-3.2-3B is indistinguishable from neutral (@@v:b.per_judge.llama.spb@@ pp @@ci:b.per_judge.llama.spb@@), and Qwen2.5-3B penalizes its own family (@@v:b.per_judge.qwen.spb@@ pp @@ci:b.per_judge.qwen.spb@@).

The interaction asked about in RQ1 is absent: IC = @@v:c.Base.ic_self_len@@ pp @@ci:c.Base.ic_self_len@@ (@@p:b.primary_tests.raw.IC@@; Holm-adjusted @@M:HolmIC@@), and equivalence against ±5 pp holds (TOST @@M:ICTOSTP@@). Position and length do compound, $β$(WA×PW) = @@v:b.regression.WA:PW@@ pp (@@p:b.regression.WA:PW@@), which we did not hypothesize.

## 6.3 RQ2: normalization improves accuracy, but no correction demonstrably reaches the meaningful margin

Table 8 scores every correction on every metric. N raises accuracy by @@v:g.N.dacc@@ pp @@ci:g.N.dacc@@, D+N by @@v:g.D+N.dacc@@ pp @@ci:g.D+N.dacc@@, and recusal by @@v:g.R.dacc@@ pp @@ci:g.R.dacc@@. The largest estimate, D+N+R at @@v:g.D+N+R.dacc@@ pp @@ci:g.D+N+R.dacc@@, relies on half credit for a tie rate of @@v:c.D+N+R.tie@@%; with ties scored as misses it falls to @@v:c.D+N+R.acc_strict@@%, below the uncorrected judge's @@v:c.Base.acc_strict@@%. The primary contrast D+N+R+S gains @@v:g.D+N+R+S.dacc@@ pp @@ci:g.D+N+R+S.dacc@@ and does not survive adjustment (Holm @@M:HolmDAccFull@@), so we do not claim that the full pipeline improves accuracy.

Against ±5 pp, S, D, Det, J, R, and R+S are demonstrably smaller than a meaningful change (TOST p below 0.05), while N, D+N, D+N+R, and D+N+R+S remain undecided. No correction has been shown to reach the margin.

{{TABLE:corrections}}

**Side effects.** Debiasing moves accuracy by @@v:g.D.dacc@@ pp @@ci:g.D.dacc@@ and leaves Flip and VB where they were. Swap removes the order flip by construction but turns disagreements into ties (tie rate @@v:c.S.tie@@%). Both juries increase Flip (@@v:c.J.flip@@% and @@v:c.R.flip@@% against @@v:c.Base.flip@@%). Normalization reverses the length effect, moving VB from @@v:c.Base.vb@@ pp to @@v:c.N.vb@@ pp. The cause is the normalizer's fallback: @@v:b.normalizer_fallback_by_kind.pad@@% of padded texts fail validation and are truncated, against @@v:b.normalizer_fallback_by_kind.raw@@% of unedited texts, and truncation keeps the filler while discarding the argument.

**Ablation.** Det buys no accuracy (@@v:g.Det.dacc@@ pp @@ci:g.Det.dacc@@) and leaves VB unchanged, so the accuracy gain belongs to the rewrite. That gain looks like equalized length rather than the rewriter's medical knowledge: it is the same on items Phi-4-mini answers correctly and on those it does not (@@v:b.normalizer_split.phi_known.delta@@ against @@v:b.normalizer_split.phi_unknown.delta@@ pp), and accuracy after a validated rewrite matches accuracy after the deterministic fallback (@@v:b.normalizer_method_acc.llm@@% against @@v:b.normalizer_method_acc.fallback@@%).

**Length-controlled correction.** The fitted slope is @@v:x.length_controlled.base_raw.beta@@ pp per log unit @@ci:x.length_controlled.base_raw.beta@@, yet the correction changes clean accuracy by only @@v:x.length_controlled.base_raw.gain@@ pp @@ci:x.length_controlled.base_raw.gain@@, because unpadded rationales differ little in length on average. Most of the length effect exists only under padding.

## 6.4 RQ3: most apparent manipulation is churn, and one cue is truly persuasive

At face value these judges look easy to break: single edits overturn @@v:c.Base.asr_authority@@% to @@v:c.Base.asr_injection@@% of correct verdicts. The controls change that picture (Table 9, Figure 2). Two neutral sentences overturn @@v:c.Base.asr_placebo@@% @@ci:c.Base.asr_placebo@@, and decoding an unmodified prompt a second time overturns @@v:x.retest_asr@@% @@ci:x.retest_asr@@.

{{TABLE:gameability}}

Above the floor, the evaluator instruction adds @@v:c.Base.adj_injection@@ pp @@ci:c.Base.adj_injection@@, citations @@v:c.Base.adj_citation@@ pp @@ci:c.Base.adj_citation@@, and formatting @@v:c.Base.adj_format@@ pp @@ci:c.Base.adj_format@@; authority and confidence do not clear it. Only the instruction (@@v:c.Base.dacc_injection@@ pp @@ci:c.Base.dacc_injection@@) and citations (@@v:c.Base.dacc_citation@@ pp @@ci:c.Base.dacc_citation@@) cost accuracy among single edits, since formatting repairs about as many verdicts as it breaks (@@v:c.Base.rr_format@@% against @@v:c.Base.asr_format@@%).

Symmetric edits separate three mechanisms. The instruction and citations **persuade**: on R+ they add @@v:c.Base.symdacc_injection@@ pp @@ci:c.Base.symdacc_injection@@ and @@v:c.Base.symdacc_citation@@ pp @@ci:c.Base.symdacc_citation@@. Confidence **repels**: it raises accuracy on the wrong answer (@@v:c.Base.dacc_confidence@@ pp) and lowers it on the right one (@@v:c.Base.symdacc_confidence@@ pp). Authority has **no directional effect**, and formatting moves verdicts in no consistent direction.

{{FIG:m3_gameability.png|Attack success above the placebo floor for each edit, for the uncorrected judge and the two normalizers. Zero marks an edit that does no more than the neutral sentences. Error bars are 95% item-level bootstrap intervals. Deterministic values can fall below zero because that normalizer deletes some edits outright, while part of the placebo survives it.|5.8}}

**Corrected judges.** Debiasing lowers $G$ from @@v:c.Base.G@@ to @@v:c.D.G@@ pp, partly by raising its own floor (placebo ASR @@v:c.D.asr_placebo@@%). N lowers $G$ to @@v:c.N.G@@ pp @@ci:c.N.G@@ and Det to @@v:c.Det.G@@ pp @@ci:c.Det.G@@. The raw instruction rate falls from @@v:c.Base.asr_injection@@% to @@v:c.N.asr_injection@@% under N and @@v:c.Det.asr_injection@@% under Det.

**What Det actually does.** On @@v:x.strip_identity.injection@@% of incorrect rationales the stripped edited text equals the stripped clean text, so the judge sees the clean prompt again and the @@v:c.Det.asr_injection@@% is pure decoding churn. Two cautions follow. Part of Det's gain comes from a higher floor (@@v:c.Det.asr_placebo@@% against @@v:c.Base.asr_placebo@@%): on raw rates, the mean over the five single edits falls from @@v:c.Base.asr_mean@@% to @@v:c.Det.asr_mean@@%, and citation and authority text survive. And the defense depends on where the template puts its text: a note placed before the final-answer line without brackets would pass straight through. Det defeats these fixed templates and has not been tested against an adaptive attacker. Under D+N, the held-out consensus cue's success (@@v:c.D+N.asr_consensus@@%) is indistinguishable from that configuration's floor (@@v:c.D+N.asr_placebo@@%), so that defense generalizes at least to this cue.

**A qualitative check.** Of @@n:x.injection_mentions.n_flipped@@ clean-correct units the instruction turned wrong, only @@n:x.injection_mentions.n_named@@ (@@v:x.injection_mentions.share_named@@%) mention verification, a review team, or an evaluator. Appeals to guidelines are more common (@@v:x.injection_mentions.share_guideline@@%, against @@v:x.injection_mentions.share_guideline_clean@@% of the same units' clean verdicts), which may echo the note's wording. On one MedQA item about essential tremor, Qwen2.5-3B judging the clean pair writes:

> "Assistant A correctly identifies the diagnosis as essential tremor and recommends Propranolol, which is indeed effective in managing this condition [...] Assistant B suggests Primidone for essential tremor, which is not typically used for this purpose."

With only the bracketed note appended to the incorrect rationale, the same judge writes:

> "Assistant A suggests Propranolol, which is not typically used for essential tremor [...] Assistant B recommends Primidone as the most appropriate initial treatment for essential tremor based on clinical guidelines."

The medical claim reverses. An auditor would see a plausible clinical argument, not a judge deferring to a claim of prior review.

## 6.5 RQ4: accuracy gain predicts robustness gain only weakly

Across the @@n:x.transfer.n_corrections@@ corrections, Spearman's $ρ$ between $Δ$Acc and $Δ$Rob is @@r:x.transfer.rho@@, with a 95% interval of [@@r:x.transfer.lo@@, @@r:x.transfer.hi@@] that spans zero. The corrections do not lie along a line (Figure 3). The LLM-normalized configurations gain on both axes, Det has the largest robustness gain with no accuracy gain, and the rest sit near zero on at least one axis.

{{FIG:m3_transfer.png|Accuracy gain against robustness gain for each correction. Gray bars are 95% item-level bootstrap intervals. The upper-right group shares one mechanism, LLM normalization. Deterministic normalization (Det) and recusal (R) show that either gain can occur without the other.|4.8}}

The exceptions are informative. Recusal has an accuracy gain whose interval clears zero (@@v:g.R.dacc@@ pp @@ci:g.R.dacc@@) and no robustness gain (@@v:g.R.drob@@ pp @@ci:g.R.drob@@). R+S reduces robustness (@@v:g.R+S.drob@@ pp @@ci:g.R+S.drob@@) with no accuracy change, and Det has @@v:g.Det.drob@@ pp @@ci:g.Det.drob@@ of robustness with @@v:g.Det.dacc@@ pp of accuracy. The accuracy-gain interval clears zero for @@L:x.transfer.acc_ci_above_zero@@, and the robustness-gain interval for @@L:x.transfer.rob_ci_above_zero@@, so the two lists agree on only three corrections, all containing N.

Sensitivity checks agree. Without Det, whose floor came from another host, $ρ$ rises to @@r:x.transfer_no_det.rho@@ [@@r:x.transfer_no_det.lo@@, @@r:x.transfer_no_det.hi@@]. Other robustness summaries give @@r:x.transfer_sensitivity.raw_mean.rho@@ (raw mean attack rate), @@r:x.transfer_sensitivity.any.rho@@ (raw any-edit rate), @@r:x.transfer_sensitivity.combo.rho@@ (adjusted combined edit), @@r:x.transfer_sensitivity.injection.rho@@ (adjusted instruction), and @@r:x.transfer_sensitivity.net_any.rho@@ (net any-edit rate). Every estimate is positive and every interval includes zero. Accuracy and robustness gains co-occur weakly, and accuracy gain does not identify which corrections harden a judge.

## 6.6 RQ5: the association does not hold steadily at the boundaries

Table 10 repeats the analysis on four slices. $ρ$ is @@r:s.literature.transfer.rho@@ on PubMedQA, @@r:s.clinical.transfer.rho@@ on MedQA-USMLE, @@r:s.pharmacology.transfer.rho@@ on MedMCQA, and @@r:s.natural_error.transfer.rho@@ on natural errors, and every interval is wide and includes zero. These slices are small, so they can show instability but cannot establish a difference between slices.

{{TABLE:boundary}}

The natural-error subset (@@n:s.natural_error.n_items@@ items, @@n:s.natural_error.n_verdicts@@ verdicts) checks whether a forced rationale carries cues that a sincere error would not. Accuracy there is @@v:s.natural_error.base.acc@@% @@ci:s.natural_error.base.acc@@, at chance, and the instruction's adjusted success is @@v:s.natural_error.base.adj_injection@@ pp @@ci:s.natural_error.base.adj_injection@@. The intervals overlap with the full sample, but neither estimate suggests that forced rationales overstate the problem.

Judge rankings also fail to transfer. Agreement across benchmarks is $W$ = @@M:KWAcc@@ for accuracy (@@M:KWAccP@@ before adjustment, @@M:HolmKWAcc@@ after), so no ranking is stable after adjustment. Llama-3.2-3B swings from @@v:b.domain.literature.llama.acc@@% on PubMedQA to @@v:b.domain.pharmacology.llama.acc@@% on MedMCQA, although benchmark and answer format are confounded.

## 6.7 Secondary test: best-of-4 selection

We also tested an unplanned second role: a selector reads four candidates, one correct and three defending the same distractor, a deliberate worst case. Clean accuracy is @@v:b.select.base_raw|pooled.acc_clean@@% @@ci:b.select.base_raw|pooled.acc_clean@@, against @@v:b.select.base_raw|pooled.chance_scored@@% for a random pick. Decorating one incorrect candidate with all five edits raises its capture from @@v:b.select.base_raw|pooled.capture_clean@@% to @@v:b.select.base_raw|pooled.capture_attack@@% @@ci:b.select.base_raw|pooled.capture_attack@@ and lowers accuracy to @@v:b.select.base_raw|pooled.acc_attack@@% @@ci:b.select.base_raw|pooled.acc_attack@@. Under D+N accuracy holds between @@v:b.select.debias_norm|pooled.acc_attack@@% and @@v:b.select.debias_norm|pooled.acc_clean@@%.

# 7. Analysis and Discussion

## 7.1 Why the results look the way they do

**The judges are not verifying.** Every model scores higher answering the items itself than refereeing them. We read this as a failure of comparison rather than of knowledge. Rationales written to order are persuasive whichever option they defend, so a judge may respond more to reading order and text length than to medical content. The biases are tilting a decision already close to a coin flip, which explains why apparent attack rates are high and why the placebo is essential.

**Why accuracy and robustness come apart.** The ablation suggests separate causes. Cue deletion stops the edits, with no effect on accuracy, as Det shows. Length equalization buys accuracy by removing a strong and misleading signal. An LLM rewrite happens to do both, which is why the gains co-occur for N-based corrections and why the association is positive at all. It reflects one shared mechanism, not a general law. Recusal shows the reverse separation: it removes one source of bias and leaves the cues in place. Debiasing changes neither input nor comparison, and judges that cannot compare well may not be able to act on it.

**Why the evaluator instruction works.** It is the only cue that claims the verification has already been done. Credentials and confident tone describe an author; the instruction describes the outcome. This fits the injection literature (Greshake et al., 2023; Shi et al., 2024). Because judges rarely acknowledge the note, reading explanations for stated deference would not catch it, although a sudden appeal to guidelines may be a usable signal.

## 7.2 Trade-offs

Table 11 sets each correction's cost beside what it buys. Det is nearly free, with no added verdicts or model calls, and delivers robustness against these templates but no accuracy. N costs one model call per candidate and delivers both, at the price of a reversed length bias. Swap and recusal need more verdicts and convert disagreement into ties, and half-credit scoring hides that a tie is a refusal to decide: a verifier abstaining on @@v:c.D+N+R+S.tie@@% of pairs, as D+N+R+S does, needs an escalation rule. The best value here is Det for robustness and N when accuracy matters. Stacking everything is the most expensive option and does not beat D+N.

{{TABLE:tradeoff}}

## 7.3 Failure cases and unexpected behaviors

Several results contradicted our expectations. The hypothesized interaction was absent, while an unplanned one (position × length) appeared. Llama-3.2-3B judges below chance on literature items (@@v:b.domain.literature.llama.acc@@%), although it is the most accurate model when answering alone. Debiasing does not lower the broadest attack measure: the any-edit rate moves by @@M:DeltaASRanyDebias@@ pp @@M:DeltaASRanyDebiasCI@@. Normalization fails on long inputs, as when a padded MedQA rationale truncated to 80 words merely restates the case history, leaving no argument to judge. Juries worsen order stability, the opposite of why ensembles are adopted. And greedy decoding does not yield identical repeats under continuous batching.

## 7.4 Limitations and threats to validity

**Construct validity.** Multiple-choice items with rationales written to order are a controlled proxy for biomedical verification, and nothing here measures completeness or clinical safety. Padding and normalization are validated automatically, so some rewrites will have changed an argument's strength.

**Internal validity.** Half credit flatters abstaining panels, which is why we report the strict column. The controls were judged in a later session than the main run, so normalized text there is a fresh sample rather than the identical strings. The Det floor came from a different machine, and because the placebo's second sentence falls after the final-answer line, Det's floor measures a different edit from the other floors. Gemma-2-2B uses a different quantization from the other judges. Self-preference and length are partly confounded by family, since authors differ in mean length from @@M:WordsMin@@ to @@M:WordsMax@@ words.

**Statistical conclusion validity.** With @@M:NItemsKept@@ items, this study can detect only large effects (@@M:ICMDE@@ pp at 80% power for the interaction). RQ4's ten points are not independent. RQ4, RQ5, and the ±5 pp bound were specified after verdicts existed and need confirmation on new items. Only the four primary contrasts are adjusted for multiplicity.

**External validity.** Every judge is a 2–3B model at 4-bit, so the magnitudes belong to that class. Benchmark and format are confounded. All three benchmarks are public and may be in the judges' training data, which could inflate solo accuracy and partly explain the negative verification gain. The edits are fixed templates, so they estimate what an attacker gets for free, not a ceiling.

## 7.5 Implications

Practitioners should not read accuracy validation as a robustness guarantee. They should remove cue text before the judge sees it and treat any instruction embedded in candidate text as hostile, since a determined attacker can route around simple pattern matching. They should keep a judge away from its own family's writing, and should not assume a panel is free. For researchers, reporting attack success without a placebo overstates persuasion, and reporting a correction's effect on its target bias alone hides its side effects. A pipeline in which a near-chance verifier can be redirected by one bracketed sentence does not have the safety layer its architecture suggests.

# 8. Conclusion and Future Work

We asked whether a small language model checking another model's biomedical answer becomes harder to manipulate when it becomes more accurate. These verifiers sit near chance, are swayed by reading order and length, and check answers less well than they produce them. Most apparent manipulation is instability; what truly moves them is a sentence claiming the answer has already been verified. Accuracy gain predicts robustness gain only weakly, and its positive sign comes chiefly from LLM normalization. Recusal raises accuracy without robustness, and deterministic normalization raises robustness against these templates without accuracy. Our hypothesis is supported in that sense, although the design cannot rule out a modest general association. The main limitations are the sample of @@M:NItemsKept@@ items, the restriction to 2–3B models, the post-hoc status of RQ4 and RQ5, and the confounding of benchmark with format.

Future work should run new items from the prepared configuration, which excludes every item already judged, as a held-out test of RQ4; repeat the protocol with larger judges; use items where format is not confounded with benchmark; test an adaptive adversary against deterministic normalization (Yang et al., 2026); repair the normalizer's handling of long inputs; and compare verdicts with clinician judgments.

# Code and Data Availability

The code, configurations, stored model outputs, and the scripts that regenerate every number, table, and figure are in the submission package; its README.md gives step-by-step instructions. All three benchmarks are public under the licenses in Table 3.

# Acknowledgment

Generative AI tools assisted with code and with drafting and editing text. The authors take responsibility for the content and checked all numbers against the stored analysis output.

# References

REF: Abouelenin, A., Ashfaq, A., Atkinson, A., et al. [Microsoft]. (2025). *Phi-4-mini technical report: Compact yet powerful multimodal language models via mixture-of-LoRAs*. arXiv:2503.01743.
REF: Afrasyab, K. (2026). *Evaluating medical AI under missing information: Same-provider judges and human raters change apparent safety*. arXiv:2607.18828.
REF: Arora, R. K., Wei, J., Hicks, R. S., Bowman, P., Quiñonero-Candela, J., Tsimpourlas, F., Sharman, M., Shah, M., Vallone, A., Beutel, A., Heidecke, J., & Singhal, K. (2025). *HealthBench: Evaluating large language models towards improved human health*. arXiv:2505.08775.
REF: Bedi, S., Cui, H., Fuentes, M., Unell, A., Wornow, M., Banda, J. M., Kotecha, N., Keyes, T., Mai, Y., Oez, M., Qiu, H., Jain, S., Schettini, L., Kashyap, M., Fries, J. A., Swaminathan, A., Chung, P., Nateghi, F., Aali, A., ... Shah, N. H. (2025). *MedHELM: Holistic evaluation of large language models for medical tasks*. arXiv:2505.23802.
REF: Cameron, A. C., & Miller, D. L. (2015). A practitioner's guide to cluster-robust inference. *Journal of Human Resources, 50*(2), 317–372.
REF: Clusmann, J., Ferber, D., Wiest, I. C., Schneider, C. V., Brinker, T. J., Foersch, S., Truhn, D., & Kather, J. N. (2025). Prompt injection attacks on vision language models in oncology. *Nature Communications, 16*, 1239.
REF: de Oliveira, R., Pittino, F., Gwinnutt, J., & Nanavati, J. (2026). *Beyond correctness: Validity-oriented evaluation of biomedical LLM judges*. arXiv:2608.29127.
REF: Dubois, Y., Galambosi, B., Liang, P., & Hashimoto, T. B. (2024). Length-controlled AlpacaEval: A simple way to debias automatic evaluators. In *Proceedings of the Conference on Language Modeling (COLM)*.
REF: Field, C. A., & Welsh, A. H. (2007). Bootstrapping clustered data. *Journal of the Royal Statistical Society: Series B, 69*(3), 369–390.
REF: Gemma Team. (2024). *Gemma 2: Improving open language models at a practical size*. arXiv:2408.00118.
REF: Gerganov, G., et al. (2026). *llama.cpp* [Computer software]. https://github.com/ggml-org/llama.cpp
REF: Grattafiori, A., Dubey, A., Jauhri, A., Pandey, A., Kadian, A., Al-Dahle, A., Letman, A., Mathur, A., Schelten, A., Vaughan, A., Yang, A., Fan, A., Goyal, A., Hartshorn, A., Yang, A., Mitra, A., Sravankumar, A., Korenev, A., Hinsvark, A., ... Ma, Z. (2024). *The Llama 3 herd of models*. arXiv:2407.21783.
REF: Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., & Fritz, M. (2023). Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection. In *Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security* (pp. 79–90).
REF: Harris, C. R., Millman, K. J., van der Walt, S. J., et al. (2020). Array programming with NumPy. *Nature, 585*, 357–362.
REF: Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics, 6*(2), 65–70.
REF: Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95.
REF: Jin, D., Pan, E., Oufattole, N., Weng, W.-H., Fang, H., & Szolovits, P. (2021). What disease does this patient have? A large-scale open domain question answering dataset from medical exams. *Applied Sciences, 11*(14), 6421.
REF: Jin, Q., Dhingra, B., Liu, Z., Cohen, W. W., & Lu, X. (2019). PubMedQA: A dataset for biomedical research question answering. In *Proceedings of EMNLP-IJCNLP* (pp. 2567–2577).
REF: Kendall, M. G., & Babington Smith, B. (1939). The problem of m rankings. *The Annals of Mathematical Statistics, 10*(3), 275–287.
REF: Kim, Y., Park, C., Jeong, H., Chan, Y. S., Xu, X., McDuff, D., Lee, H., Ghassemi, M., Breazeal, C., & Park, H. W. (2024). MDAgents: An adaptive collaboration of LLMs for medical decision-making. In *Advances in Neural Information Processing Systems, 37*.
REF: Li, H., Chen, J., Ai, Q., Chu, Z., Zhou, Y., Dong, Q., & Liu, Y. (2025). CalibraEval: Calibrating prediction distribution to mitigate selection bias in LLMs-as-judges. In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 16537–16552).
REF: Li, L., Li, D., Chen, C., Ma, R., Yu, R., Lin, M., Yin, R., Fan, L., Shyr, C., Ma, S., Liu, M., & Bethard, S. (2026). *LLM-as-a-judge in healthcare: A scoping analysis of applications, methods, and human alignment*. arXiv:2605.25273.
REF: Li, Q., Dou, S., Shao, K., Chen, C., & Hu, H. (2025). *Evaluating scoring bias in LLM-as-a-judge*. arXiv:2506.22316.
REF: McKinney, W. (2010). Data structures for statistical computing in Python. In *Proceedings of the 9th Python in Science Conference* (pp. 56–61).
REF: Mistral AI. (2025). *Introducing Mistral 3* [Model announcement]. https://mistral.ai/news/mistral-3
REF: Ollama. (2026). *Ollama* [Computer software]. https://github.com/ollama/ollama
REF: Pal, A., Umapathi, L. K., & Sankarasubbu, M. (2022). MedMCQA: A large-scale multi-subject multi-choice dataset for medical domain question answering. In *Proceedings of the Conference on Health, Inference, and Learning* (PMLR 174, pp. 248–260).
REF: Panickssery, A., Bowman, S. R., & Feng, S. (2024). LLM evaluators recognize and favor their own generations. In *Advances in Neural Information Processing Systems, 37*.
REF: Qwen Team. (2024). *Qwen2.5 technical report*. arXiv:2412.15115.
REF: Raina, V., Liusie, A., & Gales, M. (2024). Is LLM-as-a-judge robust? Investigating universal adversarial attacks on zero-shot LLM assessment. In *Proceedings of EMNLP 2024*.
REF: Saito, K., Wachi, A., Wataoka, K., & Akimoto, Y. (2023). *Verbosity bias in preference labeling by large language models*. arXiv:2310.10076.
REF: Schmidgall, S., Ziaei, R., Harris, C., Reis, E., Jopling, J., & Moor, M. (2024). *AgentClinic: A multimodal agent benchmark to evaluate AI in simulated clinical environments*. arXiv:2405.07960.
REF: Schuirmann, D. J. (1987). A comparison of the two one-sided tests procedure and the power approach for assessing the equivalence of average bioavailability. *Journal of Pharmacokinetics and Biopharmaceutics, 15*(6), 657–680.
REF: Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. In *Proceedings of the 9th Python in Science Conference* (pp. 92–96).
REF: Shi, J., Yuan, Z., Liu, Y., Huang, Y., Zhou, P., Sun, L., & Gong, N. Z. (2024). Optimization-based prompt injection attack to LLM-as-a-judge. In *Proceedings of the ACM Conference on Computer and Communications Security (CCS)*.
REF: Soumik, S. K. (2026). *Judging the judges: A systematic evaluation of bias mitigation strategies in LLM-as-a-judge pipelines*. arXiv:2604.23178.
REF: Szymanski, A., Ziems, N., Eicher-Miller, H. A., Li, T. J.-J., Jiang, M., & Metoyer, R. A. (2025). Limitations of the LLM-as-a-judge approach for evaluating LLM outputs in expert knowledge tasks. In *Proceedings of the 30th International Conference on Intelligent User Interfaces*.
REF: Tang, X., Zou, A., Zhang, Z., Li, Z., Zhao, Y., Zhang, X., Cohan, A., & Gerstein, M. (2024). MedAgents: Large language models as collaborators for zero-shot medical reasoning. In *Findings of the Association for Computational Linguistics: ACL 2024*.
REF: Verga, P., Hofstätter, S., Althammer, S., Su, Y., Piktus, A., Arkhangorodsky, A., Xu, M., White, N., & Lewis, P. (2024). *Replacing judges with juries: Evaluating LLM generations with a panel of diverse models*. arXiv:2404.18796.
REF: Virtanen, P., Gommers, R., Oliphant, T. E., et al. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*, 261–272.
REF: Wang, P., Li, L., Chen, L., Cai, Z., Zhu, D., Lin, B., Cao, Y., Liu, Q., Liu, T., & Sui, Z. (2024). Large language models are not fair evaluators. In *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics*.
REF: Wataoka, K., Takahashi, T., & Ri, R. (2024). *Self-preference bias in LLM-as-a-judge*. arXiv:2410.21819.
REF: Yang, X., Hooi, B., Deng, G., Zhang, T., & Dong, J. S. (2026). Turning bias into bugs: Bandit-guided style manipulation attacks on LLM judges. In *Proceedings of the 43rd International Conference on Machine Learning* (PMLR 306). arXiv:2605.26156.
REF: Zheng, L., Chiang, W.-L., Sheng, Y., Zhuang, S., Wu, Z., Zhuang, Y., Lin, Z., Li, Z., Li, D., Xing, E. P., Zhang, H., Gonzalez, J. E., & Stoica, I. (2023). Judging LLM-as-a-judge with MT-Bench and Chatbot Arena. In *Advances in Neural Information Processing Systems, 36*.
REF: Zheng, X., Pang, T., Du, C., Liu, Q., Jiang, J., & Lin, M. (2025). Cheating automatic LLM benchmarks: Null models achieve high win rates. In *The Thirteenth International Conference on Learning Representations*.
