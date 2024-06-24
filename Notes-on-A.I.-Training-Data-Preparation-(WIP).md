Notes on how to prepare AI input data (training, finetuning, and RAG) from sources such as a personal or company knowledge base.

## Word2Vec

Resource: https://en.wikipedia.org/wiki/Word2vec

### Goal
It aims to capture semantic relationships between words based on their co-occurrence patterns in a large corpus of text data

### Approach
Word2vec is a technique in natural language processing (NLP) for obtaining vector representations of words. These vectors capture information about the meaning of the word based on the surrounding words. The word2vec algorithm estimates these representations by modeling text in a large corpus.

### Benefit
Once trained, such a model can detect synonymous words or suggest additional words for a partial sentence.

## GloVE Model

### Goal
GloVe model aims to explicitly induce regularities in word vectors and finds origin of learning relationship between words.

### Approach
It is a word vector technique that leverages both global and local statistics of a corpus in order to come up with a principled loss function.

> At its core, it is able to put words into a vector space, where similar words cluster together and different words repel.

Unlike Word2vec, GloVe does not rely just on local statistics (local context information of words), but incorporates global statistics (word co-occurrence) to obtain word vectors.

### Benefit
They catch both the _semantic and syntactic implications_ of words. This is due to the fact that the co-occurrence matrix considers both the _context in which the words appear_ and the _frequency with which they occur together_.

It allows for _parallel implementation_, which means that it's easier to train over more data.

It is believed (GloVe) to combine the benefits of the word2vec _skip-gram model_ in the word analogy tasks, with those of _matrix factorization methods_ exploiting global statistical information.

## BERT (and RoBERTa)

> _"BERT means Bidirectional Encoder Representations from Transformers"_

### Goal
 To convert words into a format useful for AI models to undergo language processing pre-training.

### Approach
BERT converts words into numbers. This process is important because machine learning models use numbers, not words, as inputs

BERT is based on transformers, a deep learning model in which every output element is connected to every input element, and the weightings between them are dynamically calculated based upon their connection.

### Benefit
BERT and RoBERTa achieve impressive performance by mining semantic information from large-scale unlabeled texts and incorporating it into pre-trained models.

These models can be fine-tuned for specific tasks, which improves their effectiveness.

## Semantic chunking

### Goal
Much like with humans, this helps the AI to understand, and recall correctky, the relevant information.

### Approach
Chunking is the process of breaking down large pieces of text into smaller segments.

Followed on by a subsequent recoding of smaller units of information into larger, familiar units. 

Division boundaries are focused on sentence subject and use significant computational algorithmically complex resources. 

However, it has the distinct advantage of maintaining semantic consistency within each chunk.

### Benefit
It's a method to cut back on details and make your life more manageable.

Chunking is often assumed to help bypassing the limited capacity of working memory (WM)
