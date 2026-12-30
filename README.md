# hierarchical-cyclic-lrcs
Code and computational experiments for the paper "Hierarchical Cyclic LRCs via Generalized Weighted Subgroup-Coset Embeddings".

# Hierarchical Cyclic LRCs via Generalized Weighted Subgroup-Coset Embeddings

**Authors:** Rabia Zengin, Suayb S. Arslan, Mehmet E. Koroglu

This repository provides the Magma implementations of the constructions and computational results presented in the manuscript.

## Contents

| File | Description |
|---|---|
| `HLRC_rack_table.txt` | Computation of code parameters, local codes, rack-repairability properties, and repair equations (Tables 2 and 3). |
| `HLRC_repair_costs.txt` | Computation of in-rack and cross-rack read costs for erasure patterns (Table 4). |

## Requirements

Magma Computational Algebra System (tested with V2.16).

## Running the scripts

Execute the following commands in Magma:

```magma
load "HLRC_rack_table.txt";
load "HLRC_repair_costs.txt";
```

The outputs are displayed in Magma and saved to separate text files in the working directory.
