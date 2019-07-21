# Tools

The ``` clustering.py ``` tool is used to cluster emails using the k-means algorithm.

Usage:
```
$ python clustering.py -h
usage: clustering.py [-h] --input INPUT --output OUTPUT
                     [--metric {euclidean,cosine}]
                     [--vector_type {spacy,cbow,skipgram,word2vec,doc2vec}]
                     [--vector_path VECTOR_PATH] [--n_clusters N_CLUSTERS]
                     [--plot] [--method {elbow,silhouette}] [--min_cl MIN_CL]
                     [--max_cl MAX_CL] [--samples] [--keywords] [--sentence]

Tool for clustering emails using k-means allgorithm. It supports: a) Various
word vectors, such as spacy, tfidf, cbow, skip-gram, word2vec and doc2vec. b)
Automatic selection of number of clusters using either silhouette or elbow
method.

optional arguments:
  -h, --help            show this help message and exit

required arguments:
  --input INPUT         Input directory
  --output OUTPUT       Ouput directory

optional arguments:
  --metric {euclidean,cosine}
                        Metric to be used for distance between points
  --vector_type {spacy,cbow,skipgram,word2vec,doc2vec}
                        Vector representation to be used
  --vector_path VECTOR_PATH
                        If cbow, fasttext, word2vec or doc2vec is selected,
                        give the path of the trained embeddings
  --n_clusters N_CLUSTERS
                        Number of clusters to be used (if not set,
                        automatically choose one)
  --plot                Plot sum of squared errors and silhouette scores (only
                        if n_clusters is not defined)
  --method {elbow,silhouette}
                        Method for choosing optimal number of clusters
  --min_cl MIN_CL       Minimum number of clusters (only if n_clusters is not
                        defined)
  --max_cl MAX_CL       Maximum number of clusters (only if n_clusters is not
                        defined)
  --samples             If set, a file that contains a representative email
                        for each cluster is saved
  --keywords            If set, print some keywords for each cluster
  --sentence            If set, clustering is done using the sentences of the
                        emails instead of the entire emails

```
The number of clusters can be defined by the user or be computed automatically using one of the following methods:
- Elbow method
- Silhouette analysis

Also, the vector representation of the emails can be selected, that is a trivial factor for the resulting clusters. 
- [Spacy pre-trained Greek model](https://spacy.io/models/el)
- [Cbow model trained on user's emails](https://fasttext.cc/docs/en/unsupervised-tutorial.html)
- [Skipgram model trained on user's emails](https://fasttext.cc/docs/en/unsupervised-tutorial.html)
- [Word2Vec model trained on user's emails](https://radimrehurek.com/gensim/models/word2vec.html)
- [Doc2Vec model trained on user's emails](https://radimrehurek.com/gensim/models/doc2vec.html)

Finally, using ```--sentence``` arguments clustering is performed in the sentences of the emails (which is more efficient). ```--samples``` and ```--keywords``` arguments are useful in order to identify later the identity of each cluster.

The ```cluster2lm.py``` tool is used to create for each cluster a language model.
```
$ python cluster2lm.py -h
usage: cluster2lm.py [-h] --input INPUT

Tool for converting text to language model using SRILM toolkit

optional arguments:
  -h, --help     show this help message and exit

required arguments:
  --input INPUT  Input directory that contains the clusters
```

# Procedure

## Represent emails as vectors

Before clustering, we have to represent each email as a vector in such a way that similar emails will have a similar vector representation (semantic similarity). One simple way to achieve this is by using a [Bag of Words](https://machinelearningmastery.com/gentle-introduction-bag-words-model/) representation, but the results are not satisfying. The most efficient way to resolve text related problem and outperform Bag of Words is to use Greek word embeddings, which are available by [Spacy](https://spacy.io/models/el). 

It should be noted, that the Greek word embeddings that are used were trained as a part of a 2018 Google Summer of Code project that is available [here](https://github.com/eellak/gsoc2018-spacy). As we can see, their performance is really good:

```
>>> import spacy
>>> nlp = spacy.load('el_core_news_md')
>>> doc1 = nlp('Καλησπέρα τι κάνεις')
>>> doc2 = nlp('Γειά τι γίνεται')
>>> doc3 = nlp('Ευχαριστώ πολύ για την αποδοχή')
>>> doc1.similarity(doc2)
0.9827883400844197
>>> doc1.similarity(doc3)
0.18061352570108277
>>> doc2.similarity(doc3)
0.1755354704127123
```

## Cluster vectors using k-means

In order to cluster the emails, the k-means algorithm is used from the [sklearn](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html) library (others can be applied too). The most crucial part here is to automatically define the number of clusters. Two methods are applied:
- Elbow method
- Silhouette analysis
The second is preferred since it generally results in a smaller number of clusters.

## Create a language model for each cluster

As discussed in [Datasets and Adaptation](https://github.com/eellak/gsoc2019-sphinx/wiki/Datasets-and-Adaptation#language-model-adaptation), SRILM toolkit is used for creating the language models.