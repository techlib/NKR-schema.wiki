
| id              | name                       | data type | cardinality | description                                                            |
|-----------------|----------------------------|-----------|-------------|------------------------------------------------------------------------|
| id              | NKR repository identifier  | string    | 1..1        | Internal identifier of the NKR records - Handle.                       |
| repositoryName  | Repository name            | string    | 1..1        | Official repository name (usually in the original language).           |
| additionalName  | Alternative repository name| string    | 0..n        | Alternative repository name or acronym of the official repository name.|