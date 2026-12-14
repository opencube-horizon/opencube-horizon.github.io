# Hardware

The OpenCUBE testbed is currently equipped with eight compute nodes and one login node. 

## Overview

| Node | CPU            | Memory                   | HSN           | Accelerators   | Local Storage | OS               |
|:-----|----------------|--------------------------|---------------|----------------|---------------|-----------------|
| cn01 | Ampere Altra  | 512GiB DDR                | HPE Slingshot |                |      2TB NVMe | OpenSUSE Leap 16 |
| cn02 | Ampere Altra  | 512GiB DDR                | HPE Slingshot |                |      2TB NVMe | OpenSUSE Leap 16 |
| cn03 | Ampere Altra  | 512GiB DDR                | HPE Slingshot |    Xilinx U55C |      2TB NVMe | OpenSUSE Leap 16 |
| cn04 | Ampere Altra  | 512GiB DDR                | HPE Slingshot |    Xilinx U55C |      2TB NVMe | Talos v1.13.4    |
| cn05 | AmpereOne     | 512GiB DDR                | HPE Slingshot |    Xilinx U55C |   2x 2TB NVMe | OpenSUSE Leap 16 |
| cn06 | AmpereOne     | 512GiB DDR                | HPE Slingshot |    Xilinx U55C |   2x 2TB NVMe | OpenSUSE Leap 16 |
| cn07 | AmpereOne     | 512GiB DDR                | HPE Slingshot |                |   2x 2TB NVMe | OpenSUSE Leap 16 |
| cn08 | AmpereOne     | 512GiB DDR                | HPE Slingshot |                |   2x 2TB NVMe | OpenSUSE Leap 16 |
| cn09 | SiPearl Rhea1<br>(EVB1) |  64GiB HBM2e<br>16GiB DDR5  | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |
| cn10 | SiPearl Rhea1<br>(EVB1) |  64GiB HBM2e<br>16GiB DDR5  | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |
| cn11 | SiPearl Rhea1<br>(EVB2) |  64GiB HBM2e<br>256GiB DDR5 | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |
| cn12 | SiPearl Rhea1<br>(EVB2) |  64GiB HBM2e<br>256GiB DDR5 | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |
| cn13 | SiPearl Rhea1<br>(EVB2) |  64GiB HBM2e<br>256GiB DDR5 | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |
| cn14 | SiPearl Rhea1<br>(EVB2) |  64GiB HBM2e<br>256GiB DDR5 | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |
| cn15 | SiPearl Rhea1<br>(EVB2) |  64GiB HBM2e<br>256GiB DDR5 | HPE Slingshot |                |      1TB NVMe | RedHat Enterprise Linux 10 |

## Network

Each node is equipped with two network types:

1. Client Access Network
2. High-Speed Network

### Client Access Network

The Client Access Network uses two 10Gb/s Ethernet links and uses regular TCP/IP-based communication. 

### High-Speed Network

The High-Speed network is based on HPE Slingshot, which provides one 200Gb/s link. The Slingshot NIC Cassini 11 (CXI) exposes both a regular, emulated TCP/IP-based port, as well as an RDMA character device `/dev/cxi*`. Use a CXI-enabled libfabric to use Slingshot-provided RDMA communication. See [Slingshot](../slingshot/slingshot) for more information.

## Accelerators

Five Xilinx U55C FPGAs are installed in the testbed. Their location is provided in the [Overview](#overview). Programming is possible via out-of-band USB management, which are connected to the OpenCUBE login node. See [FPGA](../fpga) for more information.

## Operating System

The final OpenCUBE deployment will use the Talos Operating System. Currently, only `cn04` uses Talos. Nodes `cn{01-08}` use OpenSUSE Leap 16, nodes `cn{09-15}` use RedHat Enterprise Linux 10.

Note that raw SSH login is only possible to the non-Talos systems. For system access to the final, Talos-based deployment, refer to [System Access](../system-access).