# The BERT based Question Answering System
## Team: CAR
Introduction:
***

      The traditional Information Retrieval Engine answers a varied and Multifaceted question with entity lookup ranked based on the entity similarity to the query. The Complex Answer Retrieval aims at answering the open-ended question with more precise and well-framed answers. For example the query about the animal Elephant the user might be interested in studying the life cycle of the animal to which CAR system would retrieve a paragraph summarizing the history of the Elephant, the birth and the maturation process, and the death of the elephants. We have developed a Complex Question Answering system in a two-step Learning to Rank approach leveraging the benefits of Neural IR system. The Initial Ranker was built using a BM25 based similarity with tuned parameters which was used in training the Neural IR ranker to improve the retrieval performance of the system.

Methods:

***

       Neural IR track has gained new traction in the field of Information Retrieval. The Neural Networks are undoubtedly the state of the art Machine Learning mechanisms of recent times. The key advantages of the neural network are its ability to extract the features from the large-sized raw input, for instance, the neural network can extract the saliency and the term frequency features from the input which can be used to better improve the performance of the model. 
     We developed our system using a Pre-trined Multilayer Birdirection transformer encoder-decoder architecture to use the context-aware feature of data in re-ranking the retrieved results. To the existent model architecture, we added a dense layer with softmax activation to build a sentence classification task. The model was trained on the retrieved results from the BM25 which was annotated against the gold standard released for the TREC-2017 CAR challenge. The data for the system was retrieved from the TREC CAR challenge which was a dump of Wikipedia articles. The model showed better performance when benchmarked against the results of TREC 2017 challenge winners.


      
