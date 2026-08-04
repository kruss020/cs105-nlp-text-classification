# Scientific Text Classification

This project was completed as the final project for CS105. The goal was to build a text classification system capable of predicting the category of scientific papers using classical Natural Language Processing (NLP) techniques.

Rather than using deep learning models, this project focuses on comparing several text vectorization methods and similarity measures to determine which combinations perform best for document classification.


## Video Presentation

https://youtu.be/HK9iBytLd8s


## Dataset

The project uses the Scientific Text Classification dataset from Hugging Face.

- 78,631 scientific documents
- Filtered to the 10 largest categories for the main analysis
- Remaining 28,631 categories each contained only a single sample and were excluded from training

The final dataset contains approximately 50,000 scientific abstracts across the following categories:

- Quantum Physics
- Mathematics
- High Energy Physics Theory
- Physics
- Astrophysics
- Electrical Engineering and Systems Science
- Computer Science
- High Energy Physics Phenomenology
- Condensed Matter
- Statistics

## Methods

### Text preprocessing

- Lowercase conversion
- Regex tokenization
- Stopword removal using NLTK
- Dictionary-based document representations

### Vectorization techniques

- One-Hot Encoding
- Frequency Counts (Bag of Words)
- TF-IDF

### Similarity measures

- Cosine Similarity
- Jaccard Similarity

### Classification

Documents are classified using a K-Nearest Neighbors (KNN) style approach.

For each unseen document:

1. Vectorize the text.
2. Compute similarity against every document in the training set.
3. Select the top *k* most similar documents.
4. Predict the category using majority vote.

To reduce runtime, predictions are processed in parallel using Python's `multiprocessing` library.

## Evaluation

Model performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score

Cross-validation was used to compare different values of **k** as well as different vectorization techniques.

## Results

Some of the main observations from the project were:

- TF-IDF produced the best overall performance.
- Cosine Similarity performed slightly better than Jaccard Similarity.
- Performance generally improved as *k* increased before leveling off around **k = 10–20**.
- Astrophysics and Mathematics achieved the highest F1 scores.
- Physics and Computer Science were more difficult to classify because of overlapping vocabulary.

## Technologies

- Python
- Pandas
- NumPy
- Polars
- NLTK
- Matplotlib
- scikit-learn
- multiprocessing

## Repository Contents

```
.
├── CS105_Final_Project_Report.ipynb
├── CS105_Final_Project_Report.pdf
├── Project Presentation.pptx
└── README.md
```

## Authors

- Kyle Russell
- Ahad Hassan
- Jason Nguyen
- Jimmy Wu
- Joel Wissing
- Will Kirkpatrick
