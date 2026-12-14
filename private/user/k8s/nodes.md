# Kubernetes Node Selection

The OpenCUBE Kubernetes cluster consists of a set of heterogeneous compute nodes. Selecting nodes will therefore impact workload performance. To ease node selection, each node is given a set of descriptive lables.

| Label | Description | Values |
|---|---|---|
| `horizon-opencube.eu/role` | role of node |`compute` |
| `horizon-opencube.eu/processor` | Processor type | `amperealtra`<br>`ampereone`<br>`rhea1` |
| `horizon-opencube.eu/hsn` | presence of High-Speed-Network | `true`<br>`false` |
| `horizon-opencube.eu/fpga` | presence of FPGA | `true`<br>`false` |
| `horizon-opencube.eu/shs` | version of Slingshot-Host-Software | `15.0.0` |
| `horizon-opencube.eu/numa` | NUMA configuration of node | `4x20c-0m`<br>`1x80c-4m`<br>`4x20c-4m` |
| `horizon-opencube.eu/numa-cpu-nodes` | Number of NUMA CPU nodes | `1`<br>`4` |
| `horizon-opencube.eu/numa-memory-nodes` | Number of NUMA memory nodes | `0`<br>`4` |

For more details on node-specific configurations, refer to [Hardware](../../hardware).

## NUMA Configuration

The NUMA configuration of OpenCUBE systems is heterogeneous and may greatly impact workload performance. The label `horizon-opencube.eu/numa` describes the number of NUMA CPU nodes and the amount of cores per node (example: `4x20c` for 4 nodes with 20 cores each), as well as the number of memory nodes (example: `4m` for four memory nodes). The `numa-{cpu,memory}-nodes` labels expose this information separately.