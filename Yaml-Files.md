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

***

## Shape Yaml

| Key | Status | Expected Entry | Description | Target Predicate | Comment |
| --- | --- | --- | --- | --- | --- |
| **dimensions** | Required | Key-Value pairs, with keys being the column names in the provided data frame | `sh:property` | the expected values are dimension shapes, described below |

### Dimension Shape
| Key | Status | Expected Entry | Description | Target Predicate | Comment |
| --- | --- | --- | --- | --- | --- |
|**name** | Required | Key-Value pairs, with key being a language short hand and the corresponding value | Name of the dimension with corresponding language | `schema:name` | |
|**description** | Required | Key-Value pairs, with key being a language short hand and the corresponding value | Description of the dimension with corresponding language | `schema:description` | |
|**dimension type** | Required | Either `Key Dimension`, `Measure Dimension` or `Standard Error` | Type of dimension, which either is a measure dimension, key dimension or a standard error. Can only be one | `rdf:type` | |
|**scale type** | Required | Either `nominal`, `ordinal`, `interval`, or `ratio` | Ratio type of dimension. Please refer to [link einfügen] for further details. | `qudt:scaleType`| |
|**path** | required | a per cube unique string `path`, describing the predicate used for the dimension. | `cube:Observation` are written with `<cube_uri/observation/[unique_identifier]> <base_uri/path> "Value"`. | `sh:path` | | 
|**mapping** | required for dimensions using URI objects | key-value pairs, at least one key-value pair with key `type` and value being either `replace` or `additive` | a logic which should be employed when mapping values in the data frame to some URI | None | see comments below | 
|**unit** | required for measure dimensions | a unit from the qudt:unit namespace. Refer to [these Units here](https://www.qudt.org/doc/DOC_VOCAB-UNITS.html) - namespace does not need to be provided, for example for kg, provide `KiloGM` | Unit in which the measure dimension is provided | `unit:hasUnit` | |
|**datatype** | Required | a datatype defined in [section 3](https://www.w3.org/TR/xmlschema-2/#built-in-datatypes), without namespace | the datatype of the column in question | `sh:datatype` | currently, `cube:Undefined` is not yet supported

## New features: Shared dimension generation + Concept tables
Early March 2025, those two new features were added.  
As there might be some refactoring about the yaml configuration, you can currently find the explanations in the respective README and in the yaml examples as comments:
- Shared dimensions: [README](https://github.com/Kronmar-Bafu/lindas-pylindas/blob/main/pylindas/pyshareddimension/README.md) and [sd_description.yml](https://github.com/Kronmar-Bafu/lindas-pylindas/blob/main/example/Shared_Dimensions/shared_dimension_generation/sd_description.yml)  
- Concept tables: [README](https://github.com/Kronmar-Bafu/lindas-pylindas/blob/main/example/Cubes/concept_table_airport/README.md) and [description.yml](https://github.com/Kronmar-Bafu/lindas-pylindas/blob/main/example/Cubes/concept_table_airport/description.yml)

