# Hidden sites and secret projects

[← All areas](../README.md)

Whether there are undeclared data centers, chip plants, AI projects or banned research. Covers satellite, heat and power-grid signs of a site, intelligence gathering, financial records, whistleblowers, interviews, monitoring of staff and researchers, past cases of secret weapons programs being found or missed, and forecasts of how large or fast a secret project could be.

8 problems:

- [covert-03](#covert-03): Tracing secret data centers through suppliers, purchases and financial records (Analyzed)
- [covert-06](#covert-06): Showing convincingly that a country has no secret AI infrastructure (Analyzed)
- [covert-10](#covert-10): How well past arms control found secret weapons programs (Analyzed)
- [covert-11](#covert-11): Building the capacity to search for secret compute (Started)
- [covert-14](#covert-14): Monitoring key AI staff without exposing secrets (Analyzed)
- [covert-15](#covert-15): Detecting banned AI research (Analyzed)
- [covert-16](#covert-16): How well penalties and incentives would keep people out of banned research (Analyzed)
- [covert-17](#covert-17): Checking limits on hardware research (Posed)

<a id="covert-03"></a>

## covert-03: Tracing secret data centers through suppliers, purchases and financial records

A secret data center still needs chips, cooling and other equipment, and someone must pay for them. Records held by suppliers, sellers and banks might reveal a site that cannot be seen directly. How to use supplier information for this is an open question, though one source expects it to need little research and to serve only as a supplement. Tracing can link most chips to their owners, but may not show where the facility is. Audits can check whether cash flows add up, but documents can be forged. Many purchases also have ordinary uses, and banking secrecy laws limit what can be seen.

**What progress would look like.** A worked case study showing which supplier and financial records would have revealed a known data center, and how early.

**Status: Analyzed.** Koopmanschap & Barten (2026) analyse how far supply information can trace chips to owners, and note that it may not locate a facility. No case study tests supplier or financial records against a known data center.

**Bears on:** completeness (covert)

**Read first**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Detecting and tracing smuggled AI chips](chip-supply.md#supply-07): Following purchases and payments can show both where smuggled chips went and which secret data center they were bought for.
- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Tracing secret sites needs records held by private firms and banks, so it depends on whether national law lets authorities demand and share those records.

<a id="covert-06"></a>

## covert-06: Showing convincingly that a country has no secret AI infrastructure

Checks on declared data centers say nothing about sites nobody has declared. A country could comply at every known site and do banned work elsewhere. Proving that something does not exist is much harder than proving that it does. The evidence is often suggestive only: missing chips could mean smugglers or a state project, and classified intelligence is hard to share. Sources suggest combining supply-chain tracking, power data, satellite images, inspections, intelligence and whistleblowers. They disagree on how much this could achieve. Open questions are which mix of methods would be convincing, what an honest country could do to show it is hiding nothing, and whether it should start now, before any agreement exists.

**What progress would look like.** A published procedure a country could follow now, with an estimate of how much hidden compute it would still leave possible.

**Status: Analyzed.** Dean (2026), Verification Plan, proposes mutual declarations, a supply-chain audit with inspectors counting chips, and comparison with intelligence. Nothing has been piloted, and the plan does not say how confident others could be in the result.

**Bears on:** completeness (covert)

**Read first**

- Workshop · J.P., 2026, community discussion paper
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [How Should We 'Inspect' Artificial Intelligence?](https://www.uu.se/en/centre/alva-myrdal/collaboration-and-outreach/blog---amc-insights/archive/2026-06-16-how-should-we-inspect-artificial-intelligence) · Leklem, Maheshwari, 2026
- [How to Catch a GPU](https://arxiv.org/abs/2607.22619) · Koopmanschap, Barten, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Showing that a cluster ran nothing beyond its declared work](declared-work.md#declared-18): Showing that known clusters did nothing extra and showing that no secret sites exist are both needed, since banned work can move to whichever is weaker.
- [Knowing which kinds of AI agreement could be verified and enforced](field-readiness.md#readiness-07): Many agreements can be verified only if a country can show convincingly that it has no secret AI sites, which remains unsolved.
- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): The absence of secret sites can never be fully proved, so the parties must decide how much certainty is enough and which mix of evidence would provide it.
- [Finding and counting the AI chips that already exist](chip-supply.md#supply-01): A country can hardly show it has no secret data centers while many existing chips are uncounted, so a credible chip count is a key part of the evidence.
- [Inspection rights that states will accept and actually use](institutions.md#institutions-09): Searching for undeclared sites requires access beyond the declared ones, so the inspection rights states accept limit how convincingly a country can show it hides nothing.
- [Resolving a suspected violation when the evidence is ambiguous](institutions.md#institutions-16): Evidence about hidden sites is often only suggestive, so parties need an agreed way to follow up doubts and to let an honest country clear itself.
- [Building the political groundwork for a future agreement](institutions.md#institutions-05): Showing that a country hides no AI sites may require openness before any agreement exists, which is a political step that countries must be persuaded to take early.
- [Designing a complete verification system and showing that it is sound](rules-and-proof.md#treaty-08): A complete system must cover undeclared sites as well as declared ones, so it needs a convincing mix of evidence that nothing is hidden.

<a id="covert-10"></a>

## covert-10: How well past arms control found secret weapons programs

Nuclear and missile agreements offer past cases of secret weapons work being found or missed, but the record is hard to read. Older nuclear safeguards repeatedly missed secret facilities. The newer rules, called Additional Protocols, are nearly untested against secret weapons programs. They detected some undeclared activity in Iran, but the details and the delay are unclear, and so is who first exposed Iran's undeclared sites. The international inspectorate seems to depend on tips from national agencies. The record is also biased: well-kept secrets stay unknown, states spread misinformation, and agencies publish little about their methods. AI verification needs to know how much confidence this history supports.

**What progress would look like.** A published case-by-case dataset of how, when and by whom secret programs were found, allowing for undiscovered cases.

**Status: Analyzed.** The report Nuclear Arms Control Verification and Lessons for AI Treaties reviews past cases, including Iran, Iraq, Libya and Syria. It leaves key details and delays unresolved, and there is no systematic dataset that allows for undiscovered programs.

**Bears on:** completeness (covert)

**Read first**

- [Nuclear Arms Control Verification and Lessons for AI Treaties](https://arxiv.org/abs/2304.04123) · Baker, 2023

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Judging how well nuclear and other regimes fit AI](institutions.md#institutions-10): How well nuclear inspectors found secret programs is key evidence on whether nuclear-style inspection is a good model for AI, or a warning about its limits.
- [Filling gaps in the evidence about past arms-control monitoring](institutions.md#institutions-29): Judging how often past inspections missed secret weapons work depends on filling gaps in the historical record, which is incomplete and biased toward cases that were exposed.
- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): The past record of finding and missing secret weapons programs shows how much uncertainty states have lived with, which can guide how much certainty an AI agreement should require.

<a id="covert-11"></a>

## covert-11: Building the capacity to search for secret compute

When other checks fail, someone must still be looking for hidden data centers and chip plants. Sources say the field needs to become much better at intelligence analysis, both inside and outside state agencies. They propose persuading intelligence agencies to start searching now, and building think-tank teams that work from public information. Outsiders face limits: agencies resist being told what to do and have far more resources. Even so, one source notes that a future international AI inspectorate would have to rely on outside groups, because it would have no national intelligence service of its own.

**What progress would look like.** A funded team outside government regularly publishes a list of suspected undeclared AI data centers with its evidence.

**Status: Started.** Epoch AI, working outside government, publishes a catalog of frontier AI data centers covering about 15% of frontier AI chips. It targets large facilities; no team is shown regularly publishing suspected undeclared sites with evidence.

**Bears on:** completeness (covert)

**Read first**

- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- Workshop · J.P., 2026, community discussion paper
- Projects · Y.M., 2026, community discussion paper

**Also raised or discussed in**

- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Related problems**

- [Bringing enough skilled people into verification work](field-readiness.md#readiness-01): Searching for secret computing needs trained analysts inside and outside government, so it depends on the wider effort to bring skilled people into this small field.
- [Finding and counting the AI chips that already exist](chip-supply.md#supply-01): Searching now for existing chips and their owners needs dedicated analysts, and their early findings would give later searches for secret sites a starting point.

<a id="covert-14"></a>

## covert-14: Monitoring key AI staff without exposing secrets

A covert project needs skilled people, so an agreement might require key researchers to declare themselves and be monitored. It is hard to prove that the information given is complete, even with continuous monitoring by AI. Detailed facts about staff also create security, privacy and sovereignty problems for the party giving them. One source doubts that continuous monitoring of staff could balance openness and security, and asks whether effort is better spent monitoring digital systems.

**What progress would look like.** A trial in which a monitor catches staged violations by staff while a red team fails to extract protected information.

**Status: Analyzed.** Harack et al. (2025), Verification for International AI Governance, analyse personnel monitoring and its conflict with security and privacy. They doubt it can carry an agreement alone; no trial has measured violations caught or information leaked.

**Bears on:** completeness (covert); tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026

**Related problems**

- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Continuous monitoring of researchers could help reveal secret projects but could also become a tool of surveillance or repression, so it needs firm limits on who uses it and how.
- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): Lists and movements of key staff can reveal military or secret work, so monitoring people faces the same need to show compliance without exposing national secrets.

<a id="covert-15"></a>

## covert-15: Detecting banned AI research

An agreement might ban some advanced AI research, and parties may worry that others will hide it. One source is uncertain how easily a ban could be verified. AI research needs relatively few chips, so leaves little physical trace. Large efforts would probably be noticed, but a few researchers with common hardware might not. Watching public research might catch only people who do not hide. Reviewing training runs works only on monitored chips. An unexplained gain in a model's abilities justifies investigation but is not proof. AI systems may do much future research and are harder to detect than people.

**What progress would look like.** A pilot in which outside inspectors oversee a research team and report how many planted violations they catch.

**Status: Analyzed.** The paper Verifying Restrictions on Frontier AI Research compares ways to detect banned research, including monitoring staff devices, reviewing training runs and watching publications. None has been piloted, and no detection rate is given.

**Bears on:** completeness (covert)

**Read first**

- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Related problems**

- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Choosing which AI research to restrict should depend on which bans could actually be checked, and the choice made decides what inspectors would have to detect.
- [Protecting algorithmic secrets and restricted know-how](secrets.md#secrecy-10): Banned research may produce only small pieces of knowledge that spread easily and leave little trace, so where detecting the work fails, containing its results matters more.
- [Checking that a known cluster runs no work a rule bans](workload-kind.md#workload-03): Some banned research would run on known, monitored computers, so checking those for forbidden work covers part of a ban and leaves small hidden efforts to other methods.

<a id="covert-16"></a>

## covert-16: How well penalties and incentives would keep people out of banned research

If an agreement bans some AI research, fewer people willing to do it would mean fewer secret projects to find. Criminal penalties and social stigma should discourage many researchers and investors. One source guesses that effort on frontier AI research would fall to about 1–10% of its earlier level, but calls this figure speculative and says it depends on whether enforcement is credible. Penalties may not be the only tool. Experts could lose their jobs because of the agreement, and a center set up in 1994 to keep Soviet nuclear researchers in peaceful work shows that incentives could help too. World leaders could also declare secret work a serious offense, though this is not verification in the usual sense.

**What progress would look like.** A published estimate, with its evidence, of how far penalties and job incentives would each reduce banned research.

**Status: Analyzed.** The paper Verifying Restrictions on Frontier AI Research estimates that criminal penalties would cut effort to about 1–10% of its earlier level, and calls this speculative. The separate effect of job incentives has not been estimated.

**Bears on:** all about equally

**Read first**

- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025

**Related problems**

- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Penalties for banned AI research deter people only if national laws create them and give authorities power to enforce them, so gaps in those laws weaken the deterrent.
- [Verifying that other states enforce the agreement at home](institutions.md#institutions-24): Each state would punish banned research under its own laws, so others need a way to confirm that this enforcement is real before relying on it to deter secret work.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): A ban on some AI research is worth more if penalties and incentives keep most people out of it, so their likely effect should inform which research to restrict.

<a id="covert-17"></a>

## covert-17: Checking limits on hardware research

An agreement might limit hardware research as well as AI software, because a breakthrough could, for example, make AI chips far easier to manufacture. One source is very uncertain how to verify such limits: it might be harder than for software, but could plausibly be easier. For software, inspectors could repeat a random sample of the work. That suits hardware research less well, because two chemistry labs, say, are less alike than two AI chips, so a cheater could blame honest variation. Another idea is to watch experiments directly with a trusted monitor, but one may be hard to build. People could instead inspect random samples of recordings.

**What progress would look like.** A trial in one type of laboratory reports how many planted violations are caught by inspecting random samples of recordings.

**Status: Posed.** Dean (2026), Verification Plan, raises the problem and suggests that people inspect random samples of laboratory recordings. There is no worked-out inspection design, and no trial in any type of laboratory.

**Bears on:** correctness; compliance

**Read first**

- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
