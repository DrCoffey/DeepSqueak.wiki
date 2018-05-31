In addition to [<span class="underline">manually
classifying</span>](selection-review) calls, DeepSqueak includes two
automated methods.

[<span class="underline">Unsupervised
clustering</span>](unsupervised-clustering) applies featured-based
machine learning with *k*-means to cluster calls, by minimizing the
variance between a call's features and the nearest prototype cluster.

[<span class="underline">Supervised
classification</span>](supervised-classification) uses a convolution
neural network to classify calls based on the spectrogram.

We've found that creating clustering with unsupervised methods, and
using the cleanest clusters to train a supervised classification
network, resulted in fast and accurate clustering.

Clusters may be viewed and renamed with "Tools \> Call Classification \>
View Clusters"