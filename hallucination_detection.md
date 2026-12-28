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
- Reason: Unsupported government
