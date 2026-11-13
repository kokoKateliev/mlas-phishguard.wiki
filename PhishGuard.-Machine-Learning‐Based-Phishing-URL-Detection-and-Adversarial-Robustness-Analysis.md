# Project Overview

PhishGuard is a web-based cybersecurity application designed to detect potentially malicious URLs using machine learning. The system analyzes lexical and structural properties of URLs without accessing the associated websites, providing users with phishing risk predictions and interpretable analysis results.

## Objectives

Develop an automated URL feature extraction pipeline.
Train and evaluate multiple machine learning classifiers, including Logistic Regression and Random Forest.
Compare model performance using Precision, Recall, F1-score, confusion matrices and precision-recall curves.
Investigate the robustness of phishing detection models against controlled URL transformations.
Develop a user-friendly web application for URL analysis and visualization of experimental results.

## Methodology

The project will use a labeled dataset containing legitimate and phishing URLs. Following data cleaning and feature extraction, classification models will be trained and evaluated using reproducible experimental protocols.

An additional robustness experiment will investigate how controlled changes to URL characteristics affect predictions. The effectiveness of selected defensive techniques will also be evaluated.

## Technologies

- Frontend - Next.js, React, TypeScript, Tailwind CSS

- Backend - Python, FastAPI

- Machine Learning - scikit-learn, pandas, NumPy

- Visualization - Recharts, Matplotlib

## Expected Results

The expected outcome is a functional phishing URL detection application supported by a comparative evaluation of machine learning models, an analysis of false positives and false negatives, and an experimental assessment of adversarial robustness.

The project aims to demonstrate both the practical applicability and the limitations of machine learning techniques in cybersecurity.