### Introduction 
Topic modeling is a form of unsupervised classfication of documents based on a hidden semantic structure. The goal of this project is to generate a list of top k topics that best describes the resume. We used Bertopic to accomplish this goal. Bertopic is a topic modeling techinque that uses BERT embeddings and c-TF-IDF to create dense clusters allowing for easily interpretable topics whilst keeping important words in the topic distribution. Bertopic consists of multiple steps where each step is customizable. These steps are:
1) Constructing the embedding model
2) Reducing the dimension of the embedding model
3) Clustering the reduced embeddings into topics
4) construct the c-Tf-idf matrix 

To learn more about bertopic, visit the [official documentation](https://maartengr.github.io/BERTopic/index.html)

Each step is modular, for example the default dimensionality reduction model that bertopic uses is UMAP but we can subsitute it with PCA. 

The models used in this project are 
1) bert-base-cased for the embedding model
2) UMAP for the dimensionality reduction model
3) KMeans for the clustering algorithm
4) sklearn CountVectoizer for the tokenization and vectorization
5) we then used MaximalMarginalRelevance to filter find the best words to be used as topics. 