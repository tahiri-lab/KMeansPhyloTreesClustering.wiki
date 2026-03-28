#  HOME

# KMPTC - KMeans Phylogenetic Trees Clustering

KMPTC is a multi-platform application for clustering phylogenetic trees using K-means and inferring multiple supertrees.

---

##  Features

- Clustering phylogenetic trees using K-means
- Supports trees with same or overlapping leaves
- Uses Robinson-Foulds distance
- Automatic selection of optimal number of clusters (CH / BH)
- Supertree inference for each cluster

---

##  Quick Start

```bash
git clone https://github.com/tahiri-lab/KMeansPhylogeneticTreesClustering.git
cd src
make install
```

```bash
./KMPTC -tree ../data/your_file.txt 1 0.2 3 8
```

---

#  Installation

## Requirements

- git 2.35.1+
- macOS (tested on Monterey 12.5)

## Steps

```bash
git clone https://github.com/tahiri-lab/KMeansPhylogeneticTreesClustering.git
cd KMeansPhylogeneticTreesClustering/src
make install
```

## Help command

```bash
make help
```

---

#  Usage

## Command

```bash
./KMPTC -tree input_file cluster_validity_index α Kmin Kmax
```

## Description

This command clusters phylogenetic trees using K-means and returns:

- Clusters of trees
- Optimal number of clusters
- Supertrees

---

#  Parameters

## input_file
Path to the input file (Newick format)

## cluster_validity_index
- 1 → Calinski-Harabasz (CH)
- 2 → Ball-Hall (BH)

## α (alpha)
Penalty parameter for species overlap  
Range: 0 to 1

## Kmin
Minimum number of clusters

- CH → Kmin ≥ 2
- BH → Kmin ≥ 1

## Kmax
Maximum number of clusters

Constraint:  
Kmax ≤ N - 1  
(N = number of trees)

---



##  Choosing the best K

Two indices are used:

### Calinski-Harabasz (CH)
- Maximizes separation between clusters
- Good when clusters are well separated

### Ball-Hall (BH)
- Minimizes variance inside clusters
- Focuses on compact clusters

---

##  Supertrees

For each cluster:

- A supertree is inferred  
- Represents the group of trees  

---

#  Input / Output

## Input

- Located in `data/`
- Must be in **Newick format**

---

## Output

Generated in `output/`

### Files

- `stat.csv`
  - Clustering statistics

- `output.txt`
  - Cluster content

---

#  Example

## Example 

```bash
./KMPTC -tree ../data/Covid-19_trees.txt 1 0.2 3 8
```

## Using Makefile

```bash
make execute
```

---

#  FAQ

## Why choose CH or BH?

- CH → better for separated clusters  
- BH → better for compact clusters  

---

## What is α?

Controls penalty for species overlap between trees.

---

## Why choose Kmin and Kmax?

K-means requires a predefined number of clusters.  
CH/BH help determine the optimal K.

---

## What is a supertree?

A tree summarizing all trees in a cluster.

#  Real-World Interpretation

In real biological contexts, phylogenetic trees represent possible evolutionary relationships between species, genes, or viruses.

However, due to:

- different datasets  
- different genes  
- different inference methods  

multiple phylogenetic trees can be generated for the same problem.

KMPTC helps to make sense of this complexity.

## Key idea

- Each tree = one possible evolutionary hypothesis  
- RF distance = measures how different two hypotheses are  
- K-means = groups similar hypotheses together  

## What clustering reveals

Each cluster represents:

- a consistent evolutionary pattern  
- a group of trees that tell a similar evolutionary story  

## Why this is useful

- Identify dominant evolutionary scenarios  
- Detect alternative evolutionary pathways  
- Reduce complexity from many trees to a few meaningful groups  

## Supertrees interpretation

For each cluster:

- a supertree summarizes the trees in that cluster  
- it represents a **main evolutionary hypothesis**

## Example use cases

- Virus evolution tracking (e.g., COVID-19 variants)  
- Comparing gene evolution across species  
- Validating evolutionary models  

---
