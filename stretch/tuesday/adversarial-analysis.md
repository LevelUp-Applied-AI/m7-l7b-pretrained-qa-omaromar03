# Adversarial QA Analysis

## Hypothesis

The targeted failure mode is distractor entity selection. The input pattern is a context that contains two or more entities of the same type, such as two people, two companies, or two apps. The expected failure pattern is that the QA model returns the distractor entity instead of the correct entity connected to the question.

I hypothesized that the model may fail because it can rely heavily on entity type and local word proximity. When a passage contains multiple plausible names, the model may select the most salient or closest entity instead of carefully matching the action or role described in the question.

## Set Design

The adversarial set contains 30 examples. The examples are grouped into four pattern tags:

- `same-type-distractor`: person-versus-person examples where both names are plausible answer candidates.
- `company-distractor`: company-versus-company or app-versus-app examples where the model must choose the correct organization.
- `role-confusion`: examples where two people have different roles, such as journalist, spokesman, manager, or developer.
- `control-easy`: simple examples with only one clear answer entity.

The control examples test whether the model can answer easy extractive questions when the context does not contain a strong distractor. The distractor examples test whether the model can connect the question to the correct role, action, or organization instead of selecting a nearby same-type entity.

## Results

The Lab 7B baseline on the curated tech-news QA dataset was:

- Exact Match: 34.40%
- Token-F1: 46.11%
- Number of examples: 1,000

The adversarial set results were:

- Exact Match: 96.67%
- Token-F1: 99.33%
- Number of examples: 30

The adversarial results were much higher than the Lab 7B baseline. This suggests that the authored adversarial examples were easier for the model than the real curated news examples. The model handled most same-type distractor cases correctly, likely because the contexts were short, clean, and written with clear action verbs.

Per-pattern tags included:

- `company-distractor`
- `control-easy`
- `role-confusion`
- `same-type-distractor`

One useful result is that the hypothesis was not strongly confirmed by this version of the adversarial set. The model did not frequently select the distractor entity. A stronger future test should use longer contexts, more natural news-style writing, and distractor entities placed closer to the question-relevant phrase.

## Production Defense

A practical production defense would be adversarial retraining with harder distractor examples. The current test shows that short and clean distractor examples are not enough to expose the weakness, so a production team should build a larger adversarial dataset using realistic news passages with multiple same-type entities, longer contexts, and ambiguous sentence structure.

After retraining or fine-tuning on those examples, the team should compare performance against both the normal QA benchmark and the adversarial set. This would help ensure that the model improves on distractor-heavy contexts without losing performance on regular extractive QA.