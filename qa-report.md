# Quality Assurance Report: IMDb Sentiment Annotation

## 1. Project Summary

This report documents the quality assurance process carried out on 50 IMDb movie reviews annotated using Labelbox.

The purpose was to assess annotation consistency by comparing the assigned sentiment labels against the original IMDb dataset labels.

## 2. Annotation Review

- Total reviews annotated: 50
- Annotations submitted: 50
- Annotations approved during Labelbox initial review: 50
- Annotations rejected: 0
- Missing annotations in export: 0

## 3. Initial QA Results

| Metric | Result |
|---|---:|
| Correct matches | 43 |
| Disagreements | 7 |
| Agreement rate | 86% |
| Negative agreement | 88% |
| Positive agreement | 84% |

## 4. Disagreement Investigation

Seven reviews were identified where the assigned sentiment differed from the original IMDb label.

The reviews were examined to understand the source of disagreement. Common challenges included:

- Mixed positive and negative opinions within the same review.
- Positive comments about individual actors despite an overall negative opinion of the movie.
- Criticism of specific movie elements within an otherwise favourable review.
- Difficulty identifying the reviewer's overall sentiment from the full text.

The investigation suggested that the original reference labels were consistent with the stronger overall sentiment interpretation in these seven cases. However, these judgements should be treated as an independent review rather than definitive ground truth.

## 5. Quality Improvement Recommendations

Based on the findings, the following improvements are recommended:

1. Strengthen annotation guidelines to emphasise overall sentiment.
2. Consider the full review rather than isolated positive or negative statements.
3. Pay attention to the reviewer's concluding judgement.
4. Flag genuinely ambiguous reviews for further review.
5. Document disagreements and maintain consistent decision-making criteria.

## 6. Conclusion

The project achieved an initial agreement rate of 86% against the original IMDb labels, with all 50 reviews successfully annotated and no missing labels.

The disagreement investigation highlighted opportunities to improve sentiment classification consistency, particularly when reviews contain mixed opinions.

This exercise provided practical experience in annotation review, quality validation, disagreement investigation, and documentation.

**Project classification:** Independent portfolio project.
