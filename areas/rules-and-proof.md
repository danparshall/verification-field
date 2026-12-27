# Rule content and sufficient proof

[← All areas](../README.md)

What exactly should be checked, and how sure is sure enough. Covers definitions, computing thresholds and whether they stay valid as methods improve, what to restrict or exempt, which claims to verify first, how much evasion would matter, and acceptable error rates, delay, cost and coverage for a verification system as a whole.

21 problems:

- [treaty-01](#treaty-01): Keeping compute thresholds valid as AI methods improve (Analyzed)
- [treaty-02](#treaty-02): Choosing what to measure and count as a stand-in for danger (Posed)
- [treaty-03](#treaty-03): Knowing which AI risks compute limits can control, and how long (Analyzed)
- [treaty-04](#treaty-04): Defining which chips, factories and data centers the rules cover (Analyzed)
- [treaty-05](#treaty-05): Deciding how much computing can safely stay small, hidden or unmonitored (Analyzed)
- [treaty-06](#treaty-06): Agreeing how much certainty of compliance an agreement requires (Posed)
- [treaty-07](#treaty-07): Evaluate the options for how surely and quickly to detect violations (Analyzed)
- [treaty-08](#treaty-08): Designing a complete verification system and showing that it is sound (Analyzed)
- [treaty-09](#treaty-09): Giving enough evidence of compliance without exposing secrets (Analyzed)
- [treaty-10](#treaty-10): Turning AI policy goals into precise rules that can be checked (Analyzed)
- [treaty-11](#treaty-11): Finding verification methods suited to domestic AI regulation (Analyzed)
- [treaty-12](#treaty-12): Deciding which claims about AI are most worth verifying first (Analyzed)
- [treaty-13](#treaty-13): Choosing which AI activities an agreement restricts, verifies or exempts (Analyzed)
- [treaty-14](#treaty-14): Evaluate the options for which AI activities to restrict or allow (Analyzed)
- [treaty-15](#treaty-15): Defining which AI systems are dangerous enough to trigger controls (Analyzed)
- [treaty-16](#treaty-16): Defining which military uses of AI to limit (Posed)
- [treaty-17](#treaty-17): Holding AI progress to an agreed speed limit or pause (Analyzed)
- [treaty-18](#treaty-18): Setting limits on the growth of chips and robots (Analyzed)
- [treaty-19](#treaty-19): Deciding which details of the checking methods should be public (Posed)
- [treaty-20](#treaty-20): Agreeing on shared meanings for key AI terms (Posed)
- [treaty-21](#treaty-21): Deciding how long a halt must last and what ends it (Posed)

<a id="treaty-01"></a>

## treaty-01: Keeping compute thresholds valid as AI methods improve

Many proposed rules apply only above a set amount of training computing. Better methods keep lowering the computing needed for a given ability; sources estimate about three times less each year, with cheaper hardware on top. Reusing models, copying abilities into smaller ones and cheap fine-tuning also produce strong models below the line. A fixed threshold therefore stops covering the dangerous cases, however well it is checked. Sources ask for regular review and quick revision, but updates tend to lag, and simply lowering the line would catch many harmless systems. It is not known when an advance makes an agreed threshold obsolete, how fast efficiency improves for each kind of AI system, or how to set a sound updating rule.

**What progress would look like.** A published method for updating a compute threshold from measured efficiency gains, tested against several past years of AI progress.

**Status: Analyzed.** Ansari (2026) analyzes how efficiency gains and model reuse outdate fixed limits, and notes that the EU AI Act allows updates but gives no formula. No updating method has been tested against past years of AI progress.

**Bears on:** compliance

**Read first**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Keeping verification valid as AI and hardware change](field-readiness.md#readiness-11): Advances in AI methods can make both the agreed computing threshold and the checks built around it obsolete, so the two must be revised together.
- [Forecasting the computing trends that governance relies on](field-readiness.md#readiness-13): Setting and updating a computing threshold requires forecasts of how quickly better methods reduce the computing needed for a given ability.
- [Agreeing who sits on the governing council and how it votes](institutions.md#institutions-11): Limits on training must be revised as AI methods improve, so the council's membership and vetoes decide whether revisions come in time.
- [Evaluate the options for voting on and amending an agreement's rules](institutions.md#institutions-12): Limits based on computing go out of date as methods improve, so an agreement needs voting rules that allow quick revision without letting members weaken it.
- [Removing dangerous abilities from models so that they stay removed](models-and-use.md#models-13): Cheap further training can restore removed abilities or strengthen small models, so rules based only on large training runs may miss the resulting danger.
- [Protecting algorithmic secrets and restricted know-how](secrets.md#secrecy-10): If better training methods can be kept from spreading, a computing threshold stays meaningful for longer; if they leak, it must be lowered sooner.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): A computing threshold works only if a model's total computing can be checked independently, and that check is worth building only while the threshold still tracks danger.
- [Stopping users from copying a model through its answers](secrets.md#secrecy-11): Copying a strong model into a smaller one takes little computing, so if copying cannot be stopped, limits based on training computing miss capable models.

<a id="treaty-02"></a>

## treaty-02: Choosing what to measure and count as a stand-in for danger

Rules need something measurable that stands in for danger. Training computing is used today because it is simple to state, but it is a rough guide to what a model can do. Smaller models can beat larger ones, and computing spent when a model is used can add abilities that current thresholds do not capture. Nobody can confidently predict abilities before training. It is not known which properties best signal risk, what number to set, or what to count: only training, or also data preparation, fine-tuning, use, and every specialized part of a model. One draft treaty calls many of its own numbers best guesses. If the measure does not track danger, perfect verification would check the wrong thing.

**What progress would look like.** A published test of how well several candidate measures, each with a stated counting rule, predict dangerous abilities across past models, including reasoning and distilled models.

**Status: Posed.** Open Problems in Technical AI Governance asks which system properties best indicate risk, and a draft treaty by Scher et al. (2025) calls many of its numbers best guesses. No test compares how well candidate measures predict dangerous abilities.

**Bears on:** compliance

**Read first**

- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Making tests of AI models measure what they are meant to measure](models-and-use.md#models-01): Computing is used as a stand-in for danger partly because tests of ability are weak; better tests would change what rules should measure.
- [A standard way to count training computing](workload-kind.md#workload-10): Deciding which computing should count as a sign of danger must come with a standard way of counting it, or developers can exploit the ambiguity.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): A measure chosen for rules is useful only if outsiders can check it, and training computing is still mostly reported by developers themselves.

<a id="treaty-03"></a>

## treaty-03: Knowing which AI risks compute limits can control, and how long

Some proposals verify AI agreements through chips, partly because algorithms and data are harder to track. This works best if the most dangerous AI keeps needing large-scale computing, and how long that will last is intensely disputed. Sources say compute limits cannot reliably reach small, low-compute models, or small-scale use of models that anyone can download. Violations are also expected to get easier as chips multiply and methods improve. One study finds that at lower computing limits, stopping cheating at monitored sites and stopping unmonitored build-ups of new chips stay workable, but finding hidden computing does not. One report thinks limits probably cannot hold indefinitely. Knowing which risks they reach, and for how long, shows what else is needed.

**What progress would look like.** A published analysis showing, for each major AI risk, how much a set of compute controls reduces it at several falling thresholds.

**Status: Analyzed.** Koopmanschap & Barten (2026) analyze which enforcement measures stay workable as computing limits fall, and find that detecting hidden computing does not. They do not show, risk by risk, how much compute controls would help.

**Bears on:** compliance

**Read first**

- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Forecasting the computing trends that governance relies on](field-readiness.md#readiness-13): How long limits on computing can control the most dangerous AI depends on forecasts of how much computing such AI will need.
- [Removing dangerous abilities from models so that they stay removed](models-and-use.md#models-13): Limits on computing cannot reach small-scale changes to freely available models, so removing dangerous abilities before release may have to cover that gap.
- [Deciding how long a halt must last and what ends it](rules-and-proof.md#treaty-21): A halt enforced through computing limits can last only as long as those limits still control the dangerous kinds of AI.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Decentralized Training of Foundation Models in Heterogeneous Environments](https://doi.org/10.48550/arxiv.2206.01288) · Binhang Yuan, Yongjun He, Jared Quincy Davis et al., 2022

<a id="treaty-04"></a>

## treaty-04: Defining which chips, factories and data centers the rules cover

Tracking and inspection rules need exact definitions of an AI chip, a data center, a chip factory and its equipment. Ideally they cover all hardware that could enable a serious violation and nothing else. There is no clean line: popular AI chips have large non-AI uses, and designs will change. Past export controls were rewritten after chips just outside the criteria proved nearly as useful. Consumer gaming chips are a hard case. Slow connections to their memory and to other chips restrict them, but large-scale training on them may become possible, while covering them would intrude on ordinary users. Options include exemption, registration or bans. Older chips and convertible data centers are also unsettled. Even an imperfect definition could make evasion harder.

**What progress would look like.** A published definition of covered chips and sites, tested against real products including consumer chips, with counts wrongly included and wrongly missed.

**Status: Analyzed.** Rahman (2026) simulates how a chip-count rule could be evaded and proposes adding a memory threshold. No published definition has been tested against a range of real products, including consumer chips, with counts of wrong inclusions and misses.

**Bears on:** compliance

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Verifying how many AI chips factories make](chip-supply.md#supply-02): Inspectors can count factory output only once the rules say which chips and factories are covered, and a definition is useful only if it can be checked during production.
- [Covering existing and consumer chips that lack built-in controls](chip-supply.md#supply-11): Whether consumer and older chips fall under the rules is a question of definition, and the available ways to cover them show which definitions are workable.
- [Making inference-only chips that cannot practically be used for training](hardware-limits.md#controls-02): Rules that treat chips for running models differently from chips for training need a definition, which depends on how bad at training a chip can really be made.
- [Stopping restricted features on lower-tier chips from being unlocked](hardware-limits.md#controls-15): Rules that sort chips by their features fail if owners can turn hidden features back on, so definitions must say whether a switched-off feature counts as absent.
- [Deciding which chips need built-in controls](hardware-limits.md#controls-17): Deciding which chips must carry built-in controls and defining which chips the rules cover are linked: both must avoid gaps without reaching ordinary users' devices.
- [Making consumer graphics chips less useful for large-scale AI](hardware-limits.md#controls-26): Consumer graphics chips are a hard case when defining which chips rules cover; making them clearly worse for large AI work would make the line easier to draw.
- [Predicting whether companies will evade or move away from computing rules](institutions.md#institutions-07): Which chips and data centers a rule covers shapes what companies switch to, and past chip rules were rewritten after products just outside the limits proved nearly as useful.
- [Checking that installed chips have required features and lack restricted ones](trusted-chips.md#trusted-03): Inspectors can check chip features only once the rules say exactly which chips are covered, and those definitions are useful only if inspectors can check them.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Decentralized Training of Foundation Models in Heterogeneous Environments](https://doi.org/10.48550/arxiv.2206.01288) · Binhang Yuan, Yongjun He, Jared Quincy Davis et al., 2022
- [Heterogeneous Low-Bandwidth Pre-Training of LLMs](https://doi.org/10.48550/arxiv.2601.02360) · Yazan Obeidi, Amir Sarfi, Joel Lidin, Paul Janson, Eugene Belilovsky, 2026

<a id="treaty-05"></a>

## treaty-05: Deciding how much computing can safely stay small, hidden or unmonitored

An agreement must decide what verification can leave out: small clusters and operators, and hardware that stays hidden. If a perfect system covers 80% of a party's hardware, how worried should the other side be about the rest? One report says there is no short answer; it depends on the political reasons for the agreement. What the remainder could do is also unsettled: small or scattered sites might train together, and some dangerous work might need little computing. Proposed size cutoffs range from about 16 H100 equivalents to many thousands. One source thinks leaving about 1% of world computing unknown is enough for a stable deal; another warns that even small amounts could be dangerous.

**What progress would look like.** A published estimate of the harm possible at several levels of small, hidden or unmonitored computing, with the size cutoff and sites covered that each implies.

**Status: Analyzed.** Rahman (2026) simulates large training runs split across clusters below proposed size cutoffs, and the draft treaty by Scher et al. (2025) justifies a cutoff of 16 H100 equivalents. Harm at several levels of unmonitored computing has not been estimated.

**Bears on:** completeness (covert)

**Read first**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Finding and counting the AI chips that already exist](chip-supply.md#supply-01): How complete a count of existing chips can be decides how much stays unknown, and the agreed tolerance for unknown computing decides how complete the count must be.
- [Gathering scattered chips into a few monitored sites](chip-supply.md#supply-10): The size below which sites may stay unmonitored decides how many scattered chips must be moved, and the difficulty of moving them affects where that line can be set.
- [Deciding which chips need built-in controls](hardware-limits.md#controls-17): Leaving some chips without built-in controls is acceptable only if the computing they provide is small enough to be safely left unmonitored.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Decentralized Training of Foundation Models in Heterogeneous Environments](https://doi.org/10.48550/arxiv.2206.01288) · Binhang Yuan, Yongjun He, Jared Quincy Davis et al., 2022
- [Heterogeneous Low-Bandwidth Pre-Training of LLMs](https://doi.org/10.48550/arxiv.2601.02360) · Yazan Obeidi, Amir Sarfi, Joel Lidin, Paul Janson, Eugene Belilovsky, 2026

<a id="treaty-06"></a>

## treaty-06: Agreeing how much certainty of compliance an agreement requires

No agreement in history has been perfectly verifiable. The parties to an AI agreement must therefore decide how sure they need to be that the other side complies. Technical evidence narrows the range, but political actors decide how much remaining risk to accept, weighing certainty against time, cost and security risks. This matters because AI may be so valuable strategically that states require significant certainty, and without reliable enough verification there might be no agreement. One source says full certainty is never reached, and confidence can only be built up from independent measures. Another says it is much harder to show that something does not exist than that it does.

**What progress would look like.** A draft agreement or negotiating text that states the level of confidence in compliance the parties require.

**Status: Posed.** Harack et al. (2025) ask how certain the checking party must be, and note that certainty trades off against time, cost and security. No draft agreement or negotiating text is known to state a required level of confidence.

**Bears on:** all about equally

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- Strategy · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [How much work must be rechecked to catch cheating](declared-work.md#declared-02): The certainty the parties demand sets how much work must be rechecked, and the cost of rechecking shows them what that certainty costs.
- [Showing that a cluster ran nothing beyond its declared work](declared-work.md#declared-18): A cluster can probably never be shown with full certainty to have done nothing extra, so parties must decide how much doubt they accept.
- [Knowing which kinds of AI agreement could be verified and enforced](field-readiness.md#readiness-07): Whether an agreement counts as verifiable depends on how much certainty its parties demand, and what is verifiable limits how much certainty they can ask for.
- [Showing convincingly that a country has no secret AI infrastructure](hidden-projects.md#covert-06): The absence of secret sites can never be fully proved, so the parties must decide how much certainty is enough and which mix of evidence would provide it.
- [How well past arms control found secret weapons programs](hidden-projects.md#covert-10): The past record of finding and missing secret weapons programs shows how much uncertainty states have lived with, which can guide how much certainty an AI agreement should require.
- [Finding terms that rival and essential states would accept](institutions.md#institutions-01): How much certainty of compliance states demand decides which terms they would accept, and the terms on offer decide how much certainty is worth demanding.
- [Finding abilities that a developer or model deliberately hides](models-and-use.md#models-02): Tests cannot prove that a dangerous ability is absent, so parties must decide how much remaining doubt about hidden abilities they will accept.
- [Knowing what tests of an AI model have missed](models-and-use.md#models-30): Testing can never show that every weakness was found, so parties need to decide how much remaining uncertainty they can accept.
- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): How sure states must be that rivals comply depends on how much a rival could gain by cheating, which also decides whether an agreement stays stable.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): The certainty that parties agree to require shapes when ambiguous evidence justifies more access or a formal finding of violation.
- [Showing that a chip has no hidden backdoor](trusted-chips.md#trusted-01): No method can prove a chip has no backdoor, so the parties must decide how much leftover doubt about hardware they will accept.

<a id="treaty-07"></a>

## treaty-07: Evaluate the options for how surely and quickly to detect violations

Before choosing how certain to be, parties need to compare the options: how large a violation each would catch, how likely, how quickly, with how many false alarms and at what cost. One report says faster checking usually costs proportionally more, and past some point extra speed adds little. Yet a banned training run found only after the model is trained and copied gives information, not a warning. Nuclear inspection offers a comparison: it aims for a 90–95% chance of detection for the most sensitive material, but critics dispute its timing and the quantities it looks for. It is unclear whether inspection for AI would be as affordable. Sources differ on how much cost states would accept.

**What progress would look like.** A published comparison of several assurance levels for one verification design, giving detection probability, delay, false alarm rate, equipment, staff and cost for each.

**Status: Analyzed.** Shavit (2023) calculates the chip samples and inspectors needed for one detection probability and deadline, and Nuclear Arms Control Verification and Lessons for AI Treaties examines the nuclear trade-offs. Several assurance levels for one design, with false alarms and costs, remain uncompared.

**Bears on:** cost

**Read first**

- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- Attestation · Y.M., 2026, community discussion paper
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Strategy · R.D., 2026, community discussion paper
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [How much work must be rechecked to catch cheating](declared-work.md#declared-02): How much work must be rechecked depends on the violation size, detection chance and speed chosen, and the cost of rechecking limits which choices are affordable.
- [Telling honest errors and differences apart from cheating](declared-work.md#declared-08): How well honest errors can be told from cheating sets the false alarm rate, which parties must weigh against speed and certainty of detection.
- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): Whether states gain by cheating depends on how quickly and surely cheating is detected, so detection speed and the stability of the agreement must be studied together.
- [Judging how well nuclear and other regimes fit AI](institutions.md#institutions-10): Nuclear inspection offers ready-made targets for how surely and quickly to detect cheating, but whether those targets suit AI depends on how alike the two cases are.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): The accepted rate of false alarms determines how many unclear cases arise, and the cost of resolving them affects how sensitive checks should be.
- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): A response deters only if cheating is found in time to act, so detection speed and the choice of penalties have to be planned together.
- [Detecting hidden changes in manufactured chips](trusted-chips.md#trusted-02): How many chips must be taken apart depends on the chance of detection and the cost the parties choose, and the cost of close inspection limits those choices.
- [The performance cost of confidential computing for large AI workloads](trusted-chips.md#trusted-19): Comparing options for checking an agreement requires knowing their cost, including how much protected computing slows large AI workloads.
- [Estimating operations performed from power, chip-hours and other outside measurements](workload-kind.md#workload-07): The size of the errors in outside estimates of computing determines how large a violation can be caught, how surely, and with how many false alarms.

<a id="treaty-08"></a>

## treaty-08: Designing a complete verification system and showing that it is sound

Given an AI treaty, what inspection system would it need, and how could anyone show that it works? No single method is expected to be enough, so real systems would combine many. Missing are a full design, with a stated claim, adversary, evidence and decision rules, and an argument that its checks together enforce the rule. Combining helps only if the methods' weaknesses are independent, and small violations or accepted errors in several parts can add up. Many sources want systems that withstand well-resourced states. One says this need not be the goal at first; defenses can be added steadily. Another sets out six layers of checks.

**What progress would look like.** One complete published design for a specific agreement, with a stated adversary, decision rules and combined error margin, that has passed an independent adversarial review.

**Status: Analyzed.** Baker et al. (2025) set out six layers of checks, and Cankaya (2026) drafts a system design with a stated adversary. Neither gives a combined error margin or a proof that the parts work together, and no independent adversarial review is reported.

**Bears on:** all about equally

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How Should We 'Inspect' Artificial Intelligence?](https://www.uu.se/en/centre/alva-myrdal/collaboration-and-outreach/blog---amc-insights/archive/2026-06-16-how-should-we-inspect-artificial-intelligence) · Leklem, Maheshwari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Strategy · R.D., 2026, community discussion paper
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Judging which verification mechanisms are feasible and most promising](field-readiness.md#readiness-06): A complete verification system must be assembled from methods that work, so honest ratings of each method's feasibility are an input to its design.
- [Building working verification systems before an agreement needs them](field-readiness.md#readiness-08): Building an end-to-end verification system needs an overall design with a stated goal, and building one tests whether that design is sound.
- [Showing convincingly that a country has no secret AI infrastructure](hidden-projects.md#covert-06): A complete system must cover undeclared sites as well as declared ones, so it needs a convincing mix of evidence that nothing is hidden.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): A verification design assumes certain access for inspectors, so it works only if states grant those rights and are willing to use them.

<a id="treaty-09"></a>

## treaty-09: Giving enough evidence of compliance without exposing secrets

Verification must show that parties comply, yet it must also protect commercial and national-security secrets. Sources say these needs pull against each other. It is open what level of openness about AI research to aim for, and whether only limited agreements are possible where security concerns are extreme. Who does the checking matters too. A state or international body can inspect another state's activities itself, which gives more reliable information. Or it can rely on a go-between, such as a national regulator, which the party being checked is likely to prefer because it helps protect secrets. One source expects that better mechanisms will allow strong checking with less intrusion.

**What progress would look like.** A published comparison of several disclosure levels for one agreement type, showing what each reveals and how much assurance it gives.

**Status: Analyzed.** Harack et al. (2025) analyze trade-offs between transparency and security, including direct or indirect checking and delayed disclosure. Abdelghafar and Kulp (2026) measure leakage from technical data releases, but no one compares disclosure levels for one type of agreement.

**Bears on:** tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Proposals · R.D., 2026, community discussion paper
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Strategy · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checking declared work when code, data and weights stay secret](declared-work.md#declared-11): What can be checked while code, data and weights stay secret determines how much openness an agreement must demand from its parties.
- [Verifying that other states enforce the agreement at home](institutions.md#institutions-24): Relying on another state's own regulator protects secrets better than direct inspection, but only works if outsiders can confirm that the regulator does its job.
- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): Checks that reveal only whether rules were kept would ease the conflict between strong evidence and secrecy that otherwise limits which agreements are possible.
- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): How far military and other sensitive sites can be checked without exposing secrets decides whether agreements covering them can be more than limited.
- [Protecting algorithmic secrets and restricted know-how](secrets.md#secrecy-10): Openness about research helps show compliance but also spreads useful methods, so the level of openness agreed must reflect what needs protecting.
- [Keeping computations secret while able to prove them completely later](trusted-chips.md#trusted-24): Work that stays secret but can be fully proven later would ease the conflict between showing compliance and protecting secrets.
- [Proving facts about computing use without revealing the workload](workload-kind.md#workload-04): Proofs that reveal only a fact about computing use could ease the conflict between showing compliance and protecting secrets, which negotiators must otherwise settle by compromise.

<a id="treaty-10"></a>

## treaty-10: Turning AI policy goals into precise rules that can be checked

Before compliance can be checked, an agreement's goals usually have to be turned into technical rules about models, data or code. One source says this precision is needed for checks that are automated or fully protect privacy. For many governance efforts the translation is missing. Simple rules, such as a cap on training computing or a benchmark score, may not capture goals like preventing harmful abilities. Broad rules leave loopholes, so an inspector may not know whether a workload complies. Fine-grained rules need more complicated and intrusive checks. Suggestions include vetted lists of code and data, and closer work between policymakers and technical experts.

**What progress would look like.** A trial in which independent reviewers apply one published rule set to the same sample workloads, reporting how often they agree and what they miss.

**Status: Analyzed.** Aarne and Petrie (2025) map types of agreement onto claims that a chip-based device could check. No trial has had independent reviewers apply one rule set to the same workloads and reported how often they agree.

**Bears on:** compliance

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Strategy · R.D., 2026, community discussion paper
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Cryptographic proofs of AI computation cheap and exact enough to use](declared-work.md#declared-10): A cryptographic proof can only show a precisely stated technical claim, so policy goals must first be turned into rules of that kind.
- [Making hardware refuse work outside an approved list or plan](hardware-limits.md#controls-04): Hardware can enforce only precise technical rules, so policy goals must first be translated into rules a machine can apply, and hardware limits show how precise they must be.
- [Writing rules against misuse that a chip can check itself](hardware-limits.md#controls-06): A chip can enforce a rule by itself only if the policy goal has been turned into a precise technical test, which may not be possible for many goals.
- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): Approving workloads means applying policy goals to actual code and models, which is hard until those goals are written as precise rules that can be checked.
- [Confirming that a model follows an agreed behavior specification](models-and-use.md#models-07): An agreed description of model behavior must be turned into precise, checkable rules before anyone can confirm that a model follows it.
- [Finding and removing harmful, biased or unlicensed content in huge training datasets](models-and-use.md#models-11): Screening data at scale needs precise criteria for what is forbidden, which policy goals about harmful or unlicensed content do not yet supply.
- [Deciding what standard reports on AI systems should contain](models-and-use.md#models-26): Standard reports help check compliance only if policy goals are turned into specific technical facts that a report can state.
- [Checking software that all parties can trust](monitoring-equipment.md#equipment-17): Checking software can only test rules stated precisely, so turning policy goals into exact rules decides what the software must do.
- [Checking that a known cluster runs no work a rule bans](workload-kind.md#workload-03): Inspectors can check a cluster for banned work only if the ban is written precisely enough to apply to what a computer actually runs.
- [Which confidential AI claims can cryptography check, and at what cost?](secrets.md#secrecy-03): Cryptographic checks need rules stated as exact technical claims, so the precision of an agreement's rules limits which of them can be checked privately.

<a id="treaty-11"></a>

## treaty-11: Finding verification methods suited to domestic AI regulation

National rules on AI also need verification, and it is not known which methods suit that setting best. The United States AI Executive Order required developers to report training computing, use of biological sequence data and safety-test results, but specified no methods for verifying the reports. Companies are less able than states to tamper with their own chips, so auditors placed inside them, using existing hardware, might be enough. Still, developers are assumed willing to get around rules if they can do so unseen.

**What progress would look like.** A published mapping from each reporting duty in one national rule to a verification method, its assurance and its burden on developers.

**Status: Analyzed.** Heim et al. (2024) work out how cloud providers could help check developers' computing use under national rules. No mapping links each reporting duty to a verification method, and auditors placed inside companies remain an untested idea.

**Bears on:** all about equally

**Read first**

- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- Attestation · Y.M., 2026, community discussion paper
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Piloting verification in working facilities before a treaty depends on it](field-readiness.md#readiness-09): Domestic rules and voluntary company checks offer a cooperative setting for trying out methods, and such trials show which methods suit national regulation.
- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): National rules on AI need both legal powers to demand evidence and checking methods suited to companies; neither works well without the other.
- [Deciding what standard reports on AI systems should contain](models-and-use.md#models-26): Domestic rules that require developers to report on their systems need both a clear list of what to report and ways to check that it is true.
- [Overseeing AI developers that run their own data centers](workload-kind.md#workload-12): Domestic regulators need checks that work on developers who run their own data centers, where no independent computing provider can confirm their reports.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): National rules based on training computing rely on developers' own reports, so they need an independent way to check the total.

<a id="treaty-12"></a>

## treaty-12: Deciding which claims about AI are most worth verifying first

Verification has to start from a clear claim, but there is no settled list. Candidates include that no training took place, that a model's reasoning can be monitored, that training data or computing stayed within limits, and the promises developers already make in their own safety frameworks. Each needs a precise definition, a justification and a judgment of whether it can be checked. Some ideas of safety are too disputed between states to serve. Effort is limited, so the claims also need ranking. Workshop participants voted on importance and on what is realistic within 24 months, but how to rank the targets remained a question.

**What progress would look like.** A published ranking of precisely defined claims, with stated criteria for importance, feasibility and intrusiveness, reviewed by several expert groups.

**Status: Analyzed.** Participants in a community workshop scored possible claims by importance and by realism within 24 months. The claims were not all precisely defined, and no ranking with stated criteria has been reviewed by several expert groups.

**Bears on:** all about equally

**Read first**

- Workshop · J.P., 2026, community discussion paper
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- Neutrality · Y.M., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Strategy · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026

**Related problems**

- [Agreeing on what is unsolved and who works on it](field-readiness.md#readiness-05): A shared research agenda depends on which claims about AI most need checking, because that ranking decides which unsolved technical problems deserve effort first.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): An early phase needs a few claims that are both valuable and practical to check, so ranking claims helps decide what the first steps should be.
- [Verifying that a developer followed its safety case](models-and-use.md#models-23): Promises developers already make about safety are candidates for early verification, and how well they can be checked affects how high they should rank.
- [Judging which verification mechanisms are feasible and most promising](field-readiness.md#readiness-06): Ranking which claims to verify first depends on which checking methods are feasible, and the ranking shows which methods deserve effort.

<a id="treaty-13"></a>

## treaty-13: Choosing which AI activities an agreement restricts, verifies or exempts

An agreement could govern chip production, training, research, deployment or the behavior of finished models. One major report calls the choice of stage, and of which activities must be verified, a key political question, and says the same of how far to focus on upstream resources such as hardware. The choice decides what verification has to look at. One source wants rules that prevent concrete harm and otherwise leave beneficial uses free. Some rules may be unwelcome because of their economic or military costs. For example, one source expects AI revenue to come almost entirely from running models, not from training them.

**What progress would look like.** A draft agreement text that lists which AI activities are restricted, which are exempt and which must be verified.

**Status: Analyzed.** The draft treaty by Scher et al. (2025) proposes limits on training, chips and research, with exceptions for narrow uses. It is one group's proposal: key definitions are left to annexes, and no states have negotiated it.

**Bears on:** all about equally

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Strategy · R.D., 2026, community discussion paper
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Finding terms that rival and essential states would accept](institutions.md#institutions-01): Which activities an agreement restricts or exempts affects whether rival states would join, and what they would accept limits that choice.
- [Knowing which kinds of AI agreement could be verified and enforced](field-readiness.md#readiness-07): Parties choosing which activities to restrict need to know which of those restrictions could actually be verified and enforced.
- [Converting existing clusters so they can only serve approved models](hardware-limits.md#controls-01): An agreement that restricts training but leaves AI services running needs a practical way to hold existing clusters to running approved models.

<a id="treaty-14"></a>

## treaty-14: Evaluate the options for which AI activities to restrict or allow

Sources suggest many rules: banning especially dangerous models or uses, capping model size, limiting research that makes AI more capable or cheaper to train, or allowing only the running of trained models. They also name drawbacks. Burdens on computing access could have economic costs, and research bans are challenging when know-how is widespread. One paper on verifying research limits leaves open which research to restrict. Another found no structured way to judge which combination of policies works best or where proposals might fail. It offers a partial answer: a taxonomy of which sub-problems each proposal addresses and where enforceability breaks down first. This matters because, one source says, which rules get negotiated will largely depend on their verifiability.

**What progress would look like.** A published side-by-side comparison of candidate rule sets, including research limits, stating for each the harms prevented, gaps, cost and what must be verified.

**Status: Analyzed.** Koopmanschap and Barten (2026) classify which sub-problems policy proposals address and where enforcement fails first, and Harack et al. (2025) compare families of agreements. Harms prevented, gaps and costs of rival rule sets, including research limits, are not compared side by side.

**Bears on:** all about equally

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [How Should We 'Inspect' Artificial Intelligence?](https://www.uu.se/en/centre/alva-myrdal/collaboration-and-outreach/blog---amc-insights/archive/2026-06-16-how-should-we-inspect-artificial-intelligence) · Leklem, Maheshwari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checking training, research and other varied work, not only inference](declared-work.md#declared-05): Each kind of work that can be checked is one more activity an agreement could allow under checks and need not ban.
- [Judging which verification mechanisms are feasible and most promising](field-readiness.md#readiness-06): Which AI activities can sensibly be restricted depends on which checking methods can really be built, and the restrictions under discussion show which methods matter most.
- [Knowing which kinds of AI agreement could be verified and enforced](field-readiness.md#readiness-07): Choosing which AI activities to restrict requires knowing which of those restrictions could be checked and enforced, since a rule nobody can check gives little assurance.
- [Converting existing clusters so they can only serve approved models](hardware-limits.md#controls-01): Allowing only the running of existing models is one candidate rule, and it is a real option only if existing clusters can be converted cheaply so that they cannot train.
- [Making inference-only chips that cannot practically be used for training](hardware-limits.md#controls-02): A rule that allows running models but not training them would be simpler to check if chips existed that cannot practically train.
- [Detecting banned AI research](hidden-projects.md#covert-15): Choosing which AI research to restrict should depend on which bans could actually be checked, and the choice made decides what inspectors would have to detect.
- [How well penalties and incentives would keep people out of banned research](hidden-projects.md#covert-16): A ban on some AI research is worth more if penalties and incentives keep most people out of it, so their likely effect should inform which research to restrict.
- [Verifying what data and methods a model was trained with](models-and-use.md#models-10): Whether to ban certain training data or methods depends partly on whether outsiders can confirm that a model was trained without them.
- [Telling training, inference and non-AI work apart from observable signals](workload-kind.md#workload-01): Allowing only the running of existing models is a workable rule only if inspectors can tell that activity apart from training.
- [Deciding what must be solved before limits on AI are lifted](institutions.md#institutions-04): What must be solved before limits are lifted affects which activities to keep allowing, such as safety research that needs experiments.
- [Protecting algorithmic secrets and restricted know-how](secrets.md#secrecy-10): If research insights cannot be kept secret, limiting which research is allowed becomes the main defense, so this bears on which activities to restrict.

<a id="treaty-15"></a>

## treaty-15: Defining which AI systems are dangerous enough to trigger controls

Some rules would apply when a system reaches a dangerous ability, not when it uses a given amount of computing. States have not yet defined such risk levels or agreed on a response to each. One source says no earlier definition captured danger to whole societies without also covering many systems that are not dangerous in this way. Another source's draft definition of AI may be broad enough to catch spellcheck. The danger level may also depend on what other nations have, so it shifts over time. Combinations of many AIs, and new abilities of AI agents, also need covering. One source says clear lines tied to abilities would let policymakers respond on evidence as new abilities emerge, not only react.

**What progress would look like.** A published list of danger levels, each with a test and a proposed response, tried on real and hypothetical systems including combinations of AIs.

**Status: Analyzed.** Harack et al. (2025) analyze definitions of systemically dangerous AI, and Covert AI Projects (AI 2040) offers a baseline for AI that would undermine a deal. No list of danger levels with tests and responses has been tried on real systems.

**Bears on:** compliance

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026

**Related problems**

- [Making tests of AI models measure what they are meant to measure](models-and-use.md#models-01): Rules triggered by dangerous abilities can only be applied if tests measure those abilities reliably, and tests need the rules to say which abilities and levels matter.
- [Finding abilities that a developer or model deliberately hides](models-and-use.md#models-02): A rule triggered by dangerous abilities fails if those abilities can be hidden during testing, so what tests can rule out limits how the trigger can be written.
- [Measuring what AI agents can do and what risks they pose](models-and-use.md#models-24): Rules on dangerous AI must cover new abilities of agents and groups of agents, which requires reliable ways to measure them.
- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): Clear danger levels let states agree in advance on a proportionate response to each, instead of arguing after something is found.

<a id="treaty-16"></a>

## treaty-16: Defining which military uses of AI to limit

Future agreements could limit some AI-enabled weapons, or require that they be used only for defense. One source suggests that special chip hardware might one day verify that a weapon's AI is set up only for defense, though it calls this among its most speculative ideas. That depends on telling defense from offense, which is tricky: it is unclear which strikes inside an adversary's territory would still count as defensive. It is also debated which AI-enabled weapons could create major problems through mistakes or misuse. One major report expects controls to be more likely for such weapons, but leaves that debate outside its scope. States would have to define which devices an agreement covers.

**What progress would look like.** A published shortlist of AI-enabled weapons or uses that merit controls, with definitions that independent experts apply consistently to borderline cases.

**Status: Posed.** Aarne and Petrie (2025) ask how to tell defensive from offensive uses, and Harack et al. (2025) leave the choice of weapons outside their scope. A shortlist of weapons or uses, with definitions tested on borderline cases, is missing.

**Bears on:** compliance

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Related problems**

- [Writing rules against misuse that a chip can check itself](hardware-limits.md#controls-06): Limits on military AI may turn on purpose, such as defense or offense, which a chip may be unable to recognize, so definitions and technical means must fit together.
- [Keeping hardware guarantees in force inside military AI systems](hardware-limits.md#controls-21): Hardware guarantees inside weapons need an agreed definition of what military AI may do, and limits such as defense-only use need some technical means of being guaranteed.
- [Verifying military limits that inspecting military sites cannot settle](institutions.md#institutions-25): Which military uses are limited determines where violations could occur, and uses that could be hidden in civilian sites may be impractical to limit.
- [Verifying AI in mobile deployments, such as weapons](models-and-use.md#models-05): Limits on military AI must define which devices and uses are covered, and only limits that can be checked on the device itself can be verified there.
- [Confirming that a model follows an agreed behavior specification](models-and-use.md#models-07): A rule that military AI be set up only for defense needs a way to confirm that a model follows that agreed behavior.

<a id="treaty-17"></a>

## treaty-17: Holding AI progress to an agreed speed limit or pause

Some proposals would slow or pause advanced AI to leave more time for safety work. Verification would then have to show that each side keeps to the limit, but how to turn a "speed limit" or pause into something that can be checked is an open question. One plan warns that progress may be hard to predict from computing and staff, hard to measure, and fast by default. Caps on computing are easy to check but may control progress inaccurately. Requiring a strong safety argument for each project may be more accurate but hard to judge. That plan says going too fast risks losing control of AI, and going too slowly risks the deal failing before safety work is done.

**What progress would look like.** A published definition of a pause or speed limit in measurable terms, with a proposed check and an estimate of its accuracy.

**Status: Analyzed.** The AI 2040 Verification Plan weighs computing caps against project-by-project safety arguments, and Scher et al. (2025) draft a halt using computing thresholds. How accurately any such measure tracks or limits AI progress has not been estimated.

**Bears on:** compliance

**Read first**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026

**Related problems**

- [Verifying that known AI clusters are switched off and stay off](declared-work.md#declared-21): A pause in AI progress needs something that can be checked, and confirming that known computers are off is one blunt way to do it.
- [Forecasting the computing trends that governance relies on](field-readiness.md#readiness-13): A speed limit on AI needs a way to predict and measure progress, including how much computing and automated research would speed it up.
- [Judging whether a developer's safety case is good enough](models-and-use.md#models-06): One way to hold AI progress to a safe pace is to require a strong safety argument for each project, which works only if reviewers can judge those arguments.
- [Resuming training under joint monitoring after an AI slowdown](declared-work.md#declared-22): A slowdown that lets some training continue needs joint monitoring that can hold resumed training to the agreed pace.
- [Estimating a model's abilities from outside, without the developer's help](models-and-use.md#models-29): Estimating a developer's AI abilities from outside would help show whether each side is keeping to an agreed pace of progress.

<a id="treaty-18"></a>

## treaty-18: Setting limits on the growth of chips and robots

A country could join an agreement, build up its capacity to make AI chips, and then leave with a head start. One plan also warns that if a deal slows only software, hardware progress might cause most of the remaining danger. It proposes letting the numbers of robots and AI chips double about every six months from 2032, with companies bidding for permits. Measuring what is capped may be difficult, especially for robots. More computing also means more to verify, so a lower cap may be needed. One source says a chip quota would likely raise computing prices and could draw political opposition. One draft treaty suggests limits that allow old chips to be replaced but prevent stockpiling.

**What progress would look like.** A published model comparing several growth and stock limits by time to break out, economic cost and remaining risk.

**Status: Analyzed.** The AI 2040 Verification Plan proposes tradable permits that let chips and robots double about every six months, and Scher et al. (2025) discuss production limits. No model compares several limits by breakout time, economic cost and remaining risk.

**Bears on:** compliance

**Read first**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Verifying how many AI chips factories make](chip-supply.md#supply-02): A cap on the growth of chip numbers can be enforced only if factory output can be verified, and the cap decides how exact that check must be.
- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): A state could build up chip capacity inside an agreement and then leave with a head start, so growth limits are one way to keep the agreement stable.

<a id="treaty-19"></a>

## treaty-19: Deciding which details of the checking methods should be public

The technical details of verification mechanisms can be published or kept secret. Publishing them lets outsiders test them for flaws and helps rival parties trust them. But it could also help a cheating party find ways to fool them, above all if the methods go into use before their weaknesses are fixed. One report suggests a mix, with some details publicly vetted and others kept confidential, so that both known and unknown mechanisms deter violations. Another wants the checking systems built in the open as far as possible, with rewards for finding flaws, while the contents of some model tests stay private. Which details belong on which side is not settled.

**What progress would look like.** A published analysis for one verification mechanism that sorts its details into public and confidential, with reasons tested by an independent attack team.

**Status: Posed.** Baker et al. (2025) raise the choice between openness and secrecy and suggest a mix. Nobody is known to have sorted one mechanism's details into public and confidential and had an attack team test the reasons.

**Bears on:** tooling

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Publishing how checks work helps outsiders spot abuse of power, but may also help cheaters, so openness has to be weighed against security.
- [Trusting a verifier's hidden tests without revealing them](models-and-use.md#models-22): Deciding which checking methods to publish must weigh the trust gained by showing tests against the help this gives a party trying to cheat.
- [Network monitoring devices simple enough for rival states to trust](monitoring-equipment.md#equipment-11): Rivals can trust a network monitor more easily if its design is public, but publishing it may also show a cheater how to get around it.
- [Finding hidden flaws in checking equipment from manufacture to use](monitoring-equipment.md#equipment-14): Publishing the designs of checking equipment would help each side look for hidden flaws, but could also help a cheater find ways to fool it.
- [Checking software that all parties can trust](monitoring-equipment.md#equipment-17): Publishing checking software lets all parties look for flaws and build trust, but may also show a cheater how to fool it.
- [Making chip designs and design tools open enough to check](trusted-chips.md#trusted-05): Opening chip designs lets rivals look for hidden flaws, so how much can be opened limits how public the checking methods can be.
- [Using confidential computing to check the verification code itself](trusted-chips.md#trusted-25): The more verification code is made public, the less it needs hidden checking; what stays secret must be shown trustworthy in some other way.

<a id="treaty-20"></a>

## treaty-20: Agreeing on shared meanings for key AI terms

Terms such as "AI Security", "trustworthiness", "control" and "alignment" are widely used but often lack precise, consistent definitions, and different communities read them differently. One source says shared terms could speed learning and coordination, and that clearer terms could make future AI laws and policies more precise and consistent. It suggests surveys of how researchers, policymakers and industry use the terms, reviews of unclear wording in existing AI laws, and tests of whether new definitions improve understanding. Some differences are real disagreements about ideas or goals, so they should be documented, not defined away.

**What progress would look like.** A published survey of how researchers, policymakers and industry use key AI terms, with proposed definitions tested for whether they improve understanding.

**Status: Posed.** AI Security Priorities: A Field-Wide Agenda calls for surveys of how key terms are used, a shared glossary and tests of new definitions. None of these is reported as done.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Related problems**

- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Countries can adopt matching AI rules only if key terms mean the same thing in each country's laws.
- [Deciding what standard reports on AI systems should contain](models-and-use.md#models-26): Standard reports on AI systems can be compared only if terms such as trustworthiness and control have agreed meanings.

<a id="treaty-21"></a>

## treaty-21: Deciding how long a halt must last and what ends it

One draft treaty would halt advanced AI development until it is no longer catastrophically dangerous. How long that takes is uncertain, because experts disagree about how hard it is to make AI systems reliably do what is intended (the alignment problem). A pause of about five years might reduce risk substantially but might not be enough. The conditions for lifting restrictions also remain open to debate. Candidates include an alignment research field with a years-long record of success, agreement that its methods work, and strong controls on misuse and spread. The draft says leaders should weigh risks and benefits for different lengths of pause.

**What progress would look like.** A published set of conditions for ending a halt, each with a test for whether it is met, compared across several lengths of pause.

**Status: Posed.** The draft treaty by Scher et al. (2025) names candidate conditions for ending a halt and says they remain open to debate. Tests for whether each condition is met, and a comparison across lengths of pause, are missing.

**Bears on:** all about equally

**Read first**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Also raised or discussed in**

- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Related problems**

- [Resuming training under joint monitoring after an AI slowdown](declared-work.md#declared-22): Rules on when a halt ends decide when training may resume, and ready monitoring gives an option between a full halt and no limits.
- [Deciding what must be solved before limits on AI are lifted](institutions.md#institutions-04): What must be solved before limits are lifted determines how long a halt lasts and which conditions should end it.
- [Knowing which AI risks compute limits can control, and how long](rules-and-proof.md#treaty-03): A halt enforced through computing limits can last only as long as those limits still control the dangerous kinds of AI.
