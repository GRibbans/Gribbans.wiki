[[/images/ghwiki-header-img13.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

Notes on how to prepare AI input data (training, finetuning, and RAG) from sources such as a personal or company knowledge base.

## 1. Word2Vec

Resource: https://en.wikipedia.org/wiki/Word2vec

### Goals of Word2Vec

It aims to capture semantic relationships between words based on their co-occurrence patterns in a large corpus of text data

### Approach of Word2Vec

Word2vec is a technique in natural language processing (NLP) for obtaining vector representations of words. These vectors capture information about the meaning of the word based on the surrounding words. The word2vec algorithm estimates these representations by modeling text in a large corpus.

### Benefits of Word2Vec

Once trained, such a model can detect synonymous words or suggest additional words for a partial sentence.

## 2. GloVE Model

### Goals of GloVE Model

GloVe model aims to explicitly induce regularities in word vectors and finds origin of learning relationship between words.

### Approach of GloVE Model

It is a word vector technique that leverages both global and local statistics of a corpus in order to come up with a principled loss function.

> At its core, it is able to put words into a vector space, where similar words cluster together and different words repel.

Unlike Word2vec, GloVe does not rely just on local statistics (local context information of words), but incorporates global statistics (word co-occurrence) to obtain word vectors.

### Benefits of GloVE Model

They catch both the _semantic and syntactic implications_ of words. This is due to the fact that the co-occurrence matrix considers both the _context in which the words appear_ and the _frequency with which they occur together_.

It allows for _parallel implementation_, which means that it's easier to train over more data.

It is believed (GloVe) to combine the benefits of the word2vec _skip-gram model_ in the word analogy tasks, with those of _matrix factorization methods_ exploiting global statistical information.

## 3. BERT (and RoBERTa)

> _"BERT means Bidirectional Encoder Representations from Transformers"_

### Goals of BERT

 To convert words into a format useful for AI models to undergo language processing pre-training.

### Approach of BERT

BERT converts words into numbers. This process is important because machine learning models use numbers, not words, as inputs

BERT is based on transformers, a deep learning model in which every output element is connected to every input element, and the weightings between them are dynamically calculated based upon their connection.

### Benefits of BERT

BERT and RoBERTa achieve impressive performance by mining semantic information from large-scale unlabeled texts and incorporating it into pre-trained models.

These models can be fine-tuned for specific tasks, which improves their effectiveness.

## 4. Semantic chunking

### Goals of Semantic chunking

Much like with humans, this helps the AI to understand, and recall correctky, the relevant information.

### Approach of Semantic chunking

Chunking is the process of breaking down large pieces of text into smaller segments.

Followed on by a subsequent recoding of smaller units of information into larger, familiar units.

Division boundaries are focused on sentence subject and use significant computational algorithmically complex resources.

However, it has the distinct advantage of maintaining semantic consistency within each chunk.

### Benefits of Semantic chunking

It's a method to cut back on details and make your life more manageable.

Chunking is often assumed to help bypassing the limited capacity of working memory (WM)

***

## Next Steps for the Note

### 5 Levels Of Text Splitting

> - https://github.com/FullStackRetrieval-com/RetrievalTutorials/blob/main/tutorials/LevelsOfTextSplitting/5_Levels_Of_Text_Splitting.ipynb

Level 1: _Character Splitting_

- Simple static character chunks of data

Level 2: _Recursive Character Text Splitting_

- Recursive chunking based on a list of separators

Level 3: _Document Specific Splitting_

- Various chunking methods for different document types (PDF, Python, Markdown)

Level 4: _Semantic Splitting_

- Embedding walk based chunking

Level 5: _Agentic Splitting_

- Experimental method of splitting text with an agent-like system. Good for if you believe that token cost will trend to $0.00

Bonus Level: _Alternative Representation Chunking + Indexing_

- Derivative representations of your raw text that will aid in retrieval and indexing

## Wiki Todo List

- [ ] RALM (LLM + RAG)
- [ ] RAFT “Retrieval-Augmented Fine-Tuning” combines RAG and Fine-Tuning for better domain adaptation.
- [ ] Domain-specific Fine-tuning (DSF)
