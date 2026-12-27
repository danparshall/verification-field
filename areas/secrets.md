# Protection of secrets and model weights

[← All areas](../README.md)

Whether sensitive information and AI systems stay protected, both from the checking itself and from outside attackers. Covers leaks through inspectors, instruments and side channels, checks that reveal only the answer, users' privacy, theft of model weights, AI systems copying themselves out, and the security practices, staff vetting and security testing of AI developers.

15 problems:

- [secrecy-01](#secrecy-01): Checks that reveal only whether the rules were kept (Started)
- [secrecy-02](#secrecy-02): Checking sensitive sites and military AI without exposing national secrets (Analyzed)
- [secrecy-03](#secrecy-03): Which confidential AI claims can cryptography check, and at what cost? (Started)
- [secrecy-04](#secrecy-04): Letting outsiders examine and test models without leaking either side's secrets (Started)
- [secrecy-05](#secrecy-05): Verification equipment and facilities that cannot leak, steal or sabotage (Analyzed)
- [secrecy-07](#secrecy-07): Auditing user and training data without exposing the people in it (Posed)
- [secrecy-08](#secrecy-08): Protecting model weights from theft by the most capable states (Started)
- [secrecy-09](#secrecy-09): Showing other countries that model weights are secure and unmoved (Analyzed)
- [secrecy-10](#secrecy-10): Protecting algorithmic secrets and restricted know-how (Posed)
- [secrecy-11](#secrecy-11): Stopping users from copying a model through its answers (Posed)
- [secrecy-12](#secrecy-12): Stopping AI systems from escaping or attacking their host computers (Posed)
- [secrecy-13](#secrecy-13): Agreed AI security standards matched to the threats each component faces (Analyzed)
- [secrecy-14](#secrecy-14): Trustworthy audits and attack tests of AI developers' security (Posed)
- [secrecy-15](#secrecy-15): Vetting staff at AI companies against insider threats (Posed)
- [secrecy-17](#secrecy-17): Deterring states from stealing or sabotaging AI systems (Posed)

<a id="secrecy-01"></a>

## secrecy-01: Checks that reveal only whether the rules were kept

A verifier needs to learn whether a rule was kept, and ideally nothing else. The evidence, such as training records, code, weights or workload details, is often exactly what a company or state most wants to hide. Parties may then refuse checks. One source calls the viability of privacy-preserving checks its central technological crux. Many proposals put a trusted computer cluster between the two sides that releases only a pre-agreed result. Recent work limits disclosure on six bounded tasks, but whether this holds for frontier computing against a hostile state is still conjecture. Also unsettled are how to follow up a suspected violation, and how people can trust a verdict reached by AI on data they cannot see.

**What progress would look like.** A published check of one realistic training or inference workload that gives a correct verdict, with a measurement of what a hostile state-level verifier could learn beyond it.

**Status: Started.** Abdelghafar & Kulp (2026) measured what minimal releases reveal, using real GPU power, telemetry and electromagnetic data, across six bounded checks. Protection against repeated queries, combined data or a hostile state is not shown.

**Bears on:** tooling

**Read first**

- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Projects · Y.M., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- Strategy · R.D., 2026, community discussion paper
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Inference recomputation that keeps up with frontier models in production](declared-work.md#declared-01): Developers may refuse to have their work rerun unless the checking cluster reveals only whether the rules were kept.
- [Whether AI systems can be trusted to carry out verification](field-readiness.md#readiness-12): An AI inspector could see secret evidence and report only whether the rules were kept, but only if people can trust a verdict they cannot check.
- [Building a working flexHEG device for leading AI chips](hardware-limits.md#controls-13): A sealed device beside each AI chip could show that rules were kept without revealing model details, which is one route to checks that disclose only the answer.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): Checks that reveal only a yes-or-no answer protect secrets but leave little to go on when a violation is suspected, so follow-up steps must be agreed in advance.
- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Checks that reveal only whether a rule was kept give the checker less information to misuse, so they are a technical safeguard against surveillance and spying.
- [Designing a neutral data center that rival states both trust](monitoring-equipment.md#equipment-07): Many checks that reveal only a yes-or-no answer rely on a computing facility both sides trust to see the secrets and release nothing else.
- [Giving enough evidence of compliance without exposing secrets](rules-and-proof.md#treaty-09): Checks that reveal only whether rules were kept would ease the conflict between strong evidence and secrecy that otherwise limits which agreements are possible.
- [Checking declared work when code, data and weights stay secret](declared-work.md#declared-11): Checking declared work while code, data and weights stay secret is the main test of whether a check can reveal only a yes or no.
- [Proving facts about computing use without revealing the workload](workload-kind.md#workload-04): Proving facts about computing use without showing the workload is one concrete case of a check that reveals only whether a rule was kept.
- [Checking that a known cluster runs no work a rule bans](workload-kind.md#workload-03): Searching a cluster's work for violations can expose model weights and code, so operators may refuse unless the check reveals only whether the rules were kept.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [An Operational Approach to Information Leakage](https://doi.org/10.1109/tit.2019.2962804) · Ibrahim Issa, Aaron B. Wagner, Sudeep Kamath, 2020

<a id="secrecy-02"></a>

## secrecy-02: Checking sensitive sites and military AI without exposing national secrets

Access that shows compliance can also reveal unrelated facts: where sensitive sites are, how many AI-enabled weapons a state operates, its power grid's layout, or weaknesses an enemy could use. Inspectors can notice more than their task requires, though one source thinks this risk is low inside AI data centers. Combining checks may expose more than any one alone. The conflict is especially severe for military AI, where usage logs can hold sensor and targeting data. Proposals include blurred timestamps, delayed checks, and building AI data centers away from military sites. Open questions are how severe the trade-off is, what would ease it, whether monitoring data can fully hide location, and whether states would accept disclosure even years later.

**What progress would look like.** A published trial at a working site in which a skilled team records what unrelated facts, such as location or number of systems, the checks exposed.

**Status: Analyzed.** Harack et al. (2025) analyze how checks expose locations, fleet sizes and power grids, and propose delays and bundled data commitments to limit this. No trial at a working site has recorded what unrelated facts the checks exposed.

**Bears on:** tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Confirming that declared chips stay at their declared sites](chip-supply.md#supply-06): Counting chips on site can reveal military or commercial secrets, so ways to limit what inspectors learn decide which sites can be checked and how often.
- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): Sending log fingerprints as work happens prevents deletion but can reveal sensitive activity, so what states will disclose shapes how logs are designed.
- [Keeping hardware guarantees in force inside military AI systems](hardware-limits.md#controls-21): Showing that a controlled chip remains inside a weapon may reveal design details an enemy could use, so it depends on checks that protect military secrets.
- [Monitoring key AI staff without exposing secrets](hidden-projects.md#covert-14): Lists and movements of key staff can reveal military or secret work, so monitoring people faces the same need to show compliance without exposing national secrets.
- [Finding terms that rival and essential states would accept](institutions.md#institutions-01): States may refuse terms whose checks expose military secrets, so ways to check sensitive sites safely widen the range of terms they could accept.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): States will grant inspection rights at sensitive sites only if visits do not expose military secrets, so safer ways of checking make stronger rights acceptable.
- [Verifying military limits that inspecting military sites cannot settle](institutions.md#institutions-25): Checking military AI limits means looking at sensitive sites and possibly civilian ones too, so it depends on methods that do not expose national secrets.
- [Verifying AI in mobile deployments, such as weapons](models-and-use.md#models-05): Checking the AI inside a weapon could reveal its sensors, targeting or weaknesses, so states will allow it only if those secrets are protected.
- [Giving enough evidence of compliance without exposing secrets](rules-and-proof.md#treaty-09): How far military and other sensitive sites can be checked without exposing secrets decides whether agreements covering them can be more than limited.
- [Keeping computations secret while able to prove them completely later](trusted-chips.md#trusted-24): States may accept checks on sensitive or military AI only if details stay hidden now and can be proven later, when disclosure does less harm.

<a id="secrecy-03"></a>

## secrecy-03: Which confidential AI claims can cryptography check, and at what cost?

A company or state may need to prove a claim about its AI work without showing the evidence. Zero-knowledge proofs show only that a claim is true. Homomorphic encryption and secure multi-party computation let others compute on hidden data. It is unclear which claims these methods can cover, such as which data trained a model, how it is used, or whether legal tests like proportionality were met. Cost is another obstacle: one source reports encrypted deep learning running about 100 times slower, and another asks for radically more efficient methods. Standard proof systems for machine learning hide the weights but need the model's architecture to be public. A version for one network type hides it, revealing only approximate scale.

**What progress would look like.** A published study shows, for a named list of confidential claims about a large model, which can be proven, what stays hidden, and the computing cost.

**Status: Started.** Sun, Li & Zhang (2024) built zkLLM, which proves a 13-billion-parameter model's inference in about 13 minutes while hiding its weights. Proofs of large-model training, hidden architectures for language models, and legal or usage claims remain open.

**Bears on:** tooling; cost

**Read first**

- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Cryptographic proofs of AI computation cheap and exact enough to use](declared-work.md#declared-10): The cost and accuracy of proofs of AI computation decide which confidential claims cryptography can check in practice.
- [Requiring several parties' consent to run a shared model](hardware-limits.md#controls-23): Running a shared model on encrypted data so that no party can use it alone depends on whether such cryptography can become fast enough for real AI work.
- [Verifying what data and methods a model was trained with](models-and-use.md#models-10): Cryptography might let a developer prove what data trained a model without revealing it, if such proofs can cover this claim at an acceptable cost.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Cryptographic checks need rules stated as exact technical claims, so the precision of an agreement's rules limits which of them can be checked privately.
- [Proving facts about computing use without revealing the workload](workload-kind.md#workload-04): Showing how much computing was used, or for what, without revealing the workload is a leading use for cryptographic proofs.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Architecture-private Zero-knowledge Proof of Neural Networks](https://eprint.iacr.org/2025/2211) · Yanpei Guo, Zhanpeng Guo, Wenjie Qu, Jiaheng Zhang, 2025
- [Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B](https://arxiv.org/abs/2609.27367) · Youki Lim, Sam Yong, 2026
- [zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference](https://eprint.iacr.org/2025/1184) · Wenjie Qu, Yijun Sun, Xuanming Liu et al., 2025

<a id="secrecy-04"></a>

## secrecy-04: Letting outsiders examine and test models without leaking either side's secrets

Outsiders can check more if they see a model's code, data and internals, but deeper access may also make it easier to copy the model or carry secrets out. How this risk varies with access is an open question. The evaluator has secrets too: a developer who knows the tests can prepare for them. But a developer who cannot see the tests may fear they probe military weak points instead of compliance. One source says tests hiding each side's secrets from the other have been prototyped on existing secure hardware. Others say best practices are lacking, and existing AI chips may not withstand well-resourced states. Human reviewers cannot erase what they saw; jointly designed AI reviewers are one idea.

**What progress would look like.** A demonstrated evaluation of a real model in which an independent team finds that neither the model's secrets nor the private tests leaked.

**Status: Started.** Rowstron (2026) built an AI auditor meant to run in secure hardware and tested it on 21 real codebases. The secure hardware was only emulated, the task was software rather than model evaluation, and no independent team tested for leaks.

**Bears on:** compliance; tooling

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Workshop · J.P., 2026, community discussion paper
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- Neutrality · Y.M., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Detecting declared code and data designed to fool the checks](declared-work.md#declared-04): Spotting deceptive code requires a close look at it, so it depends on access arrangements that do not leak the developer's or the checker's secrets.
- [Whether AI systems can be trusted to carry out verification](field-readiness.md#readiness-12): AI reviewers could examine a model without people carrying away its secrets, provided both sides can confirm the reviewer is competent and has no hidden functions.
- [Finding abilities that a developer or model deliberately hides](models-and-use.md#models-02): Bringing out hidden abilities probably needs deep access to a model, and how much access outsiders can get depends on protecting both sides' secrets.
- [Giving outsiders enough access to study AI systems without causing harm](models-and-use.md#models-03): Deeper access makes outside checks of a model more meaningful but raises the risk of leaks, so ways to prevent leaks decide how much access can be given.
- [Confirming that a model follows an agreed behavior specification](models-and-use.md#models-07): Confirming that a model follows agreed behavior probably needs deep access to it, which developers will allow only if their secrets are protected.
- [Trusting a verifier's hidden tests without revealing them](models-and-use.md#models-22): Outside testing of a model must protect the tester's hidden questions as well as the developer's secrets, or one side may refuse.
- [Designing a neutral data center that rival states both trust](monitoring-equipment.md#equipment-07): A data center trusted by both sides is one place where outsiders could test a model without either side's secrets leaking.
- [Using confidential computing to check the verification code itself](trusted-chips.md#trusted-25): Outside testing of a model puts both sides' secrets at risk, and protected computing might let each side check the other's code while its own data stays hidden.

<a id="secrecy-05"></a>

## secrecy-05: Verification equipment and facilities that cannot leak, steal or sabotage

Checking may place sensors, network taps, secure rooms or a computing cluster from one country inside another's data center. The host needs assurance that this equipment holds no hidden functions for theft or sabotage, and that nothing leaves except the agreed result. Each sensor channel is a possible leak, and true isolation is harder than it looks. Simple hardware might let evidence out while protecting secrets, but this is unproven. Zero leakage may not be reachable, since a fault triggered on purpose can leak one bit each time, so an acceptable amount must be worked out. The visiting side also has secrets, such as its checking code. Partial measures include supervised on-site use of equipment the host has inspected.

**What progress would look like.** An independent team attacks a prototype verification sensor or cluster and publishes an upper bound on what it could leak.

**Status: Analyzed.** Cankaya (2026) designs a checking environment from three independently sourced computing bases, and surveys physical leak paths and defenses with cost estimates. Nothing has been built or attacked by an independent team, and no upper bound on leakage has been measured.

**Bears on:** tooling

**Read first**

- Neutrality · Y.M., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026

**Also raised or discussed in**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Secure rooms and sealed perimeters for AI hardware that both sides trust](monitoring-equipment.md#equipment-06): A secure room supplied by one side and used by the other is acceptable only if the host can confirm it contains nothing that leaks or sabotages.
- [Securing the servers that repeat computations against tampering](monitoring-equipment.md#equipment-08): A checking server inside the operator's site must resist tampering by the operator and also be unable to leak the operator's secrets to the checker.
- [Network monitoring devices simple enough for rival states to trust](monitoring-equipment.md#equipment-11): A network monitor must be simple enough for the host to confirm that it cannot steal or sabotage, and for the checker to trust its records.
- [Finding hidden flaws in checking equipment from manufacture to use](monitoring-equipment.md#equipment-14): The host's assurance that checking equipment cannot steal or sabotage depends on inspecting that equipment for hidden flaws before and after it is installed.
- [Moving data safely between the operator and the checking servers](monitoring-equipment.md#equipment-19): Data entering a checking server could be used to attack it or make it leak secrets, so safe input and leak-proof equipment must be designed together.
- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): Where a shared facility sits and who controls it decide who could tamper with it, so technical safeguards and political arrangements must be settled together.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [A generalized approach to estimation of memoryless covert channel information leakage capacity](https://doi.org/10.1016/j.array.2022.100131) · Baki Berkay Yilmaz, Nader Sehatbakhsh, Moumita Dey, Chia-Lin Cheng, Milos Prvulovic, Alenka Zajić, 2022

<a id="secrecy-07"></a>

## secrecy-07: Auditing user and training data without exposing the people in it

Judging how AI is used, or what effects it has, can require looking at user conversations, training data or cloud customers' records. These may hold personal, medical or confidential information, and storing them for checking creates its own risk. It is not known how to structure access so that audits are meaningful and the people in the data stay protected, including when records are spread over several companies. Suggested starting points are OpenSAFELY, an existing example of safe access to sensitive data, joint computation on data that stays private, and auditing by trusted AI agents.

**What progress would look like.** A published audit based on real user logs, with a measured limit on what it reveals about any one person.

**Status: Posed.** Open Problems in Technical AI Governance asks how audits can use user data while protecting people, and points to OpenSAFELY as a model. No audit design for AI user logs, and no measured limit on what one reveals about a person, is reported.

**Bears on:** compliance; tooling

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Giving outsiders enough access to study AI systems without causing harm](models-and-use.md#models-03): Outside study of training data and usage records depends on ways to protect the people whose information those records contain.
- [Finding and removing harmful, biased or unlicensed content in huge training datasets](models-and-use.md#models-11): Screening training data for harmful or unlicensed content means examining records about real people, so it needs methods that protect their privacy.
- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Access to people's conversations and records could be turned to surveillance, so technical privacy protection and legal limits on those doing the checking must support each other.
- [Learning what computing is used for without exposing private workloads](workload-kind.md#workload-06): Learning what customers use computing for can expose personal or confidential data, so privacy-safe auditing methods decide how far regulators can look.

<a id="secrecy-08"></a>

## secrecy-08: Protecting model weights from theft by the most capable states

Weights are digital, so once stolen they can be copied without limit, and limits on who has a capable model lose much of their meaning. Verification clusters that repeat a developer's computations need the same protection. Sources say no civilian AI data center is believed able to withstand a serious attack by a capable state, and that reaching the top security levels may take five years or more. Current protected hardware was not built for sustained attack by such adversaries. Proposals include data centers built from scratch, a sealed module that keeps weights encrypted and only runs models, measures so that one broken chip does not expose the weights, and interfaces that limit how much data can leave.

**What progress would look like.** An AI data center holding frontier weights in protected hardware withstands an independent test that simulates a top-level state attacker.

**Status: Started.** Rinberg et al. (2025) built and tested a detector for weights smuggled out through a model's answers, on open models up to 30 billion parameters. No data center has been shown to withstand a simulated top-level state attacker.

**Bears on:** completeness (covert)

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): A shared facility may hold copies of valuable models, so states will accept its location and operator only if theft by a capable state can be prevented.
- [Judging whether companies, one state or several should build frontier AI](institutions.md#institutions-15): A joint AI project would hold models that every rival wants, so whether and where to build it depends on protecting them from theft by capable states.
- [Setting US policy to deter theft and sabotage of AI](institutions.md#institutions-23): Technical protection of model weights and threats of retaliation are two routes to stopping theft by states; weakness in one puts more weight on the other.
- [Removing dangerous abilities from models so that they stay removed](models-and-use.md#models-13): Safeguards can be stripped once someone holds a model's weights, so weak safeguards make theft worse and durable ones would make it less harmful.
- [Designing a neutral data center that rival states both trust](monitoring-equipment.md#equipment-07): A shared facility that repeats a developer's work holds that developer's model weights, so it needs the same protection against theft by states.
- [Proving that all use of a deployed model is monitored for violations](models-and-use.md#models-14): Monitoring every use of a model fails if a copy is stolen, so claims of complete monitoring depend on strong protection of the weights.
- [Ensuring a model can run only on approved hardware](hardware-limits.md#controls-05): If a model could run only on approved hardware, stolen weights would be of little use, which offers a second line of defense against theft.
- [Showing other countries that model weights are secure and unmoved](secrets.md#secrecy-09): Strong protection of model weights has to exist before other countries can be shown that it works, and it must be built so they can check it.
- [Vetting staff at AI companies against insider threats](secrets.md#secrecy-15): Trusted staff can get around technical defenses, so protecting model weights from capable states also requires careful vetting of the people with access.
- [Deterring states from stealing or sabotaging AI systems](secrets.md#secrecy-17): Deterrence matters more while model weights cannot be fully protected, and stronger protection makes attacks costlier and less tempting.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Anti-Tamper Radio: System-Level Tamper Detection for Computing Systems](https://doi.org/10.1109/sp46214.2022.9833631) · Paul Staat, Johannes Tobisch, Christian Zenger, Christof Paar, 2022
- [Blueprint, Bootstrap, and Bridge: A Security Look at NVIDIA GPU Confidential Computing](https://arxiv.org/abs/2507.02770) · Zhongshu Gu, Enriquillo Valdez, Salman Ahmed et al., 2025
- [Confidential Computing on Heterogeneous CPU-GPU Systems: Survey and Future Directions](https://doi.org/10.1145/3793532) · Qifan Wang, David Oswald, 2026
- [EM-Fault It Yourself: Building a Replicable EMFI Setup for Desktop and Server Hardware](https://doi.org/10.1109/paine56030.2022.10014927) · Niclas Kuhnapfel, Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Christian Werling, Jean-Pierre Seifert, 2022
- [MOLE : Breaking GPU TEE with GPU-Embedded MCU](https://doi.org/10.1145/3719027.3744823) · Hongyi Lu, Yunjie Deng, Sukarno Mertoguno, Shuai Wang, Fengwei Zhang, 2025
- [One Glitch to Rule Them All: Fault Injection Attacks Against AMD's Secure Encrypted Virtualization](https://arxiv.org/abs/2108.04575) · Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Jean-Pierre Seifert, 2021
- [PMFault: Faulting and Bricking Server CPUs through Management Interfaces](https://doi.org/10.46586/tches.v2023.i2.1-23) · Zitai Chen, David Oswald, 2023
- [Plundervolt: Software-based Fault Injection Attacks against Intel SGX](https://doi.org/10.1109/sp40000.2020.00057) · Kit Murdock, David Oswald, Flavio D. Garcia, Jo Van Bulck, Daniel Gruss, Frank Piessens, 2020
- [Secure Cross-Domain Data Validation with Field Programmable Gate Arrays](https://doi.org/10.34190/iccws.21.1.4456) · Abigail Cliche, James Brock, Ryan Longwell, Jason Dahlstrom, Stephen Taylor, 2026
- [The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs](https://doi.org/10.1109/fdtc53659.2021.00021) · Otto Bittner, Thilo Krachenfels, Andreas Galauner, Jean-Pierre Seifert, 2021
- [WireTap: Breaking Server SGX via DRAM Bus Interposition](https://doi.org/10.1145/3719027.3765204) · Alex Seto, Oytun Kuday Duran, Samy Amer et al., 2025
- [faulTPM: Exposing AMD fTPMs' Deepest Secrets](https://arxiv.org/abs/2304.14717) · Hans Niklas Jacob, Christian Werling, Robert Buhren, Jean-Pierre Seifert, 2023

<a id="secrecy-09"></a>

## secrecy-09: Showing other countries that model weights are secure and unmoved

Some agreements depend on knowing where every copy of a model is, or on sharing weights only with licensed holders in member countries. That works only if other countries can confirm that the weights are well guarded and have not gone elsewhere. Sources say it may be easy to verify security good enough to stop theft of chips, but harder for the much higher level needed to stop theft of weights. Joint monitoring of network traffic is one idea, though its source leaves it out of scope. One source doubts whether verifying that a theft happened would clearly help relations between states.

**What progress would look like.** A published procedure, tried at one site, by which a foreign party confirms a data center's weight security and detects staged removals of weights.

**Status: Analyzed.** Cankaya (2026) proposes network taps that let a verifier check that all data leaving a data center is explained by declared activity. No foreign party has tried this at a site, and confirming a site's overall weight security has no procedure.

**Bears on:** completeness (covert)

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Ensuring a model can run only on approved hardware](hardware-limits.md#controls-05): Tying a model to approved hardware could help show other countries that its weights have not moved, which some agreements on sharing or limiting models would require.
- [Showing that shared AI knowledge and resources arrive and stay protected](institutions.md#institutions-03): A state sharing model weights with partners needs proof that they stay guarded and are not moved, which is one of the hardest parts of checking a sharing deal.
- [Proving that all use of a deployed model is monitored for violations](models-and-use.md#models-14): Monitoring of a model's use is complete only if every copy is accounted for, so countries need evidence that the weights have not gone elsewhere.
- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): Strong protection of model weights has to exist before other countries can be shown that it works, and it must be built so they can check it.
- [Trustworthy audits and attack tests of AI developers' security](secrets.md#secrecy-14): Other countries can believe that model weights are well guarded only if security audits are credible, including to those who distrust the developer.

<a id="secrecy-10"></a>

## secrecy-10: Protecting algorithmic secrets and restricted know-how

Training methods, design ideas and evaluation results can help a rival or a covert project even if no weights are stolen. They are often small pieces of knowledge, so they are hard to guard. One source calls for security standards for these insights, alongside those for weights. Another holds that securing most AI algorithms will be nearly impossible, so the main defense is to limit how far legal projects advance them. An agreement that requires openness about research makes this harder still. Where knowledge is shared or taught to foreign partners, controls must ensure it is not passed on. It is unsettled how much protection is achievable, and how far slowing the spread would help.

**What progress would look like.** A published assessment that sorts algorithmic insights by sensitivity and states which protections were tested and how well they held.

**Status: Posed.** AI Security Priorities calls for standards to protect algorithmic insights, while Halstead & Larsen (2026) judge that securing most algorithms is nearly impossible. No assessment sorts insights by sensitivity or tests any protection.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026

**Related problems**

- [Detecting banned AI research](hidden-projects.md#covert-15): Banned research may produce only small pieces of knowledge that spread easily and leave little trace, so where detecting the work fails, containing its results matters more.
- [Showing that shared AI knowledge and resources arrive and stay protected](institutions.md#institutions-03): States that share AI knowledge need assurance it will not be passed on, which depends on how well methods and know-how can be protected at all.
- [Keeping compute thresholds valid as AI methods improve](rules-and-proof.md#treaty-01): If better training methods can be kept from spreading, a computing threshold stays meaningful for longer; if they leak, it must be lowered sooner.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): If research insights cannot be kept secret, limiting which research is allowed becomes the main defense, so this bears on which activities to restrict.
- [Giving enough evidence of compliance without exposing secrets](rules-and-proof.md#treaty-09): Openness about research helps show compliance but also spreads useful methods, so the level of openness agreed must reflect what needs protecting.

<a id="secrecy-11"></a>

## secrecy-11: Stopping users from copying a model through its answers

Guarding stored weights is not enough. Someone who can only send questions to a model may use its answers to train a close copy, called distillation, or to recover facts about its design. This matters for an agreement because a secret project could use a legal project's model to catch up. The difficulty is that a model's ordinary answers themselves give information away. Limiting this is described as an open problem for many uses. Suggested measures include hiding the model's reasoning steps and shortening its answers to brief summaries. One source is unsure how well such measures would hold against a determined adversary, and recommends regular trials in which researchers try to copy current leading models.

**What progress would look like.** A published trial in which researchers try to copy a leading model through its answers, reporting how much each named defense reduces their success.

**Status: Posed.** AI Security Priorities calls copying through model outputs an open problem, and the AI 2040 Verification Plan suggests hiding reasoning and shortening answers. No trial reports how much any defense reduces copying of a leading model.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Ensuring a model can run only on approved hardware](hardware-limits.md#controls-05): Tying a model's weights to approved hardware does not stop someone copying the model through its answers, so that route must be limited too.
- [Verifying what data and methods a model was trained with](models-and-use.md#models-10): Copying a model by training on its answers may be hard to detect afterwards, which makes preventing it at the source more important, and the reverse.
- [Keeping compute thresholds valid as AI methods improve](rules-and-proof.md#treaty-01): Copying a strong model into a smaller one takes little computing, so if copying cannot be stopped, limits based on training computing miss capable models.

<a id="secrecy-12"></a>

## secrecy-12: Stopping AI systems from escaping or attacking their host computers

AI agents may have broad access to the systems that run them. One might try to copy its own weights out or attack its host, on its own or directed by an insider or criminal. Such agents combine the dangers of insiders and outsiders. One source says systems able to constrain sophisticated models trying to escape are not yet robust enough. Another recommends cataloging how agents could attack, and using formal verification, meaning mathematical proof that a system obeys set limits, to control which agents can communicate and how much information passes between them. Such proof cannot remove every risk. Agents approving each other's actions is weaker than human approval, since similar agents may share blind spots.

**What progress would look like.** A published catalog of agent attack routes, and a containment system that stops a capable model instructed to escape across a set of attack trials.

**Status: Posed.** AI Security Priorities calls for a catalog of ways agents could attack their hosts and for verified limits on what they exchange. No finished catalog, and no containment system tested against a capable model told to escape, is reported.

**Bears on:** completeness (covert)

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026

**Related problems**

- [Limiting and overseeing AI agents that act on their own](models-and-use.md#models-15): Limits on what AI agents may do and see are part of what must hold if an agent tries to escape or attack its host computers.
- [Measuring what AI agents can do and what risks they pose](models-and-use.md#models-24): Defenses against AI agents escaping or attacking their hosts should be matched to what tests show those agents can do.
- [Designing shared emergency powers over AI that states cannot misuse](institutions.md#institutions-18): If an AI system escapes its developer's control, states may need shared emergency powers; how well escape can be prevented shows how urgent those powers are.

<a id="secrecy-13"></a>

## secrecy-13: Agreed AI security standards matched to the threats each component faces

There are no agreed AI security standards. One source says existing processes are inconsistent or incomplete, developers often lack clear guidance, and uneven protection leaves gaps that attackers can exploit. A standard must say which parts of an AI system are critical, what threatens each one, and what protection is adequate. Publicly known attacks are only a fraction of what happens. A known fix may still go unused, because it is costly, hard to distribute or build in, or beyond what an organization can manage. Suggested steps include a table matching security goals to components, clear requirements for each security level, a shared collection of trusted tools, government pilot programs, and requirements that could tighten as AI becomes more capable.

**What progress would look like.** A standards body publishes requirements for each security level, matched to components and threats, and at least one leading developer adopts them.

**Status: Analyzed.** RAND's security levels, used in AI Security Priorities, give a tiered framework for protecting AI systems. Detailed requirements for the top level are still being defined, and no standards body has published component-by-component requirements that a leading developer has adopted.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025

**Also raised or discussed in**

- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Assessing how easily AI systems can be attacked or manipulated](models-and-use.md#models-16): Security standards for AI need tests that show whether a system resists attack, and tests need standards that say what level of resistance is adequate.
- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Security standards leave gaps if countries apply different ones, so technical content and international agreement on common rules depend on each other.
- [Trustworthy audits and attack tests of AI developers' security](secrets.md#secrecy-14): Auditors need an agreed standard to test against, and their attack tests show whether that standard asks for the right protections.
- [Setting and certifying a required level of chip hardware security](trusted-chips.md#trusted-29): Security levels for AI chips are one part of a full AI security standard, so the two need matching threats, levels and certification.
- [Protecting the off-chip keys that control many chips from theft](trusted-chips.md#trusted-27): Bodies that hold keys for many chips need security rules matched to the threat, and agreed standards could say what protection they must have.

<a id="secrecy-14"></a>

## secrecy-14: Trustworthy audits and attack tests of AI developers' security

Outsiders need a credible way to tell whether an AI developer is really secure. There is no agreement on what to test, and existing audits do not fit risks such as copied models or poisoned training data. Nobody has shown that assessments find real weaknesses, or that different assessors agree. A strong test is to have skilled people attack the developer as a real enemy would, known as red-teaming. No commercial service can fully simulate a well-resourced state, and no shared standards exist for such exercises. Underfunded or restricted teams can give false confidence. Sources ask for continuous checks of actual practice, rules on who is qualified and independent, and proof that findings are fixed. Experts are scarce.

**What progress would look like.** A published study in which several independent teams assess and attack the same AI developer, and their findings are compared with known weaknesses.

**Status: Posed.** AI Security Priorities says that whether security assessments find real weaknesses, or agree with each other, is untested. No comparison of independent teams assessing the same AI developer is reported.

**Bears on:** completeness (covert); tooling

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Related problems**

- [Agreed AI security standards matched to the threats each component faces](secrets.md#secrecy-13): Auditors need an agreed standard to test against, and their attack tests show whether that standard asks for the right protections.
- [Showing other countries that model weights are secure and unmoved](secrets.md#secrecy-09): Other countries can believe that model weights are well guarded only if security audits are credible, including to those who distrust the developer.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Truth-telling by Third-party Auditors and the Response of Polluting Firms: Experimental Evidence from India](https://doi.org/10.1093/qje/qjt024) · Esther Duflo, Michael Greenstone, Rohini Pande, Nicholas Ryan, 2013

<a id="secrecy-15"></a>

## secrecy-15: Vetting staff at AI companies against insider threats

One compromised insider could copy years of research in minutes. Ordinary background checks are described as insufficient against insiders and infiltration by foreign states. For example, they cannot identify someone whose finances leave them open to blackmail. Sources propose clearance-like systems and personnel-security laws. Unsettled points include who would be covered, how rules would be enforced, how trade secrets would be protected, and what legal powers could extend to private labs. Some strict measures might be discriminatory if a company applied them without a government mandate. The staff and procedures to process clearances also have to be built. Vetting must do this without slowing research or driving away talented people.

**What progress would look like.** A trial of a stronger vetting process at one AI company, reporting its legal basis, what it detected, and its effect on hiring and research speed.

**Status: Posed.** AI Security Priorities lists open legal and practical questions about clearance-like vetting at AI companies. No worked-out vetting scheme or company trial, with results on detection, hiring or research speed, is reported.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Also raised or discussed in**

- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025

**Related problems**

- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): Trusted staff can get around technical defenses, so protecting model weights from capable states also requires careful vetting of the people with access.
- [Setting US policy to deter theft and sabotage of AI](institutions.md#institutions-23): Foreign pressure on AI company staff is a threat that vetting tries to block and that government policy tries to deter.

<a id="secrecy-17"></a>

## secrecy-17: Deterring states from stealing or sabotaging AI systems

Besides defending systems, governments may try to discourage other states from stealing or attacking them. Sources say the United States lacks a clear strategy for this. One difficulty is showing who carried out a cyber operation or theft, and deciding how to act on that judgment. Another is knowing how rivals would read different U.S. positions, including how a crisis might grow; no consolidated analysis exists. Openly naming AI systems as strategic could also backfire by signaling both their value and their weakness. A strategy must balance what is said publicly against what is kept private, and settle the duties of companies and the help governments owe them.

**What progress would look like.** A published analysis comparing how key rivals would likely read several U.S. deterrence positions, including the risks of escalation.

**Status: Posed.** AI Security Priorities says the United States lacks a clear deterrence strategy for AI theft and sabotage. It finds no consolidated analysis of how rivals would read different positions, including the risk of escalation.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Related problems**

- [Setting US policy to deter theft and sabotage of AI](institutions.md#institutions-23): United States policy on deterring attacks on AI developers depends on the wider question of what would discourage states from stealing or sabotaging AI systems.
- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): Punishing theft or sabotage and punishing treaty violations raise the same difficulty: a response must be strong enough to deter without causing dangerous escalation.
- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): Deterrence matters more while model weights cannot be fully protected, and stronger protection makes attacks costlier and less tempting.
