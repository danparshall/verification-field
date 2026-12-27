# Models, training data and use

[← All areas](../README.md)

Whether claims about a model and its use are true: what data and methods it was trained with, what it can do, whether it is safe, which model is deployed, and how it is used. Covers dataset content and licences, evaluations and models that hide abilities, safety cases, audit trails, open weights, agents, misuse, incidents, recall or shutdown of a model, alignment, and effects on society and the environment.

28 problems:

- [models-01](#models-01): Making tests of AI models measure what they are meant to measure (Posed)
- [models-02](#models-02): Finding abilities that a developer or model deliberately hides (Analyzed)
- [models-03](#models-03): Giving outsiders enough access to study AI systems without causing harm (Analyzed)
- [models-04](#models-04): Proving the model in use is the one that was tested (Started)
- [models-05](#models-05): Verifying AI in mobile deployments, such as weapons (Analyzed)
- [models-06](#models-06): Judging whether a developer's safety case is good enough (Posed)
- [models-07](#models-07): Confirming that a model follows an agreed behavior specification (Analyzed)
- [models-09](#models-09): Explaining why a model behaves as it does (Started)
- [models-10](#models-10): Verifying what data and methods a model was trained with (Started)
- [models-11](#models-11): Finding and removing harmful, biased or unlicensed content in huge training datasets (Started)
- [models-12](#models-12): Reviewing code and models with inspectors that cannot be fooled (Started)
- [models-13](#models-13): Removing dangerous abilities from models so that they stay removed (Analyzed)
- [models-14](#models-14): Proving that all use of a deployed model is monitored for violations (Analyzed)
- [models-15](#models-15): Limiting and overseeing AI agents that act on their own (Started)
- [models-16](#models-16): Assessing how easily AI systems can be attacked or manipulated (Started)
- [models-17](#models-17): Telling AI-made content apart and tracing where it came from (Started)
- [models-18](#models-18): Keeping an auditable log of who contributed to an AI system (Posed)
- [models-19](#models-19): Getting AI incidents reported with enough useful detail (Posed)
- [models-21](#models-21): Measuring the full environmental cost of AI (Started)
- [models-22](#models-22): Trusting a verifier's hidden tests without revealing them (Posed)
- [models-23](#models-23): Verifying that a developer followed its safety case (Analyzed)
- [models-24](#models-24): Measuring what AI agents can do and what risks they pose (Started)
- [models-26](#models-26): Deciding what standard reports on AI systems should contain (Posed)
- [models-27](#models-27): Correcting or shutting down a flawed model after release (Analyzed)
- [models-29](#models-29): Estimating a model's abilities from outside, without the developer's help (Posed)
- [models-30](#models-30): Knowing what tests of an AI model have missed (Posed)
- [models-31](#models-31): Keeping test questions out of a model's training data (Analyzed)
- [models-35](#models-35): Telling banned uses of a model from permitted ones (Started)

<a id="models-01"></a>

## models-01: Making tests of AI models measure what they are meant to measure

Many possible rules on AI rely on evaluations: tests of what a model can do and what risks it poses. Regulators might one day use them to decide whether a model may be released. Today's tests are limited, and one source calls testing for some properties more an art than a science. It is unsettled which properties or measures to use, or how strict tests must be for high-stakes uses. It is hard to be sure that a score reflects the model rather than the test method, or predicts performance in real use. Tests that still work when models notice them are lacking. One source says the science of evaluations will probably have to advance a good deal before states can rely on it to verify an agreement.

**What progress would look like.** Independent teams apply one published evaluation protocol to the same model, get matching results, and show that the scores predict performance in real use.

**Status: Posed.** Open Problems in Technical AI Governance and Scher & Thiergart (2024) describe the weaknesses of today's evaluations. Missing is a shared protocol shown to give matching results across independent teams and to predict performance in real use.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Defining which AI systems are dangerous enough to trigger controls](rules-and-proof.md#treaty-15): Rules triggered by dangerous abilities can only be applied if tests measure those abilities reliably, and tests need the rules to say which abilities and levels matter.
- [Choosing what to measure and count as a stand-in for danger](rules-and-proof.md#treaty-02): Computing is used as a stand-in for danger partly because tests of ability are weak; better tests would change what rules should measure.

<a id="models-02"></a>

## models-02: Finding abilities that a developer or model deliberately hides

An agreement may require showing that a model lacks a dangerous ability. A test can show that an ability is present, but a failed test does not show it is absent. A developer, or the model itself, may underperform on purpose (sandbagging), or an ability may be locked behind a password. It is unknown whether testers can bring such abilities out, or whether the training that caused the hiding would leave traces. Sources say an upper bound on ability is not feasible today, and proof of sufficient testing may be impossible for very advanced systems. Outside evaluations now rest largely on trusting the developer, which rivals cannot assume. One suggestion is small experiments on known data.

**What progress would look like.** A published blind test in which evaluators find deliberately hidden abilities, with the miss rate reported for each level of access.

**Status: Analyzed.** Harack et al. (2025) analyze how abilities could be hidden and propose countermeasures, such as small experiments on known data to estimate what an algorithm can do. No blind test has reported how often evaluators miss hidden abilities.

**Bears on:** compliance

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025

**Also raised or discussed in**

- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Defining which AI systems are dangerous enough to trigger controls](rules-and-proof.md#treaty-15): A rule triggered by dangerous abilities fails if those abilities can be hidden during testing, so what tests can rule out limits how the trigger can be written.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): Bringing out hidden abilities probably needs deep access to a model, and how much access outsiders can get depends on protecting both sides' secrets.
- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): Tests cannot prove that a dangerous ability is absent, so parties must decide how much remaining doubt about hidden abilities they will accept.

<a id="models-03"></a>

## models-03: Giving outsiders enough access to study AI systems without causing harm

Outside auditors and researchers need access to an AI system to check it. Usually they get only query access, which can give misleading results, and many systems are not open at all. Hosted models may be replaced without notice, so studies cannot be repeated. It is not known which audit methods work at each level of access, or how deeper access changes the risk of misuse. Developers also worry about trade secrets, users' privacy, legal limits and security. The same conflict affects access to training data and to records of how people use a system. Suggestions include secure shared computing clusters, privacy-preserving access, and telling outsiders about a dataset's makeup and sources instead of handing over the data.

**What progress would look like.** Outside auditors study a real commercial system at several levels of access, and publish what each level revealed and risked.

**Status: Analyzed.** Open Problems in Technical AI Governance analyzes the limits of query-only access and the risks of deeper access, and Scher & Thiergart (2024) compare secure ways to provide it. No trial has compared access levels on a real commercial system.

**Bears on:** compliance; tooling

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023

**Related problems**

- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): Deeper access makes outside checks of a model more meaningful but raises the risk of leaks, so ways to prevent leaks decide how much access can be given.
- [Auditing user and training data without exposing the people in it](secrets.md#secrecy-07): Outside study of training data and usage records depends on ways to protect the people whose information those records contain.
- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Outside auditors may get useful access to AI systems only if the law requires it, and legal powers should reflect what access audits need.

<a id="models-04"></a>

## models-04: Proving the model in use is the one that was tested

A developer could test one model and then run another, or remove safety training after approval. A verifier needs proof that a test result belongs to a particular model and that this model is the one running. One source says comparing hashes (short digital fingerprints) inside secure hardware is mostly solved in principle, with implementation problems left. Others say it is unclear how reliable such proof can be. Running everything in protected hardware is costly. Updates add difficulty: it is unsettled how to treat models that differ slightly, how to allow needed safety fixes, and what a model registry should record.

**What progress would look like.** Outside testers fail to pass off a swapped or altered model on a production-scale service, while a declared security update is accepted.

**Status: Started.** Amodo (2026) built a prototype that checks a served model by recomputation and tested it against substituted and altered models on one server. Linking an evaluated model to a deployed one, handling legitimate updates and production scale remain open.

**Bears on:** correctness

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Also raised or discussed in**

- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Memory · D.R., A.K., 2025, community discussion paper
- Proposals · R.D., 2026, community discussion paper
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Signed reports covering everything from firmware to the running model](trusted-chips.md#trusted-17): Signed reports that cover the running model, as well as the firmware, are a main way to prove that the model in use is the one tested.
- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): Approving a model means little unless the running copy can be matched to it, and approval rules must say when an updated model needs a new decision.
- [Verifying AI in mobile deployments, such as weapons](models-and-use.md#models-05): The same question for models in general: is the model in use the one that was tested?
- [The performance cost of confidential computing for large AI workloads](trusted-chips.md#trusted-19): Running everything in protected hardware could prove which model is in use, but whether operators can afford that depends on how much it slows them.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Laminator: Verifiable ML Property Cards using Hardware-assisted Attestations](https://doi.org/10.1145/3714393.3726492) · Vasisht Duddu, Oskari Järvinen, Lachlan J. Gunn, N. Asokan, 2024

<a id="models-05"></a>

## models-05: Verifying AI in mobile deployments, such as weapons

Some agreements would limit the AI in mobile devices such as autonomous weapons. Unlike a data center, such a device stays in its owner's hands, and watching it live would reveal troop positions and plans. From outside, an autonomous weapon can look and behave like one that is not. An inspector might check which model is loaded, but the known ways are speculative, it probably needs physical access in a neutral setting, and the owner can change the software afterwards. The other route is logs that are studied later. It is unclear whether enough storage would fit in a weapon, logs could be destroyed in combat, and testing them against legal rules is likely extremely challenging. One source says its overview probably omits reasonable approaches for civilian devices.

**What progress would look like.** In a trial, an inspector confirms which model a device holds and later shows from its logs whether it was changed or broke a rule, without exposing its secrets.

**Status: Analyzed.** Harack et al. (2025) examine model fingerprints and delayed log checks for mobile devices, including weapons. They call the needed mechanisms uncertain and not known to exist; nothing has been tried on a device, and later software changes remain a problem.

**Bears on:** correctness; compliance

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025

**Related problems**

- [Keeping hardware guarantees in force inside military AI systems](hardware-limits.md#controls-21): Both seek assurance about the AI inside a weapon: one by inspecting which software it runs, the other by building in chips that hold it to agreed behavior.
- [Verifying military limits that inspecting military sites cannot settle](institutions.md#institutions-25): Limits on military AI need checks on the software inside weapons and on work done elsewhere, since civilian devices might be converted quickly.
- [Defining which military uses of AI to limit](rules-and-proof.md#treaty-16): Limits on military AI must define which devices and uses are covered, and only limits that can be checked on the device itself can be verified there.
- [Checking sensitive sites and military AI without exposing national secrets](secrets.md#secrecy-02): Checking the AI inside a weapon could reveal its sensors, targeting or weaknesses, so states will allow it only if those secrets are protected.
- [Proving the model in use is the one that was tested](models-and-use.md#models-04): The same question for models in general: is the model in use the one that was tested?
- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): The same tool for AI work in general: logs a verifier can check later.

<a id="models-06"></a>

## models-06: Judging whether a developer's safety case is good enough

A safety case is a structured argument that a training run or model is acceptably safe. Regulators might one day require one before a large training run, and one source would let AI abilities grow only as far as reliable safety cases can be made. But following one keeps risk low only if the argument is good. One source says good safety cases may be very difficult to make, and telling good from bad may be extremely hard. It is unclear whether tests can show a model is safe, even with internal access, or whether reviewers must know how it was trained. It could also be hard to assess whether a model's internal behavior matches its stated safety properties.

**What progress would look like.** Independent reviewers reliably separate sound safety cases from deliberately flawed ones.

**Status: Posed.** Scher & Thiergart (2024) and Dean (2026) say safety cases must be good to be useful and that judging them may be very hard. No method for telling sound cases from flawed ones, and no test of reviewers, is reported.

**Bears on:** compliance

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- Workshop · J.P., 2026, community discussion paper

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025

**Related problems**

- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): Approving a model may rest on the developer's argument that it is safe, so approvers need a way to tell good safety arguments from bad ones.
- [Deciding what must be solved before limits on AI are lifted](institutions.md#institutions-04): Lifting limits requires someone to judge that AI development is now safe enough, which depends on being able to tell good safety arguments from bad ones.
- [Holding AI progress to an agreed speed limit or pause](rules-and-proof.md#treaty-17): One way to hold AI progress to a safe pace is to require a strong safety argument for each project, which works only if reviewers can judge those arguments.
- [Explaining why a model behaves as it does](models-and-use.md#models-09): A safety argument that relies on a model's internal behavior is hard to judge until people can explain what happens inside the model.
- [Verifying that a developer followed its safety case](models-and-use.md#models-23): A safety argument gives assurance only if it is sound and the developer actually follows it, so both must be checked.
- [Knowing what tests of an AI model have missed](models-and-use.md#models-30): A safety argument based on test results is only as strong as the evidence that testing did not miss serious problems.

<a id="models-07"></a>

## models-07: Confirming that a model follows an agreed behavior specification

Parties might agree that AI systems must follow a shared behavior specification, for example refusing to help break an agreement, or being set up for defensive use only. It is unclear how to turn such a text into training, how to keep it changeable yet hard to tamper with, and how to confirm it was used without exposing the model. A developer might plant a backdoor, so that the model behaves well in tests and badly when triggered, or fine-tune the safeguards away. Confirmation probably needs deep access or re-running parts of training. Current tests cannot assess what a model tends to do, and formal verification is largely untested on advanced models.

**What progress would look like.** An outside party confirms that a model was trained on an agreed specification and finds deliberately planted backdoors at a stated rate.

**Status: Analyzed.** Scher & Thiergart (2024) analyze how a shared behavior specification might be verified and subverted, and judge current approaches immature. No one has confirmed training on an agreed specification or reported a detection rate for planted backdoors.

**Bears on:** compliance

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Compute Verification FAQs](https://nacicankaya.substack.com/p/compute-verification-faqs) · Cankaya, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Finding terms that rival and essential states would accept](institutions.md#institutions-01): Rivals may refuse rules on how AI models must behave, such as not favoring national interests, and are less likely to accept rules nobody can confirm.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): An agreed description of model behavior must be turned into precise, checkable rules before anyone can confirm that a model follows it.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): Confirming that a model follows agreed behavior probably needs deep access to it, which developers will allow only if their secrets are protected.
- [Defining which military uses of AI to limit](rules-and-proof.md#treaty-16): A rule that military AI be set up only for defense needs a way to confirm that a model follows that agreed behavior.

<a id="models-09"></a>

## models-09: Explaining why a model behaves as it does

Setting standards for AI safety and reliability is difficult when nobody can fully explain why a model behaves as it does. Today a model's inner workings are effectively opaque: no one can say with certainty why it made a choice, or how it will act outside its training conditions. It is not known whether behavior can be accurately traced to particular training samples, and methods must trade accuracy against computing cost. One method, TRAK, has been tested only on small foundation models and is unlikely to scale. The effects of problematic, synthetic and preference data are poorly understood, and links between design decisions and a system's properties still need to be established. Any explanation of internal mechanisms simplifies the system.

**What progress would look like.** A method correctly traces known behaviors of a frontier-scale model to their causes, and experiments confirm it.

**Status: Started.** Open Problems in Technical AI Governance reports that TRAK, a method for tracing behavior to training data, has been tested on small foundation models. It is unlikely to scale to the largest models, and causes of behavior there remain unexplained.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Deciding what must be solved before limits on AI are lifted](institutions.md#institutions-04): Lifting limits may require strong evidence that AI systems are reliable, which is hard to give while nobody can explain why models behave as they do.
- [Judging whether a developer's safety case is good enough](models-and-use.md#models-06): A safety argument that relies on a model's internal behavior is hard to judge until people can explain what happens inside the model.

<a id="models-10"></a>

## models-10: Verifying what data and methods a model was trained with

Rules may forbid training on some data, such as dangerous biological data, or limit methods such as reinforcement learning or distillation (training on another model's outputs). How an outsider can confirm this is an open question. Showing that a declared dataset is clean is not enough, since other data may have been used, and data can be disguised. Tests of whether a sample was used in training are limited, especially with access only to outputs. Distillation may be very hard to detect because it can use ordinary algorithms and amounts of computing; how powerful it could become is unknown. Suggestions include using only audited datasets, partly re-running training, and disclosing records on request, though records give weaker evidence.

**What progress would look like.** An outside checker detects planted forbidden data or a restricted training method in a large model, with stated error rates, despite attempts to hide it.

**Status: Started.** Choi, Shavit & Duvenaud (2023) tested training-data checks on small models, and Duan et al. (2024) found that tests for whether a sample was used barely beat guessing in most settings. Small harmful additions, distillation and large models remain open.

**Bears on:** correctness; compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part II: Technical Options](https://arxiv.org/abs/2506.03409) · Petrie, Aarne, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Proposals · R.D., 2026, community discussion paper
- [Proving the Negative](https://warontherocks.com/proving-the-negative-three-warnings-from-arms-control-for-the-age-of-ai/) · Daley, 2026
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Secure, Governable Chips](https://www.cnas.org/publications/reports/secure-governable-chips) · Aarne, Fist, Withers, 2024
- Strategy · R.D., 2026, community discussion paper
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026
- [Verification SITREP (AI 2040 Plan A)](https://amododesign.com/ai-verification/plan-a-sitrep/) · Amodo, 2026
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Proving which training runs produced a model, despite forged records](declared-work.md#declared-09): Rules on training data and methods can be checked from training records only if those records truly describe how the model was made.
- [Which confidential AI claims can cryptography check, and at what cost?](secrets.md#secrecy-03): Cryptography might let a developer prove what data trained a model without revealing it, if such proofs can cover this claim at an acceptable cost.
- [Evaluate the options for which AI activities to restrict or allow](rules-and-proof.md#treaty-14): Whether to ban certain training data or methods depends partly on whether outsiders can confirm that a model was trained without them.
- [Stopping users from copying a model through its answers](secrets.md#secrecy-11): Copying a model by training on its answers may be hard to detect afterwards, which makes preventing it at the source more important, and the reverse.
- [Moving data safely between the operator and the checking servers](monitoring-equipment.md#equipment-19): Showing what data a model was trained on requires the checker to receive the data really used, although some of it is usually deleted soon after.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Data Taggants: Dataset Ownership Verification via Harmless Targeted Data Poisoning](https://arxiv.org/abs/2410.09101) · Wassim Bouaziz, Nicolas Usunier, El-Mahdi El-Mhamdi, 2024
- [Do Membership Inference Attacks Work on Large Language Models?](https://doi.org/10.48550/arxiv.2402.07841) · Michael Duan, Anshuman Suri, Niloofar Mireshghallah et al., 2024

<a id="models-11"></a>

## models-11: Finding and removing harmful, biased or unlicensed content in huge training datasets

Training data may break legal or ethical principles, or make the trained model behave badly. Finding it could support rules, such as penalties for developers who use it. The main challenge for developers is writing concrete criteria for what to remove. Datasets can hold trillions of tokens, and existing analysis methods generally adapt poorly to that scale. Licences are frequently misrepresented, source links are not always provided, and it is legally unclear what counts as a copyright violation in AI training. It is also open how to measure bias across a whole dataset, and how to remove harmful data without showing malicious actors where to find it. A related suggestion is checksums to confirm that downloaded copies are unaltered.

**What progress would look like.** A published screening method with measured error rates on a trillion-token dataset, covering origin, content and licences.

**Status: Started.** Open Problems in Technical AI Governance describes working tools, including the ROOTS search tool for one 1.6-terabyte collection and the Data Provenance Initiative. Both have limited coverage; no screening method has measured error rates at trillion-token scale.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Related problems**

- [Auditing user and training data without exposing the people in it](secrets.md#secrecy-07): Screening training data for harmful or unlicensed content means examining records about real people, so it needs methods that protect their privacy.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Screening data at scale needs precise criteria for what is forbidden, which policy goals about harmful or unlicensed content do not yet supply.

<a id="models-12"></a>

## models-12: Reviewing code and models with inspectors that cannot be fooled

The code of AI algorithms may hide ways around the rules, so someone has to review it. Automated tools should catch obvious attempts, but it is unclear whether they can do the job alone. What has to be reviewed may be too large for people to read, so it is also unclear what human experts add beyond their tools, or what they could catch without time and computing to run tests. AI auditors could help, but the reviewed party might subvert them through jailbreaks, hidden instructions, secret loyalties or planted backdoors. Suggested aids are strict, modular coding practices and a registry of algorithms with public judgments on whether each one complies.

**What progress would look like.** A public exercise reports how often human, automated and AI reviewers catch rule-breaking planted in realistic training code while under attack.

**Status: Started.** Rowstron (2026) built an AI auditor and tested it on 21 real codebases, with less stable results on subjective questions. It did not test resistance to attack, planted rule-breaking in training code, or human reviewers for comparison.

**Bears on:** compliance; tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [The Compute Verification Post](https://firstscattering.com/p/the-compute-verification-post) · Hausenloy, Li, 2026

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026

**Related problems**

- [Detecting declared code and data designed to fool the checks](declared-work.md#declared-04): Finding declared code built to deceive the checks depends on human or automated reviewers who cannot themselves be fooled.
- [Whether AI systems can be trusted to carry out verification](field-readiness.md#readiness-12): Using AI systems as inspectors is viable only if the code and models they review cannot trick or subvert them.
- [Deciding which workloads, code and models should be approved](hardware-limits.md#controls-22): Approving code and models requires reviewers who can spot hidden violations, so the approval process is only as good as the people and tools doing the review.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) · Edoardo Debenedetti, Jie Zhang, Mislav Balunović, Luca Beurer-Kellner, Marc Fischer, Florian Tramèr, 2024

<a id="models-13"></a>

## models-13: Removing dangerous abilities from models so that they stay removed

A model could be made acceptable by filtering its training data, making it unlearn dangerous knowledge, or training it to refuse. None of these is robust yet. There is no settled way to measure whether unlearning worked, and removal may damage useful knowledge. Cheap fine-tuning can also restore abilities or strip safeguards once others hold the model's weights, and released models cannot be recalled or patched. The open question is how to make models resist malicious changes while allowing benign ones. Early work mostly assumes attackers with less than 1% of the original training computing; states could be much stronger. Without robust methods, a finding that a model is safe may not last.

**What progress would look like.** A removal method withstands independent attackers with a stated, large computing budget, while other abilities and benign fine-tuning still work.

**Status: Analyzed.** Mechanisms to Verify International Agreements About AI Development (Scher & Thiergart, 2024) assesses unlearning and fine-tuning prevention, finding current unlearning insufficient and most prevention work aimed at low-budget attackers. No removal method is shown to withstand a large, stated computing budget.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Hardware-Level Governance of AI Compute: A Feasibility Taxonomy](https://arxiv.org/abs/2604.04712) · Ansari, 2026
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026

**Related problems**

- [Deciding how to share AI's benefits widely without spreading its dangers](institutions.md#institutions-27): Sharing AI models widely is safer if dangerous abilities can be removed for good, so progress on removal changes how much can be shared.
- [Keeping compute thresholds valid as AI methods improve](rules-and-proof.md#treaty-01): Cheap further training can restore removed abilities or strengthen small models, so rules based only on large training runs may miss the resulting danger.
- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): Safeguards can be stripped once someone holds a model's weights, so weak safeguards make theft worse and durable ones would make it less harmful.
- [Knowing which AI risks compute limits can control, and how long](rules-and-proof.md#treaty-03): Limits on computing cannot reach small-scale changes to freely available models, so removing dangerous abilities before release may have to cover that gap.
- [Correcting or shutting down a flawed model after release](models-and-use.md#models-27): A released model cannot be recalled once others hold its weights, so durable safeguards must be built in beforehand.

<a id="models-14"></a>

## models-14: Proving that all use of a deployed model is monitored for violations

A permitted model can still be used for weapons work or banned AI research. Many AI companies already run classifiers that look for prohibited uses. One source says the large difficulty is proving to outside inspectors that monitoring is comprehensive. Two conditions must hold: every running copy is known (completeness), and every known copy really is monitored as claimed (correctness). But weights may be copied undetectably, and a copy can run on relatively little computing. Showing that the classifiers really run may be difficult too, and chips would likely need to be made more secure. One source favors keeping weights in a few secured, monitored places. How widely models may be copied is partly a political question.

**What progress would look like.** Inspectors on a production-like service find planted copies and use that were left out of monitoring, with misses and false alarms published.

**Status: Analyzed.** Scher & Thiergart (2024) design a scheme in which a required classifier sees all inputs and outputs, supported by secured weights and authorization across a cluster. Nothing has been built, and no test has looked for planted copies or unmonitored use.

**Bears on:** correctness; completeness (declared); completeness (covert)

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Covert AI Projects (AI 2040)](https://ai-2040.com/supplements/covert-ai-projects) · Halstead, Larsen, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- Off-chip · M.B., A.F., D.R., B.H., 2026, community discussion paper
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- [What Does It Take to Catch a Chinchilla? Verifying Rules on Large-Scale Neural Network Training via Compute Monitoring](https://arxiv.org/abs/2303.11341) · Shavit, 2023
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Showing from records that the declared or required code actually ran](declared-work.md#declared-14): Proving that every use of a model was monitored requires evidence that the monitoring code ran on each use and skipped nothing.
- [Ensuring a model can run only on approved hardware](hardware-limits.md#controls-05): Proving that all use of a model is monitored requires that no copy runs elsewhere, which hardware that ties the model to approved devices could help guarantee.
- [Showing other countries that model weights are secure and unmoved](secrets.md#secrecy-09): Monitoring of a model's use is complete only if every copy is accounted for, so countries need evidence that the weights have not gone elsewhere.
- [Preventing abuse of the powers that verification creates](institutions.md#institutions-19): Monitoring every use of a model gives great power to whoever runs the monitors, so it needs safeguards against surveillance and abuse.
- [Telling banned uses of a model from permitted ones](models-and-use.md#models-35): Monitoring needs both: it must reach all use, and it must recognize banned use.
- [Protecting model weights from theft by the most capable states](secrets.md#secrecy-08): Monitoring every use of a model fails if a copy is stolen, so claims of complete monitoring depend on strong protection of the weights.

<a id="models-15"></a>

## models-15: Limiting and overseeing AI agents that act on their own

AI agents use tools, keep memory and take long series of actions quickly, sometimes with other agents. People may be unable to observe most of these actions, which could let malicious behavior go unnoticed. Controls are immature. Identity and permission systems were designed for people with stable roles, and asking a person to approve every action leads tired reviewers to approve without checking. It is open which actions can be undone, how to show reviewers what they are approving, and how to trace which agent did what. Sources ask for a risk framework for agents, systems that watch agents and remove privileges, provably complete activity logs, and standards for permissions, communication and records of decisions.

**What progress would look like.** Independent groups show which permission limits, monitors and human review steps contain misbehaving agents in a shared test environment.

**Status: Started.** AgentDojo (Debenedetti et al., 2024) is a shared test environment for attacks on tool-using AI agents and defenses against them. It covers hijacking through hostile data, not permission systems, human approval, reversible actions or tracing responsibility among several agents.

**Bears on:** compliance

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Requests for Discussion on AI infrastructure security and AI verification](https://projects.aisecurity.forum/) · AI Security Forum, 2025
- [Research Priorities for AI Compute Verification](https://github.com/JamesPetrie/VerificationResearchAgenda) · Petrie, 2026

**Related problems**

- [Stopping AI systems from escaping or attacking their host computers](secrets.md#secrecy-12): Limits on what AI agents may do and see are part of what must hold if an agent tries to escape or attack its host computers.
- [Measuring what AI agents can do and what risks they pose](models-and-use.md#models-24): Deciding which permissions and oversight an AI agent needs depends on measuring what it can do and how it may fail.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) · Edoardo Debenedetti, Jie Zhang, Mislav Balunović, Luca Beurer-Kellner, Marc Fischer, Florian Tramèr, 2024
- [Custos: Practical Tamper-Evident Auditing of Operating Systems Using Trusted Execution](https://doi.org/10.14722/ndss.2020.24065) · Riccardo Paccagnella, Pubali Datta, Wajih Ul Hassan et al., 2020
- [Rethinking Tamper-Evident Logging: A High-Performance, Co-Designed Auditing System](https://doi.org/10.1145/3719027.3765024) · Rui Zhao, Muhammad Shoaib, Viet Tung Hoang, Wajih Ul Hassan, 2025

<a id="models-16"></a>

## models-16: Assessing how easily AI systems can be attacked or manipulated

One source says organizations are adopting AI systems faster than security teams can evaluate the new ways they can be attacked, making it more likely that weaknesses are exploited. It asks for standard tests of how easily different systems can be manipulated, for example by hostile instructions placed in their input, and of how well safeguards work. These would let organizations compare options and give developers clear targets. Another source says deliberately searching for failures (red-teaming) takes much labor, that automated tools are often costly and crude, and that many failures still escape. Different kinds of system need different assessments, but results should be comparable. Where agents work together, assessors should consider how malicious behavior spreads.

**What progress would look like.** A public, standard benchmark reports resistance to manipulation for widely used AI systems.

**Status: Started.** AgentDojo (Debenedetti et al., 2024) provides an extensible framework for measuring how well AI agents resist hostile instructions in the data they read. It is not a standard covering other kinds of system, other forms of manipulation, or spread between agents.

**Bears on:** compliance

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- Neutrality · Y.M., 2026, community discussion paper

**Related problems**

- [Agreed AI security standards matched to the threats each component faces](secrets.md#secrecy-13): Security standards for AI need tests that show whether a system resists attack, and tests need standards that say what level of resistance is adequate.
- [Whether AI systems can be trusted to carry out verification](field-readiness.md#readiness-12): AI systems can serve as auditors only if tests show that a party under review cannot easily manipulate them.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) · Edoardo Debenedetti, Jie Zhang, Mislav Balunović, Luca Beurer-Kellner, Marc Fischer, Florian Tramèr, 2024

<a id="models-17"></a>

## models-17: Telling AI-made content apart and tracing where it came from

People may need to know whether content was made by AI and by which system. Watermarks place a mark in the content, provenance records are attached to it, and detectors judge the content itself. Each has open weaknesses. It is unclear how to make watermarks survive deliberate removal, and they may be easy to fake; marks in text are weaker than those in images and audio. Attached records can be stripped. Detectors may fail as generative AI improves, and it is unclear how they should treat genuine content partly edited with AI. One source says legal duties to detect AI-generated media, such as those in the EU AI Act, cannot be met with present tools.

**What progress would look like.** Published results on removal, forgery and detection for text, image and audio, including genuine content partly edited with AI.

**Status: Started.** Open Problems in Technical AI Governance reports that some detection methods failed independent evaluation and that text watermarks are weaker than image and audio ones. Imadache et al. (2025) evaluate watermark-detector security. Robust marks and partly edited genuine content remain open.

**Bears on:** all about equally

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [Evaluating the security of public surrogate watermark detectors](https://doi.org/10.1109/icassp49660.2025.10889821) · Chloé Imadache, Eva Giboulot, Teddy Furon, 2025

<a id="models-18"></a>

## models-18: Keeping an auditable log of who contributed to an AI system

Many different actors can shape an AI system, from data collection through training to deployment. It is not known what technical methods could create an auditable log of all of them and what each contributed. Knowing who did what would help policymakers choose where in the chain to act. It could also help courts decide who is responsible for harm such as copyright infringement, which can occur during data collection, training or output. Finding the source may mean tracing back through the training data, the model's design or the prompt.

**What progress would look like.** An outside auditor uses such a log to trace contributions to a real system across at least two stages of its development.

**Status: Posed.** Open Problems in Technical AI Governance asks which technical methods could record every contributor from data collection to deployment. No design for such a log, and no trial on a real system, was found.

**Bears on:** correctness

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Related problems**

- [Closing gaps in legal powers to oversee AI and computing providers](institutions.md#institutions-20): Laws that assign duties to those who build and host AI need evidence of who did what, and a record of contributors could supply it.

<a id="models-19"></a>

## models-19: Getting AI incidents reported with enough useful detail

Better reports of AI incidents would allow a more targeted response to ongoing harm and help spot early warning signs of new harm. Existing databases log news articles, so they probably miss some incidents. They also do not record every detail, such as which model or safeguards were involved, which makes it harder to work out the cause. It is an open question how to get non-public incidents reported reliably, and what technical information a report needs. One source asks for clear rules on when to share incidents with regulators, partners and trusted peers, and which to handle internally. It also asks for an agreed classification of incidents and for curated collections of real ones to support research.

**What progress would look like.** A published incident classification and report template, revised after organizations use them to report non-public incidents.

**Status: Posed.** Open Problems in Technical AI Governance notes that existing incident databases rely on public sources and omit technical details. No worked-out classification, report template or trial for reporting non-public incidents was found.

**Bears on:** all about equally

**Read first**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Related problems**

- [Designing shared emergency powers over AI that states cannot misuse](institutions.md#institutions-18): Shared emergency action depends on early warning, but AI incidents are often not reported, and states may hide them as they have hidden past disasters.

<a id="models-21"></a>

## models-21: Measuring the full environmental cost of AI

Building and running AI systems takes much energy, water and materials. Policymakers need an accurate picture of the full cost, for example to set incentives and penalties that push developers to reduce it. It is an open question what information is needed and how to turn it into an accurate assessment. Energy use and carbon emissions are hard to track across many changing copies of a system. Current efforts also struggle to account for where the energy comes from, which can greatly change the result. The source asks for end-to-end predictions for data centers, including costs from cooling water and from mining minerals for chips. It adds that wide access to computing must be balanced against this cost.

**What progress would look like.** A published account of one widely deployed system's energy, carbon, water and material costs that others can check.

**Status: Started.** Jay et al. (2023) experimentally compare software tools for measuring processor and GPU power, one input to an energy account. Water, materials, energy sources and a full, checkable account of a deployed AI system remain open.

**Bears on:** all about equally

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024
- [Governing Through the Cloud: The Intermediary Role of Compute Providers in AI Regulation](https://arxiv.org/abs/2403.08501) · Heim, Fist, … Zilberman et al., 2024

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [An experimental comparison of software-based power meters: focus on CPU and GPU](https://doi.org/10.1109/ccgrid57682.2023.00020) · Mathilde Jay, Vladimir Ostapenco, Laurent Lefevre, Denis Trystram, Anne-Cécile Orgerie, Benjamin Fichel, 2023
- [Untangling GPU Power Consumption: Job-Level Inference in Cloud Shared Settings](https://doi.org/10.1145/3767295.3769333) · Pierre Jacquet, Maxime Agusti, Eddy Caron et al., 2026

<a id="models-22"></a>

## models-22: Trusting a verifier's hidden tests without revealing them

A verifier may want to run its own test code on a developer's algorithm or model. If the developer sees the code, it can prepare something that passes while avoiding the intent of the test. If the code stays hidden, the verifier may struggle to convince the developer that the test is reasonable. It is unclear where such a process would end. Running tests on the developer's training hardware could also expose their content. The tests themselves need checking, but who checks the checker? Suggestions include public code for testing private tests, comparing private tests built by many actors, and strict declarations of each test's purpose. But public checks can be circumvented, and checking code loses value once revealed.

**What progress would look like.** Two parties that distrust each other accept the result of a hidden test, after checking the test without revealing its code.

**Status: Posed.** Verification for International AI Governance (Harack et al., 2025) describes the dilemma and suggests public checking code, comparison of private tests and committed declarations. No worked-out protocol or trial shows two distrusting parties accepting a hidden test.

**Bears on:** compliance; tooling

**Read first**

- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Also raised or discussed in**

- [AI Verification: Infrastructure for Prosperity, Governance, and Peace](https://www.lawfaremedia.org/article/ai-verification--infrastructure-for-prosperity--governance--and-peace) · Harack, 2026
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- Neutrality · Y.M., 2026, community discussion paper
- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Using confidential computing to check the verification code itself](trusted-chips.md#trusted-25): Protected computing might let a developer confirm that a verifier's test does only what it claims, without the test's contents being revealed.
- [Deciding which details of the checking methods should be public](rules-and-proof.md#treaty-19): Deciding which checking methods to publish must weigh the trust gained by showing tests against the help this gives a party trying to cheat.
- [Letting outsiders examine and test models without leaking either side's secrets](secrets.md#secrecy-04): Outside testing of a model must protect the tester's hidden questions as well as the developer's secrets, or one side may refuse.
- [Keeping test questions out of a model's training data](models-and-use.md#models-31): Keeping test questions secret prevents models from being trained on them, but makes it harder for developers to trust that the test is fair.
- [Checking software that all parties can trust](monitoring-equipment.md#equipment-17): The party being checked wants to know what checking software does, but revealing hidden tests inside it would let that party prepare for them.

<a id="models-23"></a>

## models-23: Verifying that a developer followed its safety case

A safety case is a structured argument that an AI system is acceptably safe. Even a good one gives assurance only if the developer does what it says, and developers may have reasons not to: following it can be technically difficult, costly, or bar profitable uses. A verifier would need to check that the experiments it claims were run correctly and that safety measures are in place at deployment. It is also open what would reassure one developer that another follows good safety practice. Re-running experiments, tamper-resistant logs and protected hardware are suggested, but these methods are generally immature and today's chips may have weaknesses. If checks were needed soon, inspectors would probably have to review code directly.

**What progress would look like.** An outside checker confirms, from protected records and selected re-runs, that a real developer carried out the steps in its safety case.

**Status: Analyzed.** Scher & Thiergart (2024) analyze ways to check that a safety case was followed, including re-running experiments, protected logs and secure hardware, and judge them generally immature. No outside checker has confirmed a real developer's safety case this way.

**Bears on:** correctness; compliance

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [AI 2040 Plan A — How You Can Help](https://amododesign.com/ai-verification/plan-a-recommendations/) · Amodo, 2026

**Also raised or discussed in**

- [Four Institutions for Governing and Developing Frontier AI](https://arxiv.org/abs/2507.06379) · Belfield, 2025
- [Verification Methods for International AI Agreements](https://arxiv.org/abs/2408.16074) · Wasil, Reed, Miller, Barnett, 2024

**Related problems**

- [Proving which training runs produced a model, despite forged records](declared-work.md#declared-09): Showing that a developer kept the training promises in its safety case requires training records that cannot be convincingly forged.
- [Deciding which claims about AI are most worth verifying first](rules-and-proof.md#treaty-12): Promises developers already make about safety are candidates for early verification, and how well they can be checked affects how high they should rank.
- [Building tamper-evident logs of AI work that a verifier can check](declared-work.md#declared-13): Tamper-evident records of AI work could show that a developer really ran the experiments and safety measures it claimed.
- [Judging whether a developer's safety case is good enough](models-and-use.md#models-06): A safety argument gives assurance only if it is sound and the developer actually follows it, so both must be checked.

<a id="models-24"></a>

## models-24: Measuring what AI agents can do and what risks they pose

AI agents plan, use tools and act over long sequences. One source says tests that judge only an agent's output are therefore not enough. Another says evaluating agents is a young field. Benchmarks often lack adequate held-back test data, so agents can be fitted to the benchmark and the results become unreliable. Best practices are lacking, which makes results inconsistent and hard to reproduce. Users can customize agents, so their uses and risks are hard to foresee. Groups of interacting agents may show abilities or goals that no single agent has. This matters because agents can act directly in the world with little human control. One suggestion is simulated tests with conflicting goals, delayed feedback or hostile inputs.

**What progress would look like.** Independent groups run a shared agent evaluation with hidden test data and get matching results, for single agents and for groups.

**Status: Started.** AgentDojo (Debenedetti et al., 2024) is a working framework for testing AI agents that use tools on untrusted data. It addresses security against hostile instructions; hidden test data, matching results across independent groups, and groups of interacting agents remain open.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026

**Related problems**

- [Limiting and overseeing AI agents that act on their own](models-and-use.md#models-15): Deciding which permissions and oversight an AI agent needs depends on measuring what it can do and how it may fail.
- [Defining which AI systems are dangerous enough to trigger controls](rules-and-proof.md#treaty-15): Rules on dangerous AI must cover new abilities of agents and groups of agents, which requires reliable ways to measure them.
- [Stopping AI systems from escaping or attacking their host computers](secrets.md#secrecy-12): Defenses against AI agents escaping or attacking their hosts should be matched to what tests show those agents can do.

**Related work from other fields** (matched by AI models; many titles checked by Dan Parshall, papers not individually reviewed)

- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) · Edoardo Debenedetti, Jie Zhang, Mislav Balunović, Luca Beurer-Kellner, Marc Fischer, Florian Tramèr, 2024

<a id="models-26"></a>

## models-26: Deciding what standard reports on AI systems should contain

Developers can describe their systems in documents such as model cards (for models) and data sheets (for datasets). Making these reports standard could make them more useful for governance, but it is an open question what specific information they should include. Current AI standards offer general principles, yet often lack the technical detail needed to assess objectively whether a system meets safety and ethical requirements.

**What progress would look like.** A published report template is applied to several different AI systems, and outside reviewers can assess stated requirements from it.

**Status: Posed.** Open Problems in Technical AI Governance asks what standard reports such as model cards and data sheets should contain. No work was found that tests a template on several systems or shows reviewers can assess requirements from it.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Related problems**

- [Finding verification methods suited to domestic AI regulation](rules-and-proof.md#treaty-11): Domestic rules that require developers to report on their systems need both a clear list of what to report and ways to check that it is true.
- [Turning AI policy goals into precise rules that can be checked](rules-and-proof.md#treaty-10): Standard reports help check compliance only if policy goals are turned into specific technical facts that a report can state.
- [Agreeing on shared meanings for key AI terms](rules-and-proof.md#treaty-20): Standard reports on AI systems can be compared only if terms such as trustworthiness and control have agreed meanings.

<a id="models-27"></a>

## models-27: Correcting or shutting down a flawed model after release

Flaws may be found in a model after it is deployed, for example an ability nobody had noticed. The options for responding range from limiting users or features to shutting the model down, and it is not settled how feasible each one is. Shutdown is an extreme step that, done carelessly, could badly disrupt the users and services that depend on the model. Methods are needed in advance to limit that disruption. Shutting down or changing a model also conflicts with keeping it stable and available, which researchers need in order to repeat earlier studies.

**What progress would look like.** A rehearsed correction or shutdown of a deployed model fixes the flaw while dependent services keep working.

**Status: Analyzed.** O'Brien et al., as described in Open Problems in Technical AI Governance, sort corrections after release into five categories, from user restrictions to shutdown. The feasibility of each remains open, and no rehearsed correction or shutdown was found.

**Bears on:** all about equally

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Also raised or discussed in**

- [AI Security Priorities: A Field-Wide Agenda](https://arxiv.org/abs/2607.26069) · Gekker, Nevo et al., 2026
- [Computing Power and the Governance of Artificial Intelligence](https://arxiv.org/abs/2402.08797) · Sastry, Heim, … Hadfield et al., 2024

**Related problems**

- [Designing shared emergency powers over AI that states cannot misuse](institutions.md#institutions-18): States that agree to disable a dangerous AI system need a practical way to shut it down without badly harming the people and services that depend on it.
- [Removing dangerous abilities from models so that they stay removed](models-and-use.md#models-13): A released model cannot be recalled once others hold its weights, so durable safeguards must be built in beforehand.

<a id="models-29"></a>

## models-29: Estimating a model's abilities from outside, without the developer's help

Outside observers may want to estimate how capable a developer's AI systems are without relying on its cooperation. For systems deployed in the world this may be fairly easy, for example by looking at their economic impact or interacting with them. There is room for new work on inferring a model's general abilities from particular information about its deployment. Systems that are used only inside an organization and kept secret are more difficult to monitor.

**What progress would look like.** Estimates made only from outside information are compared with direct tests of the same models, with the error reported.

**Status: Posed.** Scher & Thiergart (2024) suggest that general abilities might be inferred from deployment information and note that secret internal systems are harder to monitor. No method for doing this, or comparison with direct tests, was found.

**Bears on:** compliance

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [Verifying International Agreements on AI: Six Layers of Verification for Rules on Large-Scale AI Development and Deployment](https://arxiv.org/abs/2507.15916) · Baker, Kulp, Marks, Brundage, Heim, 2025

**Related problems**

- [Keeping an agreement stable when states fear being overtaken](institutions.md#institutions-02): Uncertainty about how capable a rival's AI is pushes states to race, so better outside estimates could affect whether an agreement stays stable.
- [Holding AI progress to an agreed speed limit or pause](rules-and-proof.md#treaty-17): Estimating a developer's AI abilities from outside would help show whether each side is keeping to an agreed pace of progress.

<a id="models-30"></a>

## models-30: Knowing what tests of an AI model have missed

It is an open problem to tell whether testing has found most of an AI system's weaknesses. If a model does not show an ability, it may lack it, or the test may have failed to bring it out. Tests of behavior therefore give only a lower bound on the harm a model could do. This matters especially for abilities, such as deception, that could enable misuse or make a system hard to control. Trying every possible input is infeasible. Tests may miss whole categories of risk, and new prompting methods could later improve an old model's performance. Studying a model's internals might reveal more, but this is largely untested. Whether findings carry over between models is also open.

**What progress would look like.** A published method estimates how many weaknesses a set of tests has missed, and later independent testing confirms the estimate.

**Status: Posed.** Open Problems in Technical AI Governance asks how to measure the thoroughness of tests and find their blind spots, and says methods that study model internals are largely untested. No method for estimating missed weaknesses was found.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025

**Related problems**

- [Agreeing how much certainty of compliance an agreement requires](rules-and-proof.md#treaty-06): Testing can never show that every weakness was found, so parties need to decide how much remaining uncertainty they can accept.
- [Judging whether a developer's safety case is good enough](models-and-use.md#models-06): A safety argument based on test results is only as strong as the evidence that testing did not miss serious problems.

<a id="models-31"></a>

## models-31: Keeping test questions out of a model's training data

Models are often compared using sets of test questions that anyone can download. Questions posted online can end up in training data collected from the web, by accident or on purpose to raise scores. This seriously affects how far the scores can be trusted. One source calls current ways to reduce the problem rudimentary. Developers can look for leaked questions and correct the score, but it is open how best to account for leaks and how to prevent them. Questions can be updated often, which is expensive, or varied from templates, which may not work for every kind of task. A unique marker can make test files easy to spot in training data, but fails if some copies lack it.

**What progress would look like.** A public test set stays free of leaks into new models' training data, as confirmed by independent checks.

**Status: Analyzed.** Open Problems in Technical AI Governance reviews marker strings, frequent updates and questions varied from templates, and explains the limits of each. No public test set has been independently confirmed to stay out of new models' training data.

**Bears on:** compliance

**Read first**

- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025

**Related problems**

- [Trusting a verifier's hidden tests without revealing them](models-and-use.md#models-22): Keeping test questions secret prevents models from being trained on them, but makes it harder for developers to trust that the test is fair.

<a id="models-35"></a>

## models-35: Telling banned uses of a model from permitted ones

A permitted model can still be used for banned work, such as weapons work or AI research. Monitoring catches this only if it can tell banned use from allowed use. A rule about a topic may be easier to enforce than a rule about purpose: blocking everything about cybersecurity is simpler than blocking only what is used for attacks. The same request may be allowed in one setting and banned in another, and one source says such decisions need judgement calls. Users or models may also disguise their work to trick a classifier. One source thinks a classifier could miss many banned requests and still be useful, because effective violations would likely take many requests and finding even one would matter. Flagged requests would still need checking, for example by human inspectors.

**What progress would look like.** A published test of a monitor on openly banned and disguised requests mixed with ordinary use, with misses and false alarms.

**Status: Started.** Anthropic's Clio, described in Cankaya's A System Overview for Near-Term, Low-Trust AI Compute Verification (2026), detects coordinated misuse but is not tied to automatic enforcement. No published miss and false-alarm rates were found for disguised, treaty-banned requests.

**Bears on:** compliance

**Read first**

- [Mechanisms to Verify International Agreements About AI Development](https://arxiv.org/abs/2506.15867) · Scher, Thiergart, 2024

**Also raised or discussed in**

- [A System Overview for Near-Term, Low-Trust AI Compute Verification](https://www.lesswrong.com/posts/fgvmKqRGvBteKeDoc/a-system-overview-for-near-term-low-trust-ai-compute) · Cankaya, 2026
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](https://arxiv.org/abs/2511.10783) · Scher, Abeyta et al., 2025
- [Flexible Hardware-Enabled Guarantees, Part I: Overview](https://arxiv.org/abs/2506.15093) · Petrie, Aarne, Ammann, Dalrymple, 2025
- [Flexible Hardware-Enabled Guarantees, Part III: International Security Applications](https://arxiv.org/abs/2506.15100) · Aarne, Petrie, 2025
- [Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981) · Reuel, Bucknall et al., 2025
- [Verification Plan (AI 2040)](https://ai-2040.com/supplements/verification-plan) · Dean, 2026
- [Verification for International AI Governance](https://aigi.ox.ac.uk/publications/verification-for-international-ai-governance/) · Harack, Trager, … Awad et al., 2025
- [Verifying Restrictions on Frontier AI Research](https://arxiv.org/abs/2606.28694) · Scher, 2026
- Workshop · J.P., 2026, community discussion paper

**Related problems**

- [Proving that all use of a deployed model is monitored for violations](models-and-use.md#models-14): Monitoring needs both: it must reach all use, and it must recognize banned use.
