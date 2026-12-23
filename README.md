# imdb-sentiment-annotation-qa
IMDb sentiment annotation and quality assurance portfolio project

# IMDb Sentiment Annotation and Quality Assurance

An independent practical project demonstrating text annotation, sentiment classification, annotation guideline development, and quality assurance using Labelbox and Python.

## Project Overview

The objective was to annotate a sample of 50 IMDb movie reviews as Positive or Negative and evaluate annotation consistency against the original dataset labels.

The project involved manual annotation, review workflow completion, data extraction, comparison, and disagreement analysis.

## Project Objectives

- Perform text sentiment classification.
- Apply consistent annotation guidelines.
- Use Labelbox to manage annotation tasks.
- Extract annotation results using Python.
- Compare annotations against reference labels.
- Identify and investigate disagreements.
- Document quality findings and improvement areas.

## Dataset

- Source: [Stanford IMDb Large Movie Review Dataset](https://ai.stanford.edu/~amaas/data/sentiment/)
- Sample size: 50 reviews.
- Class distribution: 25 Positive and 25 Negative.
- Annotation categories: Positive and Negative.

## Tools and Technologies

- Labelbox – text annotation and review workflow.
- Google Colab – data processing and QA analysis.
- Python – annotation extraction and comparison.
- Pandas – data cleaning and analysis.
- GitHub – project documentation and portfolio presentation.

## Annotation Methodology

1. Selected 50 reviews from the original IMDb dataset.
2. Prepared the text data for annotation.
3. Created a single-choice sentiment classification task in Labelbox.
4. Annotated each review based on its overall sentiment.
5. Completed the available review workflow.
6. Exported the annotation results.
7. Used Python and Pandas to compare annotations against original dataset labels.

## Annotation Guidelines

Reviews were classified according to their overall opinion of the movie.

- Positive: Overall favourable opinion.
- Negative: Overall unfavourable opinion.

Mixed reviews were assessed using the complete context rather than isolated positive or negative statements.

See [Annotation Guidelines](annotation-guidelines.md).

## Quality Assurance Results

| Metric | Result |
|---|---:|
| Reviews compared | 50 |
| Matching labels | 43 |
| Disagreements | 7 |
| Initial agreement | 86% |
| Negative class agreement | 88% |
| Positive class agreement | 84% |

The initial agreement represents comparison with the original IMDb dataset labels. It should not be interpreted as a definitive measure of annotation accuracy.

The seven disagreements were investigated to understand differences in sentiment interpretation, particularly in reviews containing mixed opinions.

See the [QA Report](qa-report.md).

## Project Evidence

### 1. Labelbox Project Overview

![Labelbox Project Overview](screenshots/labelbox-project-overview.png)

### 2. Sentiment Annotation Example

![Sentiment Annotation Example](screenshots/sentiment-annotation-example.png)

### 3. Completed Annotation Workflow

![Completed Annotation Workflow](screenshots/labelbox-workflow-completion.png)

### 4. Python QA Analysis

![Python QA Analysis](screenshots/qa-analysis-results.png)

## Project Files

- [Annotation Results](IMDb_Annotation_Results.csv)
- [QA Comparison](IMDb_QA_Comparison.csv)
- [Disagreement Analysis](IMDb_QA_Disagreements.csv)
- [Annotation Guidelines](annotation-guidelines.md)
- [QA Report](qa-report.md)

## Skills Demonstrated

- Text data annotation
- Sentiment classification
- Annotation guideline application
- Labelbox annotation workflow
- Data cleaning and preprocessing
- Python and Pandas
- Annotation quality checks
- Disagreement identification and analysis
- QA documentation

## Project Type

Independent learning and portfolio project. Not paid client work.
