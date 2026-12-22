# Zomato Restaurant Clustering and Sentiment Analysis

## Project Overview

This project explores Zomato restaurant metadata and customer reviews to uncover patterns across the Indian dining landscape. By combining unsupervised segmentation, sentiment analysis, and content-based recommendations, it helps diners discover relevant venues while giving operators and platforms actionable insights into pricing, quality, and service gaps.

## Problem Statement

The project addresses two core goals: segmenting Zomato restaurants into interpretable clusters based on attributes and pricing, and evaluating customer sentiment from review text. Together, these workflows support cost-benefit comparisons, highlight top-performing venues and cuisines, and surface operational areas needing improvement.

## Data Description

* **Restaurant Metadata**
* `Name`: Restaurant name
* `Links`: Direct URL to the restaurant listing
* `Cost`: Estimated dining cost per person
* `Collections`: Editorial or platform tags (e.g., *Bar*, *Fine Dining*)
* `Cuisines`: Cuisines offered
* `Timings`: Operating hours


* **Restaurant Reviews**
* `Restaurant`: Associated restaurant name
* `Reviewer`: Reviewer name
* `Review`: Free-text customer review
* `Rating`: Numerical rating assigned by the reviewer
* `Metadata`: Reviewer activity details (such as review and follower counts)
* `Time`: Review timestamp
* `Pictures`: Count of images attached to the review



## Notebook Structure

1. **Business Problem & Scope:** Define objectives, stakeholders, and analytical deliverables.
2. **Data Ingestion:** Load and align restaurant metadata and review datasets.
3. **Cleaning & Preprocessing:** Resolve missing values, standardize data types, and merge records.
4. **Feature Engineering:** Derive domain attributes to support clustering, NLP, and modeling.
5. **Exploratory Data Analysis (EDA):** Inspect distributions, city-level leaders, Hyderabad cuisine trends, cost spread, and cost-versus-rating value.
6. **Hypothesis Formulation:** Draft testable assumptions from visual findings prior to modeling.
7. **Architecture Overview:** Insert the high-level pipeline diagram here.

## Modeling & Systems

* **Restaurant Clustering**
* Baseline K-Means segmentation on cost and ratings
* Multi-dimensional K-Means across engineered features
* PCA for dimensionality reduction and visual inspection
* Silhouette scoring and cluster profiling for actionable segments


* **Sentiment Analysis**
* Text preprocessing and polarity/sentiment distributions
* Identification of high-impact reviewers and critics
* Supervised sentiment classification and evaluation


* **Recommendation System**
* Review-text similarity modeling using cosine similarity
* User preference profiles built from historical ratings for personalized suggestions



## Conclusion

The analysis connects restaurant pricing, cuisine mix, and review sentiment into clear operational segments—highlighting standout local options, value-for-money trade-offs, and recurring customer friction points.

## Future Work

* Benchmark density-based or hierarchical clustering alongside K-Means.
* Incorporate geospatial and demographic features for finer local recommendations.
* Add automated retraining and drift checks as new review data arrives.

## Datasets

* Zomato Restaurant Metadata
* Zomato Restaurant Reviews

## Tech Stack

* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, SciPy, Matplotlib, Seaborn, NLTK, Gensim, SHAP
* **Tooling:** Jupyter Notebook, VS Code, Git

## Contact

Questions, feedback, or collaboration notes are welcome—feel free to reach out.
