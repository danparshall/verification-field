# Limits and licences built into hardware

[← All areas](../README.md)

Whether chips and clusters can be technically held to permitted uses. Covers operating licences, remote switch-off, throttling, shared technical control of a run, limits on links and bandwidth between chips, fixed sets of chips, clusters altered so they can only run approved models (inference-only), and the design, cost, updating and rollout of such controls, including flexHEG.

24 problems:

- [controls-01](#controls-01): Converting existing clusters so they can only serve approved models (Analyzed)
- [controls-02](#controls-02): Making inference-only chips that cannot practically be used for training (Analyzed)
- [controls-03](#controls-03): Confirming that fast links stay out of a datacenter (Analyzed)
- [controls-04](#controls-04): Making hardware refuse work outside an approved list or plan (Analyzed)
- [controls-05](#controls-05): Ensuring a model can run only on approved hardware (Analyzed)
- [controls-06](#controls-06): Writing rules against misuse that a chip can check itself (Analyzed)
- [controls-08](#controls-08): Building chip-group limits that owners cannot undo or bypass (Started)
- [controls-09](#controls-09): Designing chip operating licences that owners cannot cheat or evade (Analyzed)
- [controls-10](#controls-10): Turning chip licence and off-switch designs into working, hardened hardware (Analyzed)
- [controls-11](#controls-11): Requiring several parties to sign off runs, licences and updates (Analyzed)
- [controls-12](#controls-12): Limiting what future rules on deployed chips may require (Analyzed)
- [controls-13](#controls-13): Building a working flexHEG device for leading AI chips (Started)
- [controls-14](#controls-14): Checking declared workloads live, on the device, across large clusters (Analyzed)
- [controls-15](#controls-15): Stopping restricted features on lower-tier chips from being unlocked (Analyzed)
- [controls-16](#controls-16): Controlling access to AI computing through cloud providers (Analyzed)
- [controls-17](#controls-17): Deciding which chips need built-in controls (Analyzed)
- [controls-18](#controls-18): Getting governments and chip makers to develop and adopt controls (Analyzed)
- [controls-20](#controls-20): Deciding whether chips should enforce rules or only verify them (Analyzed)
- [controls-21](#controls-21): Keeping hardware guarantees in force inside military AI systems (Posed)
- [controls-22](#controls-22): Deciding which workloads, code and models should be approved (Posed)
- [controls-23](#controls-23): Requiring several parties' consent to run a shared model (Posed)
- [controls-25](#controls-25): Getting rule updates onto deployed chips safely and on time (Analyzed)
- [controls-26](#controls-26): Making consumer graphics chips less useful for large-scale AI (Started)
- [controls-27](#controls-27): Getting chips with built-in controls into wide use in time (Analyzed)

<a id="controls-01"></a>

## controls-01: Converting existing clusters so they can only serve approved models

An agreement may need to stop large training runs while AI services continue. Frontier training needs fast links across many servers, while even very large models can serve customers from a single server. So one proposal removes the fast links from existing clusters and checks that each server only does inference. Sources expect this to be fairly cheap and quick, but much of the engineering has not been done and testing would likely uncover complications. Open parts include how storage reaches the servers, how much data may be uploaded, and what stops very decentralized training over the internet. Having a tested package ready beforehand would lower the cost of joining an agreement.

**What progress would look like.** A converted test cluster serves a real model, with published cost and overhead, and withstands a public red-team attempt to train on it.

**Status: Analyzed.** The AI Security Forum's Requests for Discussion (2025) and the AI 2040 Verification Plan (Dean, 2026) set out an inference-only conversion package with threats and mitigations. No converted cluster has been reported built, costed in practice or red-teamed.

**Bears on:** prevention

**Read first**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- Proposals · R.D., 2026, community discussion paper

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Projects · Y.M., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Strategy · R.D., 2026, community discussion paper
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Inference recomputation that keeps up with frontier models in production](declared-work.md#declared-01): Clusters can be kept to running existing models by removing fast links or by rerunning samples of their work, so progress on one changes the need for the other.
- [Resuming training under joint monitoring after an AI slowdown](declared-work.md#declared-22): Clusters altered so that they only run existing models would need a planned way back to training under joint monitoring.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Allowing only the running of existing models is one candidate rule, and it is a real option only if existing clusters can be converted cheaply so that they cannot train.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): Converting clusters so they only run approved models could be an early step in a phased agreement, and its cost and speed affect whether all sides accept that step.
- [Choosing which AI activities an agreement restricts, verifies or exempts](rules-and-proof.md#treaty-13): An agreement that restricts training but leaves AI services running needs a practical way to hold existing clusters to running approved models.
- [Telling training, inference and non-AI work apart from observable signals](workload-kind.md#workload-01): Converting clusters so they can only run approved models would reduce the need to recognize training from outside signals; reliable recognition would make conversion less necessary.

<a id="controls-02"></a>

## controls-02: Making inference-only chips that cannot practically be used for training

Chips that can only run finished models would make an agreement simpler to check, because owning them would signal that no large training run is under way. For that signal to be credible, the chips must be impractical for training. Some current inference chips could likely be repurposed for training without much effort. Others lack operations that training needs, which may be enough against a less capable adversary. One idea is to build a model's weights permanently into the chip. Making such chips sufficiently bad at training may prove extremely difficult, and developing and testing them would take at least two years, plus time to produce enough of them.

**What progress would look like.** A published evaluation of an inference-only chip shows how much slower and costlier training is on it after determined attempts at repurposing.

**Status: Analyzed.** Scher & Thiergart (2024) assess on paper whether inference chips could resist repurposing for training, by type of adversary, and estimate at least two years of development. No chip has been designed for this purpose or measured for training slowdown.

**Bears on:** prevention

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): A rule that allows running models but not training them would be simpler to check if chips existed that cannot practically train.
- [Telling training, inference and non-AI work apart from observable signals](workload-kind.md#workload-01): If chips could not practically train models, inspectors would have less need to tell training from other work by outside signals; if they can, those signals matter more.
- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Rules that treat chips for running models differently from chips for training need a definition, which depends on how bad at training a chip can really be made.

<a id="controls-03"></a>

## controls-03: Confirming that fast links stay out of a datacenter

Fast links between racks matter for training large models efficiently, but much less for running finished ones. So an agreement might slow or remove these links to prevent large training runs while ordinary AI services continue. Inspectors must then confirm that groups of chips communicate only through the slowed channel, that no secret communication device is present, and that fast links are not put back later. One source proposes random inspections, security cameras and supply-chain monitoring, and expects the harder security issues to be resolvable. Another still raises the procedure as an open question. Limits set in ordinary networking equipment are easy to reverse if a country changes its mind, so a long-lasting agreement would need more permanent ones.

**What progress would look like.** A tested inspection procedure finds hidden or restored fast links in a mock datacenter at a stated detection rate.

**Status: Analyzed.** Scher & Thiergart (2024) propose random inspections, cameras, supply-chain monitoring and shielding to confirm that chip groups use only the slowed channel. No inspection procedure has been tried, and no detection rate exists.

**Bears on:** correctness; compliance

**Read first**

- Workshop · J.P., 2026, community discussion paper
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Confirming that fast links have not been put back needs repeat visits and cameras, which inspectors can use only if states grant those rights and let them be exercised.

<a id="controls-04"></a>

## controls-04: Making hardware refuse work outside an approved list or plan

An agreement may permit only certain models, code or training runs. One way to hold parties to it is hardware that refuses anything else. One source says tamper-proof chips of this kind would keep even undeclared computing clusters from being used in forbidden ways. Proposals include locked-down servers that can prove their state to outsiders, chips restricted to approved software functions, and hardware that refuses work departing from an approved training plan. Feasibility differs: one source rates software and firmware restrictions as medium, while another calls enforcing a training plan speculative. Resisting tampering is a key difficulty, and could be very hard on existing hardware. A single chip might see only part of a model.

**What progress would look like.** A public design, tested by outside attackers on a multi-chip system, refuses unapproved work, including changes made after the first check.

**Status: Analyzed.** Kulp et al. (2024), Aarne, Fist & Withers (2024) and Harack et al. (2025) describe designs for licence-limited chips, approved-code restrictions and enforced training plans. No prototype has been shown refusing unapproved work, and resistance to tampering is untested.

**Bears on:** tooling; prevention

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- Projects · Y.M., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): Hardware that refuses unapproved work needs a list or plan to enforce, and someone must decide what goes on it and when approval can be withdrawn.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): Hardware that runs only approved work gives great power to whoever controls the approvals, so the technical design and the choice of who holds that power depend on each other.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Hardware can enforce only precise technical rules, so policy goals must first be translated into rules a machine can apply, and hardware limits show how precise they must be.
- [Signed reports covering everything from firmware to the running model](trusted-chips.md#trusted-17): Hardware that refuses unapproved work must first identify everything loaded on it, which is also what a complete signed report would show to outsiders.

<a id="controls-05"></a>

## controls-05: Ensuring a model can run only on approved hardware

An agreement may need a guarantee that a powerful model's weights cannot be moved to unapproved devices. This would build a kind of wall around a group of trusted chips. Restricting all chips from running a given model is a weaker route, because covering every AI chip is hard. Ideas include on-chip licences for a model's code and weights, binding a model permanently to one device, and hardware that encrypts weights before they leave. Encryption must tell weights apart from ordinary answers, adds overhead that may be substantial, and is only as strong as the hardware protecting it. It also cannot stop leaks by unexpected routes, such as copying a model through its answers.

**What progress would look like.** A public demonstration in which outside attackers fail to run a modern model on unapproved hardware, with overhead reported.

**Status: Analyzed.** Harack et al. (2025) analyse enforced encryption of outgoing model data, including its dependencies and limits, and Aarne & Petrie (2025) discuss a closed ecosystem of trusted devices. Nothing has been demonstrated on a modern model, and overhead is unmeasured.

**Bears on:** completeness (covert); prevention

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Showing other countries that model weights are secure and unmoved](secrets.md#secrecy-09): Tying a model to approved hardware could help show other countries that its weights have not moved, which some agreements on sharing or limiting models would require.
- [Proving that all use of a deployed model is monitored for violations](models-and-use.md#models-14): Proving that all use of a model is monitored requires that no copy runs elsewhere, which hardware that ties the model to approved devices could help guarantee.
- [Stopping users from copying a model through its answers](secrets.md#secrecy-11): Tying a model's weights to approved hardware does not stop someone copying the model through its answers, so that route must be limited too.
- [Judging whether companies, one state or several should build frontier AI](institutions.md#institutions-15): Whether partners in a joint AI project can receive the model itself, or only remote access, depends partly on whether the model can be kept to approved hardware.
- [Deciding how to share AI's benefits widely without spreading its dangers](institutions.md#institutions-27): Countries could share powerful models more freely if the models ran only on approved hardware, which would limit copying and misuse.
- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): If a model could run only on approved hardware, stolen weights would be of little use, which offers a second line of defense against theft.

<a id="controls-06"></a>

## controls-06: Writing rules against misuse that a chip can check itself

Rules that a chip enforces by itself would prevent violations directly and could reduce intrusive tracking of chips. But a chip can tell forbidden computing from permitted computing only if the two are technically different. For malicious use this often fails: harm depends on what is done with the result, which the chip cannot know. Many safety properties of advanced AI systems also likely cannot, at least at first, be defined precisely enough to test automatically on the device. Fully automatic checking therefore appears unlikely to be feasible, and one source says some case-by-case, partly intrusive verification may be needed. One idea is to use fairly simple detectors to block especially risky data, such as some biological data.

**What progress would look like.** A published rule for one risky data type or use, with measured rates of missed cases and false alarms on a real device.

**Status: Analyzed.** Petrie, Aarne, Ammann & Dalrymple (2025) and Aarne & Petrie (2025) analyse which rules a chip could check, and conclude that fully automatic checking looks unlikely to be feasible. No rule for a risky data type has been written and tested for errors.

**Bears on:** compliance; prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): A chip can enforce a rule by itself only if the policy goal has been turned into a precise technical test, which may not be possible for many goals.
- [Deciding whether chips should enforce rules or only verify them](hardware-limits.md#controls-20): If few misuse rules can be checked automatically by a chip, the case for chips that only provide evidence, leaving judgment to people, becomes stronger.
- [Defining which military uses of AI to limit](rules-and-proof.md#treaty-16): Limits on military AI may turn on purpose, such as defense or offense, which a chip may be unable to recognize, so definitions and technical means must fit together.

<a id="controls-08"></a>

## controls-08: Building chip-group limits that owners cannot undo or bypass

Training the most advanced AI models needs thousands of chips joined by fast links. If hardware limited which chips may communicate fast, chips could be exported in small groups that cannot be joined to train such models. This mechanism does not yet exist, and the US export-control agency has asked the public for proposals. Chips would need to identify approved partners and throttle all other links. Groups defined by network equipment are easy to reconfigure, while groups fixed at the factory cannot be changed without returning chips to a trusted site. Open questions include replacing broken chips without creating a loophole, manufacturing cost, and retrofitting existing chips. Known attacks include faked membership, altered firmware, and spreading work across many groups.

**What progress would look like.** A working prototype enforces a fixed group of chips at full link speed, with a published threat analysis and independent attack test.

**Status: Started.** Amodo reports a prototype in which a central controller leases traffic quotas to network cards that enforce them, with encryption between nodes. A fixed group of approved chips, full link speed and independent attack testing have not been shown.

**Bears on:** tooling; prevention

**Read first**

- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Finding narrower alternatives to broad chip export bans](chip-supply.md#supply-09): Chips that can only be linked in small groups could be exported without enabling the largest training runs, which would be one narrower alternative to a ban.
- [Maintaining sealed AI hardware without giving cover for tampering](monitoring-equipment.md#equipment-04): Replacing broken chips can open a loophole both in sealed enclosures and in fixed chip groups, so both need a repair process that cheaters cannot exploit.

<a id="controls-09"></a>

## controls-09: Designing chip operating licences that owners cannot cheat or evade

Once a chip has been shipped abroad, no widely deployed technology stops an unauthorized actor from using it. A chip that runs fully only while it holds a valid, signed licence could make smuggled chips less valuable and cap the use of exported ones. An owner can block almost any shutdown command, but cannot force a licence to be renewed. Reliable licensing is not yet available. It is unsettled how long a licence should last, what use it should count, and how to slow an unlicensed chip. Licences might be stockpiled, traded, forged or used twice, and a trusted clock is hard to provide offline. Counting only one kind of arithmetic can be avoided by using another.

**What progress would look like.** A complete licence protocol, with its meter and throttle, is tested by outside attackers on real chips for stockpiling, reuse, forgery and evasion.

**Status: Analyzed.** Kulp et al. (2024) design offline licences with metering and throttling, and Petrie (2025) designs on-chip licence checks with an attack table. Stockpiling, trusted time and throttling remain unsettled, and no complete protocol has been tested on real chips.

**Bears on:** tooling; prevention

**Read first**

- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Detecting and tracing smuggled AI chips](chip-supply.md#supply-07): Chips that need a renewable licence to run would be worth less to smugglers, so good licensing could reduce how much depends on catching smuggled chips.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): A chip that needs a renewed licence to run forces a decision about who issues renewals, and that choice shapes how the licence must be designed.
- [Protecting the off-chip keys that control many chips from theft](trusted-chips.md#trusted-27): Anyone who steals the key used to issue chip licences could defeat the controls on many chips at once, so licence design and key protection depend on each other.
- [Judging whether to trade access to chips for oversight](institutions.md#institutions-28): Chip licences that must be renewed would let sellers withdraw access if a buyer stopped accepting oversight, but only if the licences cannot be evaded.
- [Building on-chip meters that count computing](workload-kind.md#workload-08): A licence that allows a chip a set amount of use needs a reliable count of that use, and shares the question of what to count.

<a id="controls-10"></a>

## controls-10: Turning chip licence and off-switch designs into working, hardened hardware

Many proposals assume chips that can meter their own use, require a licence or be switched off. These mechanisms are still at an early stage: sources call them speculative and unproven, and no prototype has been built of the embedded off-switch. Today's chips have some of the needed parts but not all. One suggested path starts with firmware updates, tested first where users are unlikely to attack them, but some mechanisms would need new silicon. It is open whether controls belong in the AI chip or in another component. One source estimates two to five years of development; another puts robust hardening at 18 months to 4 years, before wide deployment.

**What progress would look like.** A prototype that meters, licenses or disables a real data-centre chip is built, with published results from an independent security test.

**Status: Analyzed.** Petrie (2025) designs an embedded off-switch and Kulp et al. (2024) describe licensing and metering for AI chips. Ansari (2026) finds no functional prototype, so nothing has been fabricated or security-tested on a data-centre chip.

**Bears on:** tooling; prevention

**Read first**

- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Getting governments and chip makers to develop and adopt controls](hardware-limits.md#controls-18): Turning chip controls into working hardware needs chip makers and government funding, while persuading them to adopt controls is easier with tested designs and known costs.
- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): One idea for keeping an agreement stable is that each side can shut off the other's computing, which would need remote off-switches that actually work.
- [Designing shared emergency powers over AI that states cannot misuse](institutions.md#institutions-18): Shared emergency powers to pause AI need technical means of switching chips off, and those means are acceptable only with rules that prevent misuse.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Confidential Computing on Heterogeneous CPU-GPU Systems: Survey and Future Directions](https://doi.org/10.1145/3793532) · Qifan Wang, David Oswald, 2026
- [EM-Fault It Yourself: Building a Replicable EMFI Setup for Desktop and Server Hardware](https://doi.org/10.1109/paine56030.2022.10014927) · Niclas Kuhnapfel, Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Christian Werling, Jean-Pierre Seifert, 2022
- [One Glitch to Rule Them All: Fault Injection Attacks Against AMD's Secure Encrypted Virtualization](https://arxiv.org/abs/2108.04575) · Robert Buhren, Hans Niklas Jacob, Thilo Krachenfels, Jean-Pierre Seifert, 2021
- [PMFault: Faulting and Bricking Server CPUs through Management Interfaces](https://doi.org/10.46586/tches.v2023.i2.1-23) · Zitai Chen, David Oswald, 2023
- [Plundervolt: Software-based Fault Injection Attacks against Intel SGX](https://doi.org/10.1109/sp40000.2020.00057) · Kit Murdock, David Oswald, Flavio D. Garcia, Jo Van Bulck, Daniel Gruss, Frank Piessens, 2020
- [SAGE: Software-based Attestation for GPU Execution](https://arxiv.org/abs/2209.03125) · Andrei Ivanov, Benjamin Rothenberger, Arnaud Dethise, Marco Canini, Torsten Hoefler, Adrian Perrig, 2022
- [The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs](https://doi.org/10.1109/fdtc53659.2021.00021) · Otto Bittner, Thilo Krachenfels, Andreas Galauner, Jean-Pierre Seifert, 2021
- [WireTap: Breaking Server SGX via DRAM Bus Interposition](https://doi.org/10.1145/3719027.3765204) · Alex Seto, Oytun Kuday Duran, Samy Amer et al., 2025
- [faulTPM: Exposing AMD fTPMs' Deepest Secrets](https://arxiv.org/abs/2304.14717) · Hans Niklas Jacob, Christian Werling, Robert Buhren, Jean-Pierre Seifert, 2023

<a id="controls-11"></a>

## controls-11: Requiring several parties to sign off runs, licences and updates

Whoever can approve training runs, license chips or update their rules can also abuse that power, and one stolen key could disable every protection. One answer is to require signatures from several parties for each action. No prototype of this exists for training runs. Open questions are how keys are managed, how many signers are enough, who they are, what happens when one does not respond, whether routine updates can be automated, and how much delay approval adds. If all must agree, each has a veto. If only a few are needed, one could secretly extend old, looser rules. How to prevent secret double signing is also unsettled.

**What progress would look like.** A prototype gates a multi-chip job on several signatures, with a stated rule for silent signers and a published analysis of stolen keys.

**Status: Analyzed.** Petrie & Aarne (2025) sketch a protocol in which a set number of parties must sign licences and updates. Ansari (2026) notes that no prototype exists for training runs; signer selection, silent signers, delay and stolen keys remain open.

**Bears on:** tooling; prevention

**Read first**

- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): Requiring several signatures is a technical way to share control over chips; which parties sign, and whether each has a veto, is the political side of the same design.
- [Evaluate the options for voting on and amending an agreement's rules](institutions.md#institutions-12): How many parties must sign an update to chips mirrors how many must vote to change an agreement's rules, with the same trade between speed, deadlock and being outvoted.
- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Requiring several parties to approve each action is one technical safeguard against abuse of the power to control computing, and abuse risks show which actions need it.
- [Updating chip controls without letting one party weaken them](trusted-chips.md#trusted-26): Both need a safe way to collect approvals from several parties, choose the first signers and detect secret signatures before a chip accepts a change.
- [Agreeing who sits on the governing council and how it votes](institutions.md#institutions-11): If several parties must sign off training runs or chip updates, the political choice of who votes and who can block has to be built into the technical design.
- [Protecting the off-chip keys that control many chips from theft](trusted-chips.md#trusted-27): If several parties must sign each action, one stolen key is not enough to defeat the controls on a whole fleet of chips.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [CHAINIAC: Proactive Software-Update Transparency via Collectively Signed Skipchains and Verified Builds](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/nikitin) · Kirill Nikitin, Eleftherios Kokoris-Kogias, Philipp Jovanovic et al., 2017
- [TNIC: A Trusted NIC Architecture](https://arxiv.org/abs/2502.05338) · Dimitra Giantsidi, Julian Pritzi, Felix Gust, Antonios Katsarakis, Atsushi Koshiba, Pramod Bhatotia, 2025

<a id="controls-12"></a>

## controls-12: Limiting what future rules on deployed chips may require

Rules built into chips must be changeable, but whoever can change them could later abuse that power, for example by adding a rule that chips must report home. If today's rules could limit what future rules may say, parties might accept the system more readily. That is technically hard. It would need a formal language for rules and a bottom layer of firmware that can never be updated, and may not be feasible in early versions. Fixed parts cannot be patched without users' cooperation, so flaws in them may stay. Limits also remove flexibility: allowing only looser rules over time prevents starting loosely and tightening later. Choosing the minimum set of permanent permissions is not simple either.

**What progress would look like.** A published design enforces one precisely stated limit on future rules, with an independent security analysis of its fixed firmware.

**Status: Analyzed.** Petrie & Aarne (2025) and Aarne & Petrie (2025) compare permanent baseline rules, fallback versions and loosen-only rules, and explain the costs of each. No design states and enforces a precise limit on future rules, and no formal rule language exists.

**Bears on:** tooling

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025

**Also raised or discussed in**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Related problems**

- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Building limits on future rules into chips is a technical safeguard against later abuse of verification powers, alongside legal safeguards such as narrow authority and rules that expire.
- [Evaluate the options for voting on and amending an agreement's rules](institutions.md#institutions-12): Permanent limits in chips and hard-to-amend treaties face the same trade: they prevent weakening or abuse, but make it harder to adapt when AI changes.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): States may worry less about who can update chips remotely if the chips themselves limit what any future update may require.
- [Ruling out exploitable flaws in the firmware and software of trusted chips](trusted-chips.md#trusted-11): Permanently fixed rules on chips prevent later abuse, but a flaw in that fixed code could never be repaired, so it must be nearly free of errors.
- [Updating chip controls without letting one party weaken them](trusted-chips.md#trusted-26): Limiting what any future rule on a chip may say would reduce the harm if one party gained control of the update process.

<a id="controls-13"></a>

## controls-13: Building a working flexHEG device for leading AI chips

A flexHEG (flexible hardware-enabled guarantee) is a proposed tamper-evident device that pairs an AI chip with a secure processor to check and enforce agreed rules. It could let developers prove claims about their computing without sharing model details. One source says work is in its early stages. The processor should be simple enough to audit but fast enough to recheck some of the chip's work. In one design, the Interlock, all data entering or leaving the chip passes through it; whether this can match future network speeds is open. Building the processor into the chip could be more secure but takes years and needs the chip maker's help. Adapting the network card could be faster but misses direct chip-to-chip traffic.

**What progress would look like.** A manufactured prototype enforces one simple rule in a standard AI server at full link speed, with published slowdown, false-alarm and red-team results.

**Status: Started.** Petrie & Aarne (2025) give the full design, and Amodo reports a related prototype in which network cards enforce traffic quotas and encrypt links. No complete device exists, and slowdown, false alarms and resistance to attack are unpublished.

**Bears on:** correctness; compliance; tooling; prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Projects · Y.M., 2026, community discussion paper
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): A sealed device beside each AI chip could show that rules were kept without revealing model details, which is one route to checks that disclose only the answer.
- [Designing security processors that rival parties can all trust](trusted-chips.md#trusted-07): A device that enforces rules beside an AI chip relies on a security processor that every party, including rivals of its maker, can believe has no planted weakness.
- [Getting chips with built-in controls into wide use in time](hardware-limits.md#controls-27): A working device is the first step; whether it helps an agreement also depends on how many years pass before enough chips in use carry it.
- [Checking declared workloads live, on the device, across large clusters](hardware-limits.md#controls-14): A trusted device beside the AI chip is useful only with logic that can check the work, and that logic determines how fast and complex the device must be.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Security Verification of the OpenTitan Hardware Root of Trust](https://doi.org/10.1109/msec.2023.3251954) · Andres Meza, Francesco Restuccia, Jason Oberg, Dominic Rizzo, Ryan Kastner, 2023
- [TNIC: A Trusted NIC Architecture](https://doi.org/10.48550/arxiv.2502.05338) · Dimitra Giantsidi, Julian Pritzi, Felix Gust, Antonios Katsarakis, Atsushi Koshiba, Pramod Bhatotia, 2025

<a id="controls-14"></a>

## controls-14: Checking declared workloads live, on the device, across large clusters

Even with a trusted device beside the AI chip, someone must write the logic that decides whether a workload follows the rules. One approach has the user declare each step of the computation, while the device checks that the steps were performed as claimed. One source says doing this live would be the most significant breakthrough among the checking strategies, but needs significant work. The timing of chip instructions and memory changes has not been studied enough to know if it is feasible. A run spans many chips, so records must be combined in a way that scales, survives hardware failures and avoids double counting. A standard language for describing workloads is also needed.

**What progress would look like.** A prototype checks declared computations on a multi-chip training run as it happens, reporting slowdown and missed false claims as size grows.

**Status: Analyzed.** Petrie & Aarne (2025) design a scheme for declaring and checking computations, with an estimate of how fast records would grow. It has not been run on a multi-chip job, and timing, slowdown and missed false claims are unmeasured.

**Bears on:** correctness; compliance; cost

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025

**Also raised or discussed in**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Related problems**

- [Showing from records that the declared or required code actually ran](declared-work.md#declared-14): A trusted device checking each declared step live, and later analysis of records, are two routes to showing that only the declared code ran.
- [Independently verifying the total computing behind a model](workload-kind.md#workload-09): Combining records from devices beside many chips without double counting is one way to verify independently the total computing behind a model.
- [Building a working flexHEG device for leading AI chips](hardware-limits.md#controls-13): A trusted device beside the AI chip is useful only with logic that can check the work, and that logic determines how fast and complex the device must be.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Xtrace: High-Fidelity GPU Intra-Kernel Tracing via Binary-Level Instruction Splicing](https://doi.org/10.48550/arxiv.2609.28769) · Zhuobin Huang, Kai Zhang, Weihao Cui et al., 2026

<a id="controls-15"></a>

## controls-15: Stopping restricted features on lower-tier chips from being unlocked

Limits on AI chips are weaker if chips sold as unrestricted contain switched-off features that owners can turn back on. One suggestion is that restricted features be physically absent rather than switched off. Separate chip designs cost more to make, and the size of the premium is an open question. Where a feature such as clock speed is limited rather than removed, protected fuses are suggested. Unlocking features with digital tokens has its own weakness, because stolen tokens can be reused. It is also open how to treat features that makers legitimately unlock for a fee after sale, and whether some software-limited features should be allowed.

**What progress would look like.** A tested chip design whose restricted features resist re-enabling by outside attackers, with the added manufacturing cost published.

**Status: Analyzed.** The AI Security Forum's Requests for Discussion (2025) compare separate chip designs, protected fuses, signed tokens and chip-bound activation, with their trade-offs. No design has been built or attacked for this purpose, and the added manufacturing cost is unknown.

**Bears on:** tooling; prevention

**Read first**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024

**Related problems**

- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Rules that sort chips by their features fail if owners can turn hidden features back on, so definitions must say whether a switched-off feature counts as absent.
- [Checking that installed chips have required features and lack restricted ones](trusted-chips.md#trusted-03): One problem is making restricted features impossible to unlock; the other is letting inspectors confirm that installed chips really lack them.

<a id="controls-16"></a>

## controls-16: Controlling access to AI computing through cloud providers

Cloud providers can decide who uses their computers and how much, so they are a possible point for enforcing limits. This depends on knowing who the customer is. Well-resourced actors may hide their identity, AI can produce plausible fake documents, and national rules on identity and business registration differ. Limits per user need a reliable way to track the users themselves. A proposed US rule on checking the identity of all foreign cloud customers, broader than checks on frontier AI alone, was criticized as ineffective against cyber threats and as raising privacy issues. Customers can also move to providers in less regulated countries, and computers that organizations run themselves are out of reach.

**What progress would look like.** A published trial of customer checks and usage caps at a cloud provider, using testers with false identities and split accounts.

**Status: Analyzed.** Heim et al. (2024) work out how cloud providers could verify customers and account for their computing, including the difficulty of false identities. No trial of customer checks or usage caps is reported, and providers in other countries remain out of reach.

**Bears on:** correctness

**Read first**

- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Cloud providers could enforce limits on customers, but only if the law gives them the power and duty to keep records, check customers and refuse service.
- [Linking cloud accounts reliably to real people and organizations](workload-kind.md#workload-11): Limiting what each cloud customer may use depends on knowing reliably which real person or organization is behind each account.
- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Controls applied by cloud providers in one country can be avoided by renting elsewhere, so they depend on countries adopting matching rules.
- [Overseeing AI developers that run their own data centers](workload-kind.md#workload-12): Control through cloud providers does not reach developers that run their own data centers, so those developers need a separate form of oversight.
- [Predicting whether companies will evade or move away from computing rules](institutions.md#institutions-07): Controls applied through cloud providers lose force if customers move to looser countries or buy their own computers, so predicting that shift shows how useful they are.
- [Verifying that other states enforce the agreement at home](institutions.md#institutions-24): If cloud providers enforce limits under national law, other states need some way to know that those providers are really applying them.

<a id="controls-17"></a>

## controls-17: Deciding which chips need built-in controls

Built-in controls lose their value if an actor can reach its goal with chips that lack them. It is not settled which chips should be covered, and analysis is needed of whether going around the controls would cost an actor about as much as defeating them. Leading chips from different makers may pose different security problems. Covering only some chips leaves gaps, since malicious actors might obtain uncontrolled chips illegally. But sources also say restrictions suit only certain settings, such as specialized data-centre chips under export controls, and not personal devices. If a model can run on consumer hardware, bringing all such hardware under control is likely infeasible.

**What progress would look like.** A published estimate of the training and inference capability left on uncovered chips under several choices of which chips to cover.

**Status: Analyzed.** Aarne & Petrie (2025) compare covering all powerful chips with covering selected uses, and Rahman (2026) simulates training on hardware below proposed thresholds. No one has estimated the capability left on uncovered chips under different coverage choices.

**Bears on:** prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Covering existing and consumer chips that lack built-in controls](chip-supply.md#supply-11): Choosing which chips need built-in controls depends on whether chips without them can be covered some other way, and that choice decides which chips are left over.
- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Deciding which chips must carry built-in controls and defining which chips the rules cover are linked: both must avoid gaps without reaching ordinary users' devices.
- [Deciding how much computing can safely stay small, hidden or unmonitored](rules-and-proof.md#treaty-05): Leaving some chips without built-in controls is acceptable only if the computing they provide is small enough to be safely left unmonitored.
- [Checking that installed chips have required features and lack restricted ones](trusted-chips.md#trusted-03): Deciding which chips must carry built-in controls sets what inspectors look for, and a requirement nobody can check at reported sites gives little assurance.

<a id="controls-18"></a>

## controls-18: Getting governments and chip makers to develop and adopt controls

Built-in controls are features in AI chips that let their use be proven to others, limited or licensed, for example to enforce export rules. Developing and deploying them takes months at best and most likely years, so sources recommend starting now. One source says this needs substantial investment and a strong partnership between the US government and leading chip makers. Costs in chip area, power and manufacturing will affect whether industry accepts the controls, but one source says its paper does not address them. Proposed steps include a working group led by the US standards agency NIST, technical standards and reference designs, programs in which experts try to break the controls, and export rules that favour chips with security features.

**What progress would look like.** A major chip designer commits to a published technical standard for on-chip controls, backed by a government programme or export rule.

**Status: Analyzed.** Aarne, Fist & Withers (2024) set out a policy package: a NIST-led working group, technical standards, red-teaming and export incentives. No adopted standard, programme or chip-maker commitment is reported, and costs to industry are not addressed.

**Bears on:** cost; prevention

**Read first**

- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Funding verification technology that has no market yet](field-readiness.md#readiness-02): Chip makers are unlikely to develop built-in controls without outside money or guaranteed demand, so ways of funding products with no market help decide whether those controls get built.
- [Turning chip licence and off-switch designs into working, hardened hardware](hardware-limits.md#controls-10): Turning chip controls into working hardware needs chip makers and government funding, while persuading them to adopt controls is easier with tested designs and known costs.
- [Getting countries to adopt matching rules for AI, chips and computing](institutions.md#institutions-06): Built-in controls have limited effect if only one country requires them, so work with governments and chip makers must go along with matching rules across countries.
- [Setting and certifying a required level of chip hardware security](trusted-chips.md#trusted-29): Agreed security standards and certification would tell chip makers what to build and give governments something definite to require or reward.
- [Getting chips with built-in controls into wide use in time](hardware-limits.md#controls-27): How soon controlled chips are in wide use depends largely on when governments and chip makers commit to developing and adopting the controls.
- [Building on-chip meters that count computing](workload-kind.md#workload-08): Computing meters must be built into chips by their makers, so they will not exist without government and industry backing for such features.

<a id="controls-20"></a>

## controls-20: Deciding whether chips should enforce rules or only verify them

Hardware can block forbidden computing, or only provide evidence of what was done. One source argues for devices that verify, and perhaps make binding commitments, without forcing the owner's hand. Another says enforcing safety rules adds limited value, because an actor willing to break rules openly could move its work to other hardware. But verification alone can be stopped at any moment, and an owner that controls its own licensing can leave an agreement with its hardware intact. A design meant to enforce future conduct must face owners who break the agreement openly, not only those who cheat in secret. The choice shapes what the hardware must do.

**What progress would look like.** A published comparison of verify-only and enforcing designs under secret cheating, open violation and sudden withdrawal.

**Status: Analyzed.** The three-part report on flexible hardware-enabled guarantees (Aarne, Petrie and co-authors, 2025) weighs verification-only against enforcing devices, and leans towards verification. No systematic comparison covers secret cheating, open violation and sudden withdrawal together.

**Bears on:** prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Writing rules against misuse that a chip can check itself](hardware-limits.md#controls-06): If few misuse rules can be checked automatically by a chip, the case for chips that only provide evidence, leaving judgment to people, becomes stronger.
- [Choosing responses that deter violations without dangerous escalation](institutions.md#institutions-17): Chips that block violations and penalties that follow violations are alternative ways to enforce an agreement, so the strength of one affects how much the other is needed.
- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): Whether agreements last better with checking or with rules built into chips bears directly on what the hardware should be designed to do.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): Chips that enforce rules require someone to hold power over them, while chips that only provide evidence largely avoid that dispute but cannot stop a violation.
- [Safe and reliable responses when tampering is detected](monitoring-equipment.md#equipment-03): If hardware only has to provide evidence, showing that tampering happened may be enough; if it must enforce rules, it also has to disable itself or erase its keys.

<a id="controls-21"></a>

## controls-21: Keeping hardware guarantees in force inside military AI systems

Controlled chips inside military AI systems might give other states binding guarantees about how those systems will behave. The idea is still speculative. A very difficult part is building the chip into the system so that it cannot be swapped for an unrestricted one when war starts. Other states must also be able to verify this without learning too much about the rest of the system. It is unclear whether states would tolerate such limits on weapons, because nearly any design detail could help an adversary plan countermeasures. Having the chip notice military use and lock itself is also speculative, because a chip can hardly tell what it is being used for.

**What progress would look like.** A published design for one military system, with an independent estimate of the time and cost to replace its controlled chip.

**Status: Posed.** Aarne & Petrie (2025) raise the idea and call it speculative, and Harack et al. (2025) question whether states would accept it. Missing are a design for any military system and an estimate of how hard its controlled chip would be to replace.

**Bears on:** tooling; prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025

**Also raised or discussed in**

- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Defining which military uses of AI to limit](rules-and-proof.md#treaty-16): Hardware guarantees inside weapons need an agreed definition of what military AI may do, and limits such as defense-only use need some technical means of being guaranteed.
- [Verifying AI in mobile deployments, such as weapons](models-and-use.md#models-05): Both seek assurance about the AI inside a weapon: one by inspecting which software it runs, the other by building in chips that hold it to agreed behavior.
- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): Showing that a controlled chip remains inside a weapon may reveal design details an enemy could use, so it depends on checks that protect military secrets.

<a id="controls-22"></a>

## controls-22: Deciding which workloads, code and models should be approved

If chips or data centres may run only approved work, someone must decide what is approved. It may be unclear whether a workload follows the rules, and a forbidden workload could be hidden inside one that looks acceptable. Lists of approved code may help, but may only shift the difficulty to how the lists are filled. One source proposes that teams of auditors approve work by hand in research clusters. Another suggests approving a model's high-level mathematical description, because full code is much longer, more complex and changes more often. A verifier may struggle to judge work without substantial access to the developer's algorithms. Approvals that cannot be withdrawn are risky, because a model's dangers may only appear later.

**What progress would look like.** A published trial in which auditors approve or refuse realistic workloads, including disguised violations, with error rates and review time reported.

**Status: Posed.** Amodo's verification status report (2026) suggests manual approval by audit teams, and others suggest lists of approved models. Missing are a worked-out approval procedure, criteria for borderline work, and any trial measuring reviewers' errors or time.

**Bears on:** compliance; prevention

**Read first**

- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026

**Related problems**

- [Detecting declared code and data designed to fool the checks](declared-work.md#declared-04): Whoever approves workloads must be able to spot forbidden work disguised as acceptable work, or the approved list gives false assurance.
- [Making hardware refuse work outside an approved list or plan](hardware-limits.md#controls-04): Hardware that refuses unapproved work needs a list or plan to enforce, and someone must decide what goes on it and when approval can be withdrawn.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Approving workloads means applying policy goals to actual code and models, which is hard until those goals are written as precise rules that can be checked.
- [Reviewing code and models with inspectors that cannot be fooled](models-and-use.md#models-12): Approving code and models requires reviewers who can spot hidden violations, so the approval process is only as good as the people and tools doing the review.
- [Judging whether a developer's safety case is good enough](models-and-use.md#models-06): Approving a model may rest on the developer's argument that it is safe, so approvers need a way to tell good safety arguments from bad ones.
- [Proving the model in use is the one that was tested](models-and-use.md#models-04): Approving a model means little unless the running copy can be matched to it, and approval rules must say when an updated model needs a new decision.
- [Signed reports covering everything from firmware to the running model](trusted-chips.md#trusted-17): A signed report shows what is running, but someone must decide which code and models are approved before the report can show compliance.
- [Checking that a known cluster runs no work a rule bans](workload-kind.md#workload-03): One approach looks for banned work and the other approves permitted work in advance; both need a way to judge whether a given workload follows the rules.

<a id="controls-23"></a>

## controls-23: Requiring several parties' consent to run a shared model

Parties may want joint control over a powerful model, so that none can run it alone. One idea splits the model, so that each party holds only part of its weights, or an internationally monitored site performs a small but necessary step. The missing part must be very hard to work out or replace. Other ideas use protected processor areas, or computing on encrypted data, which one source says can be about 100 times slower even with the best methods. There is little prior work on model splitting for this purpose, and the approach using protected processor areas is still hypothetical. The source asks for working demonstrations and tests of how well they hold up.

**What progress would look like.** A public demonstration in which outside attackers holding one party's share fail to run a modern model alone, with slowdown reported.

**Status: Posed.** The paper Open Problems in Technical AI Governance names model splitting, protected processors and encrypted computing as candidates, and asks for demonstrations. Missing are a worked design for joint control of a modern model and any test of its strength.

**Bears on:** prevention

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Related problems**

- [Judging whether companies, one state or several should build frontier AI](institutions.md#institutions-15): States that build advanced AI together must decide who controls the result; a model that runs only with several parties' consent would make shared control enforceable.
- [Choosing where shared verification facilities sit and who controls them](institutions.md#institutions-14): One way to share control of a model is for a jointly monitored site to perform a necessary step, which raises where that site sits and who controls it.
- [Which confidential AI claims can cryptography check, and at what cost?](secrets.md#secrecy-03): Running a shared model on encrypted data so that no party can use it alone depends on whether such cryptography can become fast enough for real AI work.

<a id="controls-25"></a>

## controls-25: Getting rule updates onto deployed chips safely and on time

Chips that enforce rules will need updates, because agreements evolve and flaws are found. How to update the checking logic without introducing vulnerabilities is an open question. Updates must be accepted only when the right parties have authorized them. Voluntary updates are enough if the chip only reports which rules it follows. They are not enough for enforcement, because owners could simply not install them. One remedy is rules or licences that expire. Short lifetimes bring updates in sooner but burden operators more. A state could also delay installing an update until others have done so, leaving it the only one able to break the new rules.

**What progress would look like.** A published update protocol, tested by outside attackers on real devices, that handles malicious, refused and delayed updates.

**Status: Analyzed.** Petrie & Aarne (2025) design authorized updates backed by expiring licences or limited rule lifetimes, and discuss the trade-offs. No update protocol has been built for AI chips or tested against malicious, refused or delayed updates.

**Bears on:** tooling; prevention

**Read first**

- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Keeping verification valid as AI and hardware change](field-readiness.md#readiness-11): Checks built into chips can adapt to new technology only if updates reach chips already in use safely and on time.
- [Evaluate the options for voting on and amending an agreement's rules](institutions.md#institutions-12): Changing an agreement's rules has effect on chips only once updates are installed, so voting procedures and update methods together determine how fast the rules can adapt.
- [Updating chip controls without letting one party weaken them](trusted-chips.md#trusted-26): Rule updates must reach chips on time, yet the same update route could be used to weaken the controls, so timely delivery and safe approval must be designed together.
- [Deciding who may license, update or switch off chips remotely](institutions.md#institutions-13): Making old rules expire pushes owners to install updates, but a dispute over who approves the next update could then lock down every chip.
- [Ruling out exploitable flaws in the firmware and software of trusted chips](trusted-chips.md#trusted-11): Because flaws in chip software will still be found after release, safe and timely updates are needed, and each update could also introduce new flaws.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [CHAINIAC: Proactive Software-Update Transparency via Collectively Signed Skipchains and Verified Builds](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/nikitin) · Kirill Nikitin, Eleftherios Kokoris-Kogias, Philipp Jovanovic et al., 2017
- [PURE: Using Verified Remote Attestation to Obtain Proofs of Update, Reset and Erasure in low-End Embedded Systems](https://doi.org/10.1109/iccad45719.2019.8942118) · Ivan de Oliveira Nunes, Karim Eldefrawy, Norrathep Rattanavipanon, Gene Tsudik, 2019

<a id="controls-26"></a>

## controls-26: Making consumer graphics chips less useful for large-scale AI

Rules on AI chips would be simpler if the market separated more clearly into AI chips and other chips. Graphics chips sold to consumers can also be used for AI. One maker removed a fast chip-to-chip link from its leading gaming chips, which made them less useful for training powerful models while hardly affecting gamers. Whether built-in mechanisms could strengthen this separation is open. Ideas include licences that unlock the most AI-relevant features, which the source calls speculative, restricting fast access to memory over networks, and a small tax on general-purpose designs. One source warns that most mechanisms it discusses for preventing malicious use would suit consumer chips poorly.

**What progress would look like.** A published test of one limited consumer chip, showing its loss of AI performance and the effect on games and other ordinary uses.

**Status: Started.** One maker has already removed a fast chip-to-chip link from its leading gaming chips. Aarne, Fist & Withers (2024) discuss further mechanisms, but no published test measures the loss of AI performance or the effect on ordinary uses.

**Bears on:** prevention

**Read first**

- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Also raised or discussed in**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Covering existing and consumer chips that lack built-in controls](chip-supply.md#supply-11): If future consumer graphics chips were made less useful for large-scale AI, fewer of them would need tracking, buy-backs or sales limits.
- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Consumer graphics chips are a hard case when defining which chips rules cover; making them clearly worse for large AI work would make the line easier to draw.

<a id="controls-27"></a>

## controls-27: Getting chips with built-in controls into wide use in time

Controls built into chips take effect only after new chips are designed, made and have replaced much of the existing stock. One source calls hardware development time a central unresolved constraint, and several others say the process takes years. Estimates differ: one gives about four to eight years for a flexHEG (a proposed secure device built in beside the AI chip that enforces rules), while another says chip-level changes typically take five years or more. Some makers may take longer: notes from one source list flexHEG on Huawei chips as unlikely to work within three years. One suggestion is a staged rollout, with export licences that vary by region and by a chip's security features.

**What progress would look like.** A published year-by-year estimate of the share of AI computing covered by controls under several design and rollout schedules.

**Status: Analyzed.** Petrie & Aarne (2025) estimate 3.7 to 7.9 years for chips with built-in controls to displace older ones in frontier development. No year-by-year estimate of coverage exists for different rollout schedules, and no estimate has been checked against a real deployment.

**Bears on:** cost; prevention

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Covering existing and consumer chips that lack built-in controls](chip-supply.md#supply-11): The longer chips with built-in controls take to replace existing stock, the longer an agreement must rely on other measures for chips without them.
- [Catching large training runs from weight snapshots saved by chips](declared-work.md#declared-23): Catching large training runs from fingerprints saved by chips needs chip features that take years to design and spread into wide use.
- [Building working verification systems before an agreement needs them](field-readiness.md#readiness-08): Controls built into chips take years to spread through the existing stock, so they can serve an agreement only if development starts long before it.
- [Building a working flexHEG device for leading AI chips](hardware-limits.md#controls-13): A working device is the first step; whether it helps an agreement also depends on how many years pass before enough chips in use carry it.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): Built-in controls may take years to spread, so a phased agreement must decide what earlier steps rely on until enough chips carry them.
- [Keeping verification valid as AI and hardware change](field-readiness.md#readiness-11): Controls that take years to reach most chips may be out of date when they arrive, so rollout time and lasting usefulness must be judged together.
- [Getting governments and chip makers to develop and adopt controls](hardware-limits.md#controls-18): How soon controlled chips are in wide use depends largely on when governments and chip makers commit to developing and adopting the controls.
