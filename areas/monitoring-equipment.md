# Trustworthy monitoring equipment and facilities

[← All areas](../README.md)

Whether the equipment and buildings that both sides rely on for checking can be trusted, built, installed and kept running. Covers network taps, analog sensors, verification servers used to repeat computations, redundant devices from different makers, tamper-evident enclosures and seals, secure rooms, and neutral or jointly run data centers.

16 problems:

- [equipment-03](#equipment-03): Safe and reliable responses when tampering is detected (Started)
- [equipment-04](#equipment-04): Maintaining sealed AI hardware without giving cover for tampering (Started)
- [equipment-06](#equipment-06): Secure rooms and sealed perimeters for AI hardware that both sides trust (Analyzed)
- [equipment-07](#equipment-07): Designing a neutral data center that rival states both trust (Analyzed)
- [equipment-08](#equipment-08): Securing the servers that repeat computations against tampering (Analyzed)
- [equipment-09](#equipment-09): Trusted clusters that can repeat work across different AI chips (Started)
- [equipment-10](#equipment-10): Building network taps fast enough for AI training traffic (Started)
- [equipment-11](#equipment-11): Network monitoring devices simple enough for rival states to trust (Analyzed)
- [equipment-12](#equipment-12): Trustworthy analog sensors for AI chips (Started)
- [equipment-13](#equipment-13): Building checking hardware when rivals distrust each other's chips (Analyzed)
- [equipment-14](#equipment-14): Finding hidden flaws in checking equipment from manufacture to use (Started)
- [equipment-15](#equipment-15): Checking that installed monitoring equipment is correct and stays in place (Posed)
- [equipment-16](#equipment-16): Making and installing monitoring equipment at scale in time (Analyzed)
- [equipment-17](#equipment-17): Checking software that all parties can trust (Analyzed)
- [equipment-18](#equipment-18): Adding a trusted signing device to each AI server (Posed)
- [equipment-19](#equipment-19): Moving data safely between the operator and the checking servers (Analyzed)

<a id="equipment-03"></a>

## equipment-03: Safe and reliable responses when tampering is detected

For checking past behavior, showing that tampering happened may be enough. To guarantee future use, the protected chip must react by disabling itself or erasing its keys. It is open how to do this safely and reliably. Physically destroying parts of the chip with reactive material is experimental and raises safety concerns. Other methods need charged capacitors or must be designed into the chip. Erasing keys may be enough for most uses, according to one source. A response that fires by mistake would destroy costly hardware, and the rate of false alarms in normal operation is unknown. The response must also still work when power is cut, so an internal battery is suggested, but a battery can run out.

**What progress would look like.** A tested tamper-response design with measured false-alarm and missed-detection rates, including with outside power removed.

**Status: Started.** Immler et al. (2019) built and tested a cover whose secret key is lost if it is breached, without needing a battery. False-alarm and missed-detection rates on AI hardware, and safe ways to disable a chip, remain open.

**Bears on:** tooling; prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Proposals · R.D., 2026, community discussion paper
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024

**Related problems**

- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): Hardware that disables itself when tampered with is an automatic penalty, so its technical reliability and its political credibility have to be settled together.
- [Deciding whether chips should enforce rules or only verify them](hardware-limits.md#controls-20): If hardware only has to provide evidence, showing that tampering happened may be enough; if it must enforce rules, it also has to disable itself or erase its keys.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): A tamper alarm may be a false one, so the parties need an agreed way to investigate it, and the false alarm rate decides how often that happens.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Secure Physical Enclosures from Covers with Tamper-Resistance](https://doi.org/10.46586/tches.v2019.i1.51-96) · Vincent Immler, Johannes Obermaier, Kuan Kuan Ng et al., 2018

<a id="equipment-04"></a>

## equipment-04: Maintaining sealed AI hardware without giving cover for tampering

AI chips often fail, and every repair opens the enclosure and gives a chance to tamper. The more chips share one enclosure, the more often someone must open it. So how large an enclosure can be depends on how often chips fail, which has not been studied enough. One answer is to never open it, using spare chips and gentler operating settings. It is not known whether hardware is reliable enough for this, or what the spares would cost. Other options are repairs watched by inspectors, automated repair, returning equipment to a checking facility, and destroying every replaced part. Watched repairs have unknown overhead. A repair process must also not allow a cheater to reset the record of tampering.

**What progress would look like.** A sealed cluster runs for a stated long period without being opened, with failure rates and spare capacity published.

**Status: Started.** Ostrouchov et al. (2020) measured failures of 18,688 graphics chips over several years in a maintained supercomputer. No sealed cluster of current AI chips has been run, and the spare capacity needed is unknown.

**Bears on:** tooling

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- Projects · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- Neutrality · Y.M., 2026, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Building chip-group limits that owners cannot undo or bypass](hardware-limits.md#controls-08): Replacing broken chips can open a loophole both in sealed enclosures and in fixed chip groups, so both need a repair process that cheaters cannot exploit.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Revisiting Reliability in Large-Scale Machine Learning Research Clusters](https://doi.org/10.1109/hpca61900.2025.00096) · Apostolos Kokolis, Michael Kuchnik, John Hoffman et al., 2025
- [The GPU Resilience Lottery: Understanding and Taming Real-World Hardware Errors in Heterogeneous AI Infrastructure](https://doi.org/10.1145/3849815) · Xinkai Wang, Yunwei Li, Chao Li et al., 2026

<a id="equipment-06"></a>

## equipment-06: Secure rooms and sealed perimeters for AI hardware that both sides trust

Containing an AI cluster physically could ensure that nothing enters or leaves unseen. Secure rooms used for classified information (called SCIFs) are a mature technology, but it is open whether they can be adapted to AI computing, for example by running liquid cooling through the wall. Trust between countries is harder. A foreign country must believe that a room set up by the operator has no secret communication channels, and the operator must be able to trust a room set up by an inspector. A two-layer room, one layer from each party, might help. Proposals also assume continuous monitoring of people, devices and suspicious radio or sound signals. One source's idea, a monitored container data center, is highly speculative.

**What progress would look like.** A two-layer secure room or container is built and a test team's attempts to get data out are published.

**Status: Analyzed.** Cankaya (2026) gives a paper design and rough costs for shielded enclosures around AI racks. No two-layer room trusted by both sides has been built, and no team has tested whether data can get out.

**Bears on:** tooling

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- Projects · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Neutrality · Y.M., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): Secure rooms that both sides trust could allow checking inside one side's territory, which would reduce the need to find a neutral country.
- [Verification equipment and facilities that cannot leak, steal or sabotage](secrets.md#secrecy-05): A secure room supplied by one side and used by the other is acceptable only if the host can confirm it contains nothing that leaks or sabotages.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Analysis of EMP Shielding with Multi-Layered Waveguide-Below-Cutoff Array Using Modified Shielding Effectiveness Equation](https://doi.org/10.5515/kjkiees.2017.28.6.452) · Sangin Kim, Yuna Kim, Jong-Gwan Yook, 2017
- [Electromagnetic pulse shielding effectiveness of circular multi-waveguides for fluids](https://doi.org/10.1016/j.rinp.2020.102946) · Sangho Yoon, Kwan Jeong, Sohail Mumtaz, Eun Ha Choi, 2020
- [ODINI: Escaping Sensitive Data From Faraday-Caged, Air-Gapped Computers via Magnetic Fields](https://doi.org/10.1109/tifs.2019.2938404) · Mordechai Guri, Boris Zadov, Yuval Elovici, 2020
- [PowerHammer: Exfiltrating Data From Air-Gapped Computers Through Power Lines](https://doi.org/10.1109/tifs.2019.2952257) · Mordechai Guri, Boris Zadov, Dima Bykhovsky, Yuval Elovici, 2020
- [RAMBO: Leaking Secrets from Air-Gap Computers by Spelling Covert Radio Signals from Computer RAM](https://arxiv.org/abs/2409.02292) · Mordechai Guri, 2024

<a id="equipment-07"></a>

## equipment-07: Designing a neutral data center that rival states both trust

Many checking schemes assume a facility that rival parties all trust to repeat computations and keep secrets. Whether one can be built is unknown. The main barriers are security problems with no publicly known robust solution. Full mutual trust may not be needed: perhaps the checked party need only trust that its secrets are safe, and the checker that the results are right. Sources propose many ways to divide control, such as a third-party operator, guards from a neutral country, or the checker supplying the hardware. Also open are whether to build new or convert a site, and how both sides can watch an isolated facility without breaking its isolation. One small project of about 100 chips exists.

**What progress would look like.** A published facility design states who controls and monitors each part, its cost and unsolved security problems, and is attack-tested by both sides.

**Status: Analyzed.** Shavit (2023) and Harack et al. (2025) sketch neutral facilities, and a community discussion paper compares ways to divide control. No costed full design or attack test by both sides has been published.

**Bears on:** tooling

**Read first**

- Neutrality · Y.M., 2026, community discussion paper
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Projects · Y.M., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Checking declared work when code, data and weights stay secret](declared-work.md#declared-11): A data center that rivals both trust could check secret models by rerunning them without handing them to the other side.
- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): A data center that rivals both trust needs both a secure technical design and an acceptable location and operator; weakness in one raises the demands on the other.
- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): Many checks that reveal only a yes-or-no answer rely on a computing facility both sides trust to see the secrets and release nothing else.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): A data center trusted by both sides is one place where outsiders could test a model without either side's secrets leaking.
- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): A shared facility that repeats a developer's work holds that developer's model weights, so it needs the same protection against theft by states.

<a id="equipment-08"></a>

## equipment-08: Securing the servers that repeat computations against tampering

One way to check declared work is to repeat a random sample of it on a separate server. This only works if that server's results can be trusted. It may have to sit inside the data center being checked, possibly under the operator's control. Two sources say that hardening it needs significant research, and that the integrity of the report it sends out has not been explored. It must also not leak the operator's secrets to the checker. How to power it securely and who may give it administrative commands are open. One source says defending hardware against states with physical access is extremely hard, and suggests aiming first to detect tampering in monitored facilities.

**What progress would look like.** A published server design, including its reporting channel, survives an independent attack team with physical access.

**Status: Analyzed.** Cankaya's 2026 system overview designs a checking environment from three independently sourced computers whose outputs are compared. Nothing has been built or attack-tested, and the integrity of the outgoing report is still open.

**Bears on:** correctness; tooling

**Read first**

- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [Example Schemes for Verifying High-Stakes AI Agreements](https://amododesign.com/notes/2026-06-23-verification-algorithms/) · Amodo, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- Neutrality · Y.M., 2026, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Inference recomputation that keeps up with frontier models in production](declared-work.md#declared-01): Rerunning samples of declared AI work proves nothing unless the server doing the reruns is itself protected against tampering.
- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): Servers that repeat computations may sit under one side's control, so the location chosen determines how much physical tampering they must withstand.
- [Verification equipment and facilities that cannot leak, steal or sabotage](secrets.md#secrecy-05): A checking server inside the operator's site must resist tampering by the operator and also be unable to leak the operator's secrets to the checker.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Confidential Computing on Heterogeneous CPU-GPU Systems: Survey and Future Directions](https://doi.org/10.1145/3793532) · Qifan Wang, David Oswald, 2026
- [EM-Fault It Yourself: Building a Replicable EMFI Setup for Desktop and Server Hardware](https://doi.org/10.1109/paine56030.2022.10014927) · Niclas Kuhnapfel, Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Christian Werling, Jean-Pierre Seifert, 2022
- [One Glitch to Rule Them All: Fault Injection Attacks Against AMD's Secure Encrypted Virtualization](https://arxiv.org/abs/2108.04575) · Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Jean-Pierre Seifert, 2021
- [PMFault: Faulting and Bricking Server CPUs through Management Interfaces](https://doi.org/10.46586/tches.v2023.i2.1-23) · Zitai Chen, David Oswald, 2023
- [Plundervolt: Software-based Fault Injection Attacks against Intel SGX](https://doi.org/10.1109/sp40000.2020.00057) · Kit Murdock, David Oswald, Flavio D. Garcia, Jo Van Bulck, Daniel Gruss, Frank Piessens, 2020
- [The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs](https://doi.org/10.1109/fdtc53659.2021.00021) · Otto Bittner, Thilo Krachenfels, Andreas Galauner, Jean-Pierre Seifert, 2021
- [WireTap: Breaking Server SGX via DRAM Bus Interposition](https://doi.org/10.1145/3719027.3765204) · Alex Seto, Oytun Kuday Duran, Samy Amer et al., 2025
- [faulTPM: Exposing AMD fTPMs' Deepest Secrets](https://arxiv.org/abs/2304.14717) · Hans Niklas Jacob, Christian Werling, Robert Buhren, Jean-Pierre Seifert, 2023

<a id="equipment-09"></a>

## equipment-09: Trusted clusters that can repeat work across different AI chips

To check what a developer ran, a trusted cluster (a set of chips that both parties trust) may repeat part of the work. But its chips may differ from the developer's. Different chip designs might need different checking hardware or debugging, and debugging could be hard to do without leaking information to the checker. One source says maintaining compatible training clusters may prove quite challenging. If software is needed to convert the work, it is unclear who would write it and how it could be trusted. One suggestion is a separate trusted cluster for each type of training chip. Another is to develop checking methods that do not require the checker to repeat the training directly.

**What progress would look like.** One trusted cluster correctly repeats sampled workloads from two different chip types without leaking the developer's secrets.

**Status: Started.** Cankaya (2026) exactly reproduced the inference arithmetic of several NVIDIA chips in software on ordinary processors. Training, chips from other makers, practical speed and protection of the developer's secrets are not covered.

**Bears on:** correctness; tooling

**Read first**

- Workshop · J.P., 2026, community discussion paper
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Reproducing work on hardware different from the operator's](declared-work.md#declared-07): A trusted cluster with different chips can check a developer's work only if results can be reproduced or fairly compared across chip types.
- [Checking training, research and other varied work, not only inference](declared-work.md#declared-05): Checking training by repeating pieces of it needs a trusted cluster able to run that training, whatever chips the developer used.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Accelerating the Mitigation of LLM Inference Nondeterminism Across GPU Architectures](https://doi.org/10.48550/arxiv.2609.25624) · Liam Cooper, Shinnung Jeong, Hyeran Jeon, Jeffrey Young, Hyesoon Kim, 2026
- [Algorithms for Efficient Reproducible Floating Point Summation](https://doi.org/10.1145/3389360) · Willow Ahrens, James Demmel, Hong Diep Nguyen, 2020
- [Impacts of floating-point non-associativity on reproducibility for HPC and deep learning applications](https://doi.org/10.1109/scw63240.2024.00028) · Sanjif Shanmugavelu, Mathieu Taillefumier, Christopher Culver, Oscar Hernandez, Mark Coletti, Ada Sedova, 2024
- [Measuring and Reducing Cross-Vendor Mismatch in Language Models](https://arxiv.org/html/2610.05458) · Erland Hilman Fuadi, Chong Tian, Xiaosong Ma, Qirong Ho, 2026

<a id="equipment-10"></a>

## equipment-10: Building network taps fast enough for AI training traffic

A network tap copies, samples or fingerprints (hashes) the data moving between machines, so that a checker can later verify what was computed. It must keep up with the network without slowing AI work. About 1 Gb/s is enough for checking inference, but training probably needs 400 to 1600 Gb/s. Simple taps that split the light signal work at 400G. Sources knew of no demonstrations at 800G or 1600G. One source says hashing at full speed on reprogrammable chips (FPGAs) is mostly solved as research, but knows of no commercial product. Still open are whether sampling can replace hashing, whether off-the-shelf parts are good enough, and whether links inside a cluster, rack or chip can be tapped.

**What progress would look like.** A public demonstration records, hashes or samples live training traffic at 800 Gb/s or more, with published speed and delay measurements.

**Status: Started.** Reynolds and Foster (2026) hashed generated traffic at 400 Gb/s on a server, keeping up with large packets but not the smallest. Live training traffic, speeds of 800 Gb/s or more, and links inside racks remain undemonstrated.

**Bears on:** correctness; cost

**Read first**

- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- Projects · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checking training, research and other varied work, not only inference](declared-work.md#declared-05): Checking training by rerunning recorded pieces needs network taps fast enough to capture training traffic.
- [Explaining all of a cluster's network traffic from its declared work](declared-work.md#declared-15): Explaining all of a cluster's traffic requires recording it at full speed, and whether samples are enough for that decides how capable the taps must be.
- [Inference recomputation that keeps up with frontier models in production](declared-work.md#declared-01): Checking AI services by rerunning samples starts from traffic copied by network taps, so the taps must work at commercial scale without slowing the service.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Configurable FPGA Packet Parser for Terabit Networks with Guaranteed Wire-Speed Throughput](https://doi.org/10.1145/3174243.3174250) · Jakub Cabal, Pavel Benáček, Lukáš Kekely, Michal Kekely, Viktor Puš, Jan Kořenek, 2018
- [Hardware acceleration design of the SHA-3 for high throughput and low area on FPGA](https://doi.org/10.1007/s13389-023-00334-0) · Argyrios Sideris, Theodora Sanida, Minas Dasygenis, 2023

<a id="equipment-11"></a>

## equipment-11: Network monitoring devices simple enough for rival states to trust

A network tap records the data passing in and out of an AI cluster, for example as short fingerprints (hashes). The checker must trust it to record accurately; the operator must trust it not to enable sabotage or model theft. How to establish that trust between countries is open. One source argues for logic that is minimal and cannot be reprogrammed, but asks whether taps could also recognize what is being sent without adding serious weaknesses. Two sources suggest complex gateways that also organize and sample records. Another asks whether existing fast networking hardware could be trusted by the states involved, or new hardware built. One source warns of traffic routed around such devices and advanced physical attacks by states.

**What progress would look like.** A published security comparison of a minimal tap and a more capable gateway, each examined by an independent attack team.

**Status: Analyzed.** Cankaya (2026) designs a minimal, inspectable tap that the operator can also monitor. No version for rival states has been built, and nobody has published attack tests comparing it with a more capable gateway.

**Bears on:** tooling

**Read first**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Explaining all of a cluster's network traffic from its declared work](declared-work.md#declared-15): Explaining a cluster's traffic from its declared work is convincing only if both states trust the devices that record that traffic.
- [Verification equipment and facilities that cannot leak, steal or sabotage](secrets.md#secrecy-05): A network monitor must be simple enough for the host to confirm that it cannot steal or sabotage, and for the checker to trust its records.
- [Deciding which details of the checking methods should be public](rules-and-proof.md#treaty-19): Rivals can trust a network monitor more easily if its design is public, but publishing it may also show a cheater how to get around it.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [TNIC: A Trusted NIC Architecture](https://doi.org/10.48550/arxiv.2502.05338) · Dimitra Giantsidi, Julian Pritzi, Felix Gust, Antonios Katsarakis, Atsushi Koshiba, Pramod Bhatotia, 2025

<a id="equipment-12"></a>

## equipment-12: Trustworthy analog sensors for AI chips

Analog sensors measure power or other physical signals from AI chips. Placed near a chip, they could give evidence without trusting the chip itself. Suitable sensors must still be designed or found, and made. It is open how to make them show tampering, how to protect them from software attacks, and whether both sides could trust them. One source suggests first building sensors that reliably measure basic chip usage, and leaving recognition of the type of work for later.

**What progress would look like.** A sensor reliably measures basic chip usage on a running AI server and shows signs of tampering in independent tests.

**Status: Started.** Gargiulo and Kulp (2026) measured an AI chip's power draw externally and used it to recognize workloads. Making such a sensor show tampering, resist software attacks and earn both sides' trust remains undone.

**Bears on:** tooling

**Read first**

- Workshop · J.P., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Estimating operations performed from power, chip-hours and other outside measurements](workload-kind.md#workload-07): Estimating how much computing was done from power or other outside signals needs sensors that both sides believe, and the accuracy required shapes the sensor design.
- [Telling training, inference and non-AI work apart from observable signals](workload-kind.md#workload-01): Knowing which physical signals separate training from other work tells sensor builders what to measure, and trusted sensors are needed to use those signals in practice.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [PowerSensor3: A Fast and Accurate Open Source Power Measurement Tool](https://doi.org/10.1109/ispass64960.2025.00028) · Steven van der Vlugt, Leon Oostrum, Gijs Schoonderbeek et al., 2025
- [Taxonomy and Challenges of Out-of-Band Signal Injection Attacks and Defenses](https://arxiv.org/abs/1901.06935) · Ilias Giechaskiel, Kasper Bonne Rasmussen, 2019

<a id="equipment-13"></a>

## equipment-13: Building checking hardware when rivals distrust each other's chips

Whoever makes a device could plant a backdoor, so each side may distrust the other's chips. One source tentatively suggests no credibly neutral hardware exists for the US and China in the near term. Three decades of nuclear arms control research failed to produce mutually trusted electronics beyond simple designs. One answer is redundancy: each party supplies its own device, and a result counts only when the devices agree. This works only if they share no weaknesses, and it is unclear how to secure the alarm sent when they disagree. Other ideas are reprogrammable or purpose-built chips, older second-hand hardware, and test jobs that catch compromised machines. The smallest set of hardware that must be trusted is not settled.

**What progress would look like.** A checking computer or tap built from both sides' devices, including its alarm channel, is tested against a planted backdoor.

**Status: Analyzed.** Cankaya (2026) and Aarne and Petrie (2025) design systems in which each side supplies its own device and results are compared. No version with truly different hardware and a secure alarm has been tested against a planted backdoor.

**Bears on:** tooling

**Read first**

- Neutrality · Y.M., 2026, community discussion paper
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026

**Also raised or discussed in**

- Attestation · Y.M., 2026, community discussion paper
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Reproducing work on hardware different from the operator's](declared-work.md#declared-07): If work can be reproduced on different chips, each rival can check with hardware it trusts and need not rely on the other's chips.
- [Cryptographic proofs of AI computation cheap and exact enough to use](declared-work.md#declared-10): Affordable cryptographic proofs would reduce the need for checking hardware that rivals both trust, which is itself hard to build.
- [Getting governments, AI companies and rival states working on verification early](field-readiness.md#readiness-04): Checking hardware that rivals both accept probably needs experts from each side involved early, and joint experiments would show which designs each side is willing to trust.
- [Producing chips under mutual oversight without exposing trade secrets](trusted-chips.md#trusted-04): Making chips under joint oversight and comparing devices supplied by each side are alternative ways around distrust of the other's chip makers.
- [Designing security processors that rival parties can all trust](trusted-chips.md#trusted-07): A security processor that every rival trusts would reduce the need for duplicate devices from each side; without one, duplication matters more.
- [Showing that a chip has no hidden backdoor](trusted-chips.md#trusted-01): If no chip can be shown free of backdoors, rivals must build checking equipment that stays reliable even when some of its chips are compromised.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Accelerating the Mitigation of LLM Inference Nondeterminism Across GPU Architectures](https://doi.org/10.48550/arxiv.2609.25624) · Liam Cooper, Shinnung Jeong, Hyeran Jeon, Jeffrey Young, Hyesoon Kim, 2026
- [Algorithms for Efficient Reproducible Floating Point Summation](https://doi.org/10.1145/3389360) · Willow Ahrens, James Demmel, Hong Diep Nguyen, 2020
- [Measuring and Reducing Cross-Vendor Mismatch in Language Models](https://arxiv.org/html/2610.05458) · Erland Hilman Fuadi, Chong Tian, Xiaosong Ma, Qirong Ho, 2026
- [SAGE: Software-based Attestation for GPU Execution](https://arxiv.org/abs/2209.03125) · Andrei Ivanov, Benjamin Rothenberger, Arnaud Dethise, Marco Canini, Torsten Hoefler, Adrian Perrig, 2022

<a id="equipment-14"></a>

## equipment-14: Finding hidden flaws in checking equipment from manufacture to use

Checking equipment can be altered while it is made, shipped, installed or used. Each side must be able to confirm that a device is what it claims to be. A full design must say how to secure every step. One source says that making any lapse in a verification system's hardware, software or staff detectable is a major challenge. Suggestions are to carry out each step in an agreed way while all parties watch, and to let each party inspect every item or random samples, sometimes destroying them. Publishing design documents would help, but it is unclear whether chip factories and design owners would agree. An audit lab with the right equipment and cleared staff takes years to build.

**What progress would look like.** A blind trial in which auditors look for planted changes in a monitoring device, with the detection rate published.

**Status: Started.** Mosavirik, Schaumont and Tajik (2022) detected added or removed parts and nearby probes on commercial circuit boards by electrical measurement. Changes hidden inside chips, blind trials and securing every step from factory to use remain open.

**Bears on:** tooling

**Read first**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Neutrality · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [A chip and firmware testing lab whose findings rival states trust](trusted-chips.md#trusted-06): Finding hidden flaws in checking equipment needs a well-equipped lab with cleared staff, and its findings help only if rival states believe them.
- [Verification equipment and facilities that cannot leak, steal or sabotage](secrets.md#secrecy-05): The host's assurance that checking equipment cannot steal or sabotage depends on inspecting that equipment for hidden flaws before and after it is installed.
- [Detecting hidden changes in manufactured chips](trusted-chips.md#trusted-02): Checking equipment contains chips that could be secretly altered in manufacture, so its trustworthiness is limited by how well such changes can be detected.
- [Deciding which details of the checking methods should be public](rules-and-proof.md#treaty-19): Publishing the designs of checking equipment would help each side look for hidden flaws, but could also help a cheater find ways to fool it.
- [Making chip designs and design tools open enough to check](trusted-chips.md#trusted-05): Finding flaws in checking equipment is easier when its chip designs are published, but factories and design owners may not agree to that.

<a id="equipment-15"></a>

## equipment-15: Checking that installed monitoring equipment is correct and stays in place

Checking may depend on hundreds to hundreds of thousands of network taps spread across data centers. Someone has to confirm that each one is correctly installed, and that it is still there and unaltered later. Sources say this is not a solved problem, and that little work exists on inspecting computing hardware at scale or on inspecting a verification system. It is also unclear how to install and power taps securely. The need is wide, because records signed by network hardware are only as believable as the inspection of that hardware. Simpler network layouts could cut the number of taps to check.

**What progress would look like.** A field trial inspects several hundred installed taps and reports cost and the share of planted faults found.

**Status: Posed.** The AI 2040 verification status report says checking that large numbers of taps are correctly installed and stay in place is unsolved. No inspection method has been worked out, and no field trial has been reported.

**Bears on:** tooling

**Read first**

- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Explaining all of a cluster's network traffic from its declared work](declared-work.md#declared-15): Traffic can be fully accounted for only if every monitoring device is correctly installed and stays in place.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Confirming that monitoring devices are still in place and unaltered requires repeated physical access, which inspectors have only if the agreement grants it.

<a id="equipment-16"></a>

## equipment-16: Making and installing monitoring equipment at scale in time

Even if the devices work, they must be made, installed and tested across many data centers, possibly before an agreement takes effect. How hard, costly and slow this would be at scale is not settled. One source estimates months to a couple of years, depending on the device. If they are not made in advance, there will be a gap of unknown length, and it is unclear what interim measures could cover it. Sources disagree on how easy this is: one expects ordinary commodity parts to be enough for most pieces, while another is less certain and recommends early pilots. Suggested preparation includes stockpiles, manufacturing plans and an installation guide.

**What progress would look like.** A pilot installation in a working data center reports cost, time and downtime, with a plan for scaling up production.

**Status: Analyzed.** Cankaya (2026) estimates worldwide demand for tap components against forecast production and outlines a phased rollout. No pilot installation has measured cost, time or downtime, and interim measures remain unsettled.

**Bears on:** cost

**Read first**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Funding verification technology that has no market yet](field-readiness.md#readiness-02): Making and stockpiling monitoring equipment before an agreement exists means paying for it before anyone is required to buy it.
- [Building working verification systems before an agreement needs them](field-readiness.md#readiness-08): A working prototype is not enough if the equipment cannot be made and installed at many sites by the time an agreement needs it.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): How fast monitoring equipment can be made and installed limits how an agreement can be phased in, and early phases must cover the gap before it is ready.
- [Piloting verification in working facilities before a treaty depends on it](field-readiness.md#readiness-09): Early pilots in working facilities would show how long installation takes and what goes wrong before monitoring equipment has to be rolled out widely.

<a id="equipment-17"></a>

## equipment-17: Checking software that all parties can trust

Checking a developer's claims means running software on its data. If that software can be altered or fooled, the check is worthless, and the developer also needs assurance that it meets its own security needs. Verification software is listed as an open challenge. One source lists an internationally trusted version, on a formally verified system with good performance, against a three-year timeline. The software must also cope with data chosen by the party being checked, which could contain attacks on it, so it should run on hardened, isolated systems. Suggested defenses include formal verification where possible, extensive attack testing, redundancy, and keeping the amount of code that must be trusted small.

**What progress would look like.** A published, formally verified checking program is reviewed by experts from rival states and survives independent attack testing.

**Status: Analyzed.** Cankaya's 2026 system overview proposes small, formally verified control logic and independent systems that check each other. No such checking program has been published, reviewed by experts from rival states or attack-tested.

**Bears on:** tooling

**Read first**

- Workshop · J.P., 2026, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Neutrality · Y.M., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Checking software can only test rules stated precisely, so turning policy goals into exact rules decides what the software must do.
- [Using confidential computing to check the verification code itself](trusted-chips.md#trusted-25): Protected areas of chips could let both sides confirm which checking software ran, without either side handing over its private data.
- [Trusting a verifier's hidden tests without revealing them](models-and-use.md#models-22): The party being checked wants to know what checking software does, but revealing hidden tests inside it would let that party prepare for them.
- [Deciding which details of the checking methods should be public](rules-and-proof.md#treaty-19): Publishing checking software lets all parties look for flaws and build trust, but may also show a cheater how to fool it.
- [Ruling out exploitable flaws in the firmware and software of trusted chips](trusted-chips.md#trusted-11): Trusted chips and the software used to check AI work rest on the same requirement: code small and well proven enough that attackers cannot exploit it.

<a id="equipment-18"></a>

## equipment-18: Adding a trusted signing device to each AI server

A small device attached to each server could sign and time-stamp short records of what the server's memory holds. In one version, servers are asked at random moments to send the device such a record. The work is later repeated on a trusted cluster and the records compared. This would be evidence that each server held the right data at the right moments for its claimed work. It is open whether such devices can be attached without disruption: a standard expansion slot would work, but those are thought to be usually full. The device also needs a link to the server's processors. The random requests could be misused, so they may need limits, and should not slow the system much.

**What progress would look like.** A signing device runs on a working AI server without using a needed slot or noticeably slowing its work.

**Status: Posed.** Notes from a community workshop describe the idea and its basic needs. No detailed design or prototype has been reported, and how to attach the device without using a needed slot is unanswered.

**Bears on:** correctness; tooling

**Read first**

- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- Memory · D.R., A.K., 2025, community discussion paper

**Related problems**

- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): A trusted signing device on each server could give logs reliable signatures and times, so the operator could not quietly change them later.
- [Proving which training runs produced a model, despite forged records](declared-work.md#declared-09): Signed, time-stamped records made while training runs would be harder to forge than records a developer hands over afterwards.

<a id="equipment-19"></a>

## equipment-19: Moving data safely between the operator and the checking servers

Checking AI work can mean sending confidential data and code into a secured server. One source calls this transfer a key challenge. The party being checked supplies inputs, which could carry attacks. Two sources list three guarantees: data is matched to the chip or cluster it came from, it stays private and unaltered on the way, and nothing malicious enters. They offer no answer for the first. They suggest double encryption for the second, and perhaps an agreed format and strict message-size limits for the third. Another asks how to secure the link to and from the checker, so that evidence is not dropped. One suggests the server accept only a structured description of the model, not arbitrary code.

**What progress would look like.** A published design for the input link survives an independent team trying to insert harmful code or falsify data.

**Status: Analyzed.** Cankaya's 2026 system overview outlines one-way optical input and a monitored link, and Harack et al. (2025) sketch tightly limited outputs. Tying data to its source chip is unsolved, and no design has been attack-tested.

**Bears on:** tooling

**Read first**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Neutrality · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Verification equipment and facilities that cannot leak, steal or sabotage](secrets.md#secrecy-05): Data entering a checking server could be used to attack it or make it leak secrets, so safe input and leak-proof equipment must be designed together.
- [Verifying what data and methods a model was trained with](models-and-use.md#models-10): Showing what data a model was trained on requires the checker to receive the data really used, although some of it is usually deleted soon after.
- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): Fingerprints logged while the work runs could show that data later sent to the checker is unaltered, though they must be tied to the right machine.
