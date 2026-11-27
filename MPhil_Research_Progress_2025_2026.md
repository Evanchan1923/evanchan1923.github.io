# MPhil Research Progress Summary (October 2025 – November 2026)

> **用途：** UNSW MPhil Research Progress Review (RPR)、research proposal、supervisor meeting 和后续学术材料的事实记录。  
> **状态说明：** 本文根据截至 2026 年 10 月底至 11 月初提供的信息整理。未来活动保留为 *planned / scheduled*；未公布的结果保留为 *pending*。

## 1. 研究背景与整体方向

- **学校及学位：** University of New South Wales (UNSW)，Master of Philosophy (MPhil)。
- **入学时间：** 2025 年 10 月。
- **研究领域：** Speech processing、automatic speech recognition (ASR)、dysarthric speech recognition，以及相关的 speech production errors 和 synthetic speech。
- **总体研究目标：** 在有限数据条件下改善 dysarthric ASR，尤其关注 severe dysarthria 的识别表现。
- **论文研究结构：** 三个相互关联但可以独立评估的方向：ASR adaptation、production error correction、synthetic speech augmentation。RQ1 是当前最成熟、已有实质实验成果的主要方向。

## 2. 研究时间线

| 时间 | 活动与成果 | 进展状态 |
|---|---|---|
| **2025 年 10 月** | 开始 UNSW MPhil；逐步明确 speech processing / dysarthric ASR 方向。 | 已完成 |
| **2025 年 10 月–2026 年 2 月** | 研读 ASR、dysarthric speech、synthetic speech 的相关文献；学习和运行 pretrained speech / synthetic speech models；逐步形成 literature review 和技术基础。 | 已开展 |
| **2026 年 2 月** | 将本科 thesis 的研究扩展为 conference paper，向 **Interspeech 2026** 投稿 *Using Phonological-Level Wav2Vec2 for Mandarin Automatic Mispronunciation Detection and Diagnosis*。 | 论文后续获 main-track 接收 |
| **2026 年 3 月–10 月** | 参加 **Speech Accessibility Project Challenge 2 (SAPC2)**，团队项目中承担大部分技术开发与实验工作；研究 utterance-level CER regression 指导的 WavLM weighted fine-tuning。 | Challenge 截止；最终排名待公布 |
| **2026 年 5 月** | 开展/推进 Mandarin humorous homophone recognition and disambiguation 相关论文工作（具体投稿日期尚未确认）。 | 论文后续获 ISCSLP 2026 main-track 接收 |
| **2026 年 10 月** | 在 Interspeech 2026 进行 mispronunciation / phonological-level 相关工作的 poster presentation（按本人提供的时间）。 | 已展示 |
| **2026 年 10 月底–11 月初** | 将 SAPC2 使用的主要方法整理为 ICASSP 2027 正式论文 *Error-Aware Regression-Guided Fine-Tuning for Dysarthric Speech Recognition*。 | **已投稿；审稿中** |
| **2026 年 11 月 15 日（计划）** | 在 ISCSLP 2026 进行 Mandarin homophone 工作的 oral presentation。 | 计划进行，尚未标记为已完成 |
| **NeurIPS Workshop（具体日期待确认）** | SAPC2 工作计划进行 workshop presentation；workshop 本身不提供该工作的 archival paper，因此另外提交 ICASSP 正式论文。 | 计划展示；最终展示情况待确认 |

> **时间线核对备注：** 2026 年 5 月与第二篇研究相关，但尚未确认是启动、完成还是投稿的准确日期。该信息在正式表格中应按实际记录调整。

## 3. 论文和学术成果

### 3.1 Interspeech 2026 — First Author，Accepted

**Title:** *Using Phonological-Level Wav2Vec2 for Mandarin Automatic Mispronunciation Detection and Diagnosis*

- **会议：** Interspeech 2026, Main Track。
- **作者贡献：** First author。
- **来源：** 由本科毕业论文进一步扩展和完善，2026 年 2 月投稿。
- **研究内容：** 将 phonological-level representations 用于 Mandarin mispronunciation detection and diagnosis。
- **学术交流：** 2026 年 10 月 poster presentation（根据本人陈述）。
- **与 MPhil 的关联：** 积累 speech production / phonological modelling、错误分析方面的研究经验，为 RQ2 提供相关基础；**不应说这篇论文已经解决 dysarthric production error correction**。

### 3.2 ISCSLP 2026 — Equal-contribution Second Author，Accepted

**Title:** *Mandarin Humorous Homophone Recognition and Disambiguation in Automatic Speech Recognition*

- **会议：** ISCSLP 2026, Main Track。
- **作者贡献：** Second author，equal contribution。
- **研究内容：** Mandarin homophone recognition and disambiguation in ASR。
- **学术交流：** 2026 年 11 月 15 日计划 oral presentation。
- **与 MPhil 的关联：** 增加 ASR recognition ambiguity、linguistic disambiguation、error correction 方面的研究积累；与 RQ2 有方法和问题层面的联系，但研究对象与 dysarthric speech 不同。

### 3.3 ICASSP 2027 — First Author，Submitted / Under Review

**Title:** *Error-Aware Regression-Guided Fine-Tuning for Dysarthric Speech Recognition*

- **会议：** ICASSP 2027。
- **作者贡献：** First author。
- **状态：** **Submitted / Under Review**，不写为 accepted 或 published。
- **来源：** 将 SAPC2 challenge 中开发的主要方法转化为正式、可归档的 conference paper。
- **核心方法：**
  1. 使用 regression model 预测**当前 utterance 的 character error rate (CER)**。
  2. 根据 predicted CER 对 ASR fine-tuning 样本施加不同训练权重。
  3. 使预测错误率更高（更难识别）的语音样本获得更大的训练权重，反之则减小权重。
  4. 目标是改善 dysarthric ASR，特别关注 severe dysarthria。
- **与 MPhil 的关联：** 直接支持 RQ1，是当前最成熟的技术贡献。

**关键技术准确性：** regression 的预测目标是 **utterance-level CER**，而非直接预测 clinical intelligibility 或 severity。较高的 predicted CER 可以用于识别困难样本，但 **CER ≠ clinical intelligibility score**。如果训练权重由预测分数预先计算后保持不变，也不能未经核实称为每步动态更新或严格的 end-to-end joint training。

## 4. SAPC2 Challenge 参与情况

- **项目：** Speech Accessibility Project Challenge 2 (SAPC2)。
- **时间：** 2026 年 3 月至 10 月底。
- **合作形式：** 团队项目。
- **个人角色：** 承担了约 **80–90%** 的实际技术工作（本人估计），涵盖主要模型开发、训练、实验与评估；用于正式 RPR 时可以写作 *led most of the technical development and experimentation within the team*，不必给出未经第三方核实的精确百分比。
- **表现：** Challenge 期间系统在 leaderboard 上**持续保持 Top 5 左右的排名**；最终排名仍待公布，不能写成最终获得 Top 5 名次。
- **成果转化：** Challenge 方法整理为 ICASSP 2027 已投稿论文。
- **Workshop：** 相关工作计划在 NeurIPS Workshop 展示；按照本人描述，workshop 不会提供该工作的 archival paper，因此 ICASSP submission 是正式论文渠道。

## 5. MPhil Research Questions 与当前进度

### RQ1 — Dysarthric ASR Adaptation Across Intelligibility Levels

**研究问题：** 如何让 ASR 更好地适应不同 intelligibility levels，特别是 severe dysarthric speech？

**背景逻辑：** Dysarthric speakers 间的语音特征差异较大，speaker-independent generalisation 不稳定，尤其在严重受损语音上更困难。Personalisation 和 severity-aware training 是应对这些困难的重要策略，但并不意味着 generalisation 根本不可能。

**当前研究方法：** WavLM + utterance-level CER regression + regression-guided weighted fine-tuning。

**当前进度：** 已有 SAPC2 方法开发、训练与评估，以及 ICASSP 2027 paper submission。后续 proposal 中可进一步设计 matched baselines、severity-stratified evaluation、ablation 和 speaker-independent testing。

**写作注意：** 如果研究问题写作 *continuous intelligibility scores*，需要与实际 CER-regression target 区分。更准确的技术表述为 *error-aware / regression-guided weighting*；intelligibility/severity 是关注的评价维度，而非 regression target 本身。

### RQ2 — Dysarthric Speech Production Error Correction

**研究问题：** 如何识别并纠正 dysarthric ASR transcript 中与 speech production 相关的错误，并减少 hallucination 和 over-correction？

**可能方向：** Speech attributes、LLM-based correction、acoustic/linguistic evidence 等；这些是**候选方法，不是已确定技术路线**。

**当前进度：** 初步文献阅读、部分相关模型运行与技术探索；**尚未进行系统性实验**。

**写作注意：** Speech production errors 和 ASR recognition errors 是不同概念；intended-word recovery 和 verbatim transcription 也有不同目标，后续需明确任务定义和评价方式。

### RQ3 — Synthetic Speech for Dysarthric ASR Augmentation

**研究问题：** 如何利用 synthetic speech 扩充训练数据并改善 dysarthric ASR，特别是对 severe speakers 的表现？

**技术范围：** 允许探索不同的 synthetic speech generation methods；**不预设 TTS 是唯一或必需方案**。

**评价重点：** Synthetic speech quality，以及 synthetic data 对真实 dysarthric speech 上 downstream ASR performance 的影响。

**当前进度：** 初步 literature review，学习并运行过部分 synthetic speech models；**尚未开展系统性 augmentation 实验**。

## 6. Literature Review 与 Research Proposal

- 持续整理 dysarthria assessment / detection、speech production errors、dysarthric datasets（包括 UASpeech、TORGO）、traditional ASR、neural/SSL ASR、personalisation/severity-aware adaptation、LLM-based correction 和 synthetic speech augmentation 等研究。
- 已形成三个互相关联、但不要求整合为单一 end-to-end system 的研究问题。
- Literature Review 的目标不是宣称现有工作完全失败，而是通过已有研究的局限自然引出：
  1. Severe speech 的有效 ASR adaptation；
  2. Production-related transcription error correction 的可靠性；
  3. Synthetic speech augmentation 的代表性及实际收益。
- 2026 年 11 月计划提交 Research Proposal，并在 RPR 中陈述目标、方法、资源、时间线与 preliminary results。

## 7. 初步后续研究计划（Proposal Timeline）

| 阶段 | 计划时间 | 工作重点 |
|---|---|---|
| 数据与 baseline 准备 | 2026 Nov–2027 Feb | 数据访问（含 SAPC DUA renewal）、speaker splits、common ASR baselines |
| **Milestone 1 — ASR Adaptation** | 2027 Mar–Jun | Regression-guided weighted fine-tuning、对照与分组评估 |
| **Milestone 2 — Production Error Correction** | 2027 Jul–Oct | 分析 production-related errors；探索并评价候选纠错方案 |
| **Milestone 3 — Synthetic Speech Augmentation** | 2027 Sep–Dec | 探索合成数据生成、质量及 downstream ASR 收益 |
| 研究整合与论文撰写 | 2028 Jan–Mar | Consolidation、thesis drafting、supervisor review、revision |
| Thesis submission | 2028 Apr | 目标提交时间 |

> 以上为研究计划，不代表已完成的里程碑。Milestone 2 和 3 在 2027 年 9–10 月存在计划内重叠。

## 8. RPR B2 / B3 的叙述重点

### B2 — Research Progress

重点解释**过去一年实际做了什么、如何推进研究问题与阶段性目标**：

- 初期的文献调研和模型技术准备；
- 将本科研究扩展成 Interspeech 投稿；
- SAPC2 dysarthric ASR 实验的主要开发工作；
- Utterance-CER regression-guided WavLM weighting 方法及 ICASSP paper submission；
- RQ2/RQ3 当前仍在文献和初步模型探索阶段；
- 三个 RQ 和未来阶段计划的逐步形成。

### B3 — Impact and Engagement

重点陈述**可核实的学术成果和交流活动**：

- Interspeech 2026 first-author main-track paper — **accepted**；2026 年 10 月 poster；
- ISCSLP 2026 equal-contribution second-author main-track paper — **accepted**；2026 年 11 月 15 日 oral **scheduled**；
- ICASSP 2027 first-author dysarthric ASR paper — **submitted / under review**；
- SAPC2 international challenge — 团队系统阶段性 leaderboard Top 5，**final result pending**；
- NeurIPS Workshop presentation — **planned / scheduled**，根据实际会议情况更新。

## 9. 尚需确认或更新的事项

1. ICASSP 2027 的**准确投稿日期**和最终审稿结果。
2. ISCSLP 2026 论文在 2026 年 5 月的具体节点（启动、完成、投稿等）。
3. SAPC2 **最终排名**以及 NeurIPS Workshop 实际 presentation 时间和状态。
4. 2026 年 11 月 15 日 ISCSLP oral 是否已完成（完成后再从 *scheduled* 改为 *presented*）。
5. RQ1 的 regression-weight calculation/update 机制、实验对照与性能数据，以便更精确地描述方法创新和结果。

---

## 10. 简短英文总述（可供后续修改）

Since commencing my MPhil at UNSW in October 2025, I have developed my research direction in speech processing and dysarthric automatic speech recognition. My initial work involved reviewing the literature, studying pretrained speech and synthetic speech models, and extending earlier research on Mandarin mispronunciation detection into a first-author paper accepted at Interspeech 2026. I also contributed equally as second author to a paper on Mandarin homophone recognition accepted at ISCSLP 2026. From March to October 2026, I led most of the technical development and experimentation for our team's Speech Accessibility Project Challenge 2 system. The work employed utterance-level character error rate prediction to guide weighted fine-tuning of WavLM and was developed into a first-author paper submitted to ICASSP 2027. Together, these activities have helped establish three MPhil research directions: dysarthric ASR adaptation, production-related transcript correction, and synthetic speech augmentation. The first direction has produced substantive experimental work, while the latter two remain at the literature-review and preliminary model-exploration stages.
