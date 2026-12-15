# S2. Clustering settings

| Setting | Value |
|---|---|
| Input | Sub-topic labels returned by the topic prompt, embedded as written |
| Grouped | Separately within each OSHA index entry |
| Embedding model | text-embedding-3-small |
| Embedding dimensions | 1,536 |
| Clustering method | Agglomerative hierarchical clustering |
| Linkage | Average |
| Distance | Cosine |
| Number of groups in an entry | Preset at one per eight labels, rounded to the nearest whole number, with a minimum of 2 and a maximum of 20 |
| Entry with a single label | Formed one group |
