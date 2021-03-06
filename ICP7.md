Video Link: https://youtu.be/oM3olzMsvRM

In this ICP, we learned about natural language processing using natural language toolkit in python. The first take was to change a classifier to support vector machine to show the difference with accuracy in feature extraction. The SVM takes a long time for processing a large data. There is a different between their scores. As a first step, the fetch_20newsgroups(subset='train', shuffle=True) was used to fetch the data, then, the TF-IDF was calculated. After building the model, the accuracy score was 0.81. And the SVM was 0.99. 

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP7/screenshot/Screenshot%202021-03-05%20at%2023.00.32.png?raw=true)   

The second task is to Extract data from a URL then save it into a file .txt. There are several techniques are applied to organise and analyse the data. The content in .txt was file trained by tokenization technique which is a process to replace sensitive data without compromising its security as a word-wise. Stemming has a process to produce morphological variants of a root/base word. So the stemming algorithm reduces words using PorterStemmer(), LancasterStemmer(), SnowballStemmer(). POS, NLP and NER work with bigrams and trigrams, and locate and classify named entities in text. 

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP7/screenshot/Screenshot%202021-03-05%20at%2022.12.08.png?raw=true)