# Kind and amount of computing

[← All areas](../README.md)

What sort of work a known cluster is doing (training, inference, non-AI) and how much computing it used. Covers workload classification, power and other physical signals used to recognize work, usage metering, counting operations, adding up a model's total training computing, information cloud providers hold, and disguising or splitting work to look smaller or different.

10 problems:

- [workload-01](#workload-01): Telling training, inference and non-AI work apart from observable signals (Started)
- [workload-03](#workload-03): Checking that a known cluster runs no work a rule bans (Analyzed)
- [workload-04](#workload-04): Proving facts about computing use without revealing the workload (Started)
- [workload-06](#workload-06): Learning what computing is used for without exposing private workloads (Started)
- [workload-07](#workload-07): Estimating operations performed from power, chip-hours and other outside measurements (Started)
- [workload-08](#workload-08): Building on-chip meters that count computing (Analyzed)
- [workload-09](#workload-09): Independently verifying the total computing behind a model (Analyzed)
- [workload-10](#workload-10): A standard way to count training computing (Posed)
- [workload-11](#workload-11): Linking cloud accounts reliably to real people and organizations (Analyzed)
- [workload-12](#workload-12): Overseeing AI developers that run their own data centers (Posed)

<a id="workload-01"></a>

## workload-01: Telling training, inference and non-AI work apart from observable signals

An inspector may know where a cluster is but not whether it is training a model, running one, or doing other science. Candidate signals include power, heat, sound, electromagnetic emissions, network traffic and chip activity. It is not known which tell the most. Separating the work is hard because large training runs and other AI work use the same basic arithmetic, and reinforcement learning includes long stretches that look like inference. Most published tests used the authors' own workloads on few kinds of hardware, so results may not carry over to real or mixed data centers, or to newer chips and models. Sources disagree: some say training and inference can be told apart now, others that even detailed power data is not reliable.

**What progress would look like.** Published error rates, by signal, for separating training, inference and non-AI work on production workloads and on chip types not used to build the classifier.

**Status: Started.** Gargiulo and Kulp (2026) classified AI and non-AI work from one GPU's power draw, and Rahman and Tajdari (2026) separated training from other work on nine GPU types. Results on production workloads, large clusters and unseen chip types are missing.

**Bears on:** correctness; completeness (declared)

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- Workshop · J.P., 2026, community discussion paper
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Giving researchers shared hardware, data and test sites](field-readiness.md#readiness-03): Finding out which signals separate training from other work requires tests on varied real hardware, which most researchers cannot do without shared clusters and data.
- [Making inference-only chips that cannot practically be used for training](hardware-limits.md#controls-02): If chips could not practically train models, inspectors would have less need to tell training from other work by outside signals; if they can, those signals matter more.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Unusual computing activity could trigger an inspection automatically, but only if outside signals can reliably show what kind of work a site is doing.
- [Trustworthy analog sensors for AI chips](monitoring-equipment.md#equipment-12): Knowing which physical signals separate training from other work tells sensor builders what to measure, and trusted sensors are needed to use those signals in practice.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Allowing only the running of existing models is a workable rule only if inspectors can tell that activity apart from training.
- [Converting existing clusters so they can only serve approved models](hardware-limits.md#controls-01): Converting clusters so they can only run approved models would reduce the need to recognize training from outside signals; reliable recognition would make conversion less necessary.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [An Execution Fingerprint Dictionary for HPC Application Recognition](https://doi.org/10.1109/cluster48925.2021.00092) · Thomas Jakobsche, Nicolas Lachiche, Aurelien Cavelan, Florina M. Ciorba, 2021
- [Characterization of high-resolution AI data center training workloads on single and multiple GPU nodes](https://doi.org/10.1038/s41597-026-07496-6) · Ahmed Abd Elaziz Elsayed, Abdullah Azhar Al-Obaidi, Hany E. Z. Farag, 2026
- [Power Profile Monitoring and Tracking Evolution of System-Wide HPC Workloads](https://doi.org/10.1109/icdcs60910.2024.00018) · Ahmad Maroof Karimi, Naw Safrin Sattar, Woong Shin, Feiyi Wang, 2024
- [Recognizing HPC Workloads Based on Power Draw Signatures](https://doi.org/10.1109/candarw53999.2021.00053) · Sven Kohler, Lukas Wenzel, Max Plauth et al., 2021
- [The MIT Supercloud Workload Classification Challenge](https://doi.org/10.1109/ipdpsw55747.2022.00122) · Benny J. Tang, Qiqi Chen, Matthew L. Weiss et al., 2022
- [Using Malware Detection Techniques for HPC Application Classification](https://doi.org/10.1109/scw63240.2024.00222) · Thomas Jakobsche, Florina M. Ciorba, 2024

<a id="workload-03"></a>

## workload-03: Checking that a known cluster runs no work a rule bans

An agreement may allow flexible use of a known data center while banning some work, such as large training runs or dangerous development. Categories like training and inference are too coarse for many rules. AI chips are general processors, one chip alone may seem to just multiply matrices, and the purpose of a workload is difficult to define in a program. Once records from many chips are combined, simple properties, such as how many were linked, look fairly easy; understanding what a computation means is harder. A violation might hide behind records that look compliant. One source wants a concrete auditing procedure, with a nonconfidential version tested by competing teams. Another says checks should not leak model weights or code.

**What progress would look like.** A written auditing procedure that checks named rules from many-chip records, with published detection rates from a red-team/blue-team competition.

**Status: Analyzed.** Petrie and Aarne (2025) propose building a record of operations across many chips and checking it against rules, and discuss the limits of automated checks. No auditing procedure has been tested on many-chip records or in a red-team competition.

**Bears on:** completeness (declared); compliance

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Showing from records that the declared or required code actually ran](declared-work.md#declared-14): Judging whether a cluster ran banned work from its records requires knowing that those records show what was actually computed.
- [Detecting banned AI research](hidden-projects.md#covert-15): Some banned research would run on known, monitored computers, so checking those for forbidden work covers part of a ban and leaves small hidden efforts to other methods.
- [Verifying military limits that inspecting military sites cannot settle](institutions.md#institutions-25): Banned military work could run in civilian data centers, so limits on military AI may depend on checking that a known cluster runs nothing forbidden.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Inspectors can check a cluster for banned work only if the ban is written precisely enough to apply to what a computer actually runs.
- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): One approach looks for banned work and the other approves permitted work in advance; both need a way to judge whether a given workload follows the rules.
- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): Searching a cluster's work for violations can expose model weights and code, so operators may refuse unless the check reveals only whether the rules were kept.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Cryptomining Detection in Container Clouds Using System Calls and Explainable Machine Learning](https://doi.org/10.1109/tpds.2020.3029088) · Rupesh Raj Karn, Prabhakar Kudva, Hai Huang, Sahil Suneja, Ibrahim M. Elfadel, 2021

<a id="workload-04"></a>

## workload-04: Proving facts about computing use without revealing the workload

Computer users may want to show a verifier what they did without handing over data or code. A developer might prove how much computing a training run used, or which dataset. The owner of a large cluster might show that it ran a climate simulation and not AI training. Such proofs would let honest parties clear themselves. Sources say private auditing of training is less well explored, that similar proofs may be possible for weather, fluid or protein simulations, and that more work is needed.

**What progress would look like.** A demonstrated private proof of computing used for one realistic training run and one scientific simulation, with overhead reported.

**Status: Started.** Abdelghafar and Kulp (2026) measured how much private information leaks when facts about computing use are shown from real power and activity data, and certified one release cryptographically. Total training computing and scientific simulations are not covered.

**Bears on:** correctness; tooling

**Read first**

- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): Proving facts about computing use without showing the workload is one concrete case of a check that reveals only whether a rule was kept.
- [Which confidential AI claims can cryptography check, and at what cost?](secrets.md#secrecy-03): Showing how much computing was used, or for what, without revealing the workload is a leading use for cryptographic proofs.
- [Giving enough evidence of compliance without exposing secrets](rules-and-proof.md#treaty-09): Proofs that reveal only a fact about computing use could ease the conflict between showing compliance and protecting secrets, which negotiators must otherwise settle by compromise.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): A private proof of how much computing a training run used would let outsiders confirm a developer's reported total without seeing its code or data.
- [Learning what computing is used for without exposing private workloads](workload-kind.md#workload-06): If users could prove key facts about their computing without revealing the work, regulators would have less need to read private workloads.

<a id="workload-06"></a>

## workload-06: Learning what computing is used for without exposing private workloads

Even if a regulator knows where large-scale computing is and who is using it, it may not be able to tell what the computing is for. In principle the workloads themselves hold the answer. In practice they are hard to read: a chip sees only a sequence of very low-level instructions. Workloads also matter a great deal to their users and may contain private information, so a careless approach to monitoring could seriously harm privacy and human rights. Letting inspectors read the code would show whether work is permitted and needs little new technology, but it raises privacy and security concerns. Some usage data is hard to collect when customers rent whole machines.

**What progress would look like.** A published comparison of what usage records and code access each reveal about real workloads, and what private information each exposes.

**Status: Started.** Abdelghafar and Kulp (2026) measured what private information is exposed by power and activity records from real hardware across six verification tasks. No study compares this with what code access reveals and exposes, and the purpose of the computing is not addressed.

**Bears on:** correctness; compliance; tooling

**Read first**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Learning what computing is used for can expose private work, so methods of monitoring and legal limits on whoever sees the results must be designed together.
- [Auditing user and training data without exposing the people in it](secrets.md#secrecy-07): Learning what customers use computing for can expose personal or confidential data, so privacy-safe auditing methods decide how far regulators can look.
- [Proving facts about computing use without revealing the workload](workload-kind.md#workload-04): If users could prove key facts about their computing without revealing the work, regulators would have less need to read private workloads.
- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Laws that give cloud providers a duty to report on customers work only as far as providers can learn what the computing is for.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [An Execution Fingerprint Dictionary for HPC Application Recognition](https://doi.org/10.1109/cluster48925.2021.00092) · Thomas Jakobsche, Nicolas Lachiche, Aurelien Cavelan, Florina M. Ciorba, 2021
- [Recognizing HPC Workloads Based on Power Draw Signatures](https://doi.org/10.1109/candarw53999.2021.00053) · Sven Kohler, Lukas Wenzel, Max Plauth et al., 2021
- [The MIT Supercloud Workload Classification Challenge](https://doi.org/10.1109/ipdpsw55747.2022.00122) · Benny J. Tang, Qiqi Chen, Matthew L. Weiss et al., 2022
- [Using Malware Detection Techniques for HPC Application Classification](https://doi.org/10.1109/scw63240.2024.00222) · Thomas Jakobsche, Florina M. Ciorba, 2024

<a id="workload-07"></a>

## workload-07: Estimating operations performed from power, chip-hours and other outside measurements

A verifier could measure chips from outside and work out how many operations they performed, without trusting the operator's records. Precise estimates of this kind are unsolved. Power does not rise in step with computing, and chip-hours do not say how well the chips were used: use ranges from below 1% to around 90%, varies with workload, hardware and software, and is hard to predict for large training runs. If the verifier assumes high efficiency, honest operators may be unable to account for all their chip time. If it assumes too little, an operator could understate its work. Finer measurement tends to reduce error but needs more advanced equipment. Such checks may suit only rules that tolerate large errors.

**What progress would look like.** Published error bars for operation counts inferred from power and chip-hours on several named chips and real workloads, including under attempts to mislead.

**Status: Started.** Kimpson, Baker and Graham (2026) measured how loosely power limits hidden computing on one Nvidia A100 when the operator tries to mislead. Error bars for several chips, real mixed workloads and whole facilities, measured from outside the chip, are still missing.

**Bears on:** correctness

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Trustworthy analog sensors for AI chips](monitoring-equipment.md#equipment-12): Estimating how much computing was done from power or other outside signals needs sensors that both sides believe, and the accuracy required shapes the sensor design.
- [Evaluate the options for how surely and quickly to detect violations](rules-and-proof.md#treaty-07): The size of the errors in outside estimates of computing determines how large a violation can be caught, how surely, and with how many false alarms.
- [Building on-chip meters that count computing](workload-kind.md#workload-08): Outside measurement and counters built into chips are two routes to the same figure; better outside estimates would make new chip features less urgent.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Accurate and Convenient Energy Measurements for GPUs: A Detailed Study of NVIDIA GPU’s Built-In Power Sensor](https://doi.org/10.1109/sc41406.2024.00028) · Zeyu Yang, Karel Adamek, Wesley Armour, 2024
- [Evaluating MFU as a Proxy for GPU Power for Energy-Aware Simulation of LLM Training](https://doi.org/10.48550/arxiv.2608.03880) · Niklas Enskat, Philipp Wiesner, 2026
- [Maya: Using Formal Control to Obfuscate Power Side Channels](https://doi.org/10.1109/mm.2022.3166886) · Raghavendra Pradyumna Pothukuchi, Sweta Yamini Pothukuchi, Petros G. Voulgaris, Alexander Schwing, Josep Torrellas, 2022
- [Part-time Power Measurements: nvidia-smi's Lack of Attention](https://arxiv.org/abs/2312.02741) · Zeyu Yang, Karel Adamek, Wesley Armour, 2023
- [PowerSensor3: A Fast and Accurate Open Source Power Measurement Tool](https://doi.org/10.1109/ispass64960.2025.00028) · Steven van der Vlugt, Leon Oostrum, Gijs Schoonderbeek et al., 2025

<a id="workload-08"></a>

## workload-08: Building on-chip meters that count computing

A chip could carry counters that record how much work it does. That would give a verifier a figure that does not depend on the operator's report. One source finds no working prototypes and expects years of development by leading chip firms. It is an open question what to count: options include arithmetic operations of any number format, and the volume of memory transfers. If integer arithmetic is left out, work could shift to it uncounted. The cost in chip area and power of backup counters is unknown, as is how to handle honest resets after a repair. One source suggests existing counters for cooperative domestic use and stronger enclosed processors where more assurance is needed.

**What progress would look like.** A working prototype meter whose totals match an independent measurement within a stated error, with its area and power cost reported.

**Status: Analyzed.** Kulp et al. (2024) design a meter based on existing chip counters, with protections against tampering. Ansari (2026) finds no working prototype, so accuracy, chip area and power cost remain unmeasured.

**Bears on:** correctness

**Read first**

- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024

**Related problems**

- [Estimating operations performed from power, chip-hours and other outside measurements](workload-kind.md#workload-07): Outside measurement and counters built into chips are two routes to the same figure; better outside estimates would make new chip features less urgent.
- [A standard way to count training computing](workload-kind.md#workload-10): Designers of a chip meter must know which operations to count, and an agreed counting standard should reflect what a meter can actually record.
- [Getting governments and chip makers to develop and adopt controls](hardware-limits.md#controls-18): Computing meters must be built into chips by their makers, so they will not exist without government and industry backing for such features.
- [Designing chip operating licences that owners cannot cheat or evade](hardware-limits.md#controls-09): A licence that allows a chip a set amount of use needs a reliable count of that use, and shares the question of what to count.

<a id="workload-09"></a>

## workload-09: Independently verifying the total computing behind a model

Rules that set a threshold on training computing depend on a total that developers report themselves. One source reviewed three jurisdictions and found none with an independent technical check. Reported chip counts multiplied by time can be falsified. A true total should include every operation that went into the model, on every chip, without counting any twice. Possible routes include protected areas of chips, proof-of-training, re-running declared work, and a device beside each chip that passes a running count along with the data. It is unsettled how to count failed work and new kinds of operation. A count can also be falsified at the source, or earlier results brought in as ordinary outside data.

**What progress would look like.** A many-chip demonstration in which an outside party confirms a model's total within a stated error, despite misreporting and results brought in from outside.

**Status: Analyzed.** Baker et al. (2025) propose ways to check declared computing against physical measurements, and Petrie and Aarne (2025) sketch a running count passed between chips. Neither has been run on a many-chip training run, and no error is stated.

**Bears on:** correctness

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Proving which training runs produced a model, despite forged records](declared-work.md#declared-09): A total for the computing behind a model means little unless the training records it is added up from are shown to be true and complete.
- [Catching large training runs from weight snapshots saved by chips](declared-work.md#declared-23): Weight fingerprints saved by chips could expose training that a developer left out of its reported computing total.
- [Checking declared workloads live, on the device, across large clusters](hardware-limits.md#controls-14): Combining records from devices beside many chips without double counting is one way to verify independently the total computing behind a model.
- [Keeping compute thresholds valid as AI methods improve](rules-and-proof.md#treaty-01): A computing threshold works only if a model's total computing can be checked independently, and that check is worth building only while the threshold still tracks danger.
- [Choosing what to measure and count as a stand-in for danger](rules-and-proof.md#treaty-02): A measure chosen for rules is useful only if outsiders can check it, and training computing is still mostly reported by developers themselves.
- [Finding verification methods suited to domestic AI regulation](rules-and-proof.md#treaty-11): National rules based on training computing rely on developers' own reports, so they need an independent way to check the total.
- [Proving facts about computing use without revealing the workload](workload-kind.md#workload-04): A private proof of how much computing a training run used would let outsiders confirm a developer's reported total without seeing its code or data.
- [A standard way to count training computing](workload-kind.md#workload-10): A developer's total can be confirmed or disputed only if both sides agree on what counts as training computing and how to add it up.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [SoK: The Challenges, Pitfalls, and Perils of Using Hardware Performance Counters for Security](https://doi.org/10.1109/sp.2019.00021) · Sanjeev Das, Jan Werner, Manos Antonakakis, Michalis Polychronakis, Fabian Monrose, 2019

<a id="workload-10"></a>

## workload-10: A standard way to count training computing

Rules that apply above a certain amount of training computing need an agreed way to count it. Ways to quantify training computing exist but are not fully standardized. It is unclear how to treat techniques such as quantization (using lower-precision numbers) and drop-out (switching off parts of a network during training). Technical ambiguity in the counting creates loopholes that can weaken regulation. One source notes that others have proposed principles for counting standards that reduce gaming, but that those authors acknowledge the ambiguity remains a problem.

**What progress would look like.** A published counting standard, applied to example training runs with and without quantization and drop-out.

**Status: Posed.** Reports on AI governance say that counting methods are not standardized and that ambiguity creates loopholes. Counting principles have been suggested, but no published standard is shown that settles quantization and drop-out or is applied to example training runs.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Related problems**

- [Choosing what to measure and count as a stand-in for danger](rules-and-proof.md#treaty-02): Deciding which computing should count as a sign of danger must come with a standard way of counting it, or developers can exploit the ambiguity.
- [Building on-chip meters that count computing](workload-kind.md#workload-08): Designers of a chip meter must know which operations to count, and an agreed counting standard should reflect what a meter can actually record.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): A developer's total can be confirmed or disputed only if both sides agree on what counts as training computing and how to add it up.

<a id="workload-11"></a>

## workload-11: Linking cloud accounts reliably to real people and organizations

Cloud accounts need to be tied firmly to particular people and organizations. This supports tracing liability, licensing developers, enforcing export controls, and catching a training run spread across several cloud providers. Providers already collect a wide range of customer information, but customers can potentially fake much of it. Advances in AI may make identities harder to verify, for example by generating convincing fake documents. One source suggests thorough checks on the small number of large companies that matter for frontier AI, not on every customer. Another says customer-identity rules are unlikely to be applicable to verification between countries.

**What progress would look like.** A customer-identity scheme tested with applicants who submit false documents, with the share caught reported.

**Status: Analyzed.** Heim et al. (2024) analyze cloud providers as identity-checking intermediaries, what customer information they already collect, and how customers could fake it. No identity scheme has been tested with false documents, and no share caught is reported.

**Bears on:** correctness

**Read first**

- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024

**Also raised or discussed in**

- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Related problems**

- [Controlling access to AI computing through cloud providers](hardware-limits.md#controls-16): Limiting what each cloud customer may use depends on knowing reliably which real person or organization is behind each account.
- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Laws can require cloud providers to know their customers, but the duty means little unless accounts can be reliably linked to real people and organizations.
- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Customers can avoid identity checks by renting computing in another country, so the checks need matching rules across countries.

<a id="workload-12"></a>

## workload-12: Overseeing AI developers that run their own data centers

Many AI developers train and run their models in data centers they operate themselves. An independent computing provider could help a regulator verify and enforce rules on its customers. When the developer is also the provider, that outside check is missing, and the two roles may have a reason to collude. One source says close supervision may then need financial-style regulation, whistleblower schemes or direct inspections by the regulator. It suggests learning from finance, where regulators face a similar challenge with corporations that run their own banks. It asks for more work on both regulatory and technical tools that give robust, low-cost oversight in this situation.

**What progress would look like.** A trial oversight scheme for a developer that runs its own data center, with its cost and the misreporting it caught published.

**Status: Posed.** Heim et al. (2024) raise the problem and suggest looking to financial regulation, whistleblower schemes and direct inspections. No worked-out oversight scheme for developers running their own data centers is shown, and no trial, cost or detection result.

**Bears on:** correctness; completeness (declared)

**Read first**

- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Related problems**

- [Controlling access to AI computing through cloud providers](hardware-limits.md#controls-16): Control through cloud providers does not reach developers that run their own data centers, so those developers need a separate form of oversight.
- [Judging how well nuclear and other regimes fit AI](institutions.md#institutions-10): Bank regulation is a suggested model for AI, and developers that run their own data centers test whether it still works when no outside provider is involved.
- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Laws that rely on cloud providers as an outside check miss developers that run their own data centers, so these need separate oversight powers.
- [Finding verification methods suited to domestic AI regulation](rules-and-proof.md#treaty-11): Domestic regulators need checks that work on developers who run their own data centers, where no independent computing provider can confirm their reports.
