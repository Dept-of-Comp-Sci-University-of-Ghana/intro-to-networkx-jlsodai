[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/AYCdDWDE)

## DCSCD609 – Social Network and Graph Analysis (Assignment 1)

This repository contains the coursework for **DCSCD609 – Social Network and Graph Analysis**, implemented in Python using **NetworkX**.

The main script, `dcscd609_assignment1_22424770.py`, builds a simple social network for **Cohort C**, performs basic graph analysis, visualizes the network, and exports it for further exploration in Gephi.

### Project Contents

- **`dcscd609_assignment1_22424770.py`**: Python script that:
  - Creates a graph of fictional students, a cohort node, and a course node.
  - Computes and prints:
    - **Number of nodes and edges**
    - **Degree per node**
    - **Degree distribution**
    - **Isolated nodes**
  - Produces a **matplotlib** visualization where:
    - Edges to the **cohort** node are colored **red**.
    - Edges to the **course** node are colored **green**.
  - Exports the graph as a GEXF file (`socialgraph.gexf`) for use in Gephi.
- **`DCSCD609_Assignment1_22424770.gexf`**: A GEXF export of the graph (for Gephi).
- **`dcscd609_assignment1_22424770.png`**: Saved visualization of the network (if produced).
- **`DCSCD609_Assignment1_22424770.pdf`**: Assignment write‑up/report.

### Requirements

- **Python 3.x+** (any recent 3.x should work)
- Python packages:
  - `networkx`
  - `matplotlib`
  - `numpy`

You can install the dependencies with:

```bash
pip install networkx matplotlib numpy
```

### How to Run

From the repository directory:

```bash
python dcscd609_assignment1_22424770.py
```

This will:

- Print summary statistics and degree information to the terminal.
- Display (or save, depending on your environment) the network visualization.
- Write `socialgraph.gexf` to the current directory.

### Working with Gephi

- Open Gephi and choose **File → Open**.
- Select `socialgraph.gexf`.
- Use Gephi’s layout, statistics, and styling tools to further explore the **Cohort C** network.

### Notes

- The student names in this project are **fictional** and used solely for demonstration.