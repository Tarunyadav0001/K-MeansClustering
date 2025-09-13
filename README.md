# K-Means Clustering with Red-Black Tree (RBT) Storage

This project implements K-Means clustering on a set of 2D points and stores each resulting cluster in a Red-Black Tree (RBT) for efficient operations.

## Features

- **Reads 2D points from a file**: The file `K-MeansClustering.c` contains the list of 2D points to be clustered.
- **K-Means Clustering**: Points are clustered into `k` clusters using the K-Means algorithm.
- **Red-Black Tree per Cluster**: Each cluster is maintained as a separate Red-Black Tree for fast and balanced operations.
- **Efficient Operations Supported**:
  - **Insertion**: Insert clustered points into the respective RBT.
  - **Balanced Maintenance**: Automatic balancing of the tree via rotations and fix-up operations.
  - **Search**: Search for a specific point within a cluster's RBT.
  - **Deletion**: Delete a point from a cluster; the RBT rebalances itself after deletion.
  - **Inorder Traversal**: Display all points in sorted order from a cluster's RBT.

## Usage

1. **Input File**: Prepare a `points.txt` file with each line containing a 2D point, e.g.:
   ```
   x1 y1
   x2 y2
   ...
   ```

2. **Run the Program**:
   - The program will prompt for the number of clusters, `k`.
   - It will read all points, perform K-Means clustering, and build an RBT for each cluster.

3. **Supported Operations**:
   - *Insert*: Add a point to its cluster's RBT.
   - *Search*: Find if a point exists in a cluster.
   - *Delete*: Remove a point from a cluster.
   - *Traverse*: List points in sorted order.

## Implementation Overview

- **K-Means Clustering**: Groups points based on Euclidean distance into `k` clusters.
- **Red-Black Tree**: Each cluster uses a self-balancing binary search tree (RBT) that ensures:
  - Operations (insert, delete, search) are O(log n).
  - The tree remains balanced after insertions and deletions, using color changes and tree rotations.

## Example Workflow

1. **Cluster assignment**: Points from `points.txt` are clustered into `k` groups.
2. **Insertion**: Each point is inserted into the RBT of its assigned cluster.
3. **Search/Deletion/Traversal**: You can efficiently search for, delete, or list points in any cluster.

## File Structure

- `points.txt`: Input file with 2D points.
- `main.cpp` (or other main file): Source code implementing K-Means and RBTs.
- `README.md`: This documentation.

## Requirements

- C++/Java/Python (depending on your implementation)
- Standard libraries only (unless otherwise specified)

## How to Run

```bash
# Example for C++
g++ main.cpp -o kmeans_rbt
./kmeans_rbt
```
*(Modify commands if using a different language)*

---

## References

- [K-Means Algorithm - Wikipedia](https://en.wikipedia.org/wiki/K-means_clustering)
- [Red-Black Tree - Wikipedia](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)
