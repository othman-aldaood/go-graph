# Go Graph

A Go graph API defining interfaces for directed graphs, undirected graphs, directed acyclic graphs, and common graph algorithms.

## Status

This repository is a work-in-progress. The public API is available in `graph.go`, while implementation and build details are still being completed. The current `main.go` is only a placeholder and may require cleanup before use as an executable example.

## Intended Features

- Add vertices and weighted edges
- Query vertex and edge counts
- Breadth-first search (BFS)
- Depth-first search (DFS)
- Directed graph predecessors and successors
- Dijkstra shortest-path calculation
- Topological sorting for DAGs
- Undirected neighbors and connected components

## API Overview

The package is based on the following interfaces:

- `Graph` — vertices, edges, BFS, and DFS
- `DirectedGraph` — directed edges, predecessors, successors, and Dijkstra
- `DAG` — directed graph plus topological sorting
- `UnDirectedGraph` — undirected edges, neighbors, and connected components

Node IDs are represented by `string` values, and edge weights use `float64`.

## Requirements

- Go 1.20 or newer

Check the module configuration in `go.mod` for the module path and declared Go version.

## Run

```bash
git clone https://github.com/othman-aldaood/go-graph.git
cd go-graph
go run ./...
```

Because this repository is still under development, verify the module's current implementation before integrating it into another project.

## Project Structure

```text
.
├── go.mod
├── graph.go
└── main.go
```

## License

No license has been specified for this repository.
