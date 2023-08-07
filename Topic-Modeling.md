### Introduction 
Topic modeling is a form of unsupervised classfication of documents based on a hidden semantic structure. The goal of this project is to generate a list of top k topics that best describes the resume. We used Bertopic to accomplish this goal. Bertopic is a topic modeling techinque that uses BERT embeddings and c-TF-IDF to create dense clusters allowing for easily interpretable topics whilst keeping important words in the topic distribution. Bertopic consists of multiple steps where each step is customizable. These steps are:
1) Constructing the embedding model
2) Reducing the dimension of the embedding model
3) Clustering the reduced embeddings into topics
4) construct the c-Tf-idf matrix 

To learn more about bertopic, visit the [official documentation](https://maartengr.github.io/BERTopic/index.html)

Each of these steps is modular which provides 