The ShiCo server uses [Word2Vec](https://code.google.com/p/word2vec/) models created from the KB data set. Here we provide information on the models provided as well as instructions on how to create your own model.

# Provided Models

We provide [a set of Word2Vec models](https://github.com/c-martinez/ShiCo/tree/master/word2vecModels) usable for tracking shifting concepts (in Dutch). These models were created from the KB newspaper archives between 1950 and 1990. Each model spans a 10 year period; the time periods covered by each model overlap. Documents in the newspaper archive were pre-processed using the same methodology as described [in these script](https://github.com/c-martinez/ShiCo/tree/master/shico/kbTokenizer).

## LFS
Because the word2vec models are rather big (about 30 GB), they are distributed using [Githug LFS](https://git-lfs.github.com/). If you want to use these models, install LFS and pull the models from our repo.

# Creating your own model

We use the [Gensim implementation of word2vec](https://radimrehurek.com/gensim/models/word2vec.html). You may want to create your own set of models for tracking shifting concepts, in your own language, for a different period of time, etc. The following is a list of issues to consider when creating your own model:

 - [This tutorial](http://rare-technologies.com/word2vec-tutorial/) may be useful to guide you in creating individual models.
 - Please name your models following the same convention used here: `<from year>_<to year>.w2v`, for example: `1950_1959.w2v`


