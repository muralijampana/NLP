NATURAL LANGUAGE PROCESSING (NLP)
=================================
A beginner-friendly guide to essential NLP concepts

1. WHAT IS NLP?
---------------
Natural Language Processing (NLP) is a field of artificial intelligence (AI) that helps computers work with human language, including written text and speech. NLP combines ideas from linguistics, computer science, and machine learning to analyze and generate language.

Common applications:
- Spam detection and email classification
- Sentiment analysis of product reviews
- Chatbots and virtual assistants
- Search and question answering
- Text summarization and translation
- Extracting people, places, and organizations from documents

2. NLP DATA PREPROCESSING
-------------------------
Preprocessing prepares raw text for analysis or modeling. The right steps depend on the problem: for example, punctuation and capitalization may matter for sentiment or named entities.

Typical workflow:
1) Collect text: reviews, articles, messages, or documents.
2) Clean unwanted artifacts: normalize whitespace and handle HTML or noisy characters when appropriate.
3) Normalize case: optionally convert text to lowercase.
4) Tokenize: split text into useful units such as words or subwords.
5) Handle stopwords: optionally remove frequent words like 'the' and 'is'; do not blindly remove negations such as 'not'.
6) Normalize word forms: use stemming or lemmatization if useful.
7) Extract linguistic information: POS tags or named entities when needed.
8) Convert text to numeric features: Bag of Words or TF-IDF for traditional machine-learning models.
9) Split data into train and test sets, fitting learned preprocessing steps on training data only to avoid data leakage.

Example:
Raw:             'The Cats are RUNNING quickly!'
Lowercase:       'the cats are running quickly!'
Word tokens:     ['the', 'cats', 'are', 'running', 'quickly', '!']
Lemmas (sample): ['the', 'cat', 'be', 'run', 'quickly', '!']

3. TOKENIZATION
---------------
Tokenization splits text into smaller units called tokens. Tokens can be sentences, words, punctuation marks, or subword fragments.

Example: 'I enjoy learning NLP.'
Possible tokens: ['I', 'enjoy', 'learning', 'NLP', '.']

Why it matters: most NLP operations work with tokens rather than an undivided text string. Tokenization rules vary by language and model.

4. STEMMING
-----------
Stemming reduces related words by stripping or changing affixes according to algorithmic rules. The result is not always a dictionary word.

Examples (illustrative, algorithm-dependent):
- running -> run
- studies -> studi
- connected -> connect

Why use it? It can group related word forms efficiently in search and traditional text classification. A common algorithm is Porter stemming (available in NLTK).

5. LEMMATIZATION
----------------
Lemmatization maps an inflected word to its dictionary base form (lemma), often using grammatical context.

Examples:
- running (verb) -> run
- mice -> mouse
- was -> be
- better (adjective) -> good (depending on the model/context)

Stemming vs. lemmatization:
- Stemming: rule-based shortening; may produce non-words, e.g., studies -> studi.
- Lemmatization: linguistic base form; e.g., studies -> study.
- Neither is universally required; modern language-model workflows often use their own tokenizers.

6. PART-OF-SPEECH (POS) TAGGING
-------------------------------
POS tagging identifies the grammatical function of each token in context.

Common tags:
- NOUN: book, city
- VERB: read, run
- ADJ: beautiful, quick
- ADV: slowly, carefully
- PRON: she, they
- PROPN: Priya, Hyderabad

Example: 'The happy student reads.'
The -> determiner (DET)
happy -> adjective (ADJ)
student -> noun (NOUN)
reads -> verb (VERB)
. -> punctuation (PUNCT)

Why use it? POS tags are useful in grammatical analysis, parsing, and context-sensitive lemmatization.

7. NAMED ENTITY RECOGNITION (NER)
---------------------------------
NER finds text spans referring to real-world entities and assigns categories such as people, organizations, and locations.

Example: 'Ada works at Microsoft in Hyderabad.'
Ada       -> PERSON
Microsoft -> ORG
Hyderabad -> GPE (geopolitical entity, in common tag sets)

Why use it? NER helps organize documents, extract information from news or resumes, and build searchable knowledge bases. Entity categories depend on the NLP model.

8. BAG OF WORDS (BoW)
---------------------
Bag of Words represents a document by counts of vocabulary terms. Basic BoW ignores the original ordering of words.

Documents:
D1: 'cats like milk'
D2: 'dogs like milk'
Vocabulary: [cats, dogs, like, milk]
D1 counts: [1, 0, 1, 1]
D2 counts: [0, 1, 1, 1]

Advantages:
- Simple and interpretable
- Useful baseline for document classification
Limitations:
- Does not capture word order or meaning in its basic form
- Can produce many sparse features

Python library: scikit-learn CountVectorizer.

9. TF-IDF (TERM FREQUENCY-INVERSE DOCUMENT FREQUENCY)
-----------------------------------------------------
TF-IDF gives a term a weight based on how frequently it appears within a document and how rare it is across the collection of documents.

Intuition:
- A word appearing repeatedly in one document may be important there.
- A word appearing in nearly every document is less distinctive.

High TF-IDF: a relatively distinctive term important to a document.
Low TF-IDF: a term that contributes little distinctiveness, often because it is common across documents.

Conceptual formula:
TF-IDF(term, document) = TF(term, document) x IDF(term)
where TF measures within-document frequency and IDF downweights terms found in many documents. Exact formula, smoothing, and normalization vary by implementation.

Example:
In a collection of sports and science articles, 'photosynthesis' may receive a high weight in a biology article, whereas 'the' usually contributes little.

Advantages:
- Highlights potentially informative words
- Often strong for search and text classification
Limitations:
- Does not intrinsically understand semantic similarity or full word order
- Can struggle with synonyms and context

Python library: scikit-learn TfidfVectorizer.

10. BoW VS. TF-IDF
------------------
BoW:    Represents documents using word counts.
TF-IDF: Represents documents using adjusted weights that account for how common words are across documents.
Both:   Make numeric features and usually ignore word order in their basic unigram form.

11. EXAMPLE NLP PROJECT WORKFLOW
--------------------------------
Task: Classify product reviews as positive or negative.
1) Collect labeled reviews.
2) Split reviews into training and testing sets.
3) Clean text carefully; do not remove words such as 'not' without considering meaning.
4) Tokenize, with optional normalization.
5) Fit TF-IDF on training reviews and transform both splits.
6) Train a classifier, such as logistic regression.
7) Evaluate with precision, recall, F1-score, and a confusion matrix.
8) Analyze errors and improve the approach.

12. POPULAR PYTHON NLP TOOLS
----------------------------
- NLTK: tokenization, stemming, and educational NLP utilities.
- spaCy: tokenization, lemmatization, POS tagging, and NER with trained pipelines.
- scikit-learn: BoW, TF-IDF, and conventional machine-learning classifiers.

PROJECT FILE
------------
spacy.ipynb: Notebook associated with this repository. Open it in Jupyter Notebook or VS Code to explore its contents.

REFERENCES
----------
spaCy linguistic features: https://spacy.io/usage/linguistic-features/
NLTK stemming: https://www.nltk.org/howto/stem.html
scikit-learn feature extraction: https://scikit-learn.org/stable/modules/feature_extraction.html
scikit-learn TF-IDF: https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html


