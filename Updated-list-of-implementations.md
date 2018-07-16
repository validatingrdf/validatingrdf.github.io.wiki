This is the updated list of ShEx/SHACL implementations:

Mentioned in book:
- shex: http://book.validatingrdf.com/bookHtml010.html#sec63
- shacl: http://book.validatingrdf.com/bookHtml011.html#sec124

New ones:

| name           | ver/date        | shapes      | language | playground                           | source/distribution                                                 | Uses/dependencies. Applied to                                               | Contact       |
|----------------|-----------------|-------------|----------|--------------------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------------------|---------------|
| PyShEx         |                 | shex        | python   |                                      | https://github.com/hsolbrig/PyShEx                                  |                                                                             | @hsolbrig     |
| ShExJava       | 1.1a 2018-06-25 | shex        | java     | http://shexjava.lille.inria.fr/      | https://github.com/iovka/shex-java                                  | RDF4J, Jena, JSON-LD-Java, OWL API, Clerezza                                | @iovka        |
| ShEx NPM       |                 | shex        | js       |                                      | https://www.npmjs.com/package/shex                                  | node.js, shex.js                                                            |               |
| SHACL batch    |                 | shacl       | java     |                                      | https://github.com/PaulZH/shacl-batch-validator                     | SHACL API, Jena, Spring Boot. Output reports are turtle or html             | @PaulZH       |
| ELI-validator  |                 | shacl       | java     | http://labs.sparna.fr/eli-validator/ |                                                                     | SHACL API, Jena, Semargl RDFa parser. European Legislation Identifier (ELI) | @tfrancart    |
| ShEx-validator |                 | shex        | js       |                                      | https://github.com/HW-SWeL/ShEx-validator                           | Node.js, NPM, Bower, shex.js                                                | @AlasdairGray |
| Validata       |                 | shex        | js       | http://hw-swel.github.io/Validata/   | https://github.com/HW-SWeL/Validata                                 | ShEx-validator, browserify. HCLS-datasets, DCAT, OpenPhacts, bioschemas     | @AlasdairGray |
| ShaclEx        |                 | shacl, shex | scala    | http://shaclex.herokuapp.com/        | https://github.com/labra/rdfshape, https://github.com/labra/shaclex | Scala, SBT. FHIR, Wikidata, Schema.org, book examples                       | @labra        |
|                |                 |             |          |                                      |                                                                     |                                                                             |               |
