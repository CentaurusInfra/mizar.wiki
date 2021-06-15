# Goals

1. **Bandwidth QoS monitor & control - enhancements **
    - **Owner: Vinay**
    - **Summary:** Guarantee network bandwidth for high priority containers
      - Finish bandwidth use monitoring and dynamic adjustment of low priority pod bandwidth limits
      - Design and add support for multiple priority levels
      - Design and add mechanism to perform granular bandwidth classification and prioritization.
    - Status:
      - Requirements mostly clear.
      - Working on finishing up monitoring / dynamic adjustment.
1. **Multi-tenancy support in Mizar **
    - **Owner: Phu**
    - **Summary:** TBD
    - Status:
      - Clarifying requirements.
1. **Mizar - Arktos integration **
    - **Owner: Cathy**
    - **Summary:** Get Mizar working with arktos for including network policy.
    - Status:

1. Mizar/Zeta Integration or converged into one data plane platform
1. Complete Zeta DFT (stateful) features
1. Support more types of Arktos Services (Cluster IP, Node Port and Load Balancing)
1. Change Mizar/Zeta controllers (control plane) to Go
1. Chaining of XDP programs dynamically for complete e2e network services – service upgrade at runtime.
1. Mizar supports CNI-Genie (multiple networks)?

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
  - Issue https://github.com/CentaurusInfra/mizar/pull/487
    - No progress yet.

Hong:
  - Investigating Dr. Xiong's suggestion on AWS advanced VPC idea.

