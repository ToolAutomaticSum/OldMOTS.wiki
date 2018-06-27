# MOTS Pipeline

For the purpose of implementing state-of-the-art methods and facilitating new methods implementation, we use the pipeline decomposed as in figure.

![](https://github.com/ToolAutomaticSum/MOTS/blob/master/docs/wiki/pipeline_MOTS.PNG)

Core of our system, a summarization method is decomposed in four steps. These four steps follow the classic way of computing extractive or semi-extractive summaries. First, a method must define what a token is and how it is identified in the system. This is the index building step. Then, the method must express how a sentence is represented. This is the sentence characteristics building step. Next, it can score the sentences (not every extractive summarization method requires sentences to be scored). This is the sentence scoring step. Finally, sentences have to be selected to appear in the summary. This is the selection method step. 

A method can have multiple IndexBuilder, CharacteristicBuilder and ScoringMethod to easily combine different approaches. Each method builds a summary that can be scored using the ROUGE package, encapsulated in our system.


So MOTS system consists in reading a "multicorpus" and apply a summarization model to compute summaries. A summarization model is composed of three steps, each of them decomposable and modular:

* [Preprocess](): Apply preprocessing to each text from the multicorpus: Cutting raw text into sentences/words, lemmatization, stemming, stop words filtering, POS tagging;
* [Process]() : At this step, one or more methods are applied to summarize every single corpus. A summarization method is decomposed as: 
    * [IndexBuilder]() (5 implemented): index generation for words/n-grams;
    * [CharacteristicBuilder]() (8 implemented): generation of sentence characteristics based on the index;
    * [ScoringMethod]() (4 implemented): sentence scoring based on the characteristics;
    * [SelectionMethod]() (5 implemented): sentence selection according to sentence scores and/or  characteristics;
* [Post-processing]() (currently in development) : here can be implemented methods that are processed after sentence selection, for example sentence re-ordering, pronominal reference resolution, sentence compression...