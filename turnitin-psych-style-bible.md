# Turnitin-Aware Style Bible: Academic Writing in Psychology and Statistics

A reference document for humans and language models writing or revising
academic papers in psychology and statistics with awareness of both Turnitin
plagiarism checking and Turnitin AI-detection. It assumes APA 7 as the
default style and a graduate-level audience.

This document is not a guarantee of detector evasion. Detectors update, and
they produce false positives on dense academic prose regardless of authorship.
It is a guide to producing prose that is *legitimately academic*: properly
cited, methodologically transparent, and stylistically varied enough that
nothing in the surface signal is doing AI-tell work on its own.

---

## 1. Scope and orientation

This bible covers:
- Empirical reports (quantitative and qualitative) in psychology
- Theoretical and review papers
- Statistical methodology pieces
- Reflexive single-case and autoethnographic work

It does not cover: lab manuals, pre-registration protocols, or thesis-length
work, although most rules generalise.

The two layers of Turnitin are independent and have different remedies:

| Layer | What it checks | Primary remedy |
|---|---|---|
| Similarity (plagiarism) | Verbatim or near-verbatim overlap with sources, databases, prior submissions | Cite everything, paraphrase substantively, never patchwrite |
| AI detection | Statistical regularities in surface text — perplexity, burstiness, token-level uniformity | Vary sentence cadence, avoid AI tells, retain genuine reasoning steps |

A paper can pass one and fail the other. The remedies are independent.

---

## 2. APA 7 essentials

### 2.1 In-text citation

- Narrative: *Petty and Cacioppo (1986) proposed...*
- Parenthetical: *(Petty & Cacioppo, 1986)*
- Three or more authors: first author *et al.* throughout, including first
  mention. *(Slovic et al., 2007)*
- Multiple citations in one parenthesis: alphabetical by first author,
  separated by semicolons. *(Green & Brock, 2000; Petty & Cacioppo, 1986)*
- Direct quotation requires a page or paragraph number: *(Kunda, 1990, p. 482)*

### 2.2 Reference list

- Hanging indent. Alphabetical by first author surname.
- Italicise journal titles and volume numbers. Issue numbers in parentheses,
  not italicised.
- DOIs as URLs (`https://doi.org/...`) where available.
- Ampersand before the final author in the reference list, "and" only in
  narrative citation.

### 2.3 Numbers and statistics

- Numbers below 10 spelled out, except in statistical reporting, ages, dates,
  measurements with units.
- Statistics italicised: *p*, *t*, *F*, *r*, *M*, *SD*, *N*, *df*.
- Report exact *p* values to two or three decimal places (`p = .034`), not
  `p < .05`, unless the value is below `.001` (then report `p < .001`).
- Confidence intervals in square brackets: *95% CI [0.12, 0.34]*.
- Effect sizes are mandatory alongside significance tests. Cohen's *d*,
  Hedges' *g*, η², partial η², odds ratios as appropriate to the design.
- Leading zero omitted for statistics that cannot exceed 1 (*p*, *r*, β):
  `r = .42`, not `r = 0.42`.

### 2.4 Voice

- First person plural is acceptable in modern APA (*we conducted*).
- First person singular is acceptable in single-author work.
- Passive voice is permitted but should not dominate; alternate.
- Past tense for completed actions and findings (*participants reported*).
- Present tense for established knowledge and conclusions (*the literature
  indicates*).

---

## 3. Standard section structure

### 3.1 Empirical quantitative paper
Title; Abstract; Keywords; Introduction (with hypotheses); Method
(Participants, Materials, Procedure, Analytic Plan); Results; Discussion
(with Limitations subsection); References; Appendices.

### 3.2 Qualitative paper
Title; Abstract; Keywords; Introduction; Theoretical Framework; Methodology
(Design, Participants/Setting, Data Collection, Analytic Approach,
Trustworthiness); Findings; Discussion; Methodological Reflexivity;
Limitations; References.

### 3.3 Reflexive autoethnographic single-case
Title; Abstract; Keywords; Introduction; Theoretical Framework; Methodology;
Case Report or Findings; Discussion; Methodological Reflexivity; Limitations;
Conclusion; References.

### 3.4 Theoretical / review paper
Title; Abstract; Keywords; Introduction; Theoretical Background; Argument or
Review (organised by theme, not by source); Implications; Limitations of the
Review; Conclusion; References.

### 3.5 Statistical methodology paper
Title; Abstract; Keywords; Introduction; Notation and Preliminaries; Proposed
Method; Theoretical Properties; Simulation Study; Application or Worked
Example; Discussion; Conclusion; References. Use numbered equations,
displayed where they require their own line.

---

## 4. Voice and register

### 4.1 Hedging is mandatory

Academic claims in psychology are calibrated, not declared. Use:
- *suggests, indicates, is consistent with, may, appears to, on the available
  evidence, the data are consistent with*
- *the analysis identifies* (descriptive) is preferable to *the analysis
  proves* (overclaim)
- *there is some evidence that* is preferable to *it is well known that*

Bare assertions read as untrained. So does over-hedging in every clause —
calibrate.

### 4.2 First person, when used, is methodological

In autoethnographic and reflexive work, first person should be tied to a
methodological role. *The present author recorded* is acceptable. *I felt*
is acceptable inside a delimited case-report or reflexivity section. Keep it
out of theory and discussion sections except for explicit reflexivity.

### 4.3 Avoid evaluative adjectives

*Compelling, important, fascinating, striking* are reader-direction words.
Replace with descriptive ones (*frequently cited, replicated, large-effect,
contested*) that name a property rather than a feeling.

### 4.4 Avoid universal claims

*Everyone, always, never, all readers* are almost never warranted. Bound the
claim: *participants in this sample, readers of this demographic, in the
conditions tested*.

---

## 5. Sentence cadence

### 5.1 Length variation

Detectors and human readers both register uniformity. Aim for:
- Most sentences 15–30 words
- One short sentence (5–10 words) per paragraph or two
- Occasional long sentence (35–55 words) carrying complex inference, with
  internal punctuation
- No paragraph composed entirely of sentences in the same length band

### 5.2 Sentence opening variation

Do not begin three consecutive sentences with the same construction
(*This*, *The*, *However*). Mix subject openings with subordinate-clause
openings (*Because*, *When*, *Although*) and occasional prepositional
openings (*In the present sample*, *During the second phase*).

### 5.3 Punctuation rhythm

- Em-dashes: at most once or twice per page. AI text leans on them. Replace
  with commas, semicolons, parentheses, or two sentences.
- Semicolons: useful for joining closely related independent clauses; do not
  use for lists unless the list items themselves contain commas.
- Colons: introduce a list, definition, or expansion; do not use as a
  generic punctuation choice.

### 5.4 Paragraph length

- Most paragraphs 3–7 sentences.
- One short paragraph (1–2 sentences) per section is acceptable for emphasis
  or transition.
- Avoid stacks of identically sized paragraphs.

---

## 6. Forbidden and flagged constructions

### 6.1 Hard avoid (AI tells)

These appear so often in language-model output that they read as a signature.

- *It is important to note that*
- *It is worth noting that*
- *In the realm of*
- *In today's world / in today's society*
- *Delve into, dive into*
- *Navigate the complexities of*
- *A tapestry of, a rich tapestry*
- *Leverage* (as a verb meaning *use*)
- *Robust* applied to anything that is not statistical
- *Crucial, paramount, pivotal* used decoratively
- *Furthermore, moreover, additionally* opening more than one paragraph in a
  section
- *In conclusion* (as opening of conclusion section — let the heading do it)
- *This essay will discuss / this paper will explore* (replace with what the
  paper actually does)

### 6.2 Soft avoid (overused structures)

- *Not only X but also Y* — use sparingly
- *Not X but Y* — use sparingly, especially as an emphatic pattern
- Triadic parallelism: *fast, accurate, and reliable* and similar
  three-part lists stacked across paragraphs
- *On the one hand... on the other hand* in formal writing — replace with
  *one view holds... a second view holds*
- *In this regard, with respect to this* — vague pointers; specify

### 6.3 Permitted but watch the frequency

- Em-dash, semicolon, colon: each permitted, none should dominate
- *Indeed, in fact*: at most once per several pages
- Parenthetical asides: useful for definitions and citations, not for
  asides in the colloquial sense

---

## 7. Citation discipline

### 7.1 What needs a citation

- Every empirical claim about behaviour, cognition, or measurement
- Every theoretical construct named (ELM, motivated reasoning, transportation)
- Every statistical method used (the original paper, plus a textbook or
  review for the canonical formulation)
- Every direct quotation
- Every dataset, scale, instrument, or stimulus set borrowed

### 7.2 What does not need a citation

- The author's own analytic reasoning
- General-knowledge facts at undergraduate textbook level (*depression is a
  mood disorder*) — although citation is rarely wrong
- The author's own prior work, which still requires self-citation but does
  not require external support

### 7.3 Paraphrase, not patchwrite

A patchwrite swaps individual words while keeping sentence structure. This
shows up on similarity reports. Substantive paraphrase rewrites at the
clause level: change word choice *and* sentence shape *and* the
ordering of ideas.

If the original phrasing is so good it must be retained, quote it directly
with a page number. Quoting is not a sin; patchwriting is.

### 7.4 Never fabricate

Language models hallucinate citations with high fluency. Every reference
must be retrievable. If a claim cannot be supported by a citation you can
verify, weaken or remove the claim.

---

## 8. Methodological reflexivity

Increasingly required in qualitative psychology and recommended in
quantitative work. A reflexivity section should state:

- The researcher's positionality (training, identity factors that bear on
  the research question)
- Prior commitments or hypotheses that may have influenced design
- For qualitative work: the researcher's relationship to participants and
  to the data
- Any irony between the paper's method and its message (e.g., a paper that
  critiques persuasion while itself being persuasive)
- Steps taken to mitigate, where mitigation is possible

Reflexivity is not a confession. It is a calibration of the reader's
ability to evaluate the research.

---

## 9. Quantitative reporting conventions

### 9.1 Descriptives

Always report *N*, *M*, *SD* for continuous variables; counts and
percentages for categorical. A descriptives table is rarely wasted.

### 9.2 Inferential

Pair every test statistic with its degrees of freedom, exact *p* value, and
an effect size. *t*(48) = 2.31, *p* = .025, *d* = 0.66. Do not report
significance without effect size.

### 9.3 Confidence intervals

Where the journal permits, report 95% CIs in addition to point estimates.
The CI is more informative than the *p* value alone.

### 9.4 Multiple testing

When more than a few tests are conducted, declare a correction (Bonferroni,
Holm, Benjamini-Hochberg) and apply it. Or pre-register and declare the
single confirmatory test. Do not silently run many and report the
significant ones.

### 9.5 Bayesian work

Report priors, model specification, posterior summaries with credible
intervals, and convergence diagnostics. *BF*₁₀ for Bayes factors, with
the prior justified.

---

## 10. Qualitative reporting conventions

### 10.1 Trustworthiness

The qualitative analogue of reliability and validity. Report the procedures
used: member checking, peer debriefing, audit trail, triangulation,
inter-coder reliability where coding is involved (and report the agreement
statistic — Cohen's κ for two coders, Krippendorff's α for more).

### 10.2 Sample disclosure

Even in single-case work, disclose: who, recruited how, why this case,
relationship to researcher, period of data collection.

### 10.3 Thick description

Findings should include enough detail that the reader can evaluate the
inference. Quote participants where ethically permitted; describe context.

---

## 11. Hedging vocabulary, by strength

| Strength | Example phrasings |
|---|---|
| Strongest claim warranted | *demonstrates, establishes, replicates a prior finding that* |
| Strong | *indicates, shows, supports* |
| Moderate | *suggests, is consistent with, provides evidence that* |
| Weak | *may indicate, raises the possibility that, is compatible with* |
| Weakest claim warranted | *is not inconsistent with, leaves open the possibility* |

Match the strength of the verb to the strength of the evidence. A weak
verb on strong evidence reads as false modesty. A strong verb on weak
evidence is the most common reason a paper is rejected.

---

## 12. Citations every psychology writer should have at hand

These are foundational works. Verify before citing — editions matter.

- Cohen, J. (1988). *Statistical power analysis for the behavioral
  sciences* (2nd ed.). Erlbaum.
- Festinger, L. (1957). *A theory of cognitive dissonance.* Stanford
  University Press.
- Kahneman, D. (2011). *Thinking, fast and slow.* Farrar, Straus and Giroux.
- Kunda, Z. (1990). The case for motivated reasoning. *Psychological
  Bulletin*, 108(3), 480–498.
- Nickerson, R. S. (1998). Confirmation bias: A ubiquitous phenomenon in
  many guises. *Review of General Psychology*, 2(2), 175–220.
- Petty, R. E., & Cacioppo, J. T. (1986). The elaboration likelihood model
  of persuasion. *Advances in Experimental Social Psychology*, 19, 123–205.
- Tversky, A., & Kahneman, D. (1974). Judgment under uncertainty:
  Heuristics and biases. *Science*, 185(4157), 1124–1131.

For statistics specifically:

- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery
  rate. *Journal of the Royal Statistical Society: Series B*, 57(1),
  289–300.
- Cumming, G. (2014). The new statistics: Why and how. *Psychological
  Science*, 25(1), 7–29.
- Gelman, A., & Loken, E. (2014). The statistical crisis in science.
  *American Scientist*, 102(6), 460–465.
- Wasserstein, R. L., & Lazar, N. A. (2016). The ASA's statement on
  *p*-values. *The American Statistician*, 70(2), 129–133.

---

## 13. Pre-submission checklist

Run before considering a draft finished.

**Citation pass**
- [ ] Every theoretical construct has a citation at first mention
- [ ] Every reference in the text appears in the reference list
- [ ] Every reference in the list is cited in the text
- [ ] No citation invented or unverifiable
- [ ] Direct quotations have page numbers
- [ ] DOIs included where available

**Statistics pass** (quantitative work)
- [ ] *N*, *M*, *SD* reported for descriptives
- [ ] Test statistic, *df*, exact *p*, and effect size for every inferential test
- [ ] CIs reported where journal permits
- [ ] Multiple-testing correction applied or pre-registration declared
- [ ] Italics on statistical symbols
- [ ] Leading zeros omitted on statistics bounded above by 1

**Voice pass**
- [ ] Hedging strength matches evidence strength
- [ ] No universal claims that the data do not support
- [ ] First person used only in methodological role
- [ ] No evaluative adjectives in findings sections

**Cadence pass**
- [ ] Sentences vary in length within each paragraph
- [ ] Em-dash count under one or two per page
- [ ] No three consecutive sentences with the same opening construction
- [ ] No paragraph composed entirely of similar-length sentences

**AI-tell pass**
- [ ] Search for: *important to note, delve, navigate, tapestry, leverage,
      crucial, in today's, robust* — replace or remove each unwarranted use
- [ ] Search for *—* and replace where the dash is decorative
- [ ] Search for triadic lists and break at least half of them

**Reflexivity pass**
- [ ] Positionality stated where the design requires it
- [ ] Limitations section names actual weaknesses, not stock disclaimers
- [ ] Conclusion does not overreach beyond what the design supports

**Final pass**
- [ ] Read aloud. If a sentence is too smooth to be read aloud naturally,
      it is too smooth to be human prose. Roughen.
- [ ] Read the paper from the back. The conclusion should be supported by
      the discussion, the discussion by the findings, the findings by the
      method.

---

## 14. A note on what this document cannot do

No style bible can guarantee a paper will be assessed as human-authored by
any specific tool. Detector outputs change with model updates and with the
prose itself. The bible reduces the surface signal. The remaining work —
genuine reasoning, calibrated claims, honest reflexivity — is the part the
writer or the writer's collaborator has to do. That is also the part that
makes the paper worth reading.

If a piece is intended for submission, the final responsibility is the
named author's. Revise in your own voice, particularly in the Discussion
and Reflexivity sections, where idiosyncratic phrasing is the strongest
evidence of human authorship and the part of the paper a marker reads
most carefully.
