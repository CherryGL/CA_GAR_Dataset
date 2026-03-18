CA_GAR_Dataset
Introduction
This repository provides a dataset for research on Congestion-Aware Graph Attention Routing (CA-GAR). The dataset is generated based on the NS-3 network simulation platform, covering three typical network load scenarios: light, medium, and congestion. Each JSON file corresponds to an independent network state sample, containing complete topology information, traffic flow configurations, and the optimal link cost matrix obtained through heuristic optimization algorithms. It can serve as benchmark data for graph neural network training and routing strategy evaluation.

Repository Structure
text
CA_GAR_Dataset/
├── light/          # Light-load scenario data
├── medium/         # Medium-load scenario data
├── congestion/     # Heavy-load (congestion) scenario data
└── README.md
JSON files in each subfolder are named in the format scene_{id}_{scenario}_{index}.json.

Data File Structure
Each JSON file contains the following top-level fields:

scene_id : int
Scene number, incrementing from 1.

scenario_type : string
Load type, taking values "light", "medium", or "congestion".

delays : object
Contains the network-wide average end-to-end delay before and after optimization (unit: seconds).
initial_delay : float — Delay when using the initial cost matrix.
improved_delay : float — Delay when using the optimized cost matrix.

topology_attributes : object
Complete description of the network topology.
node_positions : object — Keys are node IDs (strings), values are [x, y] coordinate lists.
effective_bandwidth_matrix : list of list — Effective bandwidth matrix (bps), dimension N×N, where 0 indicates no link.
node_capacity : float — Node processing capacity (bps).
topology_connection_status : list of list — Physical connection matrix, where 1 indicates a directed link exists and 0 indicates no connection.
cost_matrix : list of list — Optimized link cost matrix (integer values 1~100), with "Infinity" indicating unreachability.

business : object
Collection of traffic flows, with keys as strings "(src,dst)" and values as objects containing detailed attributes of each flow:
path : list of int — The optimized shortest path for the flow (list of node IDs).
packet_size : float — Packet size (bits).
interval : float — Transmission interval (s).

All numerical fields use JSON native number types, with infinity represented as the string