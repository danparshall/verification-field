# Readiness of the verification field

[← All areas](../README.md)

Whether the methods, people, money and organizations for verification will be ready in time. Covers funding, skills, startups, pilots and test sites, research priorities, timelines, field-wide testing by attackers, gaps in the literature, limits of a source's own study, and general forecasts about AI progress.

12 problems:

- [readiness-01](#readiness-01): Bringing enough skilled people into verification work (Analyzed)
- [readiness-02](#readiness-02): Funding verification technology that has no market yet (Analyzed)
- [readiness-03](#readiness-03): Giving researchers shared hardware, data and test sites (Started)
- [readiness-04](#readiness-04): Getting governments, AI companies and rival states working on verification early (Posed)
- [readiness-05](#readiness-05): Agreeing on what is unsolved and who works on it (Started)
- [readiness-06](#readiness-06): Judging which verification mechanisms are feasible and most promising (Analyzed)
- [readiness-07](#readiness-07): Knowing which kinds of AI agreement could be verified and enforced (Analyzed)
- [readiness-08](#readiness-08): Building working verification systems before an agreement needs them (Started)
- [readiness-09](#readiness-09): Piloting verification in working facilities before a treaty depends on it (Posed)
- [readiness-11](#readiness-11): Keeping verification valid as AI and hardware change (Posed)
- [readiness-12](#readiness-12): Whether AI systems can be trusted to carry out verification (Started)
- [readiness-13](#readiness-13): Forecasting the computing trends that governance relies on (Posed)

<a id="readiness-01"></a>

## readiness-01: Bringing enough skilled people into verification work

Verification is a tiny, young field. Sources put it at about 30 to 60 people, mostly at non-profits, and one reports that only four of the seventeen workstreams its data center retrofit needs have any active effort. The work spans hardware security, cryptography, cloud engineering, policy and diplomacy, and most of those skills sit outside the field. People who can lead new projects and senior staff from the security and cloud industries are especially scarce. It is unsettled where to recruit them and how to train them quickly. Suggestions include introductory courses, hackathons, accelerators, conferences, and small groups working on open questions. One source asks how the community could grow tenfold in about six months.

**What progress would look like.** A public yearly count of full-time verification staff shows large growth, including senior hires from the security and cloud industries.

**Status: Analyzed.** Compute Verification FAQs estimates 30 to 50 people in the field in July 2026, and Get Involved in Verification finds four of seventeen workstreams active. These are one-time estimates; no yearly count or measured growth in senior hires exists.

**Bears on:** all about equally

**Read first**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [A chip and firmware testing lab whose findings rival states trust](trusted-chips.md#trusted-06): A trusted chip testing lab needs security-cleared hardware specialists, who are among the skilled people the verification field is short of and slow to train.
- [Building the capacity to search for secret compute](hidden-projects.md#covert-11): Searching for secret computing needs trained analysts inside and outside government, so it depends on the wider effort to bring skilled people into this small field.

<a id="readiness-02"></a>

## readiness-02: Funding verification technology that has no market yet

Verification technology has no existing market and gets little government research money; one source says less than $15M has been spent on it. Because the field is new, funders cannot wait for good projects to arrive. Sources suggest active grant-making, requests for proposals, prizes, new research organizations, government commitments to buy a product once it exists, and research programmes inside AI labs and governments. One asks for a large central project covering research, stockpiling and scale-up, with at least $50-150M before the end of 2026. Different problems need different kinds of money, and prizes are hard to design well. Government money must move quickly without tying the technology up in intelligence services.

**What progress would look like.** A central verification project, or an advance purchase commitment, is announced with its funding secured.

**Status: Analyzed.** AI 2040 Plan A: How You Can Help (Amodo Design, 2026) proposes a central project with $50-150M, alongside grants, prizes and purchase commitments. No secured funding for such a project, or advance purchase commitment, was found.

**Bears on:** all about equally

**Read first**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026

**Also raised or discussed in**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- Strategy · R.D., 2026, community discussion paper
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Getting governments and chip makers to develop and adopt controls](hardware-limits.md#controls-18): Chip makers are unlikely to develop built-in controls without outside money or guaranteed demand, so ways of funding products with no market help decide whether those controls get built.
- [Making and installing monitoring equipment at scale in time](monitoring-equipment.md#equipment-16): Making and stockpiling monitoring equipment before an agreement exists means paying for it before anyone is required to buy it.

<a id="readiness-03"></a>

## readiness-03: Giving researchers shared hardware, data and test sites

Very few people in the field, even experts, have been able to experiment directly on AI hardware, and few have the measuring equipment. Large data centers are not always available for test exercises. Sources ask for open clusters with low-level access to the machines, particularly in neutral countries; dedicated test ranges; demonstrations on national research computers; and a shared dataset of side-channel signals (physical traces given off by running AI workloads). Two organizations have already set up open research clusters that could be built on. Setting up a cluster takes months, so it has to start early. One source cautions that talent and ideas are a bigger bottleneck than hardware.

**What progress would look like.** An open cluster or test range with low-level hardware access hosts outside teams, and they publish results from it.

**Status: Started.** AI 2040 Plan A: How You Can Help (Amodo Design, 2026) points to the Side Channel Cloud and the UK's Scaling Inference Lab as examples of test ranges. Published results from outside teams given low-level hardware access were not found.

**Bears on:** all about equally

**Read first**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Related problems**

- [Telling training, inference and non-AI work apart from observable signals](workload-kind.md#workload-01): Finding out which signals separate training from other work requires tests on varied real hardware, which most researchers cannot do without shared clusters and data.

<a id="readiness-04"></a>

## readiness-04: Getting governments, AI companies and rival states working on verification early

Verification needs governments and companies that have not yet organized around it, and methods that rival states both trust. One source says the diplomatic groundwork is badly neglected. Sources ask governments to build understanding and invest, AI labs to talk to each other and commit publicly, and middle powers and international forums to take part. Work with China is one unsettled part of this. Most people in the field work in American organizations, and one source found essentially no treaty-verification community in mainland China. It is unclear when and how to involve Chinese researchers, or whether China would trust a US supplier. One proposal is a joint experiment modelled on the US-Soviet one on nuclear test yields.

**What progress would look like.** Government-backed teams from at least two rival countries run a joint verification experiment and publish a shared account of it.

**Status: Posed.** AI 2040 Plan A: How You Can Help (Amodo Design, 2026) calls for a joint international experiment modelled on the US-Soviet nuclear one. No experiment between rival governments, or worked-out plan for one, was found.

**Bears on:** all about equally

**Read first**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Reproducing work on hardware different from the operator's](declared-work.md#declared-07): Rival states may not trust one supplier's chips, so reproducing work across chip types affects whether both could accept the same checking method.
- [Building the political groundwork for a future agreement](institutions.md#institutions-05): Political groundwork for an agreement and early government and company work on verification methods depend on each other: each gives the other a reason to go forward.
- [Building checking hardware when rivals distrust each other's chips](monitoring-equipment.md#equipment-13): Checking hardware that rivals both accept probably needs experts from each side involved early, and joint experiments would show which designs each side is willing to trust.
- [Finding terms that rival and essential states would accept](institutions.md#institutions-01): Early joint work between rival states can show which checks each would accept, and the terms they might accept show which methods are worth developing together.
- [Making signed reports from different makers' chips checkable by everyone](trusted-chips.md#trusted-21): US and Chinese chips cannot easily check each other's reports, so a shared method needs early technical work involving both countries.

<a id="readiness-05"></a>

## readiness-05: Agreeing on what is unsolved and who works on it

One source says research on AI verification is held back partly by a lack of shared vision, and that clear goals help with hiring and fundraising. Another says the field has lacked people meeting and agreeing on next steps, which challenges deserve most attention, and who does what. Existing lists have gaps. One workshop ran out of time for several topics, and the authors of a list for technical AI governance say there is no ground truth to test it against. A survey of priorities in AI security relied on small expert groups and could not capture confidential work. Sources ask for a paper listing the open questions, and for discussions about every six months of the most promising path.

**What progress would look like.** Several verification organizations publish a shared, ranked list of open questions, with an owner named for each and a date for revision.

**Status: Started.** Published lists cover parts of the field, including Open Problems in Technical AI Governance and Amodo Design's AI 2040 Plan A: Verification SITREP (2026), which tracks the state of workstreams. No jointly agreed ranking with named owners and a revision date was found.

**Bears on:** all about equally

**Read first**

- Workshop · J.P., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Deciding which claims about AI are most worth verifying first](rules-and-proof.md#treaty-12): A shared research agenda depends on which claims about AI most need checking, because that ranking decides which unsolved technical problems deserve effort first.
- [Judging which verification mechanisms are feasible and most promising](field-readiness.md#readiness-06): The field cannot agree on who should work on what without a sound judgment of which mechanisms are feasible and promising.

<a id="readiness-06"></a>

## readiness-06: Judging which verification mechanisms are feasible and most promising

Many verification mechanisms have been proposed, but it is not settled which could be built, which are most promising for each step, and which would do harm. Policy proposals often cite hardware mechanisms without checking that they are feasible, and one survey says the literature often describes them all at one level, hiding large differences in readiness. Published ratings rest on optimistic assumptions or lack independent review. Surveys say their lists are incomplete, so better options may be missing, and one leaves detailed analysis of specific uses to future work. One paper warns that many proposals need physical changes to chips or nearby equipment, which may prove infeasible. This matters because decision-makers often lack the information to judge governance options.

**What progress would look like.** An independently reviewed comparison rates the main mechanisms for each verification step by assurance, cost, readiness, harms and need for hardware changes.

**Status: Analyzed.** Ansari (2026) rates the feasibility of about twenty hardware governance mechanisms from published literature. The ratings are one author's judgment without independent review, and do not compare every main mechanism for each verification step.

**Bears on:** all about equally

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- Attestation · Y.M., 2026, community discussion paper
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- Strategy · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Agreeing on what is unsolved and who works on it](field-readiness.md#readiness-05): The field cannot agree on who should work on what without a sound judgment of which mechanisms are feasible and promising.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Which AI activities can sensibly be restricted depends on which checking methods can really be built, and the restrictions under discussion show which methods matter most.
- [Designing a complete verification system and showing that it is sound](rules-and-proof.md#treaty-08): A complete verification system must be assembled from methods that work, so honest ratings of each method's feasibility are an input to its design.
- [Deciding which claims about AI are most worth verifying first](rules-and-proof.md#treaty-12): Ranking which claims to verify first depends on which checking methods are feasible, and the ranking shows which methods deserve effort.
- [Finding out which AI chips support confidential computing, and when](trusted-chips.md#trusted-28): Which chips support protected computing, and when, largely decides whether verification methods that depend on it are realistic options.

<a id="readiness-07"></a>

## readiness-07: Knowing which kinds of AI agreement could be verified and enforced

Rules can be written that nobody can check. One source finds agreements to prepare for emergencies or regulate AI largely unverifiable today, though near-term methods might work in less sensitive areas such as civilian AI. Another says verifying a slowdown today would be costly. A third says extremely high assurance of a US-China pause would probably require powering down data centers. One source finds no structured way to judge whether proposed agreements are enforceable or where they might fail, and offers a first method. One source calls governance of military AI underexplored, and another leaves domestic regulation to future work. Domestic regulation might need no new technology, but methods built for large-scale computing may not work at small scale.

**What progress would look like.** A published evaluation matches each type of agreement, including domestic and military ones, to what existing methods could verify and where it would likely fail.

**Status: Analyzed.** Harack et al. (2025) match families of international agreement to their verification needs and available mechanisms, finding rules on AI development largely unverifiable today. Military AI and domestic regulation remain less explored, and the conclusions have not been tested in practice.

**Bears on:** all about equally

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Strategy · R.D., 2026, community discussion paper
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Verifying that known AI clusters are switched off and stay off](declared-work.md#declared-21): High assurance of a pause may require powering down data centers, so whether a pause is verifiable depends on being able to confirm shutdown.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Choosing which AI activities to restrict requires knowing which of those restrictions could be checked and enforced, since a rule nobody can check gives little assurance.
- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): Whether an agreement counts as verifiable depends on how much certainty its parties demand, and what is verifiable limits how much certainty they can ask for.
- [Showing convincingly that a country has no secret AI infrastructure](hidden-projects.md#covert-06): Many agreements can be verified only if a country can show convincingly that it has no secret AI sites, which remains unsolved.
- [Finding terms that rival and essential states would accept](institutions.md#institutions-01): Negotiators need terms that rival states would accept and that can also be checked; knowing either set alone does not show which agreements are possible.
- [Choosing which AI activities an agreement restricts, verifies or exempts](rules-and-proof.md#treaty-13): Parties choosing which activities to restrict need to know which of those restrictions could actually be verified and enforced.

<a id="readiness-08"></a>

## readiness-08: Building working verification systems before an agreement needs them

Most verification mechanisms have not been built or stress-tested, and none of these sources reports a complete system that joins the parts together. Those that high-stakes agreements need most, such as on-chip metering and proof of training, are still in research and may take 6 to 8 years or more. For parts such as network taps, analog sensors and tamper detection, it is unclear how well they work at scale. Supply chains still need to be prepared for wider deployment. Without ready systems, agreements become costlier, narrower or more intrusive. Sources ask for prototypes, an end-to-end demonstration and an early start on slow items. Ways to verify underground nuclear tests came too late to be truly useful for nonproliferation.

**What progress would look like.** A public end-to-end demonstration verifies one real or stand-in AI workload, with a published schedule for taking each component to mass deployment.

**Status: Started.** Amodo Design (2026) built a first-stage prototype that checks AI inference by recomputation on one eight-GPU server. It is not a complete system: network taps, tamper protection, training and a schedule for mass deployment are not covered.

**Bears on:** cost

**Read first**

- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [All Hands on Deck to Build the Datacenter Lie Detector](https://nacicankaya.substack.com/p/all-hands-on-deck-to-build-the-datacenter) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- Strategy · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Resuming training under joint monitoring after an AI slowdown](declared-work.md#declared-22): Training can resume quickly after a slowdown only if the monitoring systems were built and tested before the agreement needed them.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): The order in which an agreement can be phased in depends on which checking systems are ready, and the planned phases show which systems must be finished first.
- [Designing a complete verification system and showing that it is sound](rules-and-proof.md#treaty-08): Building an end-to-end verification system needs an overall design with a stated goal, and building one tests whether that design is sound.
- [Making and installing monitoring equipment at scale in time](monitoring-equipment.md#equipment-16): A working prototype is not enough if the equipment cannot be made and installed at many sites by the time an agreement needs it.
- [Getting chips with built-in controls into wide use in time](hardware-limits.md#controls-27): Controls built into chips take years to spread through the existing stock, so they can serve an agreement only if development starts long before it.

<a id="readiness-09"></a>

## readiness-09: Piloting verification in working facilities before a treaty depends on it

Methods need to be tried in real facilities before an agreement relies on them. Pilots would expose integration and performance problems, build the skills to run the systems, and give parties a shared technical baseline before their positions harden. One source knew of no frontier AI company or government actively working to pilot compute verification. Suggested routes are voluntary company commitments, companies auditing their own compute use, trials on AI systems that governments buy, work with AI safety institutes, and startups selling products people want today. Arms control offers a precedent: the Joint Verification Experiment tested seismic monitoring before large-scale use.

**What progress would look like.** A frontier AI company or government publishes results from a pilot in an operating data center, including problems, costs and failures.

**Status: Posed.** A community discussion paper reports no frontier AI company or government actively working to pilot compute verification, and several documents call for pilots. No results from a pilot in an operating data center were found.

**Bears on:** all about equally

**Read first**

- Strategy · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): Pilots in working facilities can serve as small, low-risk first steps toward a full regime and give parties the experience they need to accept later ones.
- [Inference recomputation that keeps up with frontier models in production](declared-work.md#declared-01): Rechecking samples of AI services has early versions but has not been shown at commercial scale, which only trials in working facilities can settle.
- [Finding verification methods suited to domestic AI regulation](rules-and-proof.md#treaty-11): Domestic rules and voluntary company checks offer a cooperative setting for trying out methods, and such trials show which methods suit national regulation.
- [Confirming that declared chips stay at their declared sites](chip-supply.md#supply-06): Companies could start practicing chip inspections at their own data centers now, showing how often visits are practical before an agreement relies on them.
- [Building the political groundwork for a future agreement](institutions.md#institutions-05): Trial runs of checking methods give rival states shared experience before talks begin, while political contacts are needed to get joint trials started.
- [Filling gaps in the evidence about past arms-control monitoring](institutions.md#institutions-29): Past joint trials of nuclear monitoring are a model for trying out AI checks, and a fuller history would show what made such trials succeed.
- [Making and installing monitoring equipment at scale in time](monitoring-equipment.md#equipment-16): Early pilots in working facilities would show how long installation takes and what goes wrong before monitoring equipment has to be rolled out widely.
- [Making confidential AI workloads practical to run in production](trusted-chips.md#trusted-22): Pilots in real facilities would expose the practical barriers to protected AI computing, and tools that remove those barriers would make such pilots easier to run.

<a id="readiness-11"></a>

## readiness-11: Keeping verification valid as AI and hardware change

One report says many of its mechanisms are designed for today's technology and threats. Chip design changes made for performance or security could invalidate whole verification designs, and one survey says it does not systematically cover brain-inspired, quantum or optical computing. The shift toward reasoning models and heavier computing when models run may change what needs governing. If AI speeds up science, technology could change too fast for a verification regime to keep up, and many mechanisms depend on hardware that is slow to replace. One source thinks it is likely futile to design now for a world with superintelligent AI. The open question is which mechanisms would survive which changes, and how the rest could be updated in time.

**What progress would look like.** A published analysis states, for each main mechanism, which AI or hardware developments would break it and how it could be updated.

**Status: Posed.** Research Priorities for AI Compute Verification warns that chip design changes could invalidate verification designs and asks for someone to monitor them. No analysis was found stating which developments would break each main mechanism and how it could be updated.

**Bears on:** tooling

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [How Should We 'Inspect' Artificial Intelligence?](https://www.uu.se/en/centre/alva-myrdal/collaboration-and-outreach/blog---amc-insights/archive/2026-06-16-how-should-we-inspect-artificial-intelligence) · Leklem, Maheshwari, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Evaluate the options for voting on and amending an agreement's rules](institutions.md#institutions-12): Checking methods can keep pace with changing technology only if the agreement's rules can be amended quickly, without making them easy to weaken.
- [Keeping compute thresholds valid as AI methods improve](rules-and-proof.md#treaty-01): Advances in AI methods can make both the agreed computing threshold and the checks built around it obsolete, so the two must be revised together.
- [Getting rule updates onto deployed chips safely and on time](hardware-limits.md#controls-25): Checks built into chips can adapt to new technology only if updates reach chips already in use safely and on time.
- [Getting chips with built-in controls into wide use in time](hardware-limits.md#controls-27): Controls that take years to reach most chips may be out of date when they arrive, so rollout time and lasting usefulness must be judged together.

<a id="readiness-12"></a>

## readiness-12: Whether AI systems can be trusted to carry out verification

AI systems might do verification work themselves, for example as auditors. One source calls this under-explored and possibly especially effective. It matters because it could widen what parties are able to check. Whether it is viable depends on developments that have not yet happened: the systems would have to be competent, trustworthy and robust against adversaries trying to fool them. It is unclear when AI agents will be capable and reliable enough to act as auditors, and deploying them raises logistical and cybersecurity problems. The sources here do not say how such trust would be established or tested.

**What progress would look like.** A published test measures an AI verifier's competence and its resistance to adversaries on a defined verification task.

**Status: Started.** Rowstron (2026) built an AI auditor and measured its judgments on 21 real codebases, finding it reliable on objective questions and less stable on subjective ones. Resistance to adversaries was not tested, and the task was not compute verification.

**Bears on:** tooling

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Checks that reveal only whether the rules were kept](secrets.md#secrecy-01): An AI inspector could see secret evidence and report only whether the rules were kept, but only if people can trust a verdict they cannot check.
- [Reviewing code and models with inspectors that cannot be fooled](models-and-use.md#models-12): Using AI systems as inspectors is viable only if the code and models they review cannot trick or subvert them.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): AI reviewers could examine a model without people carrying away its secrets, provided both sides can confirm the reviewer is competent and has no hidden functions.
- [Assessing how easily AI systems can be attacked or manipulated](models-and-use.md#models-16): AI systems can serve as auditors only if tests show that a party under review cannot easily manipulate them.

<a id="readiness-13"></a>

## readiness-13: Forecasting the computing trends that governance relies on

Limits on AI that work through computing rest on trends that may not last. One source says training AI to a given level takes less, cheaper and more spread-out computing each year, which makes the data centers involved harder to identify and AI harder to govern. It is unclear whether this will continue, how far computing can grow before money or electricity runs short, and how much AI research depends on it. Studies disagree on that last point. If progress came to depend less on computing, plans built on controlling it would have a weaker case. One source asks how trends in current systems can be extrapolated, and suggests testing how accurate such predictions are.

**What progress would look like.** Published forecasts of computing growth and efficiency, with stated uncertainty, are later scored against what happened.

**Status: Posed.** Open Problems in Technical AI Governance asks for predictions from past trends to be checked. Sources cite trend rates, but no forecast of computing growth or efficiency with stated uncertainty has been scored against what happened.

**Bears on:** all about equally

**Read first**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Knowing which AI risks compute limits can control, and how long](rules-and-proof.md#treaty-03): How long limits on computing can control the most dangerous AI depends on forecasts of how much computing such AI will need.
- [Keeping compute thresholds valid as AI methods improve](rules-and-proof.md#treaty-01): Setting and updating a computing threshold requires forecasts of how quickly better methods reduce the computing needed for a given ability.
- [Holding AI progress to an agreed speed limit or pause](rules-and-proof.md#treaty-17): A speed limit on AI needs a way to predict and measure progress, including how much computing and automated research would speed it up.
- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): States' fear of being overtaken depends on how fast they expect AI to advance, so better forecasts affect whether an agreement stays stable.
