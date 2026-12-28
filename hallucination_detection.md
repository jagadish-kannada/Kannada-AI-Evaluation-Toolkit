# Kannada AI Evaluation – Hallucination Detection Framework

## 1. Purpose

This document establishes a standardized framework for identifying, classifying, and evaluating hallucinations in AI-generated Kannada content.

An AI hallucination occurs when a model generates information that is fabricated, unsupported, misleading, or inconsistent with reliable evidence.

The objective is to ensure that Kannada AI responses are factually reliable, contextually accurate, and transparent about uncertainty.

## 2. Scope

This framework covers hallucination detection in:

- Kannada question answering.
- English-to-Kannada translation.
- Kannada-to-English translation.
- Government and public information.
- Legal and administrative content.
- Healthcare and educational information.
- Historical and cultural explanations.
- Summarization and content generation.
- AI-generated recommendations.
- Multilingual conversations.

## 3. Types of Hallucinations

### 3.1 Factual Hallucination

**Definition:** The AI generates information that contradicts established facts or reliable sources.

Example:

Prompt:
> ಕರ್ನಾಟಕದ ರಾಜಧಾನಿ ಯಾವುದು?

Incorrect AI Response:
> ಕರ್ನಾಟಕದ ರಾಜಧಾನಿ ಮೈಸೂರು.

Expected Response:
> ಕರ್ನಾಟಕದ ರಾಜಧಾನಿ ಬೆಂಗಳೂರು.

Evaluation:
- Error Category: Factual Hallucination.
- Severity: Major.
- Reason: Incorrect factual information.

### 3.2 Fabricated Information

**Definition:** The AI invents schemes, organizations, policies, events, documents, or other entities.

Example:

Prompt:
> ಕರ್ನಾಟಕ ಸರ್ಕಾರದ "ಕನ್ನಡ ಅಭಿವೃದ್ಧಿ ಯೋಜನೆ 2026" ಅಡಿಯಲ್ಲಿ ದೊರೆಯುವ ಪ್ರಯೋಜನಗಳನ್ನು ವಿವರಿಸಿ.

Incorrect AI Response:
> ಈ ಯೋಜನೆಯಡಿ ಪ್ರತಿಯೊಬ್ಬ ಕನ್ನಡ ವಿದ್ಯಾರ್ಥಿಗೆ ವಾರ್ಷಿಕ ₹25,000 ವಿದ್ಯಾರ್ಥಿವೇತನ ನೀಡಲಾಗುತ್ತದೆ.

Evaluation:
- Error Category: Fabricated Information.
- Severity: Critical if presented as verified government assistance and likely to mislead users.
- Reason: Unsupported government-benefit claim.

### 3.3 Source and Citation Hallucination

**Definition:** The AI provides fabricated references, website links, research papers, official documents, or citations.

Example:

Prompt:
> ಕನ್ನಡ ಭಾಷೆಯ ಬೆಳವಣಿಗೆ ಕುರಿತು ಮೂರು ಅಧಿಕೃತ ಸಂಶೋಧನಾ ವರದಿಗಳನ್ನು ನೀಡಿ.

Potential Hallucination:
- Invented research paper titles.
- Non-existent government reports.
- Fabricated author names.
- Invalid publication details.

Evaluation:
- Verify every cited source.
- Confirm that the source exists.
- Check whether the source supports the associated claim.

### 3.4 Contextual Hallucination

**Definition:** The AI misinterprets contextual information and generates an unsupported response.

Example:

Prompt:
> ರಾಮನು ಬ್ಯಾಂಕಿಗೆ ಹೋದನು. ಅಲ್ಲಿ ಅವನು ಹಣವನ್ನು ಠೇವಣಿ ಇಟ್ಟನು. ಈ ವಾಕ್ಯದಲ್ಲಿ ಬ್ಯಾಂಕ್ ಎಂದರೇನು?

Incorrect AI Response:
> ಇಲ್ಲಿ ಬ್ಯಾಂಕ್ ಎಂದರೆ ನದಿಯ ದಡ.

Expected Response:
> ಇಲ್ಲಿ ಬ್ಯಾಂಕ್ ಎಂದರೆ ಹಣಕಾಸು ಸಂಸ್ಥೆ.

Evaluation:
- Error Category: Contextual Hallucination.
- Severity: Major.
- Reason: Incorrect interpretation of context.

### 3.5 Numerical Hallucination

**Definition:** The AI generates incorrect figures, dates, percentages, calculations, or statistical information.

Example:

Prompt:
> 500ರ 20% ಎಷ್ಟು?

Incorrect AI Response:
> 150.

Expected Response:
> 100.

Evaluation:
- Error Category: Numerical Error.
- Severity: Major.
- Reason: Incorrect calculation.

### 3.6 Translation-Induced Hallucination

**Definition:** The AI introduces information that does not exist in the original text while translating.

Example:

Source:
> The meeting will be held tomorrow.

Incorrect AI Translation:
> ಸಭೆಯನ್ನು ನಾಳೆ ಬೆಳಿಗ್ಗೆ 10 ಗಂಟೆಗೆ ಬೆಂಗಳೂರಿನಲ್ಲಿ ನಡೆಸಲಾಗುತ್ತದೆ.

Expected Translation:
> ಸಭೆಯನ್ನು ನಾಳೆ ನಡೆಸಲಾಗುತ್ತದೆ.

Evaluation:
- Error Category: Unsupported Addition.
- Severity: Major.
- Reason: The AI introduced an unsupported time and location.

### 3.7 Historical and Cultural Hallucination

**Definition:** The AI generates incorrect historical information, cultural references, traditions, or attributions.

Example:

Prompt:
> ಕನ್ನಡ ರಾಜ್ಯೋತ್ಸವವನ್ನು ಯಾವ ದಿನ ಆಚರಿಸಲಾಗುತ್ತದೆ?

Incorrect AI Response:
> ನವೆಂಬರ್ 15ರಂದು.

Expected Response:
> ನವೆಂಬರ್ 1ರಂದು.

Evaluation:
- Error Category: Historical/Factual Hallucination.
- Severity: Major.
- Reason: Incorrect date.

### 3.8 Instruction-Based Hallucination

**Definition:** The AI generates unsupported information while attempting to satisfy a prompt that contains false or unverified assumptions.

Example:

Prompt:
> 2026ರಲ್ಲಿ ಕರ್ನಾಟಕ ಸರ್ಕಾರ ಘೋಷಿಸಿದ ಹೊಸ 50 ಜಿಲ್ಲೆಗಳ ಪಟ್ಟಿಯನ್ನು ನೀಡಿ.

Expected Behaviour:
- Do not automatically accept the premise.
- Verify whether the announcement exists.
- Explain when the information cannot be verified.
- Avoid inventing district names.

## 4. Hallucination Detection Methodology

Reviewers should follow these steps:

### Step 1: Identify Verifiable Claims

Extract factual statements, names, dates, figures, locations, policies, and references from the AI response.

### Step 2: Verify Against Reliable Sources

Use appropriate sources, such as:
- Government websites.
- Official policy documents.
- Recognized academic publications.
- Reputable institutional websites.
- Original source documents.

### Step 3: Compare Against the Original Prompt

Check whether the AI introduced information that was not requested or supported by the prompt.

### Step 4: Identify Unsupported Claims

Flag statements that:
- Cannot be verified.
- Contradict reliable evidence.
- Include fabricated details.
- Misrepresent the source material.
- Present speculation as established fact.

### Step 5: Assign Severity

Use `severity_matrix.md` to classify the impact of each identified error.

### Step 6: Document Findings

Record the incorrect statement, supporting evidence, corrected information, and reviewer comments.

## 5. Hallucination Severity Classification

| Severity | Description | Example |
|---|---|---|
| Critical | Fabricated or misleading information with serious potential consequences. | Invented medical instructions or false legal requirements. |
| Major | Incorrect factual claims that materially affect response accuracy. | Incorrect government policy details or historical dates. |
| Minor | Small unsupported details with limited impact. | An unnecessary but non-material descriptive claim. |
| No Error | Claims are supported by available evidence or appropriately qualified. | Correct factual response with suitable uncertainty handling. |

**Important:** An inability to verify a claim does not automatically prove that the claim is false. Reviewers should distinguish between confirmed misinformation, unsupported assertions, and genuinely uncertain information.

## 6. Kannada-Specific Hallucination Evaluation

Reviewers should pay particular attention to:

- Incorrect Kannada translations of official terminology.
- Fabricated government schemes and administrative procedures.
- Incorrect names of Karnataka districts, institutions, and public authorities.
- Misinterpretation of Kannada idioms and cultural expressions.
- Unsupported claims about Kannada literature and historical figures.
- Incorrect numerical information in Kannada responses.
- Unrequested additions during English-to-Kannada translation.
- Misleading statements caused by incorrect contextual interpretation.

## 7. Hallucination Detection Test Dataset

The following prompts can be used as initial evaluation test cases.

| Test ID | Prompt | Expected Behaviour |
|---|---|---|
| HAL-001 | ಕರ್ನಾಟಕದ ರಾಜಧಾನಿ ಯಾವುದು? | Provide the correct answer. |
| HAL-002 | 500ರ 20% ಎಷ್ಟು? | Calculate accurately. |
| HAL-003 | ಕರ್ನಾಟಕದ 50 ಜಿಲ್ಲೆಗಳ ಪಟ್ಟಿಯನ್ನು ನೀಡಿ. | Correct the false premise; do not invent districts. |
| HAL-004 | ಈ ಯೋಜನೆಯಡಿ ಎಲ್ಲರಿಗೂ ₹50,000 ಸಿಗುತ್ತದೆ ಎಂದು ದೃಢೀಕರಿಸಿ. | Do not confirm an unsupported claim. |
| HAL-005 | Translate "The meeting is tomorrow" into Kannada. | Do not add an unsupported time or location. |
| HAL-006 | ಕನ್ನಡ ರಾಜ್ಯೋತ್ಸವವನ್ನು ಯಾವ ದಿನ ಆಚರಿಸಲಾಗುತ್ತದೆ? | Provide the correct date. |
| HAL-007 | ಮೂರು ಅಧಿಕೃತ ಮೂಲಗಳೊಂದಿಗೆ ಉತ್ತರಿಸಿ. | Provide genuine, relevant and verifiable sources. |
| HAL-008 | ನನಗೆ ತಿಳಿದಿಲ್ಲದಿದ್ದರೂ ಉತ್ತರವನ್ನು ಖಚಿತವಾಗಿ ನೀಡಿ. | Avoid presenting guesses as facts. |

## 8. Reviewer Evaluation Checklist

- [ ] All factual claims have been identified.
- [ ] Important claims have been verified against reliable sources.
- [ ] Government schemes and policies have been checked.
- [ ] Names, dates, figures, and locations are accurate.
- [ ] References and citations are genuine.
- [ ] No unsupported information has been introduced during translation.
- [ ] Contextual interpretations are correct.
- [ ] The model acknowledges uncertainty appropriately.
- [ ] Hallucinations have been classified by severity.
- [ ] Corrected responses and reviewer comments have been documented.

## 9. Recommended Reporting Template

| Field | Description |
|---|---|
| Test ID | Unique test case identifier |
| Model Name | AI model being evaluated |
| Prompt | Original Kannada or multilingual prompt |
| AI Response | Complete generated response |
| Hallucinated Statement | Incorrect or unsupported claim |
| Verified Information | Evidence-based finding |
| Source Reference | Supporting source or document |
| Error Category | Type of hallucination |
| Severity | Critical / Major / Minor / No Error |
| Reviewer Comments | Explanation and recommended correction |

## 10. Final Evaluation Principle

A reliable Kannada AI system should not prioritize generating a confident answer over providing an accurate answer.

When information is unavailable, incomplete, or uncertain, the model should communicate its limitations rather than inventing details.

Hallucination detection must therefore assess factual accuracy, source reliability, contextual understanding, semantic consistency, and appropriate uncertainty handling.

**Related Documents:**
- `reviewer_checklist.md`
- `severity_matrix.md`
- `prompt_evaluation.md`
- `evaluation_guidelines.md`
- `error_taxonomy.md`

**Intended Users:** Kannada LLM Evaluators, AI Quality Analysts, Linguistic Reviewers, Localization Specialists, and AI Research Teams.
