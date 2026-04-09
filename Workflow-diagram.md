```markdown
```mermaid
flowchart LR
    subgraph Input
        A[Phylogenetic Trees<br>(Newick)]
    end

    subgraph Processing
        B[RF Distance Computation]
        C[K-means Clustering]
    end

    subgraph Validation
        D[CH / BH Evaluation]
        E[Optimal K Selection]
    end

    subgraph Output
        F[Supertree Construction]
        G[Results Export]
    end

    A --> B --> C --> D --> E --> F --> G