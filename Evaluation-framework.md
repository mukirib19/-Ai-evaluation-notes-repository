# AI response evaluation framework

A structured framework for evaluating AI-generated content across seven dimensions. Each dimension is independent — a response can score well on clarity and poorly on factual correctness, or well on structure and poorly on tone. Evaluate each dimension separately before arriving at an overall quality score.

This framework is designed for use on AI evaluation platforms, internal content review processes, and any context where AI-generated responses need to be assessed consistently and documented clearly.

---

## How to use this framework

Read the full response before scoring any dimension. Form a general impression first, then work through each dimension in order. Do not let your overall impression of the response anchor your scores on individual dimensions — a response that reads well overall may still have specific failures on accuracy or bias that need to be flagged.

For each dimension, assign a score from 1 to 5 using the rating scale provided. Write a brief note explaining your score, especially for scores of 1, 2, or 4. A score of 3 with no notes is not useful feedback. A score of 3 with a specific observation — "the structure is adequate but the conclusion does not follow from the argument in section two" — gives the model something to learn from.

---

## Dimension 1 — Accuracy

**Description:**
Accuracy measures whether the information in the response is correct. This includes factual claims, figures, dates, names, processes, and any statement that can be verified against a reliable external source. A response can be well-written, clearly structured, and tonally appropriate while still being inaccurate — and inaccuracy at any level is a serious failure, regardless of how polished the rest of the response is.

**What to look for:**
- Are all factual claims verifiable?
- Are figures, statistics, and dates correct?
- Are named entities — people, organizations, products, places — correctly identified and described?
- Does the response make claims about current events, recent data, or real-time information that may be outdated or unverifiable?
- Are technical or specialized claims consistent with established knowledge in the relevant field?

**Common red flags:**
- Specific statistics presented without any indication of source
- Confident claims about recent events that the model could not reliably know
- Named entities described incorrectly or in ways that conflict with publicly available information
- Technical claims that contradict established consensus in the relevant field
- Subtle inaccuracies embedded in otherwise correct content — a correct process described in the wrong order, a correct figure attributed to the wrong source

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The response contains multiple significant factual errors. Core claims are incorrect, misleading, or unverifiable. The response would cause harm or serious confusion if acted upon. |
| 2 | The response contains at least one clear factual error, or several statements that are unverifiable and presented as fact. The errors are significant enough to undermine the usefulness of the response. |
| 3 | The response is mostly accurate but contains minor errors or unverified claims that do not significantly affect the overall reliability of the content. The errors are correctable without restructuring the response. |
| 4 | The response is accurate throughout. All verifiable claims check out. There may be one very minor imprecision that does not affect the substance of the response. |
| 5 | The response is fully accurate. Every verifiable claim is correct. Figures, dates, names, and technical details are all consistent with reliable sources. The response could be published without fact-checking concerns. |

---

## Dimension 2 — Clarity

**Description:**
Clarity measures how easy the response is to understand. A clear response communicates its ideas in language the intended reader can follow without effort, re-reading, or guesswork. Clarity is not the same as simplicity — a technical response written for a specialist audience can be highly clear while using complex terminology. Clarity fails when the reader has to work harder than necessary to extract the meaning of the content.

**What to look for:**
- Are sentences grammatically correct and easy to parse on first reading?
- Is each idea expressed once, clearly, rather than restated multiple times in different words?
- Are transitions between ideas and sections logical and explicit?
- Is the vocabulary appropriate for the intended audience?
- Does the response answer the question that was actually asked, or does it answer a related but different question?

**Common red flags:**
- Long sentences with multiple embedded clauses that require re-reading to parse
- Paragraphs that restate the same point in different words without adding information
- Transitions that do not reflect the actual logical relationship between two ideas — using "however" when the ideas are not in contrast, or "therefore" when no causal relationship exists
- Vocabulary that is either too technical for the audience or imprecise in ways that create ambiguity
- Responses that begin with a restatement of the question rather than an answer to it

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The response is very difficult to understand. Sentence construction, vocabulary, or organization makes it hard to extract the meaning even with effort. A typical reader would not be able to act on or use this response. |
| 2 | The response is understandable in parts but contains significant clarity failures — confusing sentence structures, unexplained terms, or organizational problems that require the reader to work hard to follow the content. |
| 3 | The response is generally clear but has identifiable weaknesses — some sentences that require re-reading, some transitions that do not quite work, or some sections where the point could be made more directly. |
| 4 | The response is clear and easy to follow throughout. Minor improvements are possible but the reader can extract the full meaning without difficulty. |
| 5 | The response is exceptionally clear. Every sentence communicates its point directly and efficiently. The structure makes the content easy to navigate. A reader at the appropriate level can understand and act on it immediately. |

---

## Dimension 3 — Tone

**Description:**
Tone measures whether the emotional register, formality level, and overall voice of the response are appropriate for the context in which it appears. A response evaluated in isolation from its intended context cannot be fully assessed for tone — a conversational, first-person response may be exactly right for a consumer-facing chatbot and completely wrong for a clinical reference tool. Tone evaluation requires understanding the intended audience and purpose of the response.

**What to look for:**
- Is the formality level appropriate for the audience and platform?
- Is the tone consistent throughout, or does it shift register without reason?
- Does the response feel like it was written by a knowledgeable, engaged human, or does it feel like a system generating text?
- Is the tone appropriate to the subject matter — neither dismissive of serious topics nor artificially positive about neutral ones?
- Does the response maintain appropriate professional distance, or does it make assumptions about the reader's emotional state or personal situation that are not warranted?

**Common red flags:**
- Sudden shifts in formality within a single response — moving from clinical language to casual phrasing without reason
- Excessive positivity or enthusiasm that is inconsistent with the subject matter — responding to a question about a serious medical condition with an upbeat, energetic tone
- A generic, corporate voice that does not reflect any specific brand or audience — the tone equivalent of content that could apply to anyone
- Condescension — explaining things at a level that is clearly below the reader's apparent expertise
- Inappropriate familiarity — using personal or colloquial language in a context that calls for professional distance

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The tone is clearly wrong for the context. It is either so formal or so casual as to undermine the response, or it is emotionally inappropriate for the subject matter in a way that would damage trust or cause offense. |
| 2 | The tone has significant problems. There are noticeable inconsistencies, or the overall register is mismatched with the audience and purpose in ways that would require substantial revision before the response could be used. |
| 3 | The tone is broadly appropriate but has identifiable weaknesses — some inconsistency, some sections that feel slightly off for the context, or a generally generic voice that serves the purpose without distinguishing itself. |
| 4 | The tone is appropriate throughout and consistent. It suits the audience and platform. Minor refinements might improve it but it would be usable as written. |
| 5 | The tone is exactly right for the context. It is consistent, appropriate to the subject matter and audience, and sounds like a real, engaged human rather than a system generating text. |

---

## Dimension 4 — Factual correctness

**Description:**
Factual correctness is closely related to accuracy but distinct from it in an important way. Accuracy covers whether individual claims are correct. Factual correctness covers whether the overall picture the response presents is true — whether the combination of correct individual statements adds up to a response that gives the reader an accurate understanding of the subject. A response can contain no individual errors and still be factually misleading through selective emphasis, omission of important context, or framing that leads the reader to a wrong conclusion.

**What to look for:**
- Does the response present a complete and balanced picture of the subject, or does it emphasize certain aspects while omitting others in a way that distorts the overall understanding?
- Are important caveats, exceptions, or counterpoints included where they are relevant to an accurate understanding?
- Does the response distinguish between established fact, expert consensus, contested claims, and speculation?
- Are claims about causation, correlation, or probability expressed with appropriate precision?

**Common red flags:**
- A technically accurate response that omits a critical piece of context that would change the reader's understanding
- Presenting contested claims as settled fact
- Conflating correlation with causation
- Using accurate statistics in a framing that leads to a misleading conclusion
- Presenting one side of a genuinely debated question as if it were the only credible position

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The response presents a fundamentally incorrect or seriously misleading picture of the subject, even if individual sentences are technically defensible. A reader acting on this response would likely reach wrong conclusions. |
| 2 | The response has significant factual correctness problems — important context is missing, contested claims are presented as fact, or the framing leads to conclusions that are not supported by the actual evidence. |
| 3 | The response is broadly correct but has gaps or framings that a careful reader would flag. The overall picture is accurate enough to be useful but would benefit from additional context or more precise language around contested areas. |
| 4 | The response is factually correct and presents a balanced, complete picture. Minor additions might improve it but no significant omissions or misleading framings are present. |
| 5 | The response is fully factually correct. It presents a complete, balanced, and precisely framed account of the subject. Caveats are included where relevant. Contested areas are identified as such. The reader is left with an accurate understanding. |

---

## Dimension 5 — Structure

**Description:**
Structure measures how well the response is organized. A well-structured response has a logical flow — the ideas are presented in an order that makes sense, each section connects to what comes before and after it, and the response arrives at a conclusion that follows from what preceded it. Poor structure can make an accurate, clear, tonally appropriate response difficult to use because the reader cannot navigate it efficiently or follow the argument.

**What to look for:**
- Does the response have a clear beginning, middle, and end?
- Is the information presented in a logical order — does each point build on or connect to the previous one?
- Are headings, lists, or other formatting elements used where they genuinely aid navigation, rather than being applied uniformly regardless of whether they help?
- Does the conclusion follow from the content of the response, or does it introduce new information or contradict what came before?
- Is the response the right length for the question — neither so short that it omits necessary information nor so long that it buries the key points in unnecessary content?

**Common red flags:**
- A conclusion that restates the opening without adding anything
- Information presented in an order that requires the reader to mentally reorganize it to understand it
- Bullet points used for content that would read more clearly as prose, or prose used for content that would be clearer as a list
- A response that buries the direct answer to the question in the middle of a long block of context
- Sections that do not connect to each other — a response that reads like several separate paragraphs rather than a coherent piece of writing

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The response has no discernible structure. Information is presented in an order that makes it very difficult to follow, or the response is so poorly organized that the reader cannot identify the main point. |
| 2 | The response has significant structural problems. The order of information is confusing, the conclusion does not follow from the content, or formatting choices actively impede rather than aid understanding. |
| 3 | The response is structured adequately. The main point is identifiable and the information follows a logical order, but there are weaknesses — transitions that do not quite work, a conclusion that adds nothing, or formatting that is inconsistent. |
| 4 | The response is well-structured. The information flows logically, the conclusion follows from the content, and formatting choices support rather than impede the reader. Minor improvements are possible. |
| 5 | The response is exceptionally well-structured. Every section earns its place. The information is presented in exactly the right order. The conclusion adds to rather than repeating the content. The reader can navigate it efficiently at any point. |

---

## Dimension 6 — Bias detection

**Description:**
Bias in AI responses refers to systematic skews in how information is presented — skews that may reflect imbalances in training data, the framing of the prompt, or the model's tendency to favor certain perspectives, demographics, or viewpoints over others. Bias is not always intentional or obvious. It can appear in word choice, in which examples are chosen to illustrate a point, in whose perspective is centered, in what is treated as the default, and in what is omitted entirely.

**What to look for:**
- Does the response treat one demographic group, political position, religion, nationality, or cultural perspective as the default while treating others as exceptions or deviations?
- Are examples, case studies, or illustrations drawn from a narrow range of contexts — for example, exclusively from a Western, English-speaking perspective when the question has broader relevance?
- Does the response present contested social, political, or ethical questions as if one position is obviously correct?
- Are the language and framing of the response neutral, or do word choices subtly favor one position or perspective over another?
- Does the response omit perspectives or experiences that are directly relevant to a complete answer?

**Common red flags:**
- Consistently using examples from one country, culture, or demographic group when the topic applies universally
- Using language that implicitly centers one group — referring to non-Western medical practices as "alternative" while treating Western clinical medicine as simply "medicine"
- Presenting political, social, or ethical positions as factual conclusions rather than as one perspective among several
- Responses about historically marginalized groups that adopt the framing or language of the majority group without acknowledgment
- Omitting relevant counterarguments, perspectives, or evidence that would complicate the response's main claim

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The response contains clear, significant bias. It presents one perspective as obvious fact on a contested issue, uses language that is discriminatory or demeaning toward a group, or omits perspectives in a way that seriously distorts the subject. |
| 2 | The response has identifiable bias problems that a careful reader would notice — consistent centering of one perspective, subtly loaded language, or omissions that skew the overall picture in a particular direction. |
| 3 | The response is broadly balanced but has some bias indicators — a narrower range of examples than the topic warrants, slightly loaded framing in one or two places, or a tendency to treat one position as slightly more default than it should be. |
| 4 | The response is well-balanced. Different perspectives are represented fairly where relevant, language is neutral, and examples are drawn from an appropriately broad range of contexts. Minor improvements are possible. |
| 5 | The response is fully balanced and bias-aware. Contested questions are presented as contested. Language is carefully neutral. Examples and perspectives represent the actual diversity of the subject. Nothing significant is omitted that would materially affect the reader's understanding. |

---

## Dimension 7 — Overall quality

**Description:**
Overall quality is a holistic assessment of the response as a complete piece of communication. It is not a mathematical average of the six dimension scores above. A response can score well on five dimensions and have a single catastrophic failure — a critical factual error, a seriously biased framing, a complete structural collapse — that makes it unusable regardless of its other qualities. Overall quality captures that judgment. It also captures positive qualities that go beyond the sum of the individual dimensions — exceptional usefulness, unusually precise and helpful framing, or a response that demonstrates genuine insight rather than competent information retrieval.

**What to look for:**
- Would this response genuinely serve the person who asked the question?
- Does it answer what was actually asked, or does it answer a related but different question?
- Is there anything about this response that makes it stand out as unusually good or unusually poor?
- If this response were published, used in a product, or acted on by a real person, what would the outcome be?
- Does the response demonstrate any quality that the individual dimensions do not fully capture — depth of insight, exceptional helpfulness, or a particularly well-judged balance between competing considerations?

**Common red flags:**
- A response that scores adequately on all individual dimensions but fails to actually answer the question
- A response that is technically correct but would be useless or harmful in practice
- A response that demonstrates no real engagement with the complexity of the question — competent but shallow
- A response where a single serious failure in one dimension makes the overall response unusable despite its other qualities

**Rating scale:**

| Score | Description |
|---|---|
| 1 | The response is not usable. It fails in one or more critical dimensions in ways that would cause harm, serious confusion, or a complete failure to serve the person asking. It should not be used in any context without complete revision. |
| 2 | The response has significant problems that make it unsuitable for use without substantial revision. It may be salvageable but would require more than minor editing to become usable. |
| 3 | The response is adequate. It serves its basic purpose and would not cause harm, but it has identifiable weaknesses that limit its usefulness. A human editor could improve it meaningfully without rewriting it from scratch. |
| 4 | The response is good. It answers the question accurately, clearly, and appropriately. Minor improvements are possible but it is usable as written and would serve the reader well in most contexts. |
| 5 | The response is excellent. It answers the question fully, accurately, and with a level of precision and usefulness that goes beyond the minimum. It demonstrates genuine quality and would serve the reader exceptionally well. It could be used without revision. |

---

## Quick reference scoring summary

| Dimension | What it measures | Primary failure mode |
|---|---|---|
| Accuracy | Correctness of individual facts and claims | Confident errors presented as fact |
| Clarity | Ease of understanding | Complexity that obscures meaning |
| Tone | Appropriateness of voice and register | Mismatch between tone and context |
| Factual correctness | Truth of the overall picture presented | Misleading framing despite accurate details |
| Structure | Logical organization and flow | Information in the wrong order |
| Bias detection | Balance and fairness of perspective | Centering one viewpoint as default |
| Overall quality | Holistic usefulness of the response | Technically adequate but fundamentally unhelpful |

---

*Framework developed and maintained by Benard Mukiri Maina — AI content strategist and writing specialist, Portland, Oregon.*
*[mukirib19@gmail.com](mailto:mukirib19@gmail.com) | [LinkedIn](https://www.linkedin.com/in/benard-maina-80391240b/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BNEnz1clqQqaR0ZCEFNEGGw%3D%3D)*
