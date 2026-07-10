# Theory

The engine is a recombination of established techniques, not a new invention. The named prior art:

| Concept in the engine                | Prior art                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| declared / synthesized / inherited   | **attribute grammars** (Knuth, 1968). JastAdd, Silver, Kiama are production AG tools |
| construct / attribute / metaprogram  | the **decorated AST**: parse, semantic analysis, transformation                      |
| `attr(path, name, value)`            | the **entity-attribute-value** model. RDF triple stores, Datomic datoms              |
| a program queried as a relation      | **program-as-database**: CodeQL/Semmle, Glean, Doop/Souffle                          |
| the description sharing substructure | **hash-consing / maximal sharing**. ATerm                                            |
