# Declared work is true and complete

[← All areas](../README.md)

Whether a known cluster did the work its operator declared, and nothing else. Covers logs and commitments, repeating a sample of the work, making computations repeatable, proofs of computation, proof of training, network traffic checks, spare capacity, memory checks, hidden channels used for undeclared work, and checking that known computers are switched off.

17 problems:

- [declared-01](#declared-01): Inference recomputation that keeps up with frontier models in production (Started)
- [declared-02](#declared-02): How much work must be rechecked to catch cheating (Started)
- [declared-04](#declared-04): Detecting declared code and data designed to fool the checks (Analyzed)
- [declared-05](#declared-05): Checking training, research and other varied work, not only inference (Started)
- [declared-06](#declared-06): Making AI computations and network traffic exactly repeatable (Started)
- [declared-07](#declared-07): Reproducing work on hardware different from the operator's (Started)
- [declared-08](#declared-08): Telling honest errors and differences apart from cheating (Started)
- [declared-09](#declared-09): Proving which training runs produced a model, despite forged records (Started)
- [declared-10](#declared-10): Cryptographic proofs of AI computation cheap and exact enough to use (Started)
- [declared-11](#declared-11): Checking declared work when code, data and weights stay secret (Started)
- [declared-13](#declared-13): Building tamper-evident logs of AI work that a verifier can check (Started)
- [declared-14](#declared-14): Showing from records that the declared or required code actually ran (Analyzed)
- [declared-15](#declared-15): Explaining all of a cluster's network traffic from its declared work (Started)
- [declared-18](#declared-18): Showing that a cluster ran nothing beyond its declared work (Started)
- [declared-21](#declared-21): Verifying that known AI clusters are switched off and stay off (Posed)
- [declared-22](#declared-22): Resuming training under joint monitoring after an AI slowdown (Posed)
- [declared-23](#declared-23): Catching large training runs from weight snapshots saved by chips (Analyzed)

<a id="declared-01"></a>

## declared-01: Inference recomputation that keeps up with frontier models in production

An operator says a cluster only runs a declared model for users. In an AI slowdown, a verifier wants to know it is not secretly training new models. A leading check copies network traffic with taps, then reruns a random sample on a trusted server. Early versions are being tested. Missing is a system shown to work with frontier models at commercial scale. The method must change as model designs change, so two sources want model developers to build it. One source says a rerun cluster both sides trust is probably needed and does not exist. Another recommends reruns on the operator's own isolated machines where confidentiality is required. Two sources question whether taps and reruns are the best approach.

**What progress would look like.** A public demonstration serves a frontier-scale model at high utilization while a sample of its outputs is rerun, with cost and error rates reported.

**Status: Started.** Amodo Design (2026) built a prototype that reruns sampled outputs of open-weight models of 7B to 120B parameters on one eight-GPU server. Frontier models, commercial scale and a separate trusted cluster remain undemonstrated.

**Bears on:** correctness; completeness (declared); cost

**Read first**

- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Neutrality · Y.M., 2026, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Securing the servers that repeat computations against tampering](monitoring-equipment.md#equipment-08): Rerunning samples of declared AI work proves nothing unless the server doing the reruns is itself protected against tampering.
- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): Rerunning declared work may need a shared cluster, and rival states must first agree where it sits and who controls it.
- [Converting existing clusters so they can only serve approved models](hardware-limits.md#controls-01): Clusters can be kept to running existing models by removing fast links or by rerunning samples of their work, so progress on one changes the need for the other.
- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): Developers may refuse to have their work rerun unless the checking cluster reveals only whether the rules were kept.
- [Making AI computations and network traffic exactly repeatable](declared-work.md#declared-06): Rerunning samples of a production service is simpler and harder to cheat when the original computation can be repeated exactly.
- [Piloting verification in working facilities before a treaty depends on it](field-readiness.md#readiness-09): Rechecking samples of AI services has early versions but has not been shown at commercial scale, which only trials in working facilities can settle.
- [Building network taps fast enough for AI training traffic](monitoring-equipment.md#equipment-10): Checking AI services by rerunning samples starts from traffic copied by network taps, so the taps must work at commercial scale without slowing the service.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B](https://arxiv.org/abs/2609.27367) · Youki Lim, Sam Yong, 2026
- [zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference](https://eprint.iacr.org/2025/1184) · Wenjie Qu, Yijun Sun, Xuanming Liu et al., 2025

<a id="declared-02"></a>

## declared-02: How much work must be rechecked to catch cheating

A verifier cannot repeat all of an operator's work, so it repeats a random sample. Several sources give formulas for how much to recheck. One says the work needed to limit the share of false reports does not grow with the amount of computing monitored. But rare cheating is costly to catch: the fewer pieces it touches, the more must be checked. One source estimates that catching 100,000 fake tokens in a 100-trillion-token training run means rechecking 0.7% to 7% of it, depending on batch size. Still open are whether better ways of choosing what to check exist, how much delay from slow rechecking is tolerable, and whether another approach would give the same assurance for less.

**What progress would look like.** A published table of detection probability against cost for several violation sizes and cluster sizes, tested on a real training run with planted fake data.

**Status: Started.** Jin et al. (2026) implemented sampled auditing of fine-tuning and inference on Llama-3.1-8B and related detection probability to the share checked. Costs across violation and cluster sizes, tested on a large training run with planted fake data, are missing.

**Bears on:** correctness; cost

**Read first**

- Proposals · R.D., 2026, community discussion paper
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Evaluate the options for how surely and quickly to detect violations](rules-and-proof.md#treaty-07): How much work must be rechecked depends on the violation size, detection chance and speed chosen, and the cost of rechecking limits which choices are affordable.
- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): The certainty the parties demand sets how much work must be rechecked, and the cost of rechecking shows them what that certainty costs.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Sweeter than SUITE: Supermartingale Stratified Union-Intersection Tests of Elections](https://arxiv.org/abs/2207.03379) · Jacob V. Spertus, Philip B. Stark, 2022

<a id="declared-04"></a>

## declared-04: Detecting declared code and data designed to fool the checks

Even if the declared program really ran, its code or data may have been designed to deceive the verifier. Tests to detect this are needed. Suggested aids include compiling the code under the auditor's control, safer programming languages, measures against hidden messages, and AI-assisted checks. Some checks are costly. Formal proofs may force strict formatting and slow engineers down. Manual audits could take much skilled time. It is not known how well automated inspectors resist an operator trying to fool them, or whether theoretical limits on analysing programs matter in practice. One suggestion is to store programs securely and analyse them again when methods improve, which could deter long-running violations.

**What progress would look like.** A public test set of compliant and deceptive AI programs and data, with measured detection rates for several checking methods.

**Status: Analyzed.** Baker et al. (2025), Six Layers of Verification, analyse ways to validate declared code and data and the limits of each. No public test set of deceptive programs exists, and no detection rates have been measured.

**Bears on:** compliance; tooling

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Reviewing code and models with inspectors that cannot be fooled](models-and-use.md#models-12): Finding declared code built to deceive the checks depends on human or automated reviewers who cannot themselves be fooled.
- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): Whoever approves workloads must be able to spot forbidden work disguised as acceptable work, or the approved list gives false assurance.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): Spotting deceptive code requires a close look at it, so it depends on access arrangements that do not leak the developer's or the checker's secrets.

<a id="declared-05"></a>

## declared-05: Checking training, research and other varied work, not only inference

A verifier also needs to confirm that declared training and research work matches what actually ran. Several sources propose the tools already suggested for inference: network taps plus rerunning random, repeatable packets of work. They think this is solvable but needs work. One open point is how to capture everything needed to rerun a training step when the data is split across servers. Taps between servers miss traffic between chips inside a server. The suggested path is to move recording to lower levels over time, so that smaller pieces can be checked. Special protocols for training runs and evaluations are also suggested. Each new type of work covered makes an agreement that permits only declared work less restrictive.

**What progress would look like.** A test cluster running mixed training and research work where any chosen step can be rerun from recorded traffic, with bandwidth cost and smallest detectable fake stated.

**Status: Started.** Arun et al. (2025), Verde, built a system that traces a disputed training run to one step and reruns it, tested on models up to 8B parameters. Reruns from recorded network traffic, multi-server training and mixed research work remain unshown.

**Bears on:** correctness

**Read first**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Each kind of work that can be checked is one more activity an agreement could allow under checks and need not ban.
- [Resuming training under joint monitoring after an AI slowdown](declared-work.md#declared-22): Training can restart under joint monitoring only once there is a working way to check that training matches what was declared.
- [Building network taps fast enough for AI training traffic](monitoring-equipment.md#equipment-10): Checking training by rerunning recorded pieces needs network taps fast enough to capture training traffic.
- [Trusted clusters that can repeat work across different AI chips](monitoring-equipment.md#equipment-09): Checking training by repeating pieces of it needs a trusted cluster able to run that training, whatever chips the developer used.

<a id="declared-06"></a>

## declared-06: Making AI computations and network traffic exactly repeatable

Checking work by running it again is simplest when an honest rerun gives the same result. By default outputs can depend on random sampling, on what else is in the batch, and on the order in which operations finish. Network software also splits the same data differently each time. The more honest results vary, the more room a cheater has. Some demonstrations tolerate small differences instead of removing them. Sources expect a fully repeatable system to need substantial software work and some loss of speed. One source doubts this is possible yet for training on leading hardware; another says separate developers have achieved it for training and for inference. Repeatable packets may need firmware or even hardware changes.

**What progress would look like.** A public software stack gives bit-identical outputs and network packets across repeated runs on a multi-server cluster, with the slowdown measured.

**Status: Started.** He & Thinking Machines Lab (2025) got 1,000 identical completions from a large model on one server, with some slowdown. Repeatable network packets, and a full stack that repeats exactly across a multi-server cluster, have not been shown.

**Bears on:** correctness

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- Memory · D.R., A.K., 2025, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Telling honest errors and differences apart from cheating](declared-work.md#declared-08): The more exactly honest work can be repeated, the fewer innocent mismatches there are for a cheater to hide among.
- [Inference recomputation that keeps up with frontier models in production](declared-work.md#declared-01): Rerunning samples of a production service is simpler and harder to cheat when the original computation can be repeated exactly.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Accelerating the Mitigation of LLM Inference Nondeterminism Across GPU Architectures](https://doi.org/10.48550/arxiv.2609.25624) · Liam Cooper, Shinnung Jeong, Hyeran Jeon, Jeffrey Young, Hyesoon Kim, 2026
- [Algorithms for Efficient Reproducible Floating Point Summation](https://doi.org/10.1145/3389360) · Willow Ahrens, James Demmel, Hong Diep Nguyen, 2020
- [Beyond Reproducibility: Token Probabilities Expose Large Language Model Nondeterminism](https://doi.org/10.1109/tc.2026.3732142) · Tairan Fu, Gonzalo Martínez, Javier Conde et al., 2026
- [DASH: Deterministic Attention Scheduling for High-throughput Reproducible LLM Training](https://doi.org/10.48550/arxiv.2601.21824) · Xinwei Qiang, Hongmin Chen, Shixuan Sun, Jingwen Leng, Xin Liu, Minyi Guo, 2026
- [Deterministic Inference across Tensor Parallel Sizes That Eliminates Training-Inference Mismatch](https://doi.org/10.48550/arxiv.2511.17826) · Ziyang Zhang, Xinheng Ding, Jiayi Yuan et al., 2025
- [Impacts of floating-point non-associativity on reproducibility for HPC and deep learning applications](https://doi.org/10.1109/scw63240.2024.00028) · Sanjif Shanmugavelu, Mathieu Taillefumier, Christopher Culver, Oscar Hernandez, Mark Coletti, Ada Sedova, 2024
- [Measuring and Reducing Cross-Vendor Mismatch in Language Models](https://arxiv.org/html/2610.05458) · Erland Hilman Fuadi, Chong Tian, Xiaosong Ma, Qirong Ho, 2026
- [Vosti: Specifying, Implementing, and Verifying Deterministic LLM Inference](https://doi.org/10.48550/arxiv.2609.38981) · Jianxing Qin, Alexander Du, Danfeng Zhang, Matthew Lentz, Danyang Zhuo, 2026

<a id="declared-07"></a>

## declared-07: Reproducing work on hardware different from the operator's

A verifier may want to rerun work on its own, different chips. The same code can then give different results, because chips use reduced-precision arithmetic, where the order of operations and the rounding rules change the answer. The verifier may be unable to tell this from a false declaration. One source says the problem is smaller for standard high-level code and hard for code tuned to particular hardware. Imitating a chip's arithmetic down to each rounding error has been done for one GPU generation, but it runs many times slower; speeding it up is described as engineering. Without an answer, the verifier may have to depend on the same chips as the party being checked.

**What progress would look like.** A large workload run on one chip type is reproduced on another, exactly or within a proven error bound, with the slowdown reported.

**Status: Started.** Cankaya (2026) reproduced NVIDIA GPU inference arithmetic exactly on ordinary processors for a 4B-parameter model; Badash et al. (2026) did similar for matrix multiplication. Large workloads, other vendors' chips and a measured slowdown at scale are still missing.

**Bears on:** correctness

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper
- Memory · D.R., A.K., 2025, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- Neutrality · Y.M., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Trusted clusters that can repeat work across different AI chips](monitoring-equipment.md#equipment-09): A trusted cluster with different chips can check a developer's work only if results can be reproduced or fairly compared across chip types.
- [Building checking hardware when rivals distrust each other's chips](monitoring-equipment.md#equipment-13): If work can be reproduced on different chips, each rival can check with hardware it trusts and need not rely on the other's chips.
- [Getting governments, AI companies and rival states working on verification early](field-readiness.md#readiness-04): Rival states may not trust one supplier's chips, so reproducing work across chip types affects whether both could accept the same checking method.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Accelerating the Mitigation of LLM Inference Nondeterminism Across GPU Architectures](https://doi.org/10.48550/arxiv.2609.25624) · Liam Cooper, Shinnung Jeong, Hyeran Jeon, Jeffrey Young, Hyesoon Kim, 2026
- [Algorithms for Efficient Reproducible Floating Point Summation](https://doi.org/10.1145/3389360) · Willow Ahrens, James Demmel, Hong Diep Nguyen, 2020
- [Impacts of floating-point non-associativity on reproducibility for HPC and deep learning applications](https://doi.org/10.1109/scw63240.2024.00028) · Sanjif Shanmugavelu, Mathieu Taillefumier, Christopher Culver, Oscar Hernandez, Mark Coletti, Ada Sedova, 2024
- [Measuring and Reducing Cross-Vendor Mismatch in Language Models](https://arxiv.org/html/2610.05458) · Erland Hilman Fuadi, Chong Tian, Xiaosong Ma, Qirong Ho, 2026

<a id="declared-08"></a>

## declared-08: Telling honest errors and differences apart from cheating

A check can fail when nobody cheated, for example because of a hardware fault, and the mismatch does not show its cause. If operators can explain mismatches away as malfunctions, the check deters less. If every fault is treated as cheating, the agreement could collapse. Tests must accept honest differences but flag dishonest ones, such as running a model at lower precision. One source reports early experiments where compact fingerprints of a model's internal values told these two apart. Another says thresholds may need setting per model. Another asks how often cross-checks of a chip's activity counters raise false alarms in normal operation. One source also wants an agreed investigation procedure that ends by attributing error or malice.

**What progress would look like.** Published false-alarm and missed-cheating rates for one comparison method, measured over an extended period on normal workloads with planted substitutions.

**Status: Started.** Karvonen et al. (2025) measured how well a statistical check separates honest hardware differences from altered models, and Amodo Design (2026) found honest runs that failed. Long-run error rates and a way to attribute mismatches to faults or cheating are missing.

**Bears on:** correctness

**Read first**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Memory · D.R., A.K., 2025, community discussion paper

**Also raised or discussed in**

- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Making AI computations and network traffic exactly repeatable](declared-work.md#declared-06): The more exactly honest work can be repeated, the fewer innocent mismatches there are for a cheater to hide among.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): Technical tests can narrow down whether a mismatch was a fault or cheating, and an agreed procedure must settle the cases that stay unclear.
- [Evaluate the options for how surely and quickly to detect violations](rules-and-proof.md#treaty-07): How well honest errors can be told from cheating sets the false alarm rate, which parties must weigh against speed and certainty of detection.
- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): Punishing a violation is safe and credible only if parties can tell that a failed check was cheating and not a malfunction.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [The GPU Resilience Lottery: Understanding and Taming Real-World Hardware Errors in Heterogeneous AI Infrastructure](https://doi.org/10.1145/3849815) · Xinkai Wang, Yunwei Li, Chao Li et al., 2026

<a id="declared-09"></a>

## declared-09: Proving which training runs produced a model, despite forged records

To check whether training rules were kept, a verifier needs true records. A developer can hand over a record of a training run (data, settings, saved versions of the model) and claim it produced a given model. The verifier must tell a true record from a false one, although a cheater knows the true record and may spend heavily on a fake. Current schemes rest on rules of thumb, and published attacks have fooled the original version. A later scheme adds defences, but was tested only against single attacks and does not suit training where data is generated along the way. Scaling to the largest runs is also open. One source leaves finding provably secure, efficient methods to future work.

**What progress would look like.** A proof-of-training protocol with a stated security argument survives published attacks and an open forgery challenge on a large run, with overhead reported.

**Status: Started.** Choi, Shavit & Duvenaud (2023) tested defences against forged training records on small language models, one attack at a time. There is no formal security proof, no test on a large run, and no method for training data generated along the way.

**Bears on:** correctness; tooling

**Read first**

- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Also raised or discussed in**

- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): A total for the computing behind a model means little unless the training records it is added up from are shown to be true and complete.
- [Verifying what data and methods a model was trained with](models-and-use.md#models-10): Rules on training data and methods can be checked from training records only if those records truly describe how the model was made.
- [Catching large training runs from weight snapshots saved by chips](declared-work.md#declared-23): Fingerprints of weights saved by chips must be matched to training records, so forged records would defeat them and true ones would explain them.
- [Verifying that a developer followed its safety case](models-and-use.md#models-23): Showing that a developer kept the training promises in its safety case requires training records that cannot be convincingly forged.
- [Adding a trusted signing device to each AI server](monitoring-equipment.md#equipment-18): Signed, time-stamped records made while training runs would be harder to forge than records a developer hands over afterwards.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Founding Zero-Knowledge Proof of Training on Optimum Vicinity](https://doi.org/10.1145/3719027.3744862) · Gefei Tan, Adria Gascon, Sarah Meiklejohn, Mariana Raykova, Xiao Wang, Ning Luo, 2025
- [Independence Tests for Language Models](https://doi.org/10.48550/arxiv.2502.12292) · Sally Zhu, Ahmed Ahmed, Rohith Kuditipudi, Percy Liang, 2025
- [Model Provenance Testing for Large Language Models](https://doi.org/10.52202/085713-1146) · Ivica Nikolic, Teodora Baluta, Prateek Saxena, 2025
- [PoTS: Proof-of-Training-Steps for Backdoor Detection in Large Language Models](https://doi.org/10.1109/fllm67465.2025.11391059) · Issam Seddik, Sami Souihi, Mohamed Tamaazousti, Sara Tucci Piergiovanni, 2025
- [Proof-of-Learning with Incentive Security](https://arxiv.org/abs/2404.09005) · Zishuo Zhao, Zhixuan Fang, Xuechao Wang et al., 2024
- [Zero-Knowledge Proofs of Training for Deep Neural Networks](https://doi.org/10.1145/3658644.3670316) · Kasra Abbaszadeh, Christodoulos Pappas, Jonathan Katz, Dimitrios Papadopoulos, 2024
- [“Adversarial Examples” for Proof-of-Learning](https://doi.org/10.1109/sp46214.2022.9833596) · Rui Zhang, Jian Liu, Yuan Ding, Zhibo Wang, Qingbiao Wu, Kui Ren, 2022

<a id="declared-10"></a>

## declared-10: Cryptographic proofs of AI computation cheap and exact enough to use

A zero-knowledge proof could show that a computation was done correctly without revealing the model or its inputs, and so reduce the need for trusted hardware. Proofs now exist for realistic models, but cost is the main obstacle: one source gives about 10,000 times the cost of the computation as typical. A second obstacle is accuracy. The proofs work on integers, while AI chips use rounded arithmetic, so the proved output may differ slightly from the real one. Imitating the chip exactly inside a proof adds unknown cost. Proofs can also mislead if trivial weights pass. Open directions include proving only random samples, mixing proofs with hardware, and starting with inference before training.

**What progress would look like.** A published proof of inference for a frontier-size model that matches the chip's real output exactly, with its overhead and what it reveals stated.

**Status: Started.** Sun, Li & Zhang (2024), zkLLM, proved inference for 13B-parameter models, taking about 803 seconds for 2,048 tokens. Frontier-size models, an exact match to the chip's rounded arithmetic, and practical proofs of training remain open.

**Bears on:** correctness; cost

**Read first**

- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Projects · Y.M., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Which confidential AI claims can cryptography check, and at what cost?](secrets.md#secrecy-03): The cost and accuracy of proofs of AI computation decide which confidential claims cryptography can check in practice.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): A cryptographic proof can only show a precisely stated technical claim, so policy goals must first be turned into rules of that kind.
- [Building checking hardware when rivals distrust each other's chips](monitoring-equipment.md#equipment-13): Affordable cryptographic proofs would reduce the need for checking hardware that rivals both trust, which is itself hard to build.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Architecture-private Zero-knowledge Proof of Neural Networks](https://eprint.iacr.org/2025/2211) · Yanpei Guo, Zhanpeng Guo, Wenjie Qu, Jiaheng Zhang, 2025
- [Founding Zero-Knowledge Proof of Training on Optimum Vicinity](https://doi.org/10.1145/3719027.3744862) · Gefei Tan, Adria Gascon, Sarah Meiklejohn, Mariana Raykova, Xiao Wang, Ning Luo, 2025
- [Hawkeye: Reproducing GPU-Level Non-Determinism](https://arxiv.org/abs/2603.20421) · Erez Badash, Dan Boneh, Ilan Komargodski, Megha Srivastava, 2026
- [Hollow-LLM Attack: Computationally Trivial Weights in Zero-Knowledge Verification of LLM Inference](https://arxiv.org/abs/2607.28884) · Chen Gong, Beijie Liu, Mengyuan Li, 2026
- [Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B](https://arxiv.org/abs/2609.27367) · Youki Lim, Sam Yong, 2026
- [Structured Matrix Constraint Systems for Architecture-Hiding Succinct Zero-Knowledge Proofs for Neural Networks](https://eprint.iacr.org/2026/111) · Mingshu Cong, Sherman S. M. Chow, Tsz Hon Yuen, Siu-Ming Yiu, 2026
- [Zero-Knowledge AI Inference with High Precision](https://doi.org/10.1145/3719027.3765056) · Arman Riasi, Haodi Wang, Rouzbeh Behnia, Viet Vo, Thang Hoang, 2025
- [Zero-Knowledge Location Privacy via Accurate Floating-Point SNARKs](https://doi.org/10.1109/sp61157.2025.00057) · Jens Ernstberger, Chengru Zhang, Luca Ciprian, Philipp Jovanovic, Sebastian Steinhorst, 2025
- [Zero-Knowledge Proofs of Training for Deep Neural Networks](https://doi.org/10.1145/3658644.3670316) · Kasra Abbaszadeh, Christodoulos Pappas, Jonathan Katz, Dimitrios Papadopoulos, 2024
- [zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference](https://eprint.iacr.org/2025/1184) · Wenjie Qu, Yijun Sun, Xuanming Liu et al., 2025

<a id="declared-11"></a>

## declared-11: Checking declared work when code, data and weights stay secret

Operators want to protect their models, code and data, while a verifier needs evidence strong enough to catch a capable cheater. Anyone can check inference of an open-weights model by running the same model and comparing. This does not work for a proprietary model, because the checker has no copy. One source says that would need a deployment vouched for by a third party or by hardware. Another reports that detailed checks using secure hardware areas are not currently possible without observing customer code or data. Nuclear arms control offers no obvious parallel. Methods that verify computing use with minimal access are described as underexplored.

**What progress would look like.** An outside party confirms that outputs came from a specific proprietary model without receiving its weights, code or data.

**Status: Started.** Sun, Li & Zhang (2024), zkLLM, built proofs that check a 13B-parameter model's output while keeping its weights hidden. They are too slow for production, and no outside party has confirmed the outputs of a real proprietary model.

**Bears on:** correctness; tooling

**Read first**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- Memory · D.R., A.K., 2025, community discussion paper
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Giving enough evidence of compliance without exposing secrets](rules-and-proof.md#treaty-09): What can be checked while code, data and weights stay secret determines how much openness an agreement must demand from its parties.
- [Designing a neutral data center that rival states both trust](monitoring-equipment.md#equipment-07): A data center that rivals both trust could check secret models by rerunning them without handing them to the other side.
- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): Checking declared work while code, data and weights stay secret is the main test of whether a check can reveal only a yes or no.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Laminator: Verifiable ML Property Cards using Hardware-assisted Attestations](https://doi.org/10.1145/3714393.3726492) · Vasisht Duddu, Oskari Järvinen, Lachlan J. Gunn, N. Asokan, 2024

<a id="declared-13"></a>

## declared-13: Building tamper-evident logs of AI work that a verifier can check

Many checks depend on a record made while AI work runs and inspected later. The operator must not be able to change or delete entries unnoticed. A common idea is to give the verifier hashes: short fingerprints that later show whether revealed data was altered. Sources ask for a standard logging protocol, trustworthy software or on-chip logging, and, more ambitiously, logging of each operation as it runs. One source thinks a simple, non-private version looks doable. Open design questions include how much network traffic one hash should cover, how to store logs over a chip's lifetime, and whether logs survive hardware failure. For logs kept by weapons in combat, one source finds that sending hashes continuously stops deletion but can reveal sensitive activity, while sending them afterwards is less trustworthy.

**What progress would look like.** A published log format and working logger, run on a real cluster, survive an independent attempt to falsify or omit entries.

**Status: Started.** Reynolds & Foster (2026) measured how fast ordinary servers and network cards can hash all traffic on one 400-gigabit link, a building block for such logs. An agreed log format, a complete logger and an independent falsification attempt are missing.

**Bears on:** correctness; completeness (declared); tooling

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Memory · D.R., A.K., 2025, community discussion paper

**Also raised or discussed in**

- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): Sending log fingerprints as work happens prevents deletion but can reveal sensitive activity, so what states will disclose shapes how logs are designed.
- [Showing from records that the declared or required code actually ran](declared-work.md#declared-14): Showing that the declared code really ran depends on having logs that the operator could not quietly change or delete.
- [Verifying that a developer followed its safety case](models-and-use.md#models-23): Tamper-evident records of AI work could show that a developer really ran the experiments and safety measures it claimed.
- [Adding a trusted signing device to each AI server](monitoring-equipment.md#equipment-18): A trusted signing device on each server could give logs reliable signatures and times, so the operator could not quietly change them later.
- [Moving data safely between the operator and the checking servers](monitoring-equipment.md#equipment-19): Fingerprints logged while the work runs could show that data later sent to the checker is unaltered, though they must be tied to the right machine.
- [Verifying AI in mobile deployments, such as weapons](models-and-use.md#models-05): The same tool for AI work in general: logs a verifier can check later.
- [Keeping computations secret while able to prove them completely later](trusted-chips.md#trusted-24): Proving past work later depends on a record made at the time that cannot be altered and does not reveal the work early.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Forward Security with Crash Recovery for Secure Logs](https://doi.org/10.1145/3631524) · Erik-Oliver Blass, Guevara Noubir, 2023

<a id="declared-14"></a>

## declared-14: Showing from records that the declared or required code actually ran

Knowing which code was loaded does not show what was actually computed, and one source says violations hide in that gap. Records must close it. The step from low-level records, such as chip programs seen on the network, to the conclusion that only the declared code ran is described as unsolved. One proposal is to declare every operation on memory and check each one, but reports of memory transfers inside a server could be false. Work whose steps depend on the data is harder to declare in advance. One case is a monitor required on every inference: the verifier needs evidence that it ran properly and skipped nothing, preferably from logs linking each inference to its check.

**What progress would look like.** A prototype takes records from a multi-chip workload and correctly accepts or rejects the declared code, including runs where a required monitor was skipped.

**Status: Analyzed.** Petrie & Aarne (2025), flexHEG Part 2, design a way to declare each operation and check it as it runs. It has not been run on a multi-chip workload, and detection of a skipped monitor is untested.

**Bears on:** correctness; completeness (declared)

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): Showing that the declared code really ran depends on having logs that the operator could not quietly change or delete.
- [Proving that all use of a deployed model is monitored for violations](models-and-use.md#models-14): Proving that every use of a model was monitored requires evidence that the monitoring code ran on each use and skipped nothing.
- [Checking declared workloads live, on the device, across large clusters](hardware-limits.md#controls-14): A trusted device checking each declared step live, and later analysis of records, are two routes to showing that only the declared code ran.
- [Checking that a known cluster runs no work a rule bans](workload-kind.md#workload-03): Judging whether a cluster ran banned work from its records requires knowing that those records show what was actually computed.
- [Signed reports covering everything from firmware to the running model](trusted-chips.md#trusted-17): A signed report of what was loaded does not show what was then computed, so both kinds of evidence are needed to confirm the declared work.

<a id="declared-15"></a>

## declared-15: Explaining all of a cluster's network traffic from its declared work

Tapping the network might show what went into and out of a cluster without trusting its software. Undeclared work could then appear as unexplained traffic. Whether this can amount to proof is open. Much traffic is unrelated to AI work, legitimate use varies, and some switches operate on the data they carry. It is unclear how feasible it is to require that incoming traffic explain all outgoing traffic. Volume is an obstacle: one source estimates that storing everything from one tap would fill a 1 TB drive in about 0.1 to 10 seconds. Open design questions are whether to record hashes (short fingerprints) of the full stream or only a random sample, and where the original data would be stored.

**What progress would look like.** A test on a working cluster reports the share of outgoing traffic explained by incoming traffic, with the processing and storage used.

**Status: Started.** Reynolds & Foster (2026) measured the processing needed to hash all traffic on one 400-gigabit link; small packets were too fast for it. Nobody has measured what share of a working cluster's outgoing traffic its incoming traffic explains.

**Bears on:** completeness (declared)

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- Projects · Y.M., 2026, community discussion paper
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026

**Also raised or discussed in**

- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Network monitoring devices simple enough for rival states to trust](monitoring-equipment.md#equipment-11): Explaining a cluster's traffic from its declared work is convincing only if both states trust the devices that record that traffic.
- [Checking that installed monitoring equipment is correct and stays in place](monitoring-equipment.md#equipment-15): Traffic can be fully accounted for only if every monitoring device is correctly installed and stays in place.
- [Building network taps fast enough for AI training traffic](monitoring-equipment.md#equipment-10): Explaining all of a cluster's traffic requires recording it at full speed, and whether samples are enough for that decides how capable the taps must be.

<a id="declared-18"></a>

## declared-18: Showing that a cluster ran nothing beyond its declared work

Checking that declared work is correct does not show that the declaration is complete. A verifier also needs confidence that few or no other computations ran. One source calls this very important but leaves it out of scope. Two related plans do not check that spare computing goes unused, because that seems very challenging; they try to ensure that only verified outputs leave the cluster. Another proposal checks that declared work explains all network traffic, computing and memory use. Its authors ask others to scrutinize their conclusions, find better limits on secret training and inference, and build systems that reach tight limits. One source reports growing interest in almost software-only solutions, to avoid physical security and large hardware changes.

**What progress would look like.** A red-team exercise on a real cluster reports how much undeclared computing escapes a stated set of checks, compared with a reviewed theoretical bound.

**Status: Started.** Cankaya (2025) reports experiments in which timing revealed hidden work running beside declared inference, without giving detection rates. No red team has measured how much undeclared computing escapes a full set of checks on a real cluster.

**Bears on:** completeness (declared)

**Read first**

- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026

**Also raised or discussed in**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): A cluster can probably never be shown with full certainty to have done nothing extra, so parties must decide how much doubt they accept.
- [Showing convincingly that a country has no secret AI infrastructure](hidden-projects.md#covert-06): Showing that known clusters did nothing extra and showing that no secret sites exist are both needed, since banned work can move to whichever is weaker.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [An Execution Fingerprint Dictionary for HPC Application Recognition](https://doi.org/10.1109/cluster48925.2021.00092) · Thomas Jakobsche, Nicolas Lachiche, Aurelien Cavelan, Florina M. Ciorba, 2021
- [Empirical Evaluation of Memory-Erasure Protocols](https://arxiv.org/abs/2509.10224) · Reynaldo Gil-Pons, Sjouke Mauw, Rolando Trujillo-Rasua, 2025
- [Software-Based Memory Erasure with Relaxed Isolation Requirements](https://doi.org/10.1109/csf61375.2024.00022) · Sergiu Bursuc, Reynaldo Gil-Pons, Sjouke Mauw, Rolando Trujillo-Rasua, 2024
- [Using Malware Detection Techniques for HPC Application Classification](https://doi.org/10.1109/scw63240.2024.00222) · Thomas Jakobsche, Florina M. Ciorba, 2024

<a id="declared-21"></a>

## declared-21: Verifying that known AI clusters are switched off and stay off

An agreement may require known AI computers to stop, for example in an emergency. Others then need to confirm that they stay off. Sources differ on how hard this is. One rates unplugging a data center as highly feasible, and says power draw can likely verify it from outside. Another says remote checks are weaker: they could miss secret cooling, or that chips were moved elsewhere. It wants a shutdown procedure ready to use at once, with assigned people and drills. It must specify what inspectors look for, whether they stay on site, and whether inspections inside could make outside signals reliable. A contest could test it, but how to set one up is unclear. Shutdowns may be very costly.

**What progress would look like.** A written shutdown procedure is run as a drill at a real data center against attempts to keep some computers running unnoticed.

**Status: Posed.** Several documents judge how feasible outside checks of a shutdown are and call for a ready procedure and drills. No written procedure, inspection checklist or exercise has been published.

**Bears on:** correctness; completeness (declared)

**Read first**

- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Knowing which kinds of AI agreement could be verified and enforced](field-readiness.md#readiness-07): High assurance of a pause may require powering down data centers, so whether a pause is verifiable depends on being able to confirm shutdown.
- [Designing shared emergency powers over AI that states cannot misuse](institutions.md#institutions-18): Shared powers to halt AI in an emergency need both rules against misuse and a practical way to confirm that computers really stopped.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Confirming that a data center stays off may require inspectors inside or on site for long periods, which states must agree to allow.
- [Holding AI progress to an agreed speed limit or pause](rules-and-proof.md#treaty-17): A pause in AI progress needs something that can be checked, and confirming that known computers are off is one blunt way to do it.
- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): Ordering known computers to stop is one possible response to a violation, but it is usable only if others can confirm that they stay off.

<a id="declared-22"></a>

## declared-22: Resuming training under joint monitoring after an AI slowdown

In an initial slowdown, AI clusters might be converted to run existing models only, with training stopped. One source says it would be good to have a solution ready that lets training resume quickly under joint monitoring, so that agreed training rules are enforced. It argues that verification solutions prepared in advance lower the economic cost of entering such an agreement.

**What progress would look like.** A written and trialled procedure for moving a cluster from inference only to jointly monitored training, stating what the monitors check.

**Status: Posed.** A community discussion paper says a ready way to resume training under joint monitoring would be useful. No procedure has been written, and nothing states what the monitors would check.

**Bears on:** compliance

**Read first**

- Strategy · R.D., 2026, community discussion paper

**Also raised or discussed in**

- Proposals · R.D., 2026, community discussion paper
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Checking training, research and other varied work, not only inference](declared-work.md#declared-05): Training can restart under joint monitoring only once there is a working way to check that training matches what was declared.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): Some phased deals begin with a pause and later allow training again, which requires joint monitoring of training to be ready by then.
- [Deciding how long a halt must last and what ends it](rules-and-proof.md#treaty-21): Rules on when a halt ends decide when training may resume, and ready monitoring gives an option between a full halt and no limits.
- [Converting existing clusters so they can only serve approved models](hardware-limits.md#controls-01): Clusters altered so that they only run existing models would need a planned way back to training under joint monitoring.
- [Building working verification systems before an agreement needs them](field-readiness.md#readiness-08): Training can resume quickly after a slowdown only if the monitoring systems were built and tested before the agreement needed them.
- [Holding AI progress to an agreed speed limit or pause](rules-and-proof.md#treaty-17): A slowdown that lets some training continue needs joint monitoring that can hold resumed training to the agreed pace.

<a id="declared-23"></a>

## declared-23: Catching large training runs from weight snapshots saved by chips

One source proposes that AI chips occasionally save a fingerprint (a hash) of the model weights they hold. Inspectors would sample chips and use any fingerprint found to ask the operator for the original weights. This could reveal large training runs that break agreed rules. Another source calls the chip features needed speculative and not yet available. The chip must find the weights in memory, where their place differs between programs. Snapshots must come at random times, or the operator could swap in fake weights first. Frequent snapshots slow training, but chips used in a large run must reliably hold one. More chips must be sampled to catch operators who share a run, or as chips and algorithms improve.

**What progress would look like.** A prototype on real AI chips saves random weight snapshots during a training run, with the slowdown and the chance of missing the run reported.

**Status: Analyzed.** Shavit (2023) designs random weight snapshots and calculates how many chips inspectors must sample. The chip features it needs do not exist yet, and no prototype has measured the slowdown or the chance of missing a run.

**Bears on:** completeness (declared); compliance

**Read first**

- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Proving which training runs produced a model, despite forged records](declared-work.md#declared-09): Fingerprints of weights saved by chips must be matched to training records, so forged records would defeat them and true ones would explain them.
- [Getting chips with built-in controls into wide use in time](hardware-limits.md#controls-27): Catching large training runs from fingerprints saved by chips needs chip features that take years to design and spread into wide use.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): Weight fingerprints saved by chips could expose training that a developer left out of its reported computing total.
