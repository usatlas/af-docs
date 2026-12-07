# Hardware available at University of Chicago Analysis Facility (UC AF)

## Cluster Summary

<!--
How to update the AF numbers on this page (Cluster Summary, Node Breakdown, GPU
tables). They come from the Kubernetes node list of the AF cluster:

  kubectl config use-context af
  kubectl get nodes -o json | python3 -c '
  import json, sys, collections
  types = {"c": "Compute", "g": "GPU", "l": "Login", "s": "Service/storage", "h": "Head", "x": "XCache"}
  t = collections.defaultdict(lambda: [0, 0, 0, 0])
  for n in json.load(sys.stdin)["items"]:
      cap = n["status"]["capacity"]
      row = (1, int(cap["cpu"]), int(cap["memory"].rstrip("Ki")) * 1024, int(cap.get("nvidia.com/gpu", 0)))
      for k in (types[n["metadata"]["name"][0]], "Total"):
          t[k] = [a + b for a, b in zip(t[k], row)]
  for k, (nodes, cores, mem, gpus) in t.items():
      print(f"{k}: {nodes} nodes, {cores} cores, {mem / 2**40:.1f} TiB, {gpus} GPUs")
  '

The node type is the first letter of the node name (c = compute, g = GPU,
login, s = service/storage, head, xcache). For the GPU tables:

  kubectl get nodes -l nvidia.com/gpu.product -L nvidia.com/gpu.product,nvidia.com/gpu.count

The queue capacities under Batch Compute come from the HTCondor worker pods,
which run as fixed-size deployments in the htcondor namespace (no autoscaling).
Capacity of a queue = sum over its deployments of replicas x cores per pod:

  kubectl get deploy -n htcondor
  condor_status -af Machine PARTITION TotalSlotCpus | sort -u   (on a login node)

The first gives replicas per workers-* deployment; the second gives each
worker's partition (long/short) and cores per pod. Count configured replicas,
not only the pods advertising at the moment, since some may be down.

The MWT2 Compute table comes from the MWT2 capacity inventory (MWT2_UC rows
that have nodes in service), maintained by the MWT2 admins.

When these numbers change, also check docs/uchicago/batch.md (flocking section)
and docs/computing/facilities.md (UChicago overview).
-->

| Metric          | Value   |
| --------------- | ------- |
| Total nodes     | 141     |
| Total CPU cores | 10,444  |
| Total memory    | ~39 TiB |
| Total GPUs      | 74      |

Batch jobs can also flock to the
[MWT2 worker nodes at UChicago](#mwt2-compute-flocking), which add 151 nodes and
11,376 job slots.

## Interactive Nodes

| Access Protocol  | Number of Nodes |
| ---------------- | --------------- |
| ssh              | 4               |
| Jupyter Notebook | 4               |

## Batch Compute (HTCondor)

| Queues | Capacity (cores) | Walltime Limit | Notes                                                              |
| ------ | ---------------- | -------------- | ------------------------------------------------------------------ |
| long   | 5,140            | 168 Hours      | Default queue                                                      |
| short  | 1,160            | 4 Hours        | Request with `+queue="short"`; only runs jobs shorter than 4 hours |

## MWT2 Compute (flocking)

By default, HTCondor jobs submitted at the AF can also run on MidWest Tier-2
(MWT2) worker nodes at UChicago. See
[Flocking to the MidWest Tier-2](batch.md#flocking-to-the-midwest-tier-2) for
how to opt out.

| Processor                       | Number of Nodes | Job Slots Per Node | Total Job Slots | Memory Per Node | Memory Per Slot       |
| ------------------------------- | --------------- | ------------------ | --------------- | --------------- | --------------------- |
| Intel Xeon Gold 6148 @ 2.40 GHz | 19              | 80                 | 1,520           | 192 GB          | 2.40 GB               |
| Intel Xeon Gold 6242 @ 2.80 GHz | 8               | 64                 | 512             | 192 GB          | 3.00 GB               |
| AMD EPYC 7402 24-Core           | 44              | 96                 | 4,224           | 256 GB          | 2.67 GB               |
| AMD EPYC 7302 16-Core           | 80              | 64                 | 5,120           | 256 GB          | 4.00 GB               |
| **Total**                       | **151**         |                    | **11,376**      | **36,928 GB**   | **3.25 GB** (average) |

Job slots are hyperthreaded cores.

## Storage Spaces

| Storage    | Type                 | Capacity                                                       | Default Quota | Notes                                                                                                                                                                                                                        |
| ---------- | -------------------- | -------------------------------------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/data`    | Ceph Filesystem      | 4.5PB                                                          | 5TB           | Storage provided by the batch worker nodes. Two types of disks: spinning disks from hyperconverged nodes form the regular pool (in production), NVMe disks from the fast compute nodes form the fast pool (to be configured) |
| `/cold`    | Ceph Filesystem      | 4.5PB                                                          | 0TB           | Cold storage for parking data that needs to be kept around that cannot be placed in an RSE                                                                                                                                   |
| `/home`    | NFS filesystem       | 19TB                                                           | 100GB         |                                                                                                                                                                                                                              |
| `/scratch` | SSD Local Filesystem | 2TB on the hyperconverged nodes, 6TB on the fast compute nodes | N/A           |                                                                                                                                                                                                                              |

## Hardware Specifications

### Node Breakdown

| Node Type             | Number of Nodes | Total Cores | Total Memory |
| --------------------- | --------------- | ----------- | ------------ |
| Compute workers       | 114             | 8,644       | 33.2 TiB     |
| GPU workers           | 7               | 544         | 2.4 TiB      |
| Login nodes           | 8               | 768         | 2.0 TiB      |
| Service/storage nodes | 7               | 320         | 0.8 TiB      |
| Head/management nodes | 4               | 120         | 0.3 TiB      |
| XCache node           | 1               | 48          | 187 GiB      |

### XCache Node

| Node Type    | Number of Nodes | Processor Per Node                              | Cores Per Node | Memory Per Node   | Storage Per Node        | Notes                     |
| ------------ | --------------- | ----------------------------------------------- | -------------- | ----------------- | ----------------------- | ------------------------- |
| XCache Nodes | 1               | Two Intel(R) Xeon(R) Silver 4214 CPU @ 2.20 GHz | 24C/48T        | 192 GB DDR4 SDRAM | Twenty four 1.5 TB NVMe | Two 25 Gbps network links |

### GPU Workers

| Node | GPU Model                  | Schedulable GPUs | Notes                                       |
| ---- | -------------------------- | ---------------- | ------------------------------------------- |
| g001 | NVIDIA A100 SXM4 40GB      | 28 MIG slices    | 4 physical A100s partitioned as 1g.5gb each |
| g002 | NVIDIA A100 SXM4 40GB      | 4                | Full (non-MIG) GPUs                         |
| g003 | NVIDIA GeForce RTX 2080 Ti | 8                |                                             |
| g005 | Tesla V100 PCIE 16GB       | 4                |                                             |
| g006 | NVIDIA GeForce RTX 2080 Ti | 8                |                                             |
| g007 | NVIDIA GeForce RTX 2080 Ti | 8                |                                             |
| g008 | NVIDIA H200 NVL            | 14 MIG slices    | Partitioned as 1g.18gb each                 |

#### GPU Summary by Model

| GPU Model                          | Count | Notes                     |
| ---------------------------------- | ----- | ------------------------- |
| NVIDIA A100 SXM4 40GB (MIG slices) | 28    | g001 — 1g.5gb MIG slices  |
| NVIDIA H200 NVL (MIG slices)       | 14    | g008 — 1g.18gb MIG slices |
| NVIDIA GeForce RTX 2080 Ti         | 24    | g003, g006, g007          |
| NVIDIA A100 SXM4 40GB (full)       | 4     | g002                      |
| Tesla V100 PCIE 16GB               | 4     | g005                      |
