# The BERT based Question Answering System
## Team: CAR

### Introduction:
       The Traditional Information Retrieval system aims to answer the question with a varied and multifaceted question with a multitude of lookup answering the question most relevant to the query. The CAR System aims to provide a more precise answer to an open-ended question looking up across the Wikipedia corpus. For example, a person querying about the Lifecycle of the Caterpillar the user would expect to read about the article describing the birth, maturity and the death of the creature the system aims to provide the user more precise answers to the user query. 
       In the system, we have implemented a Complex Question Answering system in a two-step ranking Learning to Rank approach. We have measured the relevance of the article with respect to the query using the BM25 algorithm tuned with their parameters. The results of the BM25 are re-ranked using the BERT based sentence classification model to improve the relevance of the results to the query.

Methods:


       Neural IR retrieval is gaining new traction in the domain of Information Retrieval. The Neural IR re-ranker builds on top of the State of the art Neural Network model to model the context of the Paragraph to improve retrieval performance. The Wikipedia articles snapshots till the month of "July,2017 to be modified" was used in building the Information Retrieval engine. The Lucene, a Java-based toolkit was used in building the index.

### Indexing using Lucene:

### Initial Ranker using BM25: 

### Neural IR ranking based on BERT:

### Conclusion

      
