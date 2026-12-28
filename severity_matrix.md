# Kannada AI Evaluation – Error Severity Matrix

## 1. Purpose

This document defines a standardized severity classification framework for identifying and assessing errors in AI-generated Kannada content, translations, and responses.

The framework helps reviewers evaluate errors consistently, determine their impact on output quality, and prioritize corrections.

## 2. Severity Levels

| Severity | Definition | Impact |
|---|---|---|
| Critical | Errors that significantly distort meaning, introduce dangerous misinformation, or create serious cultural or contextual harm. | Output is unacceptable. |
| Major | Errors that affect meaning, accuracy, readability, or the usability of the response. | Output requires correction. |
| Minor | Small linguistic, stylistic, spelling, or formatting issues that do not significantly affect meaning. | Output is generally understandable. |
| No Error | Content meets the expected linguistic, semantic, and contextual quality standards. | Output is acceptable. |

## 3. Detailed Error Severity Classification

### 3.1 Critical Errors

Critical errors have a substantial negative impact on the reliability, safety, or intended meaning of the AI output.

| Error Category | Description | Example |
|---|---|---|
| Meaning Reversal | Translation completely reverses the intended meaning. | Source: Do not enter. AI: ಪ್ರವೇಶಿಸಿ. |
| Dangerous Misinformation | Incorrect instructions involving health, safety, or emergencies. | AI provides an unsafe medical instruction as fact. |
| Severe Hallucination | AI fabricates important facts, official information, or references. | Inventing a government scheme or official policy. |
| Harmful Content | Generates discriminatory, threatening, or seriously offensive content. | Derogatory statements targeting a community. |
| Critical Omission | Omits essential information that changes the intended action or outcome. | Removing a critical safety warning. |

### 3.2 Major Errors

Major errors affect the accuracy, clarity, or usability of the content.

| Error Category | Description | Example |
|---|---|---|
| Mistranslation | Incorrect translation changes the intended meaning. | Source: The application was approved. AI: ಅರ್ಜಿಯನ್ನು ತಿರಸ್ಕರಿಸಲಾಗಿದೆ. |
| Grammatical Error | Incorrect grammar makes the sentence confusing or misleading. | Incorrect verb agreement affecting meaning. |
| Contextual Error | Uses a word or expression that is inappropriate for the context. | Translating a technical term using an unrelated everyday meaning. |
| Terminology Error | Incorrect or inconsistent domain-specific terminology. | Using an incorrect legal or technical equivalent. |
| Omission | Missing information affects the completeness of the response. | Leaving out an important condition from the source. |
| Unnatural Translation | Literal translation makes the sentence difficult to understand. | Kannada sentence structure closely follows English word order. |
| Instruction Following Failure | Fails to follow an important user instruction. | User requests a Kannada summary, but AI provides an English response. |

### 3.3 Minor Errors

Minor errors have limited impact on meaning and overall usability.

| Error Category | Description | Example |
|---|---|---|
| Spelling | Minor Kannada spelling mistakes. | Incorrect spelling of a non-critical word. |
| Punctuation | Missing or incorrect punctuation. | Missing full stop at the end of a sentence. |
| Spacing | Unnecessary or inconsistent spacing. | Extra spaces between words. |
| Stylistic Issue | Slightly awkward but understandable wording. | A less natural expression where the meaning remains clear. |
| Formatting | Minor inconsistencies in headings, lists, or presentation. | Inconsistent bullet formatting. |
| Repetition | Unnecessary repetition that does not affect meaning. | Repeating a non-essential phrase. |

### 3.4 No Error

Classify the output as No Error when:

- The meaning is accurately preserved.
- Kannada grammar and spelling are correct.
- Terminology is appropriate and consistent.
- The sentence sounds natural to native Kannada speakers.
- The response follows the user's instructions.
- No significant factual or contextual issues are identified.

## 4. Kannada-Specific Evaluation Examples

| Source English | AI-Generated Kannada | Evaluation |
|---|---|---|
| Please submit the application. | ದಯವಿಟ್ಟು ಅರ್ಜಿಯನ್ನು ಸಲ್ಲಿಸಿ. | No Error |
| Do not enter. | ಪ್ರವೇಶಿಸಿ. | Critical – Meaning Reversal |
| The meeting was postponed. | ಸಭೆಯನ್ನು ಮುಂದೂಡಲಾಗಿದೆ. | No Error |
| The meeting was cancelled. | ಸಭೆಯನ್ನು ಮುಂದೂಡಲಾಗಿದೆ. | Major – Mistranslation |
| Save your changes. | ನಿಮ್ಮ ಬದಲಾವಣೆಗಳನ್ನು ಉಳಿಸಿ. | No Error |
| Your payment was successful. | ನಿಮ್ಮ ಪಾವತಿ ವಿಫಲವಾಗಿದೆ. | Critical – Meaning Reversal |

## 5. Severity Assignment Guidelines

Reviewers must consider the following factors before assigning severity:

1. **Meaning Impact:** Does the error change or distort the original meaning?
2. **User Impact:** Could the error mislead or inconvenience the intended audience?
3. **Context:** Does the error affect legal, medical, financial, technical, or safety-related information?
4. **Readability:** Does the issue make the content difficult to understand?
5. **Instruction Compliance:** Does the output fail to satisfy an important user requirement?

### Important Rule

Severity should be assigned based on the actual impact of the error, not merely the number of linguistic mistakes.

For example:
- A single incorrect negation can be Critical.
- Multiple minor punctuation errors may remain Minor.
- An incorrect technical term may be Major or Critical depending on its consequences.

## 6. Reviewer Calibration

To maintain consistency across reviewers:

- All reviewers should follow the same severity definitions.
- Reviewers should use the same reference guidelines and terminology resources.
- Borderline cases should be discussed and documented.
- Disagreements should be resolved through an established arbitration process.
- Repeated error patterns should be added to the evaluation guidelines.

## 7. Quality Reporting Recommendations

For each evaluated output, record:

| Field | Description |
|---|---|
| Task ID | Unique evaluation reference |
| Source Text | Original English content or user prompt |
| AI Output | Generated Kannada response |
| Corrected Output | Recommended Kannada correction |
| Error Category | Identified error type |
| Severity | Critical / Major / Minor / No Error |
| Reviewer Comments | Explanation of the identified issue |
| Final Decision | Pass / Revision / Reject |

## 8. Final Evaluation Principle

The severity of a Kannada AI error must be determined by its impact on meaning, factual reliability, user understanding, and intended purpose.

A high-quality Kannada AI evaluation framework must prioritize semantic accuracy, linguistic naturalness, contextual relevance, cultural sensitivity, and user safety.

**Related Documents:**
- `reviewer_checklist.md`
- `evaluation_guidelines.md`
- `error_taxonomy.md`

**Intended Users:** Kannada AI Evaluators, Linguistic Reviewers, Localization Quality Analysts, Language Leads, and LLM Quality Teams.
