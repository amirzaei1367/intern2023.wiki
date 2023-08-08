# Introduction
This project is dedicated to Image Caption Generation; here we have an image captioning evaluation system that calculates cosine similarity between generated captions and ground truth captions. 

## Libraries
The system uses several Python libraries, including nltk, gensim, and cv2, to process text, load pre-trained word embeddings and handle image processing, respectively. The evaluation is done by comparing each generated caption against its original ground truth as well as all ground truth captions using cosine similarity as the similarity metric. 

### nltk:
Natural Language Toolkit (NLTK) is a powerful library for natural language processing (NLP) tasks in Python. It provides various functionalities, such as tokenization, stemming, lemmatization, part-of-speech tagging, and more. In the context of the code, nltk is likely being used for tokenizing the generated captions and ground truth captions into individual words, preparing them for further processing and similarity calculation.

### sklearn.metrics.pairwise: 
This module is part of the scikit-learn library, which is a Python machine learning library. The pairwise module in scikit-learn provides functions for calculating pairwise distances and similarities between data points. In the code, the cosine_similarity function from this module is used to calculate the cosine similarity between vector representations of the generated captions and ground truth captions. Cosine similarity is a common metric used to measure the similarity between two vectors, particularly in text-related tasks.

### gensim.downloader:
Gensim is a library for natural language processing and topic modeling. The downloader submodule in Gensim is used for accessing and downloading pre-trained word embeddings and language models. In the code, the api.load function from this module is used to load pre-trained word embeddings from the Gensim repository. Word embeddings are vector representations of words in a high-dimensional space, learned from large text corpora. These embeddings capture semantic relationships between words and are commonly used in various NLP tasks, including measuring similarity between text passages.

Together, these libraries are the necessary tools for processing and comparing text data, such as captions, using cosine similarity based on pre-trained word embeddings. This combination of NLP and vector similarity techniques is commonly used in tasks like caption generation evaluation, information retrieval, and semantic similarity analysis.

# Objective

The cosine similarity score is then used to find the top 5, 10, and 20 closest ground truth captions for each generated caption. If the target serial number (corresponding to the original ground truth) appears in the top closest, it is considered a "hit"; otherwise, it is a "miss."


The nltk library is used for natural language processing tasks. It is used to tokenize the generated and ground truth captions, breaking them into individual words. The gensim library loads pre-trained GloVe word embeddings to create vector representations for words in the captions. These vectors are used to calculate the vector representation of each caption, which are then compared using cosine similarity. The cv2 library is employed to load and process images, converting them into RGB format and displaying them. The evaluation results are stored in a dictionary and printed, including the accuracy (percentage of hits), as well as additional information for misses, such as the generated caption, the top closest ground truth captions, and the corresponding images.


# Limitations






