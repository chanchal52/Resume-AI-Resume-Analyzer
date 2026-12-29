
# ResumeIQ — AI-Powered Resume Analyzer

An intelligent resume analysis and job matching system
using Natural Language Processing (NLP), semantic
embeddings, and hybrid similarity scoring.
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/chanchal52/Resume-AI-Resume-Analyzer/blob/main/resumeanaylzer.ipynb)

## Overview

ResumeIQ analyzes resumes against job descriptions
to identify relevant skills, detect skill gaps,
calculate compatibility scores, and provide
personalized improvement recommendations.

## Features

- PDF resume text extraction
- Natural Language Processing
- TF-IDF keyword similarity
- Transformer-based semantic similarity
- Cosine similarity
- Skill extraction and gap analysis
- Hybrid compatibility scoring
- Resume section analysis
- Personalized recommendations
- Visual performance dashboard
- Downloadable analysis reports

## System Architecture

Resume PDF + Job Description
        |
Text Extraction and Preprocessing
        |
TF-IDF + Semantic Embeddings + Skill Extraction
        |
Hybrid Compatibility Scoring
        |
Skill Gap Analysis and Recommendations

## Technology Stack

- Python
- PyMuPDF
- Scikit-learn
- Sentence Transformers
- all-MiniLM-L6-v2
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Hybrid Scoring Methodology

The overall compatibility score combines:

- TF-IDF Similarity: 20%
- Semantic Similarity: 40%
- Skill Matching: 40%

These weights are initial heuristic design choices
and have not yet been experimentally optimized.

## Getting Started

1. Clone or download this repository.
2. Open ResumeIQ.ipynb in Google Colab.
3. Run the notebook.
4. Upload a text-based PDF resume.
5. Enter the target job description.
6. View and download the analysis report.

## Limitations

- Compatibility scores are heuristic estimates.
- Skill extraction depends on a predefined dictionary.
- The system cannot verify actual skill proficiency.
- Scores do not represent hiring probabilities.
- Formal benchmark evaluation is pending.

## Future Enhancements

- Context-aware skill extraction
- Evidence-based skill matching
- Required and preferred skill prioritization
- Experience-aware matching
- Comparative benchmark evaluation
- Streamlit web application

## Author

Chanchal Agrawal

M.Tech | Computer Science and Engineering
MANIT Bhopal
