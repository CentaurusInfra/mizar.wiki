# Goals

1. Mizar/Zeta Integration or converged into one data plane platform
1. Complete Zeta DFT (stateful) features
1. Support more types of Arktos Services (Cluster IP, Node Port and Load Balancing)
1. Change Mizar/Zeta controllers (control plane) to Go
1. Chaining of XDP programs dynamically for complete e2e network services – service upgrade at runtime.
1. Mizar supports CNI-Gene (multiple networks)?

---

# Scrum meeting notes

## 03/12/2021
Vinay:
  - [ ] Get rid of master branch, merge dev-next latest release to main branch.
  - [ ] 20.0.0.0 -> 10.0.0.0 .
  - [ ] coredns crashing - scaled endpoint regression.
  - [ ] Documentation cleanup and wiki for "Dev tips and tricks"
  - [ ] Simple b/w accounting and adjustment for QoS project.

Phu:
  - Agent tail-call offload to Netronome NIC.
  - Edge team and Alcor team questions.
  - Create design doc for Qian's requirements.
  - Qian's mizar as a service.
  - Phu out July 5th - 17th.

Cathy:
  - Arktos<->Mizar integration, revert back to working version.
  - Issue https://github.com/CentaurusInfra/mizar/pull/497 
    - Try using gdb to debug.
  - Issue https://github.com/CentaurusInfra/mizar/pull/487 no progress yet.

Hong:
  - Investigating Dr. Xiong's suggestion on AWS advanced VPC idea.

