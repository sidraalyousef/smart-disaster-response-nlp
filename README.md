# Smart Systems for Disaster Preparedness: Türkiye Earthquake Analysis
This repository contains an end-to-end NLP and Geospatial pipeline designed to extract real-time distress signals ("calls for help") from social media during the February 2023 Türkiye earthquakes.


## Project Overview
During the 72 hours following the earthquakes, we processed approximately 936,218 tweets to identify urgent rescue requests. By combining Machine Learning classification with Named Entity Recognition (NER), this system maps collapsed building locations to assist emergency responders.

Key Achievement: Our social media-derived distress map achieved a 91% match when validated against official collapsed building data from TMMOB.


## Technical Pipeline
**1. Data Processing & Cleaning**

Initial Dataset: 10.5 million tweets collected via Twitter API.


Noise Reduction: Removed retweets, duplicates, and spam (accounts with <1 follower, excessive hashtags/URLs, or <3 words).



Preprocessing: Lowercasing, punctuation removal, and Turkish stopword elimination.

**2. NLP & Classification**

Topic Modeling: Used Latent Dirichlet Allocation (LDA) to identify 15 core topics, isolating 3 that specifically related to urgent rescue needs.



Keyword Filtering: Implemented a binary filter using 19 manually compiled crisis terms (e.g., apartmanı, altında, ses geliyor).


Machine Learning: Evaluated Logistic Regression, Random Forest, and BERTurk.


Top Model: Logistic Regression (Accuracy: 0.88, F1: 0.87) used in a two-fold process to first filter for relevance and then detect distress calls.


**3. Geolocation & Visualization**

Extraction: Leveraged BERT-based NER models (HuggingFace) to extract province, county, and district data from tweet text.



Mapping: Matched extracted locations against OpenStreetMap GeoJSON data using fuzzy logic and custom gazetteers.

Outputs: Generated geospatial heatmaps representing the density of distress calls per province and county.

## Results

Identified: 53,427 unique "calls for help" regarding collapsed buildings.



Impact: Provided high-resolution situational awareness that corresponds closely to ground-truth damage reports.
