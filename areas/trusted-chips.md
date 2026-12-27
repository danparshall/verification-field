# Trustworthy chips, firmware and attestation

[← All areas](../README.md)

Whether an AI chip, its firmware and the signed reports it gives (attestation) can be believed. Covers backdoors, supply-chain attacks on chips, inspecting or imaging chips against their design, open chip designs, secure boot, keys and key theft, attacks on chip security features, and confidential computing: its security, its speed and its standards.

19 problems:

- [trusted-01](#trusted-01): Showing that a chip has no hidden backdoor (Started)
- [trusted-02](#trusted-02): Detecting hidden changes in manufactured chips (Started)
- [trusted-03](#trusted-03): Checking that installed chips have required features and lack restricted ones (Analyzed)
- [trusted-04](#trusted-04): Producing chips under mutual oversight without exposing trade secrets (Analyzed)
- [trusted-05](#trusted-05): Making chip designs and design tools open enough to check (Started)
- [trusted-06](#trusted-06): A chip and firmware testing lab whose findings rival states trust (Posed)
- [trusted-07](#trusted-07): Designing security processors that rival parties can all trust (Started)
- [trusted-11](#trusted-11): Ruling out exploitable flaws in the firmware and software of trusted chips (Started)
- [trusted-14](#trusted-14): Creating and recording chip keys that distrusting parties can rely on (Analyzed)
- [trusted-17](#trusted-17): Signed reports covering everything from firmware to the running model (Started)
- [trusted-19](#trusted-19): The performance cost of confidential computing for large AI workloads (Started)
- [trusted-21](#trusted-21): Making signed reports from different makers' chips checkable by everyone (Analyzed)
- [trusted-22](#trusted-22): Making confidential AI workloads practical to run in production (Started)
- [trusted-24](#trusted-24): Keeping computations secret while able to prove them completely later (Started)
- [trusted-25](#trusted-25): Using confidential computing to check the verification code itself (Posed)
- [trusted-26](#trusted-26): Updating chip controls without letting one party weaken them (Analyzed)
- [trusted-27](#trusted-27): Protecting the off-chip keys that control many chips from theft (Analyzed)
- [trusted-28](#trusted-28): Finding out which AI chips support confidential computing, and when (Analyzed)
- [trusted-29](#trusted-29): Setting and certifying a required level of chip hardware security (Analyzed)

<a id="trusted-01"></a>

## trusted-01: Showing that a chip has no hidden backdoor

A backdoor is a hidden flaw put into a chip on purpose. It could let a chip give false reports, switch off logging or survive a memory wipe. Any of the many firms that design and make a chip could add one, perhaps for a government, and the chipmaker might collude with the party being checked. The sources say there is no accepted method for proving that an electronic system has no vulnerabilities, and no clear way to argue that hardware is free of state-planted backdoors. Suggested directions are building hardware from the ground up with this goal, checking at every production step, and spreading a computation over more circuits so that a hidden one must be larger.

**What progress would look like.** A design and test method finds backdoors planted by an independent team in a realistic chip, with its miss rate published.

**Status: Started.** Puschner et al. (2023) report a real-world red-team and blue-team study of finding hidden malicious circuits across four generations of chip technology. No method is shown to prove an AI chip free of backdoors, or to have a known miss rate on one.

**Bears on:** tooling

**Read first**

- Neutrality · Y.M., 2026, community discussion paper
- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- Attestation · Y.M., 2026, community discussion paper
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Building checking hardware when rivals distrust each other's chips](monitoring-equipment.md#equipment-13): If no chip can be shown free of backdoors, rivals must build checking equipment that stays reliable even when some of its chips are compromised.
- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): No method can prove a chip has no backdoor, so the parties must decide how much leftover doubt about hardware they will accept.
- [Producing chips under mutual oversight without exposing trade secrets](trusted-chips.md#trusted-04): Watching every design and production step together is one of the main ways to gain confidence that nobody planted a backdoor in a chip.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [A2: Analog Malicious Hardware](https://doi.org/10.1109/sp.2016.10) · Kaiyuan Yang, Matthew Hicks, Qing Dong, Todd Austin, Dennis Sylvester, 2016
- [Hardware Trojan Insertion in Finalized Layouts: From Methodology to a Silicon Demonstration](https://doi.org/10.1109/tcad.2022.3223846) · Tiago D. Perez, Samuel Pagliarini, 2023
- [LAT-UP: Exposing Layout-Level Analog Hardware Trojans Using Contactless Optical Probing](https://doi.org/10.1109/isvlsi59464.2023.10238545) · Sajjad Parvin, Mehran Goli, Thilo Krachenfels et al., 2023
- [Lurking in the Shadows: Challenges for X-Ray Inspection to Uncover Electromigration-Based Hardware Trojans in Advanced Packaging](https://doi.org/10.1109/paine66113.2025.11320190) · Katayoon Yahyaei, Susann Rothe, Mahmood Vawoo Dawood Naina et al., 2025
- [Non-Destructive Hardware Trojan Circuit Screening by Backside Near Infrared Imaging](https://doi.org/10.1109/paine58317.2023.10317961) · Junichi Sakamoto, Hirofumi Sakane, Yohei Hori, Shinichi Kawamura, Yuichi Hayashi, Makoto Nagata, 2023
- [Red Team vs. Blue Team: A Real-World Hardware Trojan Detection Case Study Across Four Modern CMOS Technology Generations](https://doi.org/10.1109/sp46215.2023.10179341) · Endres Puschner, Thorben Moos, Steffen Becker, Christian Kison, Amir Moradi, Christof Paar, 2023
- [Toward In-House 3D Nanoscale X-Ray Tomography of Integrated Circuits for Quality Control and Hardware Security at Speed of Need](https://doi.org/10.1109/paine66113.2025.11320158) · Jordan Fonseca, Nathan Nakamura, Paul Szypryt et al., 2025
- [Trojan awakener: detecting dormant malicious hardware using laser logic state imaging (extended version)](https://doi.org/10.1007/s13389-023-00323-3) · Thilo Krachenfels, Jean-Pierre Seifert, Shahin Tajik, 2023
- [ViTaL: Verifying Trojan-Free Physical Layouts through Hardware Reverse Engineering](https://doi.org/10.1109/paine54418.2021.9707702) · Matthias Ludwig, Ann-Christin Bette, Bernhard Lippmann, 2021

<a id="trusted-02"></a>

## trusted-02: Detecting hidden changes in manufactured chips

A verifier may hold a chip and its published design, yet have no proof that the chip was made to that design. A hidden change could leak data or defeat controls built into the chip. One source says no non-destructive way is known to image a whole leading-edge chip; another says one X-ray method images chips well but is far too costly. Removing layers one by one destroys the chip. Close inspection is costly, so only a random sample can be checked. If few chips are altered, many thousands must be tested. What sampling rate is enough is not settled. Another proposal is to look for unusual patterns in factory data, but many false alarms are expected.

**What progress would look like.** A blind trial reports which planted changes inspectors find and miss in advanced AI chips, with the cost per chip.

**Status: Started.** Puschner et al. (2023) report a real-world red-team and blue-team study of detecting malicious changes across four generations of chip technology. No blind trial on advanced AI chips is known, and the inspection cost per chip and sufficient sampling rate remain open.

**Bears on:** tooling; cost

**Read first**

- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Attestation · Y.M., 2026, community discussion paper
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Neutrality · Y.M., 2026, community discussion paper
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Finding hidden flaws in checking equipment from manufacture to use](monitoring-equipment.md#equipment-14): Checking equipment contains chips that could be secretly altered in manufacture, so its trustworthiness is limited by how well such changes can be detected.
- [Evaluate the options for how surely and quickly to detect violations](rules-and-proof.md#treaty-07): How many chips must be taken apart depends on the chance of detection and the cost the parties choose, and the cost of close inspection limits those choices.
- [Making chip designs and design tools open enough to check](trusted-chips.md#trusted-05): A finished chip can be compared with its design only if enough of that design is open to the people checking.
- [A chip and firmware testing lab whose findings rival states trust](trusted-chips.md#trusted-06): Looking for hidden changes in chips takes a specialist lab, and the lab's findings are only as good as the inspection methods available to it.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [A2: Analog Malicious Hardware](https://doi.org/10.1109/sp.2016.10) · Kaiyuan Yang, Matthew Hicks, Qing Dong, Todd Austin, Dennis Sylvester, 2016
- [An Overview of Risk-Based EEE Counterfeit Part Detection Based on SAE AS6171](https://doi.org/10.31399/asm.cp.istfa2018p0051) · Michael H. Azarian, 2018
- [Hardware Trojan Insertion in Finalized Layouts: From Methodology to a Silicon Demonstration](https://doi.org/10.1109/tcad.2022.3223846) · Tiago D. Perez, Samuel Pagliarini, 2023
- [LAT-UP: Exposing Layout-Level Analog Hardware Trojans Using Contactless Optical Probing](https://doi.org/10.1109/isvlsi59464.2023.10238545) · Sajjad Parvin, Mehran Goli, Thilo Krachenfels et al., 2023
- [Lurking in the Shadows: Challenges for X-Ray Inspection to Uncover Electromigration-Based Hardware Trojans in Advanced Packaging](https://doi.org/10.1109/paine66113.2025.11320190) · Katayoon Yahyaei, Susann Rothe, Mahmood Vawoo Dawood Naina et al., 2025
- [Red Team vs. Blue Team: A Real-World Hardware Trojan Detection Case Study Across Four Modern CMOS Technology Generations](https://doi.org/10.1109/sp46215.2023.10179341) · Endres Puschner, Thorben Moos, Steffen Becker, Christian Kison, Amir Moradi, Christof Paar, 2023
- [Trojan awakener: detecting dormant malicious hardware using laser logic state imaging (extended version)](https://doi.org/10.1007/s13389-023-00323-3) · Thilo Krachenfels, Jean-Pierre Seifert, Shahin Tajik, 2023
- [ViTaL: Verifying Trojan-Free Physical Layouts through Hardware Reverse Engineering](https://doi.org/10.1109/paine54418.2021.9707702) · Matthias Ludwig, Ann-Christin Bette, Bernhard Lippmann, 2021

<a id="trusted-03"></a>

## trusted-03: Checking that installed chips have required features and lack restricted ones

An agreement may require AI chips to carry certain design features, or forbid others. Inspectors then need to confirm that few chips at reported sites break these rules. Forbidden features are often only switched off and remain on the chip, where a well-resourced attacker might turn them back on. Limits set only in firmware (the software built into a chip) are weaker still. One source says authorities should be able to audit designs to confirm that restricted features are truly absent. Methods for checking hardware, given inspection access, still have to be developed so that they are secure, protect private information and cost an acceptable amount.

**What progress would look like.** A field trial on installed AI chips correctly identifies missing required features and recoverable restricted ones, and reports cost and information revealed.

**Status: Analyzed.** An AI Security Forum Request for Discussion examines ways to check for switched-off features, such as X-ray imaging and removing layers, and the limits of each. No field trial on installed AI chips has been reported.

**Bears on:** correctness; compliance

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023

**Also raised or discussed in**

- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Stopping restricted features on lower-tier chips from being unlocked](hardware-limits.md#controls-15): One problem is making restricted features impossible to unlock; the other is letting inspectors confirm that installed chips really lack them.
- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Inspectors can check chip features only once the rules say exactly which chips are covered, and those definitions are useful only if inspectors can check them.
- [Deciding which chips need built-in controls](hardware-limits.md#controls-17): Deciding which chips must carry built-in controls sets what inspectors look for, and a requirement nobody can check at reported sites gives little assurance.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Checking the features of installed chips needs physical access, so it depends on inspection rights that states accept and actually use.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Red Team vs. Blue Team: A Real-World Hardware Trojan Detection Case Study Across Four Modern CMOS Technology Generations](https://doi.org/10.1109/sp46215.2023.10179341) · Endres Puschner, Thorben Moos, Steffen Becker, Christian Kison, Amir Moradi, Christof Paar, 2023
- [ViTaL: Verifying Trojan-Free Physical Layouts through Hardware Reverse Engineering](https://doi.org/10.1109/paine54418.2021.9707702) · Matthias Ludwig, Ann-Christin Bette, Bernhard Lippmann, 2021

<a id="trusted-04"></a>

## trusted-04: Producing chips under mutual oversight without exposing trade secrets

Rival parties may not trust each other's chip designers and factories. One answer is to verify, or jointly carry out, the design and manufacture of the chips they rely on. No method yet does this for leading-edge chips without revealing trade secrets, and leading firms depend on those secrets. Options include joint production with open designs and older factory processes, whose limits are unknown, and buying processors from different makers and comparing their outputs. Proposed oversight measures include locked manufacturing equipment, on-site monitoring, independent automated testing and random assignment of chips to test facilities. Whether joint design and manufacture is technically or politically feasible is far from clear.

**What progress would look like.** A pilot production run is checked by outside parties at a working factory, which confirms that no trade secrets were revealed.

**Status: Analyzed.** Aarne and Petrie (2025) design an oversight scheme with locked equipment, on-site monitoring, independent testing and random sampling. It has not been piloted, and protecting trade secrets at a leading-edge factory remains unsolved.

**Bears on:** tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Also raised or discussed in**

- Attestation · Y.M., 2026, community discussion paper
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- Neutrality · Y.M., 2026, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Building checking hardware when rivals distrust each other's chips](monitoring-equipment.md#equipment-13): Making chips under joint oversight and comparing devices supplied by each side are alternative ways around distrust of the other's chip makers.
- [Showing that a chip has no hidden backdoor](trusted-chips.md#trusted-01): Watching every design and production step together is one of the main ways to gain confidence that nobody planted a backdoor in a chip.
- [Verifying how many AI chips factories make](chip-supply.md#supply-02): Counting chips at the factory and overseeing how they are made both need inspectors inside plants, and both face the same objection about trade secrets.

<a id="trusted-05"></a>

## trusted-05: Making chip designs and design tools open enough to check

If a chip's design is public, a party that distrusts the maker can look for backdoors and compare the design with the finished part. But some design blocks are licensed from third parties, key steps need closed software from a few suppliers, and the final layout for leading-edge chips depends on details that factories keep confidential. Opening the full design is more feasible for older processes. Proposed steps include persuading factories to open better processes, paying a company to release old design software, and using reconfigurable chips (FPGAs) whose configuration can be publicly audited.

**What progress would look like.** A security chip is made on a high-quality process with all its design files, from source code to final layout, published.

**Status: Started.** Partly open security chip designs such as OpenTitan, Cramium and Tropic Square exist, as a community discussion paper describes. Their final layouts and some other details stay closed, so outsiders cannot check the full path from source code to finished chip.

**Bears on:** tooling

**Read first**

- Neutrality · Y.M., 2026, community discussion paper
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Deciding which details of the checking methods should be public](rules-and-proof.md#treaty-19): Opening chip designs lets rivals look for hidden flaws, so how much can be opened limits how public the checking methods can be.
- [Detecting hidden changes in manufactured chips](trusted-chips.md#trusted-02): A finished chip can be compared with its design only if enough of that design is open to the people checking.
- [Finding hidden flaws in checking equipment from manufacture to use](monitoring-equipment.md#equipment-14): Finding flaws in checking equipment is easier when its chip designs are published, but factories and design owners may not agree to that.
- [Designing security processors that rival parties can all trust](trusted-chips.md#trusted-07): A security processor that rivals can all inspect needs chip designs, design tools and factory processes that are open enough to check.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Trojan awakener: detecting dormant malicious hardware using laser logic state imaging (extended version)](https://doi.org/10.1007/s13389-023-00323-3) · Thilo Krachenfels, Jean-Pierre Seifert, Shahin Tajik, 2023

<a id="trusted-06"></a>

## trusted-06: A chip and firmware testing lab whose findings rival states trust

One source says verification hardware can be trusted only if someone can audit it. That calls for a lab with the right equipment and security-cleared staff, which takes years to build. Two sources recommend a prototype and laying the groundwork now. One says the lab would take chips apart to learn how they work, audit firmware (the software built into a chip) and test verification protocols. Both name the Huawei Cyber Security Evaluation Centre in the UK as a model. Still open are what equipment and staff each task needs, how the lab should be organized (for example under a government, a nonprofit or a consortium), and how to handle international trust in its findings.

**What progress would look like.** A pilot lab publishes a chip or firmware evaluation that experts from two rival states both accept.

**Status: Posed.** The AI Security Forum's Requests for Discussion and a community discussion paper recommend a prototype modelled on the UK's Huawei evaluation centre. No such lab for AI verification is reported, nor a plan for getting rival states to accept its findings.

**Bears on:** tooling

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- Projects · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Bringing enough skilled people into verification work](field-readiness.md#readiness-01): A trusted chip testing lab needs security-cleared hardware specialists, who are among the skilled people the verification field is short of and slow to train.
- [Finding hidden flaws in checking equipment from manufacture to use](monitoring-equipment.md#equipment-14): Finding hidden flaws in checking equipment needs a well-equipped lab with cleared staff, and its findings help only if rival states believe them.
- [Detecting hidden changes in manufactured chips](trusted-chips.md#trusted-02): Looking for hidden changes in chips takes a specialist lab, and the lab's findings are only as good as the inspection methods available to it.
- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): A chip testing lab serving rival states is a shared facility, so its findings will be trusted only if its location and control are acceptable to them.

<a id="trusted-07"></a>

## trusted-07: Designing security processors that rival parties can all trust

Some proposals put a dedicated security processor on or beside AI chips to carry out checks for an agreement. Every party must believe that nobody built a weakness into it, even if its vendor is an adversary. Such a design may be difficult, and there is little precedent; OpenTitan is the example given. It is unsettled whether such a block can hold up under hostile audit. Sources recommend open, expert-reviewed designs, with each choice justified in an international review, or a fresh design made as an international collaboration. Open designs may still hide subtle flaws, and open-source projects often have limited resources.

**What progress would look like.** An open security processor design is published and passes an audit by teams acting for rival parties.

**Status: Started.** OpenTitan is an open security processor design, and Meza et al. (2023) report work verifying its security. No audit by teams acting for rival states is known, nor a version built and accepted for checking AI agreements.

**Bears on:** tooling

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Building a working flexHEG device for leading AI chips](hardware-limits.md#controls-13): A device that enforces rules beside an AI chip relies on a security processor that every party, including rivals of its maker, can believe has no planted weakness.
- [Building checking hardware when rivals distrust each other's chips](monitoring-equipment.md#equipment-13): A security processor that every rival trusts would reduce the need for duplicate devices from each side; without one, duplication matters more.
- [Making chip designs and design tools open enough to check](trusted-chips.md#trusted-05): A security processor that rivals can all inspect needs chip designs, design tools and factory processes that are open enough to check.
- [Setting and certifying a required level of chip hardware security](trusted-chips.md#trusted-29): A certification scheme could show that a security processor meets an agreed level, but someone must first design a processor worth certifying.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Security Verification of the OpenTitan Hardware Root of Trust](https://doi.org/10.1109/msec.2023.3251954) · Andres Meza, Francesco Restuccia, Jason Oberg, Dominic Rizzo, Ryan Kastner, 2023
- [TNIC: A Trusted NIC Architecture](https://doi.org/10.48550/arxiv.2502.05338) · Dimitra Giantsidi, Julian Pritzi, Felix Gust, Antonios Katsarakis, Atsushi Koshiba, Pramod Bhatotia, 2025

<a id="trusted-11"></a>

## trusted-11: Ruling out exploitable flaws in the firmware and software of trusted chips

Secure boot can show that a chip runs the approved code, but not that this code is free of flaws. One software or firmware flaw could let a party break the controls on many chips very quickly, without physical access. Large systems are especially hard to secure. Formal verification means proving mathematically that software does what it should. It takes much labor, is hard to apply to complex systems, and does not remove every risk. Small security modules with simple code may be easier to prove correct, and sources also ask for verified hypervisors and network systems. AI that finds vulnerabilities could help attackers or defenders, and it is not known which side would gain.

**What progress would look like.** The full firmware of one security module for an AI chip is formally verified, with the proof and total effort published.

**Status: Started.** Aarne, Fist and Withers (2024) report that NVIDIA has formally verified some GPU code, yet still found several bugs a week in it. No complete firmware for an AI chip's security module has a published proof and total effort.

**Bears on:** tooling

**Read first**

- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Limiting what future rules on deployed chips may require](hardware-limits.md#controls-12): Permanently fixed rules on chips prevent later abuse, but a flaw in that fixed code could never be repaired, so it must be nearly free of errors.
- [Getting rule updates onto deployed chips safely and on time](hardware-limits.md#controls-25): Because flaws in chip software will still be found after release, safe and timely updates are needed, and each update could also introduce new flaws.
- [Checking software that all parties can trust](monitoring-equipment.md#equipment-17): Trusted chips and the software used to check AI work rest on the same requirement: code small and well proven enough that attackers cannot exploit it.

<a id="trusted-14"></a>

## trusted-14: Creating and recording chip keys that distrusting parties can rely on

A chip can sign reports with a secret key, showing which chip they came from. Anyone else who holds the key could forge reports. One source says nothing proves that keys were not leaked at manufacture, or that they can stay hidden forever. A maker's government might also force it to disclose them. Parties therefore need to create, record and replace keys in a way all of them trust. Who should do this is unsettled; in current systems it defaults to the hardware vendor. One proposal has all parties take part in measuring each chip's key and writing it to a public, tamper-proof ledger. Another has each party that monitors manufacturing publish its own key table for comparison.

**What progress would look like.** Two distrusting parties both accept a demonstrated process for creating and registering the keys of a batch of chips.

**Status: Analyzed.** Petrie and Aarne (2025) sketch public key tables kept separately by each party watching manufacture, and a note on neutral compute proposes jointly measuring chip keys and recording them on a ledger. No such process has been demonstrated between distrusting parties.

**Bears on:** tooling

**Read first**

- Attestation · Y.M., 2026, community discussion paper
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- Neutrality · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Verifying how many AI chips factories make](chip-supply.md#supply-02): Monitors placed in factories to count chips could also record each chip's key, giving every party its own list to compare.
- [Making signed reports from different makers' chips checkable by everyone](trusted-chips.md#trusted-21): Checking reports from different makers' chips requires a shared, trusted record of which keys belong to genuine chips.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Anti-BlUFf: towards counterfeit mitigation in IC supply chains using blockchain and PUF](https://doi.org/10.1007/s10207-020-00513-8) · Leonardo Aniello, Basel Halak, Peter Chai, Riddhi Dhall, Mircea Mihalea, Adrian Wilczynski, 2020
- [Cloning Physically Unclonable Functions](https://doi.org/10.1109/hst.2013.6581556) · Clemens Helfmeier, Christian Boit, Dmitry Nedospasov, Jean-Pierre Seifert, 2013
- [One Glitch to Rule Them All: Fault Injection Attacks Against AMD's Secure Encrypted Virtualization](https://arxiv.org/abs/2108.04575) · Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Jean-Pierre Seifert, 2021

<a id="trusted-17"></a>

## trusted-17: Signed reports covering everything from firmware to the running model

A verifier wants a signed report that covers everything relevant on a chip: its identity, firmware, operating system, libraries, data and model. Current reports for protected virtual machines with GPUs stop at the firmware layers. One source says adding the model's identity is easy; others point to missing firmware and to closed AI software and hardware. Reports must keep working through firmware updates and across large deployments. They should also be complete, so that a party cannot delete the certificate of a workload it wants to hide.

**What progress would look like.** An outside party checks a report covering firmware through model identity on an AI server, and detects a deleted workload certificate.

**Status: Started.** Gu et al. (2025) examined the startup chain and signed reports of Nvidia's H100, and Chuang et al. (2026) showed that such reports can be relayed from another machine. Coverage up to model identity, and detecting deleted workload certificates, remain undemonstrated.

**Bears on:** correctness; completeness (declared); tooling

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Proving the model in use is the one that was tested](models-and-use.md#models-04): Signed reports that cover the running model, as well as the firmware, are a main way to prove that the model in use is the one tested.
- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): A signed report shows what is running, but someone must decide which code and models are approved before the report can show compliance.
- [Making hardware refuse work outside an approved list or plan](hardware-limits.md#controls-04): Hardware that refuses unapproved work must first identify everything loaded on it, which is also what a complete signed report would show to outsiders.
- [Showing from records that the declared or required code actually ran](declared-work.md#declared-14): A signed report of what was loaded does not show what was then computed, so both kinds of evidence are needed to confirm the declared work.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [On the TOCTOU Problem in Remote Attestation](https://doi.org/10.1145/3460120.3484532) · Ivan De Oliveira Nunes, Sashidhar Jakkamsetti, Norrathep Rattanavipanon, Gene Tsudik, 2021
- [PURE: Using Verified Remote Attestation to Obtain Proofs of Update, Reset and Erasure in low-End Embedded Systems](https://doi.org/10.1109/iccad45719.2019.8942118) · Ivan de Oliveira Nunes, Karim Eldefrawy, Norrathep Rattanavipanon, Gene Tsudik, 2019
- [SAGE: Software-based Attestation for GPU Execution](https://arxiv.org/abs/2209.03125) · Andrei Ivanov, Benjamin Rothenberger, Arnaud Dethise, Marco Canini, Torsten Hoefler, Adrian Perrig, 2022

<a id="trusted-19"></a>

## trusted-19: The performance cost of confidential computing for large AI workloads

Confidential computing runs work in a protected part of a chip, hides code and data from others, and gives a signed report of what ran. A verifier could use such reports to check claims about AI work, but only if the protection does not slow that work too much. Sources ask how large the slowdown is for a whole large training or inference workload, on single chips and on clusters. The author of one set of notes reports having evaluated training on one machine and across many GPUs, but the result for 1,024 GPUs rests on simulation. Other sources call for more work on costs across GPU generations, and for standard performance tests covering different hardware, models and workloads.

**What progress would look like.** Measured, not simulated, slowdown is published for confidential training across at least 1,000 GPUs.

**Status: Started.** Asad and Grunseid (2026) measured confidential training and inference on Nvidia B200 GPUs in one machine, and Lee et al. (2025) studied distributed training. No measured, published slowdown for training across 1,000 or more GPUs is shown.

**Bears on:** cost

**Read first**

- Workshop · J.P., 2026, community discussion paper
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Evaluate the options for how surely and quickly to detect violations](rules-and-proof.md#treaty-07): Comparing options for checking an agreement requires knowing their cost, including how much protected computing slows large AI workloads.
- [Proving the model in use is the one that was tested](models-and-use.md#models-04): Running everything in protected hardware could prove which model is in use, but whether operators can afford that depends on how much it slows them.
- [Making confidential AI workloads practical to run in production](trusted-chips.md#trusted-22): Companies will run protected AI services in production only if the slowdown is acceptable, and real deployments would show what that slowdown is.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs](https://doi.org/10.48550/arxiv.2608.26575) · Amean Asad, Ansgar Grunseid, 2026
- [Characterization of GPU TEE Overheads in Distributed Data Parallel ML Training](https://doi.org/10.48550/arxiv.2501.11771) · Jonghyun Lee, Yongqin Wang, Rachit Rajat, Murali Annavaram, 2025
- [Confidential LLM Inference: Performance and Cost Across CPU and GPU TEEs](https://doi.org/10.1109/iiswc66894.2025.00017) · Marcin Chrapek, Marcin Copik, Etienne Mettaz, Torsten Hoefler, 2025
- [Dissecting Performance Overheads of Confidential Computing on GPU-based Systems](https://doi.org/10.1109/ispass64960.2025.00020) · Yang Yang, Mohammad Sonji, Adwait Jog, 2025
- [Performance of Confidential Computing GPUs](https://doi.org/10.1109/icdcsw63273.2025.00046) · Antonio Martínez Ibarra, Julian James Stephen, Aurora Gonzáalez Vidal, K. R. Jayaram, Antonio Fernando Skarmeta Góomez, 2025
- [The Serialized Bridge: Understanding and Recovering LLM Serving Performance under Blackwell GPU Confidential Computing](https://doi.org/10.48550/arxiv.2606.23969) · Hang Yin, Kevin Wang, 2026

<a id="trusted-21"></a>

## trusted-21: Making signed reports from different makers' chips checkable by everyone

Some chips can run work in a protected area, called a trusted execution environment. A signed report, or attestation, lets others check that it works as intended. One source says there is no common standard for checking such areas across different makers, and suggests shared report formats and checking tools. Another says standards across firms need further work, including for reports covering many devices in a cluster. National systems add an obstacle. One set of notes says Huawei's design cannot use the US-origin infrastructure that Western chips rely on for attestation, and that China's certificate system does not work with most Western ones. The notes list possible fixes, such as a neutral body re-issuing reports, but say all seem difficult.

**What progress would look like.** A published attestation format is supported by at least two chipmakers' products and can be checked by one open tool.

**Status: Analyzed.** Notes from a community workshop compare ways to bridge Chinese and Western report systems, including a neutral body re-issuing reports, and find all of them difficult. No shared format or open checking tool working across two chipmakers' products is shown.

**Bears on:** tooling

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Creating and recording chip keys that distrusting parties can rely on](trusted-chips.md#trusted-14): Checking reports from different makers' chips requires a shared, trusted record of which keys belong to genuine chips.
- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Common formats for chip reports need countries to agree on shared hardware security standards, and matching rules are easier to apply when everyone can check the reports.
- [Getting governments, AI companies and rival states working on verification early](field-readiness.md#readiness-04): US and Chinese chips cannot easily check each other's reports, so a shared method needs early technical work involving both countries.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Breaking and Provably Restoring Authentication: A Formal Analysis of SPDM 1.2 including Cross-Protocol Attacks](https://eprint.iacr.org/2024/2047) · Cas Cremers, Alexander Dax, Aurora Naska, 2024

<a id="trusted-22"></a>

## trusted-22: Making confidential AI workloads practical to run in production

Confidential computing runs work inside an isolated area of a chip that shields code and data while they are in use. It can also show an outside party that only approved code handled the data. The source says there is a substantial gap between demonstrations and systems in real use. Barriers include fitting signed reports into software release processes, managing keys at scale, logging securely, documenting compliance, and responding to incidents without looking inside the isolated area. Missing tools include encryption proxies for inference, monitoring and performance measurement tools, and layers that let different vendors' systems work together. Current efforts focus mainly on inference, so methods for fine-tuning and pre-training are still needed.

**What progress would look like.** A production AI service runs under confidential computing using published open tools for release, logging, keys and incident response.

**Status: Started.** Yin and Wang (2026) measured language-model serving under confidential computing on two Nvidia Blackwell platforms and traced the main cause of lost speed. Release processes, key management at scale, secure logging and incident response in a production service remain open.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Related problems**

- [The performance cost of confidential computing for large AI workloads](trusted-chips.md#trusted-19): Companies will run protected AI services in production only if the slowdown is acceptable, and real deployments would show what that slowdown is.
- [Piloting verification in working facilities before a treaty depends on it](field-readiness.md#readiness-09): Pilots in real facilities would expose the practical barriers to protected AI computing, and tools that remove those barriers would make such pilots easier to run.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Attestable Build Chain: Enabling Trust in Reproducible Builds](https://doi.org/10.1109/dsn-w70714.2026.00051) · Kenichiro Muto, Kuniyasu Suzaki, 2026
- [Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs](https://doi.org/10.48550/arxiv.2608.26575) · Amean Asad, Ansgar Grunseid, 2026
- [Characterization of GPU TEE Overheads in Distributed Data Parallel ML Training](https://doi.org/10.48550/arxiv.2501.11771) · Jonghyun Lee, Yongqin Wang, Rachit Rajat, Murali Annavaram, 2025
- [Confidential LLM Inference: Performance and Cost Across CPU and GPU TEEs](https://doi.org/10.1109/iiswc66894.2025.00017) · Marcin Chrapek, Marcin Copik, Etienne Mettaz, Torsten Hoefler, 2025
- [Dissecting Performance Overheads of Confidential Computing on GPU-based Systems](https://doi.org/10.1109/ispass64960.2025.00020) · Yang Yang, Mohammad Sonji, Adwait Jog, 2025
- [Performance of Confidential Computing GPUs](https://doi.org/10.1109/icdcsw63273.2025.00046) · Antonio Martínez Ibarra, Julian James Stephen, Aurora Gonzáalez Vidal, K. R. Jayaram, Antonio Fernando Skarmeta Góomez, 2025
- [Securing AI Inference in the Cloud: Is CPU-GPU Confidential Computing Ready?](https://doi.org/10.1109/cloud62652.2024.00028) · Apoorve Mohan, Mengmei Ye, Hubertus Franke, Mudhakar Srivatsa, Zhuoran Liu, Nelson Mimura Gonzalez, 2024
- [The Serialized Bridge: Understanding and Recovering LLM Serving Performance under Blackwell GPU Confidential Computing](https://doi.org/10.48550/arxiv.2606.23969) · Hang Yin, Kevin Wang, 2026

<a id="trusted-24"></a>

## trusted-24: Keeping computations secret while able to prove them completely later

A country may want its AI work kept secret, yet be able to prove later exactly and completely what its chips computed. The sources call this verifiable confidential computing. No existing system is known to do it, though an approximation using existing hardware appears possible. Two approaches are proposed: signed reports from protected areas of chips, and recording all data exchanged between key machines so that it can be revealed later. Much more exploration of these and of alternatives is needed. How to combine them is unresolved, since complex mixtures of cryptographic systems can fail in new ways. The approach also covers only digital rules, and cannot alone verify work that uses outside tools such as the internet.

**What progress would look like.** A prototype proves afterwards everything a test cluster computed, and reviewers find no leak of the private data.

**Status: Started.** Reynolds and Foster (2026) measured one component, hashing all traffic on a fast network link for later checking. Harack et al. (2025) describe the full design. No prototype proves everything a cluster computed, and none has been reviewed for leaks.

**Bears on:** correctness; completeness (declared); tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): States may accept checks on sensitive or military AI only if details stay hidden now and can be proven later, when disclosure does less harm.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): Being able to reveal exactly what was computed could settle an ambiguous suspicion, but the parties must agree beforehand when such disclosure can be demanded.
- [Giving enough evidence of compliance without exposing secrets](rules-and-proof.md#treaty-09): Work that stays secret but can be fully proven later would ease the conflict between showing compliance and protecting secrets.
- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): Proving past work later depends on a record made at the time that cannot be altered and does not reveal the work early.

<a id="trusted-25"></a>

## trusted-25: Using confidential computing to check the verification code itself

Verification tools must themselves be verified. The party being checked will want to know that an evaluation serves its declared purpose and not a secret one, but the full evaluation data should not be revealed to it. Confidential computing lets both sides review code before it runs while protecting their data from each other, so it may address the computational side of this problem. Whether it can give robust answers in general is open, including for assessing algorithms. One idea is to develop fully open evaluations that both sides can check, and use them to test what evaluations with hidden content are really doing.

**What progress would look like.** A demonstration convinces a skeptical party that an evaluation with hidden content does only what was declared.

**Status: Posed.** Harack et al. (2025) raise the question and suggest confidential computing and fully open evaluations as possible routes. No worked-out method or demonstration shows a skeptical party that an evaluation with hidden content does only what was declared.

**Bears on:** tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Trusting a verifier's hidden tests without revealing them](models-and-use.md#models-22): Protected computing might let a developer confirm that a verifier's test does only what it claims, without the test's contents being revealed.
- [Checking software that all parties can trust](monitoring-equipment.md#equipment-17): Protected areas of chips could let both sides confirm which checking software ran, without either side handing over its private data.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): Outside testing of a model puts both sides' secrets at risk, and protected computing might let each side check the other's code while its own data stays hidden.
- [Deciding which details of the checking methods should be public](rules-and-proof.md#treaty-19): The more verification code is made public, the less it needs hidden checking; what stays secret must be shown trustworthy in some other way.

<a id="trusted-26"></a>

## trusted-26: Updating chip controls without letting one party weaken them

Controls built into chips for an agreement must be updatable, because needs change and security flaws are found. But an attacker, or one party acting alone, could use updates to weaken the controls. Today the hardware vendor typically approves firmware, the software built into a chip. Two sources propose accepting an update only when enough of a named group of parties have signed it. It is open how to choose the first signers, and how to update firmware safely while a chip is in operation. Proving that a party did not sign an update would need evidence from every device holding its key. One source asks how to allow legitimate patches on weapons locked to one verified AI model.

**What progress would look like.** A multi-party update scheme runs on an AI chip and rejects every update that lacks the required signatures.

**Status: Analyzed.** Petrie and Aarne (2025) sketch an update scheme that needs signatures from a set number of named parties, with stricter rules for some update types. No prototype on an AI chip exists, and choosing the first signers is unresolved.

**Bears on:** tooling; prevention

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Requiring several parties to sign off runs, licences and updates](hardware-limits.md#controls-11): Both need a safe way to collect approvals from several parties, choose the first signers and detect secret signatures before a chip accepts a change.
- [Getting rule updates onto deployed chips safely and on time](hardware-limits.md#controls-25): Rule updates must reach chips on time, yet the same update route could be used to weaken the controls, so timely delivery and safe approval must be designed together.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): Protecting chip updates from abuse by one party needs a named group of approvers, and choosing that group is a political question.
- [Evaluate the options for voting on and amending an agreement's rules](institutions.md#institutions-12): Voting rules for changing an agreement decide which updates chips should accept, and the chips' approval process must match so neither can be used to weaken it.
- [Limiting what future rules on deployed chips may require](hardware-limits.md#controls-12): Limiting what any future rule on a chip may say would reduce the harm if one party gained control of the update process.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [CHAINIAC: Proactive Software-Update Transparency via Collectively Signed Skipchains and Verified Builds](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/nikitin) · Kirill Nikitin, Eleftherios Kokoris-Kogias, Philipp Jovanovic et al., 2017
- [PURE: Using Verified Remote Attestation to Obtain Proofs of Update, Reset and Erasure in low-End Embedded Systems](https://doi.org/10.1109/iccad45719.2019.8942118) · Ivan de Oliveira Nunes, Karim Eldefrawy, Norrathep Rattanavipanon, Gene Tsudik, 2019

<a id="trusted-27"></a>

## trusted-27: Protecting the off-chip keys that control many chips from theft

Some controls on chips depend on secret keys kept outside the chip, for example by a licensing body that renews permission to operate. One source warns that stealing such a key might immediately defeat the controls on a whole fleet of chips. Another says these keys are more feasible to protect than design documents, but still recommends strong measures, such as splitting a key's storage across independent systems. It also suggests designing remote-disabling controls so a stolen key could not shut chips down. What to do if the key of someone who approves updates is compromised is an open question. One source says protecting chip makers and certificate authorities (bodies that vouch for keys) will likely involve regulation and policy.

**What progress would look like.** An independent attack team fails to steal or misuse the off-chip keys of a working chip-control scheme.

**Status: Analyzed.** Aarne, Fist and Withers (2024) analyze the theft risk and propose splitting key storage across independent systems, plus a design in which stolen keys could not shut chips down. No working scheme has been tested by an independent attack team.

**Bears on:** tooling; prevention

**Read first**

- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Designing chip operating licences that owners cannot cheat or evade](hardware-limits.md#controls-09): Anyone who steals the key used to issue chip licences could defeat the controls on many chips at once, so licence design and key protection depend on each other.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): Whoever is given power to license or switch off chips must also guard the secret keys, since a thief could take over that power.
- [Requiring several parties to sign off runs, licences and updates](hardware-limits.md#controls-11): If several parties must sign each action, one stolen key is not enough to defeat the controls on a whole fleet of chips.
- [Agreed AI security standards matched to the threats each component faces](secrets.md#secrecy-13): Bodies that hold keys for many chips need security rules matched to the threat, and agreed standards could say what protection they must have.

<a id="trusted-28"></a>

## trusted-28: Finding out which AI chips support confidential computing, and when

Confidential computing runs work in a protected part of a chip and can give a signed report of what ran. Some verification methods may depend on it. Sources ask which AI chips support it, with what features and by when. One says only relatively new chips have it. One set of notes says only Nvidia's H100 really supports it, expects major improvement in Nvidia's Blackwell chips, and finds no apparent support yet in several other AI chips. It is unclear which Huawei chip, if any, has the version described in a Huawei research paper. Another source finds some versions less relevant to frontier AI, because their reports mainly cover the CPU or because they suit small devices.

**What progress would look like.** A published table lists each major AI chip's confidential computing features, their dates, and which verification methods they allow.

**Status: Analyzed.** Ansari (2026) reviews several confidential computing technologies for their relevance to AI governance, and Wang and Oswald (2026) survey CPU-GPU systems. No published table covers every major AI chip, with dates and the verification methods each feature allows.

**Bears on:** all about equally

**Read first**

- Workshop · J.P., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Judging which verification mechanisms are feasible and most promising](field-readiness.md#readiness-06): Which chips support protected computing, and when, largely decides whether verification methods that depend on it are realistic options.
- [Covering existing and consumer chips that lack built-in controls](chip-supply.md#supply-11): Chips without protected computing cannot give trustworthy signed reports, so knowing which ones lack it shows how many existing chips need another kind of check.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Blueprint, Bootstrap, and Bridge: A Security Look at NVIDIA GPU Confidential Computing](https://arxiv.org/abs/2507.02770) · Zhongshu Gu, Enriquillo Valdez, Salman Ahmed et al., 2025
- [Confidential Computing on Heterogeneous CPU-GPU Systems: Survey and Future Directions](https://doi.org/10.1145/3793532) · Qifan Wang, David Oswald, 2026

<a id="trusted-29"></a>

## trusted-29: Setting and certifying a required level of chip hardware security

Some verification methods rely on chips that report on their own use. One source says reporting through firmware (the software built into a chip) requires agreement on chip manufacturing and implementation standards, and is difficult to implement. Another recommends establishing robust international standards for AI chips, hardware security and supply chains, as groundwork for a future agreement. Other proposals build on existing schemes. Requirements for tamper protection and signed reports could be added to data center security standards such as FedRAMP, to create demand for the technology. A certification process similar to FIPS 140-3, which measures the security of hardware security modules, could potentially be used for the dedicated processor that one design adds to AI chips.

**What progress would look like.** A security processor for AI chips is certified under a published standard that several countries accept.

**Status: Analyzed.** Aarne and Petrie (2025) compare three routes to a trusted international standard: adapting commercial designs, using open-source projects, or designing jointly from scratch. No standard for AI-chip security processors has been written, and none has been certified or accepted by several countries.

**Bears on:** tooling

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Getting governments and chip makers to develop and adopt controls](hardware-limits.md#controls-18): Agreed security standards and certification would tell chip makers what to build and give governments something definite to require or reward.
- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Security standards for AI chips have limited effect unless several countries adopt them, and matching national rules need an agreed technical standard to point to.
- [Agreed AI security standards matched to the threats each component faces](secrets.md#secrecy-13): Security levels for AI chips are one part of a full AI security standard, so the two need matching threats, levels and certification.
- [Designing security processors that rival parties can all trust](trusted-chips.md#trusted-07): A certification scheme could show that a security processor meets an agreed level, but someone must first design a processor worth certifying.
