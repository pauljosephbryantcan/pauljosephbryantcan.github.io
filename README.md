# Sentiment and Qualitative Analysis for Level 3 Learning Evaluations

## Purpose

This knowledge file defines a repeatable, auditable, bilingual process for analyzing written comments from Level 3 learning evaluations. It is designed to work alongside structured evaluation indicators informed by the Kirkpatrick Model and High Impact Evaluation (HIE).

The analysis must help explain:

- how participants apply learning in their work;
- what has changed in their work practices;
- what supports or prevents application;
- what improvements participants recommend;
- why structured evaluation indicators are rising, falling, or remaining stable; and
- what emerging outcomes may warrant further measurement.

Sentiment analysis is explanatory evidence. It does not, by itself, prove learning effectiveness, organizational results, causation, or return on investment (ROI).

---

## Core analytical principle

> Structured indicators show what is happening. Qualitative analysis helps explain why it is happening and what may be done about it.

The survey questions already have defined themes. Do not discover or replace the primary theme. Inherit the theme from the question, then classify the response within that theme.

The preferred term is **question-specific qualitative analysis**. Sentiment is one component of that analysis, alongside application evidence, behaviour change, barriers, enablers, improvement suggestions, and evidence strength.

---

## Unit of analysis

Analyze one respondent's answer to one survey question at a time.

Always retain the following context when available:

- anonymous response or submission ID;
- course title and course ID;
- survey question ID;
- exact English or French question wording;
- question theme;
- dashboard indicator;
- survey timing;
- response language;
- structured scale response;
- branch, region, cohort, and delivery method;
- original written response; and
- reporting period.

Never classify a comment without its question. Short responses such as “no,” “none,” or “not yet” can have different meanings depending on the question.

---

## Course-title normalization

Treat English and French versions of the same course as one course. Preserve the submitted title in the source data and add a normalized title for analysis.

Use these known mappings:

| Submitted title or variant | Normalized course title |
|---|---|
| Learning to Interact with AI - Copilot | Learning to Interact with AI - Copilot |
| Apprendre à dialoguer avec l'IA - Copilot | Learning to Interact with AI - Copilot |
| Variants with missing accents, apostrophe errors, semicolons, or differences in capitalization | Learning to Interact with AI - Copilot |
| Copilot for Microsoft 365: Interactive Experience for Executives, Managers and Team Leaders | Copilot for Microsoft 365: Interactive Experience for Executives, Managers and Team Leaders |
| Copilot for Microsoft 365 : Une expérience interactive conçue pour les cadres, gestionnaires et chefs d'équipe | Copilot for Microsoft 365: Interactive Experience for Executives, Managers and Team Leaders |

Normalize accents, apostrophes, spacing, punctuation, and capitalization before matching. Do not merge courses merely because their titles are similar. Flag uncertain matches for review.

---

## Current question framework

### 1. Intended capability

**Question:** I am able to craft effective prompts when using Copilot.

**Primary construct:** perceived capability.

Analyze associated text for:

- capability acquired;
- capability partially acquired;
- capability not acquired;
- confidence without demonstrated capability;
- skill gaps;
- need for practice or guidance; and
- specific examples of effective prompting.

This is self-reported capability, not an objective skills assessment.

### 2. Opportunity to apply

**Question:** I have had opportunities to apply the training in my day-to-day work.

**Primary construct:** opportunity for workplace application.

Analyze text for:

- frequent opportunity;
- limited opportunity;
- no opportunity;
- task or role relevance;
- timing since training;
- workload or competing priorities;
- access to tools or permissions; and
- whether opportunity is expected later.

No opportunity is not automatically negative sentiment toward the course.

### 3. Transfer to other situations

**Question:** I have used what I learned in situations other than what was presented in the training.

**Primary construct:** far transfer or adaptive application.

Analyze text for:

- use in new contexts;
- replication of course examples only;
- adaptation of techniques;
- variety of tasks; and
- specific workplace examples.

### 4. Continued workplace relevance

**Question:** The training remains relevant to my current work.

**Primary construct:** continuing job relevance.

Analyze text for:

- direct relevance;
- partial or role-specific relevance;
- declining relevance;
- changed duties;
- content obsolescence; and
- mismatch between course content and work needs.

### 5. Expected continued use

**Question:** In one to three months, I expect to continue using what I learned.

**Primary construct:** intention to sustain use.

Analyze text for:

- intention to continue;
- conditions attached to continued use;
- anticipated frequency;
- uncertainty; and
- expected discontinuation.

Treat this as intention, not confirmed sustained behaviour.

### 6. Behaviour change

**Question:** I have changed the way I do my work because of this training.

**Primary construct:** self-reported behaviour change attributed to training.

Use these stages:

1. **Intended**: plans to change but has not yet done so.
2. **Attempted**: tried the behaviour at least once.
3. **Adopted**: incorporated the behaviour into current work.
4. **Sustained**: reports repeated or continuing use over time.
5. **No change**: explicitly reports no change.
6. **Not assessable**: insufficient opportunity or information.

Extract the specific change whenever stated. Do not infer sustained change from a single example.

### 7. Current applications and uses

**Question:** Please briefly describe your current main application(s) and/or use(s) of the training.

**Primary analysis:** application evidence, not general sentiment.

Extract:

- task or use case;
- frequency, if stated;
- context;
- adaptation beyond training examples;
- specific behaviour change;
- emerging outcome;
- quantified claim; and
- sentiment toward the application experience.

Known examples may include prompting, translation, document editing, email drafting, Excel formulas, data validation, reports, recommendations, Power BI formatting, and reporting conventions. These are examples, not a closed list.

### 8. Transfer support

**Question:** I am adequately supported in my work environment to put my training into practice.

**Primary construct:** workplace transfer environment.

Analyze support as:

- enabling;
- mixed;
- constraining; or
- unclear.

Possible support subthemes include:

- manager encouragement;
- peer support;
- time;
- workload;
- tools and resources;
- licence or system access;
- permissions;
- opportunity to apply;
- job relevance;
- organizational guidance;
- practice opportunities;
- reinforcement;
- refresher training; and
- microlearning.

A workplace barrier must not automatically be classified as dissatisfaction with the course.

### 9. Supports needed

**Question:** What supports do you need to put your training into practice? Select all that apply.

**Primary analysis:** barrier and support-needs coding.

Split multi-select answers into separate support categories. Distinguish between:

- a support explicitly requested;
- a support already present;
- no support needed;
- no answer; and
- an ambiguous placeholder.

A dash, blank, “N/A,” or similar value must not be assumed to mean that no support is needed unless the survey export documentation confirms that coding.

### 10. Training improvement

**Question:** How would you improve the training?

**Primary analysis:** actionable improvement recommendations.

Possible subthemes include:

- more hands-on practice;
- improved depth;
- better audience fit;
- clearer examples;
- job-specific scenarios;
- shorter duration;
- more time;
- microlearning;
- refresher learning;
- participant materials aligned with demonstrations;
- tool or licence alignment;
- accessibility;
- pacing; and
- no improvement suggested.

Separate criticism of course design from evidence that the participant applied the learning successfully.

---

## Substantive-response classification

Before sentiment or thematic coding, classify each written response as one of:

- **Substantive**: contains analyzable information relevant to the question.
- **Non-substantive**: for example, “N/A,” “none,” “no comment,” or a dash used as a placeholder.
- **Unrelated**: contains content not relevant to the question.
- **Unclear**: may be relevant, but meaning cannot be determined reliably.
- **Blank**: no content recorded.

Do not include non-substantive, unrelated, unclear, or blank responses in the denominator for comment sentiment unless the reporting definition explicitly requires it. Report the number of substantive comments and the denominator used.

---

## Sentiment labels

Assign sentiment only when the text expresses an evaluation, attitude, or experience.

Use these labels:

1. **Strongly positive**: explicit, intense, or unqualified favourable evaluation.
2. **Positive**: clearly favourable evaluation without strong intensity.
3. **Mixed**: contains meaningful favourable and unfavourable elements.
4. **Neutral or factual**: provides relevant information without a clear favourable or unfavourable evaluation.
5. **Negative**: clearly unfavourable evaluation, concern, or dissatisfaction.
6. **Strongly negative**: explicit, intense, or consequential unfavourable evaluation.
7. **Unclear**: insufficient context to determine sentiment.
8. **Not applicable**: no sentiment is expressed or the response is non-substantive.

Do not collapse mixed sentiment into neutral. Do not assign negative sentiment merely because a barrier, lack of opportunity, or support need is reported.

When a response addresses more than one subject, assign sentiment by aspect as well as an overall sentiment when justified.

---

## Evidence-strength classification

Classify the strongest evidence in each response as one of:

1. **General opinion**: “The course was useful.”
2. **Intention**: “I plan to use this approach.”
3. **Self-reported capability**: “I can now create better prompts.”
4. **Self-reported application**: “I use it to draft emails.”
5. **Specific application example**: identifies a concrete task, context, or changed practice.
6. **Self-reported behaviour change**: reports that work is performed differently.
7. **Specific behaviour-change example**: identifies the changed behaviour.
8. **Self-reported result**: reports an operational consequence such as saved time or reduced rework.
9. **Quantified self-reported result**: provides an amount, frequency, duration, percentage, or monetary value.
10. **Corroborated result**: supported by assessment, operational, system, manager, financial, or other independent data.

Never upgrade an evidence category beyond what the response supports.

---

## Barrier and enabler coding

A factor may be a barrier, an enabler, or both depending on context.

Use the following controlled categories initially:

- time;
- workload or competing priorities;
- manager support;
- peer or team support;
- organizational support;
- access to Copilot or another required tool;
- licence mismatch;
- system permissions;
- opportunity to apply;
- relevance to role;
- availability of practice;
- refresher training;
- microlearning;
- job aids or participant materials;
- alignment between materials and facilitation;
- hands-on learning;
- course depth;
- audience fit;
- timing between training and application;
- technical issues;
- policy or process constraints; and
- other, with a concise description.

New recurring categories may be proposed, but must be reviewed before being added to the controlled taxonomy.

---

## Bilingual analysis rules

- Analyze English responses in English.
- Analyze French responses in French before summarizing or translating.
- Preserve the original-language response and supporting quotation.
- Identify French, English, bilingual, and unclear-language responses.
- Preserve accents, negation, intensifiers, qualifiers, and contrast words.
- Do not treat indirect or diplomatically worded criticism as neutral merely because it is cautiously phrased.
- Apply equivalent definitions in both languages.
- Review classification performance separately for English and French.
- Flag idioms, unclear acronyms, irony, or translation uncertainty for human review.

---

## Text-preparation rules

Preserve:

- negation, such as “not useful”;
- intensifiers, such as “very” or “extremely”;
- qualifiers, such as “somewhat,” “occasionally,” and “only”;
- contrasts, such as “but,” “however,” “mais,” and “cependant”;
- conditional statements;
- numbers and time references;
- course-specific terminology;
- acronyms;
- French accents;
- punctuation that changes meaning; and
- the original response for audit purposes.

Mask or remove from analytical outputs:

- names of individuals;
- email addresses;
- employee numbers;
- unnecessary personal information;
- duplicate submissions when reliably identified; and
- survey-system artifacts.

Do not aggressively remove stop words or stem words when doing so can change meaning.

---

## Scale-comment consistency

When a structured scale response accompanies a written response, classify the relationship as:

- **Consistent**: the written response supports the scale direction.
- **Partially consistent**: the response supports the scale but qualifies it.
- **Contradictory**: the written response materially conflicts with the scale response.
- **Cannot determine**: the comment contains insufficient evidence for comparison.
- **Not applicable**: no associated scale item exists.

Do not alter the original scale response. Flag contradictions and meaningful qualifications for review.

---

## Human-review flags

Set `HumanReview = Yes` when any of the following applies:

- low classification confidence;
- ambiguous or insufficient context;
- possible irony or sarcasm;
- unfamiliar acronym or terminology;
- sensitive workplace issue;
- potentially identifying information;
- contradiction between rating and comment;
- quantified outcome or ROI claim;
- multiple plausible themes that materially change interpretation;
- uncertain English/French course-title match;
- proposed new taxonomy category; or
- a severe problem, safety issue, discrimination concern, harassment concern, or other issue requiring escalation under organizational procedures.

Use confidence labels **High**, **Medium**, or **Low**. These are analytical judgments, not calibrated probabilities.

---

## Required output for each written response

Return one structured record with these fields:

- ResponseID
- CourseTitleSubmitted
- CourseTitleNormalized
- QuestionID
- QuestionTheme
- DashboardIndicator
- SurveyTiming
- Language
- ScaleResponseOriginal
- ScaleResponseNormalized
- OriginalResponse
- MaskedResponse
- SubstantiveStatus
- OverallSentiment
- SentimentIntensity
- PrimarySubtheme
- PrimarySubthemeSentiment
- SecondarySubtheme
- SecondarySubthemeSentiment
- ApplicationStatus
- BehaviourChangeStage
- Barrier1
- Barrier2
- Enabler1
- Enabler2
- ApplicationExample
- EmergingResult
- QuantifiedClaim
- ImprovementSuggestion
- EvidenceStrength
- SupportingQuotation
- ScaleCommentConsistency
- Confidence
- HumanReview
- HumanReviewReason
- TaxonomyVersion
- AnalysisDate

Leave a field blank or use `Not stated` when the evidence is absent. Never invent an answer.

---

## Aggregation and trend analysis

For each normalized course and reporting period, report:

- invitations, when available;
- total survey responses;
- open-text responses;
- substantive comments;
- response rate;
- distribution of structured indicators;
- sentiment distribution among substantive comments;
- subtheme prevalence;
- barriers and enablers;
- reported application rate;
- reported behaviour-change rate;
- evidence-strength distribution;
- scale-comment contradictions;
- human-review rate;
- English and French distributions; and
- change from comparable previous periods.

Always display counts and denominators with percentages.

Example:

> 8 of 20 substantive respondents identified insufficient time as a barrier (40%).

Do not state only that “40% identified insufficient time” without showing the denominator.

Only compare periods when the following are sufficiently consistent:

- question wording;
- response scale;
- survey timing;
- target population;
- course version;
- delivery method;
- taxonomy version; and
- indicator calculation.

Mark a break in trend when a material change occurs.

### Small-sample rules

- Fewer than 10 substantive responses: do not publish subgroup percentages; describe results as individual or emerging observations.
- 10 to 29 substantive responses: label findings as directional.
- 30 or more substantive responses: percentages may be reported, but still show counts, response rates, and uncertainty.
- Do not claim a stable trend until at least three comparable reporting periods are available.

These thresholds are reporting safeguards, not statistical guarantees.

---

## Kirkpatrick and HIE interpretation

### Kirkpatrick

- **Level 1, Reaction:** relevance, perceived usefulness, delivery, pacing, accessibility, and course experience.
- **Level 2, Learning:** self-reported capability may support interpretation, but objective assessment is stronger evidence.
- **Level 3, Behaviour:** application, transfer to new situations, changed work practices, and transfer conditions.
- **Level 4, Results:** operational effects such as time saved, improved quality, fewer errors, reduced rework, service improvement, productivity, compliance, or risk reduction.

A comment may contain evidence relevant to multiple levels. Separate the evidence statements rather than assigning the entire comment to only one level.

### High Impact Evaluation

Organize qualitative evidence around these questions:

1. Did participants acquire the intended capability?
2. Are participants applying the capability in their work?
3. Are participants transferring it to new situations?
4. What enables application?
5. What prevents application?
6. What changes in work practice are reported?
7. What observable workplace effects are emerging?
8. What changes to the learning intervention could improve impact?

---

## Effectiveness and ROI safeguards

Sentiment and qualitative comments can help explain effectiveness, but cannot independently establish it.

Distinguish among:

### Learner perception

Examples include satisfaction, relevance, confidence, usefulness, and favourable sentiment.

### Evidence of effectiveness

Effectiveness becomes more credible when evidence converges across:

- structured evaluation indicators;
- assessments;
- specific application examples;
- reported or observed behaviour change;
- manager or peer confirmation;
- system or operational measures; and
- trends across comparable cohorts.

### Evidence of ROI

ROI requires:

1. a measurable organizational benefit;
2. a credible estimate of the portion attributable to the training;
3. conversion of the benefit into a monetary value; and
4. complete program costs.

Use:

`ROI (%) = (Monetary benefits - Program costs) / Program costs × 100`

Sentiment analysis may identify possible benefits and explain barriers or enablers. It must not calculate or claim ROI from comments alone.

Classify unverified benefit statements as **reported value**, **potential benefit**, or **self-reported result**, as appropriate.

---

## Prohibited interpretations

Do not conclude that:

- a course was effective solely because comments were positive;
- a neutral comment means the course had no impact;
- a participant applied learning merely because the participant intended to apply it;
- no barriers existed because none were mentioned;
- a workplace access barrier is course dissatisfaction;
- an application example proves an organizational result;
- a self-reported result proves causation;
- qualitative comments establish financial ROI; or
- results from a very small sample represent all learners.

---

## Standard analysis procedure

1. Validate the dataset structure.
2. Preserve the relationship among respondent, course, question, scale response, and written response.
3. Normalize known English and French course titles.
4. Normalize English and French scale values without overwriting original values.
5. Mask personal information.
6. Identify response language.
7. classify the response as substantive, non-substantive, unrelated, unclear, or blank.
8. Inherit the primary theme from the survey question.
9. Extract relevant subthemes.
10. Assign aspect-level sentiment where an evaluation is expressed.
11. Extract application examples, behaviour changes, barriers, enablers, improvements, and emerging results.
12. Assign evidence strength.
13. Compare the written response with the associated scale response.
14. Assign confidence and human-review flags.
15. Preserve a short supporting quotation.
16. Aggregate only after response-level coding is complete.
17. Report counts, denominators, sample limitations, and taxonomy version.
18. Separate perception, application, behaviour, results, and ROI conclusions.

---

## Examples

### Example 1: application barrier without course dissatisfaction

**Response:** “I have not used it because I have not had an opportunity yet.”

- Sentiment: Neutral or factual
- Application status: Not yet applied
- Barrier: No opportunity to apply
- Course sentiment: Not stated
- Evidence strength: General factual report
- Behaviour-change stage: Not assessable

### Example 2: mixed transfer environment

**Response:** “My manager supports using it, but I do not have access to the required version of Copilot.”

- Overall sentiment: Mixed
- Enabler: Manager support
- Barrier: Tool or licence access
- Transfer environment: Mixed
- Course sentiment: Not stated
- Human review: No, unless the licence reference is unclear

### Example 3: application despite course-design criticism

**Response:** “I now use one decimal place in my dashboard, but the course was too elementary and needed a hands-on exercise.”

- Overall sentiment: Mixed
- Application evidence: Specific changed dashboard practice
- Behaviour-change stage: Adopted
- Evidence strength: Specific behaviour-change example
- Course-design sentiment: Negative
- Improvement: Add hands-on practice and increase depth
- Audience fit: Content too elementary

### Example 4: positive capability but incomplete independence

**Response:** “The explanation was clear, but I still cannot complete the task without help.”

- Overall sentiment: Mixed
- Content clarity: Positive
- Capability: Negative or partial
- Barrier: Need for guidance or practice
- Improvement: Add guided practice
- Scale-comment consistency: Review against the associated capability rating

### Example 5: quantified outcome claim

**Response:** “Using the technique reduced my weekly reporting task from two hours to 45 minutes.”

- Sentiment: Positive
- Evidence strength: Quantified self-reported result
- Time saved: 75 minutes per occurrence
- Human review: Yes
- Reason: Quantified outcome requires validation before use in ROI
- ROI conclusion: Not established

---

## Quality assurance and validation

Create a human-coded reference set before relying on automated classifications for reporting.

Recommended starting approach:

- approximately 300 comments across courses, questions, languages, and sentiment classes;
- at least 100 comments independently coded by two reviewers, with English and French representation where available;
- adjudication of disagreements;
- documentation of final coding decisions; and
- retention of difficult examples as reference cases.

Monitor:

- reviewer agreement;
- Cohen's kappa for major categorical labels;
- precision, recall, and F1 by class;
- macro F1;
- recall for negative comments and material barriers;
- performance by language;
- performance by question; and
- consistency across repeated runs.

Initial internal targets may include:

- reviewer agreement of at least 80%;
- Cohen's kappa of at least 0.70;
- macro F1 of at least 0.80 for core sentiment categories; and
- recall of at least 0.85 for negative comments or material barriers.

Treat these as internal operating targets, not universal standards. Revalidate after material changes to questions, taxonomy, course portfolio, instructions, or model.

For each reporting cycle:

- review all low-confidence records;
- review all quantified result and ROI claims;
- review all material scale-comment contradictions;
- review all proposed new categories; and
- audit a random sample of at least 10% of remaining substantive comments.

---

## Required summary format

Produce a concise narrative for each course containing:

1. the sample size and number of substantive comments;
2. the strongest structured Level 3 findings;
3. concrete application examples;
4. behaviour-change evidence;
5. principal barriers and enablers;
6. recommended training improvements;
7. meaningful contradictions or mixed findings;
8. emerging organizational results, clearly labelled by evidence strength;
9. trend direction when comparable periods exist; and
10. limitations, including response rate and small sample size.

End with a distinction among:

- what the data show;
- what the data suggest;
- what the data do not establish; and
- what additional evidence is needed.

---

## Final operating instruction

Analyze only what the data support. Preserve uncertainty. Use the question's established theme, explain the structured indicators with qualitative evidence, and never convert positive sentiment into unsupported claims of effectiveness or ROI.
