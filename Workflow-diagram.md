## Workflow diagram 

```mermaid
flowchart TD

A[Input: Phylogenetic Trees<br>.txt Newick] --> B[Parsing & Validation]
B --> C[Extract Splits from Trees]
C --> D[Compute RF Distance Matrix]
D --> E[K-means Clustering]

E --> F[Try multiple K values]
F --> G[Evaluate with CH / BH]
G --> H[Select Optimal K]

H --> I[Build Supertrees per Cluster]
I --> J[Output Results]

J --> K1[output.txt<br>Cluster content]
J --> K2[stat.csv<br>Statistics]