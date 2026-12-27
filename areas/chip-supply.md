# Chip production, ownership and location

[← All areas](../README.md)

Whether we know how many AI chips exist, who makes, sells and owns them, and where they are, from the factory to resale and disposal. Covers fab monitoring, chip tracking, registries, export and transfer controls, smuggling, location checks, gathering chips into monitored sites, and which existing chips can be brought under a regime or recalled for upgrading.

8 problems:

- [supply-01](#supply-01): Finding and counting the AI chips that already exist (Analyzed)
- [supply-02](#supply-02): Verifying how many AI chips factories make (Analyzed)
- [supply-03](#supply-03): Forecasting how long advanced chip production stays concentrated (Posed)
- [supply-06](#supply-06): Confirming that declared chips stay at their declared sites (Started)
- [supply-07](#supply-07): Detecting and tracing smuggled AI chips (Analyzed)
- [supply-09](#supply-09): Finding narrower alternatives to broad chip export bans (Analyzed)
- [supply-10](#supply-10): Gathering scattered chips into a few monitored sites (Analyzed)
- [supply-11](#supply-11): Covering existing and consumer chips that lack built-in controls (Analyzed)

<a id="supply-01"></a>

## supply-01: Finding and counting the AI chips that already exist

Checks on how chips are used only cover the chips that inspectors know about. Chips made before an agreement are already spread around the world, so a secret project would most likely draw on them. Nobody has a full count of them, their owners and their locations. One source puts the chips whose owner is unknown at somewhere between several hundred thousand and several million, and expects about a million to stay untraced. Chips not yet installed, custom chips that are only rented out, and illegally obtained chips are especially hard to see. Suggested tools include declarations, audits of large owners' sales records, intelligence work, whistleblowers, and amnesty for people who hand in missing chips. How complete a count these could give is known only from estimates.

**What progress would look like.** A published estimate of the world's AI chips, with error ranges and the share traced to a known owner and site.

**Status: Analyzed.** Koopmanschap & Barten (2026) estimate from published production and ownership figures that roughly a million chips are untraced. No census or audit has been run, and there is no worldwide count with error ranges and the share traced to a known site.

**Bears on:** completeness (covert)

**Read first**

- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Deciding how much computing can safely stay small, hidden or unmonitored](rules-and-proof.md#treaty-05): How complete a count of existing chips can be decides how much stays unknown, and the agreed tolerance for unknown computing decides how complete the count must be.
- [Showing convincingly that a country has no secret AI infrastructure](hidden-projects.md#covert-06): A country can hardly show it has no secret data centers while many existing chips are uncounted, so a credible chip count is a key part of the evidence.
- [Building the capacity to search for secret compute](hidden-projects.md#covert-11): Searching now for existing chips and their owners needs dedicated analysts, and their early findings would give later searches for secret sites a starting point.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [A Hurdle Approach to Modeling Audit Samples with Partial Misstatements](https://doi.org/10.31234/osf.io/b8tu2_v2) · Koen Derks, jacques de swart, ruud wetzels, 2025
- [Risk-limiting Financial Audits via Weighted Sampling without Replacement](https://arxiv.org/abs/2305.06884) · Shubhanshu Shekhar, Ziyu Xu, Zachary C. Lipton, Pierre J. Liang, Aaditya Ramdas, 2023

<a id="supply-02"></a>

## supply-02: Verifying how many AI chips factories make

Secret chip production would make any count based only on known chips misleading. Suggested checks draw on supplier records, staff interviews, manufacturing equipment, materials and waste. Several sources think monitoring is feasible because few companies can do the key steps, and one expects a chip-tracking regime to be sufficient today. But the methods are not settled. A draft treaty leaves the exact production steps and monitoring methods to be specified later. Another source finds it unclear whether raw materials are worth tracking. One says factory inspections are costly, invasive and a risk to trade secrets, and may miss violations without specialist expertise. A state might conceivably coordinate false supplier records. Costs could be much higher if checks interrupt the factory.

**What progress would look like.** A trial at one working factory that estimates chip output within a stated error and reports the production time lost.

**Status: Analyzed.** Halstead & Larsen (2026) work out how to cross-check chip output against suppliers' purchases, inventories and production at each layer. No factory's output has been estimated in a trial, and the error and lost production time are unknown.

**Bears on:** correctness; completeness (covert)

**Read first**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Setting limits on the growth of chips and robots](rules-and-proof.md#treaty-18): A cap on the growth of chip numbers can be enforced only if factory output can be verified, and the cap decides how exact that check must be.
- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Inspectors can count factory output only once the rules say which chips and factories are covered, and a definition is useful only if it can be checked during production.
- [Producing chips under mutual oversight without exposing trade secrets](trusted-chips.md#trusted-04): Counting chips at the factory and overseeing how they are made both need inspectors inside plants, and both face the same objection about trade secrets.
- [Creating and recording chip keys that distrusting parties can rely on](trusted-chips.md#trusted-14): Monitors placed in factories to count chips could also record each chip's key, giving every party its own list to compare.

<a id="supply-03"></a>

## supply-03: Forecasting how long advanced chip production stays concentrated

Chip registries, supply chain monitoring and export controls are feasible, one source says, because few companies make advanced chips. That may not last. Assessments of China vary: one calls its chip manufacturing generations behind in key segments, while another reports domestic chips approaching parity with recent Western designs. It is unclear when Chinese manufacturers might compete with TSMC, the dominant maker. Some market share figures are ambiguous about which capacity they count. Some argue high-end chips could be made without extreme ultraviolet lithography machines, which TSMC relies on, but much less efficiently. Export controls could encourage a separate supply chain, though building one would be hard. Governance plans that ignore this possible change rest on a foundation they cannot control.

**What progress would look like.** A published forecast of advanced chip capacity by country, with stated indicators that are later checked.

**Status: Posed.** Ansari (2026) notes that assessments of China's chipmaking range from generations behind to near parity, and that governance must plan for change. No forecast of advanced capacity by country, with indicators that can be checked later, is reported.

**Bears on:** completeness (covert)

**Read first**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verifiable Semiconductor Manufacturing](https://aigi.ox.ac.uk/publications/verifiable-semiconductor-manufacturing/) · Ilhan, Withers, Gietz, Harack, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Predicting whether chip export controls work and how other countries respond](institutions.md#institutions-22): Export controls may protect or erode the concentration of chipmaking, so forecasts of concentration and judgments about whether the controls backfire depend on each other.
- [Judging whether to trade access to chips for oversight](institutions.md#institutions-28): Offering chips in return for oversight works only while a few allied countries lead in chipmaking, so forecasts of that lead show how long the offer has value.

<a id="supply-06"></a>

## supply-06: Confirming that declared chips stay at their declared sites

Inspectors can visit a data center and match its chips to a list, but there are millions of AI chips and visits are laborious. Between visits, chips could be moved or resold. One source calls inspections usable today but not continuous. Another says limited checks are feasible, but frequent full checks are not. If visits prove too rare, one source suggests cameras and perimeter controls. A cheater might borrow chips to pass an audit, or claim that the requested chips had just been shipped. Suggested remedies include short notice, recording serial numbers at every visit, and minimum holding periods. One source wants technical ways to show that many chips share one data center. Companies could begin practicing inspections now.

**What progress would look like.** A trial in a working data center that reports inspector effort and the chance of detecting a stated number of missing chips.

**Status: Started.** Tee & Happel (2026) told apart 24 rented GPUs of one model by software fingerprint, a step toward noticing moved or swapped chips. Stability over time and resistance to cheating are untested, and no data-center inspection trial reports effort or detection rates.

**Bears on:** correctness

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Short-notice visits to count chips work only if states grant the right to make them and use it, and practical counting methods show what rights are needed.
- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): Counting chips on site can reveal military or commercial secrets, so ways to limit what inspectors learn decide which sites can be checked and how often.
- [Piloting verification in working facilities before a treaty depends on it](field-readiness.md#readiness-09): Companies could start practicing chip inspections at their own data centers now, showing how often visits are practical before an agreement relies on them.

<a id="supply-07"></a>

## supply-07: Detecting and tracing smuggled AI chips

One source says a deal is stable only if neither side can have built a large hidden stock of chips, and sees smuggled chips as a likely source. The number smuggled is uncertain: one source says 100,000 to 1 million advanced chips have likely reached China. The share whose final buyer cannot be identified is an intuitive guess in another source. False identities or cash sales could leave tracing unable to show where chips went, unless intelligence fills the gap. Chips are not radioactive, so they are harder to detect at borders than nuclear material. Once lost or stolen, they are likely hard to tell from other computers remotely. Sources call for dedicated black-market tracking and coordination between agencies.

**What progress would look like.** A test on a known set of smuggled chips, reporting the share traced to a final buyer and the false alarm rate.

**Status: Analyzed.** Halstead & Larsen (2026) analyze how sales tracing could follow smuggled chips and where false identities or cash sales would break it. The untraceable share is a guess, and no method has been tested on known smuggled chips.

**Bears on:** completeness (covert)

**Read first**

- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Get Involved in Verification](https://ai-2040.com/supplements/verification-plan/get-involved) · AI 2040, 2026
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024

**Related problems**

- [Designing chip operating licences that owners cannot cheat or evade](hardware-limits.md#controls-09): Chips that need a renewable licence to run would be worth less to smugglers, so good licensing could reduce how much depends on catching smuggled chips.
- [Tracing secret data centers through suppliers, purchases and financial records](hidden-projects.md#covert-03): Following purchases and payments can show both where smuggled chips went and which secret data center they were bought for.
- [Judging whether to trade access to chips for oversight](institutions.md#institutions-28): Access to chips is a weak reward for accepting oversight if countries can get them through smuggling, so detecting smuggled chips supports the bargain.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Dodging Trade Sanctions? Evidence from Military Goods](https://doi.org/10.2139/ssrn.5193145) · Lisa Scheckenhofer, Feodora Teti, Joschka Wanner, 2025

<a id="supply-09"></a>

## supply-09: Finding narrower alternatives to broad chip export bans

Export controls aim to keep advanced chips from certain states or buyers. Broad bans block legitimate uses, raise political tension, cost exporters revenue, and may push others to build their own chip industry. A middle path would be to export chips under conditions agreed in advance. Whether such conditions can be enforced after delivery is an open question. One source, writing about agreements to share chips between states, says the receiving state would have to control later use in a way others can check, to prevent resale or unapproved transfers. One source calls for research into more refined alternatives; another notes disagreement over whether technical solutions would work or could be circumvented.

**What progress would look like.** A published comparison of a broad ban with at least two narrower designs, including conditional export, covering evasion, cost and legitimate use.

**Status: Analyzed.** Kulp et al. (2024) set out drawbacks of broad chip bans and design on-chip licensing that could attach conditions to exports. Nothing has been built, and no side-by-side comparison covers evasion, cost and legitimate use.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Predicting whether chip export controls work and how other countries respond](institutions.md#institutions-22): Evidence on whether broad export controls help or backfire shows how much is gained by replacing them with narrower conditions.
- [Building chip-group limits that owners cannot undo or bypass](hardware-limits.md#controls-08): Chips that can only be linked in small groups could be exported without enabling the largest training runs, which would be one narrower alternative to a ban.
- [Judging whether to trade access to chips for oversight](institutions.md#institutions-28): Selling chips to countries that accept oversight is one form of conditional export, so it needs both a workable bargain and conditions that can be enforced after delivery.
- [Showing that shared AI knowledge and resources arrive and stay protected](institutions.md#institutions-03): Sharing chips or computing with another state needs conditions on later use that can still be enforced and checked after delivery.

<a id="supply-10"></a>

## supply-10: Gathering scattered chips into a few monitored sites

Monitoring is easier if powerful chips sit in a small number of known, secured data centers. Sources propose moving chips there in stages while owners keep ownership and permitted use, helped by payments, cheap power or cloud hosting. Large data centers are easy to find, but sites with 1,000 chips may be harder, and those below 100 quite difficult. New capacity may have to be built, and a staged move gives states more chances to hide chips. One source sets out a staged plan that starts with the largest sites, but says finding the smaller ones is likely to be challenging. Another notes that gathering chips early may not be politically feasible.

**What progress would look like.** A pilot that moves several small clusters into a monitored site and reports cost, time and chips missed.

**Status: Analyzed.** Scher et al. (2025) set out a staged plan in a draft treaty for moving chips into monitored sites, starting with the largest clusters. No pilot has measured cost, time or chips missed, and finding small clusters remains hard.

**Bears on:** completeness (covert)

**Read first**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Deciding how much computing can safely stay small, hidden or unmonitored](rules-and-proof.md#treaty-05): The size below which sites may stay unmonitored decides how many scattered chips must be moved, and the difficulty of moving them affects where that line can be set.
- [Phasing in a verification regime so all sides accept each step](institutions.md#institutions-26): Moving chips into monitored sites happens in stages, and each stage must be small and reassuring enough that no side fears losing ground.
- [Deciding how to share AI's benefits widely without spreading its dangers](institutions.md#institutions-27): Gathering chips into a few monitored sites makes checking easier but may leave poorer countries without computing, so access for them has to be planned alongside it.

<a id="supply-11"></a>

## supply-11: Covering existing and consumer chips that lack built-in controls

Some plans rely on new chips with built-in control features. But hundreds of thousands of AI chips have been sold, many without such features, and consumer graphics cards lack them while growing more powerful. Either could be gathered into a cluster outside the rules. Sources hope some AI chips could be recalled and refitted, but many may be impossible to find or refit, and recalling consumer cards would likely be impractical. Other options are sales tracking and limits, voluntary buy-backs, a tradable cap on new consumer chips, and checks outside the chip. It is not well known how useful consumer devices are for advanced AI work. Which measures would be enough, and what they would cost ordinary owners, is unsettled.

**What progress would look like.** A published estimate, by chip and owner type, of usefulness for advanced AI and the share that could realistically be recalled or covered.

**Status: Analyzed.** Aarne, Fist & Withers (2024) analyze which controls existing chips could take through firmware alone, and how long uptake might take. No one has estimated the share of chips, by type and owner, that could realistically be recalled or covered.

**Bears on:** completeness (covert)

**Read first**

- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Hardware-Enabled Governance Mechanisms](https://www.rand.org/pubs/working_papers/WRA3056-1.html) · Kulp et al., 2024
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Deciding which chips need built-in controls](hardware-limits.md#controls-17): Choosing which chips need built-in controls depends on whether chips without them can be covered some other way, and that choice decides which chips are left over.
- [Defining which chips, factories and data centers the rules cover](rules-and-proof.md#treaty-04): Whether consumer and older chips fall under the rules is a question of definition, and the available ways to cover them show which definitions are workable.
- [Getting chips with built-in controls into wide use in time](hardware-limits.md#controls-27): The longer chips with built-in controls take to replace existing stock, the longer an agreement must rely on other measures for chips without them.
- [Making consumer graphics chips less useful for large-scale AI](hardware-limits.md#controls-26): If future consumer graphics chips were made less useful for large-scale AI, fewer of them would need tracking, buy-backs or sales limits.
- [Finding out which AI chips support confidential computing, and when](trusted-chips.md#trusted-28): Chips without protected computing cannot give trustworthy signed reports, so knowing which ones lack it shows how many existing chips need another kind of check.
