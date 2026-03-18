# CA_GAR_Dataset Introduction

This repository provides the official dataset for the paper: **"Congestion-Aware Adaptive Routing Based on Graph Attention Networks and Dynamic Cost Optimization"**.

The dataset is generated based on the **NS-3 network simulation platform**, covering three typical network load scenarios:
- Light
- Medium
- Congestion

Each JSON file corresponds to an independent network state sample, containing:
- Complete topology information
- Traffic flow configurations
- The optimal link cost matrix obtained through heuristic optimization algorithms

It can serve as benchmark data for graph neural network training and routing strategy evaluation.

## Repository Structure

```text
CA_GAR_Dataset/
├── light/          # Light-load scenario data
├── medium/         # Medium-load scenario data
├── congestion/     # Heavy-load (congestion) scenario data
└── README.md
Note: JSON files in each subfolder are named in the format scene_{id}{scenario}{index}.json.
Data File Structure
Each JSON file contains the following top-level fields:
1. scene_id
Type: int
Description: Scene number, incrementing from 1.
2. scenario_type
Type: string
Description: Load type, taking values "light", "medium", or "congestion".
3. delays
Type: object
Description: Contains the network-wide average end-to-end delay before and after optimization (unit: seconds).
initial_delay (float): Delay when using the initial cost matrix.
improved_delay (float): Delay when using the optimized cost matrix.
4. topology_attributes
Type: object
Description: Complete description of the network topology.
node_positions (object): Keys are node IDs (strings), values are [x, y] coordinate lists.
effective_bandwidth_matrix (list of list): Effective bandwidth matrix (bps), dimension $N \times N$, where 0 indicates no link.
node_capacity (float): Node processing capacity (bps).
topology_connection_status (list of list): Physical connection matrix, where 1 indicates a directed link exists and 0 indicates no connection.
cost_matrix (list of list): Optimized link cost matrix (integer values 1~100), with "Infinity" indicating unreachability.
5. business
Type: object
Description: Collection of traffic flows, with keys as strings "(src,dst)" and values as objects containing detailed attributes of each flow:
path (list of int): The optimized shortest path for the flow (list of node IDs).
packet_size (float): Packet size (bits).
interval (float): Transmission interval (s).
Data Format Note: All numerical fields use JSON native number types, with infinity represented as the string "Infinity".