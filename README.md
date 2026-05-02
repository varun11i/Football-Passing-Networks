# Football Passing Networks

This project applies graph theory and network analysis to football passing data from the 2022 FIFA World Cup. The goal is to model football teams as passing networks, where players are represented as nodes and passes between players are represented as directed weighted edges.

The project focuses on understanding how passing structure, player centrality, and team connectivity relate to team performance. It uses event data from StatsBomb and team-level statistics from the 2022 World Cup to build, analyze, and visualize football passing networks.

---

## Author

**Varun Mehrotra**

DSA Final Project  
Applications of Graphs in Creating Football Passing Networks

---

## Project Overview

Football is naturally network-based. A team's attacking structure depends on how players connect, recycle possession, progress the ball, and create passing triangles. This project uses graph-based methods to convert passing sequences into networks and analyze them using metrics such as density, transitivity, degree centrality, closeness centrality, betweenness centrality, and eigenvector centrality.

The project includes:

- Data collection using the StatsBomb API
- Filtering regular-play passes from the 2022 FIFA World Cup
- Construction of team passing graphs
- Calculation of team-level and player-level graph metrics
- Correlation analysis between graph metrics and team performance
- Player ranking based on centrality measures
- Passing network visualizations
- Weighted passing network diagrams
- Positional heatmap overlays
- Team comparison visualizations

---

## Dataset

The project uses two main data sources:

1. **StatsBomb Open Data**
   - Used through the `statsbombpy` Python package.
   - Provides event-level football data, including passes, player names, teams, locations, pass recipients, and match information.
   - The project focuses on the 2022 FIFA World Cup.

2. **WC22 Team Data**
   - Stored in `WC22_team_data.csv`.
   - Contains team-level statistics for all 32 teams in the 2022 World Cup.
   - Includes variables such as goals, assists, possession, expected goals, passes, defensive actions, goalkeeping metrics, cards, fouls, and other match performance indicators.

---

## Methodology

The project workflow follows these steps:

1. Load 2022 World Cup event data using the StatsBomb API.
2. Extract all passes from regular play.
3. Convert pass start and end locations into usable x-y coordinates.
4. Build directed passing graphs for each team.
5. Represent players as nodes.
6. Represent passes between players as directed edges.
7. Use edge weights to represent passing frequency.
8. Calculate graph metrics at the team and player levels.
9. Compare graph metrics with team performance measures.
10. Generate passing network and heatmap visualizations.

---

## Graph Metrics Used

### Team-Level Metrics

- **Density**  
  Measures how connected a team's passing network is.

- **Transitivity**  
  Measures the presence of triangular passing relationships. Higher transitivity suggests stronger passing triangles and more interconnected buildup play.

- **Average Goals**  
  Team-level attacking output calculated from World Cup team data.

- **Average Goals Conceded**  
  Team-level defensive performance indicator.

- **Average Point Difference**  
  Used as a performance-related measure for comparing teams.

### Player-Level Metrics

- **Degree Centrality**  
  Measures how involved a player is in the passing network.

- **Closeness Centrality**  
  Measures how quickly a player can connect with the rest of the team through the network.

- **Betweenness Centrality**  
  Measures how often a player acts as a bridge between other players.

- **Eigenvector Centrality**  
  Measures a player's influence based on connections to other important players.

---

## Visualizations

The project includes several football network visualizations stored in the `img/` folder.

### Passing Maps

Shows passing connections between players for selected teams.

![Passing Maps](img/passing_maps.png)

### Weighted Passing Network

Shows passing relationships where thicker edges represent more frequent passes.

![Weighted Passing Network](img/weighted-passingnetwork.png)

### Argentina Positional Heatmap with Network

Combines a positional heatmap with Argentina's passing network to identify active zones and common passing patterns.

![Argentina Positional Heatmap with Network](img/argentina_positional_heatmap_with_network.png)

### Team Comparison

Compares passing network structures between teams.

![Team Comparison](img/team_comparison_final.png)

---

## Key Analysis

The project explores how graph structure can help explain team style and performance.

Some major analysis areas include:

- Ranking teams by transitivity to identify highly interconnected passing networks.
- Ranking players by closeness and degree centrality to identify influential passers.
- Studying how triangular passing patterns relate to team organization.
- Comparing Argentina and Saudi Arabia using passing networks from their World Cup match.
- Creating weighted networks to show the strength of player-to-player passing relationships.
- Overlaying passing networks on pitch maps to make the tactical structure easier to understand.
- Using correlation heatmaps to study relationships between graph metrics and performance indicators.

---

## Complexity Analysis

The project also includes a theoretical complexity analysis for graph construction, metric calculation, and network visualization.

### Graph Construction

Let:

- `V` = number of unique players/nodes
- `E` = number of unique passes/edges

Adding nodes takes:

```text
O(V)
```

Adding edges takes:

```text
O(E)
```

Overall graph construction takes:

```text
O(V + E)
```

### Metric Calculation

Some centrality metrics are more computationally expensive than others:

```text
Degree Centrality: O(V + E)
Closeness Centrality: O(V * (V + E))
Betweenness Centrality: O(V * (V + E))
Eigenvector Centrality: O(K * (V + E))
```

where `K` is the number of iterations required for eigenvector centrality to converge.

For dense graphs, the overall complexity can approach:

```text
O(V^3)
```

For sparse graphs, it is closer to:

```text
O(V^2)
```

### Plotting Complexity

For one passing network plot:

```text
O(V + E)
```

For `T` teams or scenarios:

```text
O(T * (V + E))
```

---

## Project Structure

```text
Football-Passing-Networks/
│
├── README.md
├── Varun Mehrotra_DSA_Project.ipynb
├── Varun Mehrotra_DSA_Report.pdf
├── WC22_team_data.csv
│
└── img/
    ├── argentina_positional_heatmap_with_network.png
    ├── passing_maps.png
    ├── weighted-passingnetwork.png
    └── team_comparison_final.png
```

---

## Requirements

The notebook uses the following main Python libraries:

```text
statsbombpy
pandas
numpy
networkx
matplotlib
seaborn
```

Install the required packages using:

```bash
pip install statsbombpy pandas numpy networkx matplotlib seaborn
```

The original notebook uses older versions of some packages, including `networkx==1.11` and `matplotlib==2.2.3`. If running the notebook in a modern environment, small code adjustments may be needed for compatibility with newer package versions.

---

## How to Run

1. Clone this repository.

```bash
git clone https://github.com/varun11i/Football-Passing-Networks.git
cd Football-Passing-Networks
```

2. Install the required packages.

```bash
pip install statsbombpy pandas numpy networkx matplotlib seaborn
```

3. Open the notebook.

```bash
jupyter notebook "Varun Mehrotra_DSA_Project.ipynb"
```

4. Run the notebook cells in order.

The notebook pulls event data from the StatsBomb API and uses `WC22_team_data.csv` for team-level statistics.

---

## .gitignore

Use the following `.gitignore` for this project:

```gitignore
# macOS system files
.DS_Store
.AppleDouble
.LSOverride
__MACOSX/

# Python cache files
__pycache__/
**/__pycache__/
*.py[cod]
*$py.class

# Jupyter notebook checkpoints
.ipynb_checkpoints/
**/.ipynb_checkpoints/

# Virtual environments
venv/
.venv/
env/
ENV/

# Environment variables / secrets
.env
.env.*

# Logs and temporary files
*.log
*.tmp
*.temp
*.bak
*.swp

# IDE/editor files
.vscode/
.idea/
```

---

## Uploading to GitHub

First, extract the zip and open the extracted project folder in VS Code.

Make sure you are inside the correct folder:

```bash
pwd
ls
```

You should see:

```text
Varun Mehrotra_DSA_Project.ipynb
WC22_team_data.csv
Varun Mehrotra_DSA_Report.pdf
img
README.md
.gitignore
```

Then initialize Git:

```bash
git init
git branch -M main
git add .
git status
```

Check that `.DS_Store` and `__MACOSX` are not being added.

Then commit:

```bash
git commit -m "Initial commit"
```

Connect the repo:

```bash
git remote add origin https://github.com/varun11i/Football-Passing-Networks.git
```

If it says `remote origin already exists`, run:

```bash
git remote set-url origin https://github.com/varun11i/Football-Passing-Networks.git
```

Push:

```bash
git push -u origin main
```

If GitHub says the remote already has files, run:

```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

After the push finishes, refresh:

```text
https://github.com/varun11i/Football-Passing-Networks
```

---

## Notes

- The project uses publicly available StatsBomb football event data.
- The analysis focuses on the 2022 FIFA World Cup.
- Passing networks are built from regular-play passes only.
- The included images show final visual outputs generated from the notebook.
- The report PDF is included for additional explanation and project context.

---

