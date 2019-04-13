## BM25
***

The system was designed leveraging the benefits of the two-step learning to ranking approach. In the two Step Learning to rank approach the performance of the re-ranker widely relies on the performance of the initial ranker. To build an effective ranker we used one of the most prominent and proven algorithms for search similarity called > BM25>. The BM25 is a large corpus search algorithm works based on the document length and term frequency feature to rank the relevance of the document with respect to the user entered query.
                 
## Implementation
***
The Lucene API was used to add the search functionality to the CAR Engine. The Index built using the Lucene was queried every time to search for the relevant paragraphs in the entire corpus. The Supplied query to the system can be a single word or multi-word query hence the query was parsed before being fed being search using a AND operator to retrieve based on all the query terms. Once the query was passed the query information was processed using the Index searcher which retrieved the requested number of results and ranked it based on BM25 search similarity function. 




##Code.

***
The entire source to develop the index was implemented using the Java Programming Language. The program was written to be thread safe and also handles all the exception pretty well. To replicate the Search process, java version 1.8(JDK) must be used as the former version was used in building the application. The code for the model is situated at Car-challenger/src/Helper.java.