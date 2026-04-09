```mermaid
flowchart LR
    A[Input Trees<br>(Newick file)] --> B[Compute Distances<br>Robinson-Foulds]
    B --> C[K-means Clustering]
    C --> D[Cluster Validation<br>CH / BH indices]
    D --> E[Select Optimal K]
    E --> F[Build Supertrees]
    F --> G[Output Results<br>stat.csv / output.txt]