## Data
***
The CAR information system was developed using the training paragraphs released by the Organizers of the TREC CAR challenge. The data was released as a Concise Binary Object Representation hence the data had to parsed before being indexed. The organizers had released tools to decode the data representation and to build the IR system[1]. The released tool had the functionalities to retrieve paragraphs, Entity and other related information about the training paragraphs.
## Indexing

***

Lucene is a java based open source information toolkit used for building a full fledge Information Retrieval system. Lucene API(7.0.1) was used in building the Index for the application. The training paragraphs and their ID were indexed for the System. The Lucene Considers each of the paragraphs as a separate document for indexing so using the TREC tools for every data point in the TREC training data the paragraph ID and text was retrieved and later indexed. The Standard Analyzer was used in parsing each word in the paragraph to build an inverted index. In order to support the retrieval using both the Paragraph ID and the Keyword, both the ID and Paragraph was stored as a Stored field.

Code
***
The entire source to develop the index was implemented using the Java Programming Language. The program was written to be thread safe and also handles all the exception pretty well. To replicate the Indexing process, java version 1.8(JDK) must be used as the former version was used in building the application.



References

***

[1][TREC CAR Tools](https://github.com/TREMA-UNH/trec-car-tools)

