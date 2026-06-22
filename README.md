# Department Collaboration Network Analysis

### Web and Social Media Analytics

## Project Overview
This project builds and analyses a collaboration network of a university department using graph theory and network analysis techniques. The analysis identifies key influencers, detects research communities, and finds optimal collaboration paths between faculty members using various graph algorithms.

## Datasets
- **depart_nodes.csv** — Department members with their roles (Professor, Associate Professor, Assistant Professor, Researcher)
- **collab_edges.csv** — Collaboration links between members with weights representing collaboration strength and project information

## Tools & Technologies
- **Language:** Python
- **Libraries:** Pandas, NetworkX, Matplotlib, Python-Louvain (community)
- **Environment:** Jupyter Notebook

## Analysis Structure

### Network Construction
- Built an undirected weighted graph from nodes and edges CSV files
- Nodes represent department members; edges represent collaborations
- Edge weights reflect collaboration strength across projects including AI, NLP, Deep Learning, Data Science, Robotics, and Cloud Computing

### Network Visualisation
- Spring layout visualisation of the full collaboration network
- Node size scaled by Degree Centrality to highlight influential members
- Edge width scaled by collaboration strength (edge weight)

### Centrality Measures
Three centrality metrics computed to identify key members:

| Metric | What it measures |
|---|---|
| Degree Centrality | Number of direct collaborations |
| Betweenness Centrality | How often a member acts as a bridge between others |
| Eigenvector Centrality | Influence based on the importance of collaborators |

### Community Detection
Three algorithms applied and compared:

| Algorithm | Approach |
|---|---|
| **Louvain** | Maximises modularity — groups members by collaboration density |
| **Girvan-Newman** | Divisive — progressively removes weak edges to reveal structure |
| **Label Propagation** | Efficient propagation — identifies overlapping community boundaries |

### Shortest Path Analysis
- **BFS (Breadth-First Search)** — finds the path with fewest connections between Prof_Davis and Prof_Williams
- **Dijkstra's Algorithm** — finds the path with strongest collaboration weights between the same pair
- Results compared to understand the difference between structural proximity and collaboration strength

## Key Findings
- Central faculty members (Prof_Smith, Dr_Jones, Dr_Williams, Prof_Brown) act as bridges across research disciplines including AI, Data Mining, Robotics, and Cloud Computing
- The three community detection algorithms produced different groupings, reflecting their distinct methodologies — Louvain grouped by modularity, Girvan-Newman by hierarchy, and Label Propagation identified Dr_Miller as a bridge between multiple communities
- BFS identified a shorter path (fewer hops) between Prof_Davis and Prof_Williams, while Dijkstra's identified a longer but stronger collaborative route — demonstrating that the most direct path is not always the most collaborative
- The department exhibits a well-connected structure with both efficient direct collaborations and strategically weighted interdisciplinary partnerships

## Files
| File | Description |
|---|---|
| `department_collaboration_network.ipynb` | Full Jupyter Notebook with code, visualisations, and commentary |
| `depart_nodes.csv` | Department members and roles dataset |
| `collab_edges.csv` | Collaboration edges with weights and project information |

## Author
**Zakaria Gou-Ali**
MSc Business Analytics — University of Greenwich
[LinkedIn](https://www.linkedin.com/in/zakaria-gou-ali-896175347/)
