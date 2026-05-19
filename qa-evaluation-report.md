# QA Evaluation Report

## Dataset Description

This evaluation uses a curated tech and entertainment news question-answering dataset with 1,000 examples. Each row includes a question, a context passage, and a gold answer span that the model should extract from the context.

## Model

The model used is `distilbert-base-cased-distilled-squad` from Hugging Face.

Model URL: https://huggingface.co/distilbert-base-cased-distilled-squad

## Aggregate Metrics

The model achieved an Exact Match score of **34.40%** and a token-F1 score of **46.11%** across **1,000** examples.

The token-F1 score is higher than Exact Match, which suggests that the model often finds partially correct answer spans even when the predicted answer does not exactly match the gold answer.

## Failure-Mode Taxonomy

### 1. Distractor entity selection

Example:
- qid: NEWS_0221_Q5
- question: Who is fast-tracking to get married?
- gold answer: Jade Goody
- predicted answer: Tweed

The model selected a nearby related person from the context instead of the main person asked about in the question.

### 2. Partial answer span

Example:
- qid: PUT_QID_HERE
- question: PUT_QUESTION_HERE
- gold answer: PUT_GOLD_ANSWER_HERE
- predicted answer: PUT_PREDICTED_ANSWER_HERE

The model found part of the correct answer but missed one or more important words from the full gold answer.

### 3. Over-extended answer span

Example:
- qid: PUT_QID_HERE
- question: PUT_QUESTION_HERE
- gold answer: PUT_GOLD_ANSWER_HERE
- predicted answer: PUT_PREDICTED_ANSWER_HERE

The model selected the correct area of the context but included extra words around the answer.

## Domain Judgment

I would not ship this model directly for a high-risk domain such as legal contracts or medical literature. Even though the model can often extract useful spans, it lacks strong no-answer support and can make small span-selection mistakes. I would only use it with human review and additional domain-specific evaluation.