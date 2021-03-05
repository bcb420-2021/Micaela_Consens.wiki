# January 24, 2021

Time predicted: 1.5 hours 

Time taken: 1.75 hours

## Bioinformatics Basics
### Abstractions for Bioinformatics
*  transcription factors are involved in many processes (they can positively or negatively regulate many genes and other transcription factors which eventually influences protein expression
* proteins in turn undergo post translational modifications that are part of their regulation & function, and other proteins catalyze these modifications
* an abstraction to define these complex regulatory interactions is known as a "gene regulatory network", "a graph in which the nodes are gene labels and the edges define a relationship that is either activating or repressing... the individual facts are represented as the existence of nodes and edges, and as attributes to nodes and edges" 
* this abstraction cannot capture everything, as some transcription factors and proteins have conditional activating/repressing interactions (these interactions are dyanmic)

### Storing Data
* text files are a good place to *start* but ultimately small projects have a tendency to grow larger and text file storage isn't scalable, its worthwhile to spend time planning out your data model
* excel spreadsheets are the next step (note: excel sometimes turns gene names into dates, annoying) but it has two major caveats:
> complex queries need programming (in Visual Basic, you should just switch to R at this point) 

> excel is not scalable either
* even better is to use R, where you can store data as data frames or lists, or store them as an R object (allows us to read from disk, analyze, modify, and write back s.t. R becomes our database engine) or the third option is to connect R to a real database...
> "a relational database like mySQL, MariaDB, or PostgreSQL... an object/document database like {{WP|MongoDB}... or even a graph-database like Neo4j"

* mySQL allows us...
>  to scale data larger than what the computer can keep in memory all at once

> have concurrency, allows more than one person accesses data at the same time

> follows ACID (atomicity, consistency, isolation, durability) where 
1. atomicity is s.t. each transaction is handled "indivisibly", the entire transaction succeeds with all requested elements, or not at all
2. consistency is s.t. any transaction will bring the database from one valid state to another
3. isolation is s.t. any transactions that are concurrent results in the exact same database state as if transactions would have been executed serially, one after the other
4. durability is basically an autosave, s.t. a "committed transaction remains permanently committed, even in the event that the database crashes or later errors occur"

* an Entity-Relationship Diagram (ERD) is a "structural diagram for use in database design. An ERD contains different symbols and connectors that visualize two important information: The major entities within the system scope, and the inter-relationships among these entities" (Visual Paradigm, 2020)

### Bioinformatics Databases
* [databases](https://bcb420-2021.github.io/Bioinfo_Basics/boris_docs/BIN-Databases.pdf)
* primary databases are archives of experimental results 
* secondary databases curate compilations and interpretations

### NCBI Data Services
* the Entrex system (Entrez Help, 2005)
1. boolean operators:  AND (intersection) , OR (union) , NOT ("documents that contain the term on the left but not the term on the right of the operator, the subtraction of the right hand search from the one on the left")
2. wildcards: ending of the term is replaced by an asterisk “*” to represent any character
3. filters: facet filters may restrict to certain types of records or exclude undesired ones
4. limits: is it the stuff in [ ] ? here Mbp1[protein name] AND "Saccharomyces cerevisiae"[organism] 


### References
Entrez Help [Internet]. Bethesda (MD): National Center for Biotechnology Information (US); 2005-. Entrez Help. 2006 Jan 20 [Updated 2016 May 31]. Available from: https://www.ncbi.nlm.nih.gov/books/NBK3837/

Steipe, B., & Isserlin, R. (2021, January 8). BCB420 - Computational System Biology Bioinfo - Basics. Retrieved January 24, 2021, from https://bcb420-2021.github.io/Bioinfo_Basics/index.html

Visual Paradigm. (2020). What is Entity Relationship Diagram (ERD)? Retrieved January 24, 2021, from https://www.visual-paradigm.com/guide/data-modeling/what-is-entity-relationship-diagram/