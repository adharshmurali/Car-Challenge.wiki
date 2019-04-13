## Data
***
The CAR information system was developed using the training paragraphs released by the Organizers of the TREC CAR challenge. The data was released as a Concise Binary Object Representation hence the data had to parsed before being indexed. The organizers had released tools to decode the data representation and to build the IR system[1]. The released tool had the functionalities to retrieve paragraphs, Entity and other related information about the training paragraphs.
## Indexing
Lucene is a java based open source information toolkit used for building a full fledge Information Retrieval system. Lucene API(7.0.1) was used in building the Index for the application. The data for the building the system was released as .cbor files by the competition organizers hence 



References
[1][TREC CAR Tools](https://github.com/TREMA-UNH/trec-car-tools)