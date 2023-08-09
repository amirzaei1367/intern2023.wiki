# Introduction
## Objective

This project is dedicated to Image Caption Generation; here we have an image captioning evaluation system that calculates cosine similarity between generated captions and ground truth captions. 


1. It iterates through each row in the DataFrame obtained from the CSV file, extracts serial numbers and ground truth captions.
1. Loads images using serial numbers, generates captions using the Blip model, and tokenizes the generated and ground truth captions.
1. Calculates average word embeddings for the captions and computes cosine similarity between the generated and ground truth captions.
1. Stores generated and ground truth captions along with cosine similarity in dictionaries.
1. Defines a target serial number and retrieves its generated and ground truth captions.
1. Calculates cosine similarity between the target caption and other ground truth captions.
1. Sorts the list of cosine similarities in descending order.
1. The cosine similarity score is then used to find the top 5, 10, and 20 closest ground truth captions for each generated caption. 
1. Retrieves the generated and ground truth captions corresponding to the provided serial numbers and returns them. _(You can insert any valid serial numbers from the dataset)_, then generating variables containing the corresponding captions for both generated and ground truth captions.  If captions are available, you're printing them and attempting to display the respective images using OpenCV's imread() and the previously defined showImage() function. If the images are not found, you're printing an error message.

# Libraries

The system uses several Python libraries, including nltk, gensim, and cv2, to process text, load pre-trained word embeddings and handle image processing, respectively. The evaluation is done by comparing each generated caption against its original ground truth as well as all ground truth captions using cosine similarity as the similarity metric. 

1.  **nltk**

Natural Language Toolkit (NLTK) is a powerful library for natural language processing (NLP) tasks in Python. It provides various functionalities, such as tokenization, stemming, lemmatization, part-of-speech tagging, and more. In the context of the code, nltk is likely being used for tokenizing the generated captions and ground truth captions into individual words, preparing them for further processing and similarity calculation.

2. **sklearn.metrics.pairwise**

This module is part of the scikit-learn library, which is a Python machine learning library. The pairwise module in scikit-learn provides functions for calculating pairwise distances and similarities between data points. In the code, the cosine_similarity function from this module is used to calculate the cosine similarity between vector representations of the generated captions and ground truth captions. Cosine similarity is a common metric used to measure the similarity between two vectors, particularly in text-related tasks.

3. **gensim.downloader**

Gensim is a library for natural language processing and topic modeling. The downloader submodule in Gensim is used for accessing and downloading pre-trained word embeddings and language models. In the code, the api.load function from this module is used to load pre-trained word embeddings from the Gensim repository. Word embeddings are vector representations of words in a high-dimensional space, learned from large text corpora. These embeddings capture semantic relationships between words and are commonly used in various NLP tasks, including measuring similarity between text passages.

**"IPython.display"** for displaying images in the notebook.
**"Thread"** from the threading module to run functions in separate threads.
**"datetime"** for handling date and time operations.

This code defines a function `showImage(img)` that takes an image as input and displays it using the IPython `display` function. The function `show()` is nested inside, which encodes the image as JPEG format using OpenCV's `imencode()` and then converts it to bytes for display. The `Thread` class is used to run the `show()` function in a separate thread, ensuring that it doesn't block the main program.



Together, these libraries are the necessary tools for processing and comparing text data, such as captions, using cosine similarity based on pre-trained word embeddings. This combination of NLP and vector similarity techniques is commonly used in tasks like caption generation evaluation, information retrieval, and semantic similarity analysis.


# Limitations

For my chosen model, the Cosine Similarities have proven to be accurate, reflecting 80% to 97% similarities, however it comes with limitations. 

1. **Quality and Availability of Data:**
   - The accuracy of image captioning and similarity calculations heavily relies on the quality of both images and captions. Low-quality images or captions with grammatical errors can affect the results.
   - If the ground truth captions are not accurate or descriptive, it can impact the evaluation of generated captions and similarity scores.

2. **Image Captioning Model:**
   - The accuracy of generated captions depends on the underlying image captioning model. If the model is not well-trained or not suitable for the given data, the generated captions might be inaccurate or irrelevant.
   - The choice of model architecture, dataset, and training methodology can influence the quality of the generated captions.

3. **Evaluation Metrics:**
   - The use of cosine similarity or other vector-based metrics cannot fully capture the quality of generated captions. Other metrics like BLEU, METEOR, or ROUGE are also used for caption evaluation, but they have their own limitations as well. Capturing the quality, relevance, and coherence of a caption involves subjective factors that are challenging to quantify.

4. **Performance and Efficiency:**
   - Processing a large number of images and calculating similarity scores can be computationally intensive and time-consuming. Optimizations might be required to handle large datasets efficiently.

5. **Assumption of Caption Similarity:**
   - The assumption that cosine similarity between averaged word embeddings captures the similarity of captions might not always hold true. Captions can be similar in meaning but structurally different, leading to inaccurate similarity scores.

6. **Dependency on External Libraries and Models:**
   - This code relies on external libraries and pre-trained models. Changes or deprecation of these resources could impact the functionality and accuracy of the codes.


The image displays are for human evaluation.

