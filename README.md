# Azuredataset
The dataset packing_trace_zone_a_v1.sqlite contains real-world workload traces collected from Azure cloud data centers.
It contains detailed traces of virtual machine (VM) activity, including arrivals, departures, and resource demands across CPU, memory, and network bandwidth. The dataset also records VM placement on physical machines (PMs), making it suitable for experiments in VM placement, resource optimization, and fragmentation-aware scheduling.

Format:

SQLite database (.sqlite) for easy querying and extraction

Tables include VM resource requirements, placement information, and timestamps for allocation and deallocation events

Key Features:

Multi-dimensional resource usage (CPU, memory, bandwidth)

Timestamped VM allocation events

Heterogeneous workload patterns for realistic cloud simulation

Suitable for testing VM placement, consolidation, and scheduling algorithms

Usage:
The dataset can be queried using standard SQL commands or loaded into Python, R, or other data analysis tools to perform experiments on cloud resource management.
