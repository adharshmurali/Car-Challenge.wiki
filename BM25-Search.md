## Search 
***

The system was designed leveraging the benefits of the two-step learning to ranking approach. In the two Step Learning to rank approach the performance of the re-ranker widely relies on the performance of the initial ranker. To build an effective ranker we used one of the most prominent and proven algorithm for search similarity called > BM25>. The BM25 is a large corpus search algorithm works based on the document length and term frequency feature to rank the relevance of the document with respect to the user entered query.  The Mathematical formula of BM25

                                       \begin{displaymath}
RSV_d = \sum_{t \in q} \log\left[\frac{N}{\docf_t}\right]\cd...
...mf_{td}}
{k_1 ((1-b) + b\times (L_d/ L_{ave})) + \termf_{td}}
\end{displaymath}