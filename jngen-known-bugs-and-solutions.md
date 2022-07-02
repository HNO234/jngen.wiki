# 1
* Time: 2022/04/??
* Bug: Function `doRandomSketched` may have multiple edges.
* Solution: Add `usedEdges.insert({v, u});` after `edges.emplace_back(v, u);`.

# 2
* Time: 2022/04/??
* Bug: Function `doRandomBipartite` does not produce bipartite graph.
