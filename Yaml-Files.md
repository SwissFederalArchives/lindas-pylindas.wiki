# Introduction
`PyCube` expects two yaml files as input: one describing the cube itself and one describing its dimensions. In the following, the content of these two files is described in more details.

### Namespaces 
| **PREFIX** | **IRI** | 
| --- | --- |
| `cube` | `https://cube.link/` |
| `dcterms` | `http://purl.org/dc/terms/` |
| `schema` | `http://schema.org/` |

***



## Cube Yaml


| Key | Status | Expected Entry | Description | Target Predicate | Comment |
| --- | --- | --- | --- | --- | --- |
|**Name** | Required | Key-Value pairs, with key being a language short hand (norm?) and the corresponding value | Name of the dataset with corresponding language | `schema:name`, `dcterms:title` | |
**Description** | Required | Key-Value pairs, with key being a langugage short hand (norm?) and the corresponding value | Description of the data set with correspoing language | `schema:description`, `dcterms:description` | |
|**Publisher** | Required | List of Key-Value pairs, with `key = IRI` and the correct IRI | Describes the publisher of the dataset with the correct IRI | `schema:publisher`, `dcterms:publisher` | |
|**Creator** | Required | List of Key-Value pairs, with `key = IRI` and the correct IRI | Describes the creator of the dataset with the correct IRI | `schema:creator`, `dcterms:creator` | |
|**Contributor** | Required | List of Key-Value pairs, with `key = IRI` and the correct IRI and `key = Name`| Describes the contributors of the dataset. with both, the correct IRI and name | `schema:contributor`, `dcterms:contributor` | |
|**Date Created** | Required | Date of Publication, given in ISO Format xxxx, i.e. YYYY-MM-DD | Publication date of the dataset.  |  |
