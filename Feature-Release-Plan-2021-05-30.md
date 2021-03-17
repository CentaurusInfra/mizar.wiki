# Goals

1. **Label based network policies – Security Groups for IaaS network**
    - **Owner: Hong Chang**
    - Design doc in-progress
1. **Bandwidth QoS monitor & control (for container networking)**
    - **Owner: Vinay**
    - Collocate high priority containers with low priority container, but needs to guarantee network bandwidth for high priority containers
    - Overall Mizar network monitoring and QoS
1. **Mizar Performance Test & eBPF/XDP offloading to NIC card**
    - **Owner: Phu**
    - Compare Mizar perf (non-offloaded) with other CNI solutions, e.g cilium, ovn-k8s
      - Metrics: Scalability, Latency, (TODO: What else..)
    - Evaluate Netronome NIC support for Mizar eBPF/XDP offload. If feasible, design & implement
      - Physical machines in Bellevue lab available for use.
    - Compare eBPF/XDP offload perf with DPDK perf (TODO: Check if this is apples-to-apples comparison)
1. **Mizar <--> Arktos improvements**
    - **Owner: Cathy + C2C?**
    - Identify and fix bugs to get Mizar working for Arktos
      - Pods don't come up and running (Github issue: [#436](https://github.com/CentaurusInfra/mizar/issues/436))
    - Network Controller changes to add network policy support in Arktos. Design & implement.
1. **Stretch goal: Make Mizar work for scaleout architecture**
    - **Owner: TBD**

***

# Scrum meeting notes

## 03/12/2021
Vinay:
  - Investigating Google EDT for Bandwidth QoS project
  - Setup a talk to go over k8s components arktos-up.
  - Setup a session to understand mizar - how things flow.

Phu:
  - Working on understanding data-plane and DPDK.

Cathy:
  - Arktos mizar bugs

Hong:
  - Design doc for Net policy WIP, ETA 03/15


## 03/17/2021
Vinay:
  - Need to upload the arktos-up & kube-up overview and share. [AI]
  - Design doc for QoS and colocation of high/low pri pods.
    - Use mutating webhook to add anti-affinity to high-network-priority annotated pods.
    - Investigating how to use EDT.

Phu:
  - Loading XDP program in offload mode. CLI option for it.

Cathy:
  - Working on binary searching akrtos master CL to narrow down where the Mizar CNI integration broke. [AI]

Hong:
  - Working on adding E2E workflow diagram.
  - Need pointers with how GENEVE is used today in Mizar.

