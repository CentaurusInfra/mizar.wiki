# Goals

1. Mizar-Arktos Integration - Vinay + Phu
    - Drive scale-up architecture Mizar Arktos integration work from C2C to completion.
      - This is with arktos-up and GCE kube-up only.
      - Network policy is stretch goal
    - Make Mizar work on Arktos in scale-out architecture.

2. Performance - Identify and Fix Performance Bottlenecks/Issues (stretch) - Hong Chang.
    - Transition plan:
      - Document on how to setup and run perf tests along with the data presented last week
      - Document detailing how to bring up Mizar in ansible setup to get apple-2-apple with Cilium
      - Fix CI issue in PR https://github.com/CentaurusInfra/mizar/pull/542 - ETA 10/29.
    - Finish data plane performance analysis, identify and fix bottlenecks.
    - Control plane performance (need a plan). Post 1/30 release.

3. Stability - Make Mizar a Production Ready Networking Solution - Hong Chang is primary, whole team contributes.
    - Network policy a stretch goal.

4. Mizar supporting Multiple NICs via CNI-Genie? (not a goal) - Hong Chang
    - Keep CNI genie project active so that it is not archived (minimal effort)


***

## 1/30 release stability Issues Progress Tracking
| Issue Number  | Issue Description                                          | Assignee |   ETA  | Summary Status                          |
| ------------- | -----------------------------------------------------------|----------|--------|-----------------------------------------|
| #557          | Mizar CRDs stuck in Init state                             |          |        |      Closed                             |
| #556          | Mizar takes excessive time to deploy for first time        |          |        |      Closed                             |
| #552          | Create, delete, again create pod doesn't work              |          |        |      Closed                             |
| #551          | Mizar doesn't cleanup when mizar yaml is deleted.          |          |        |                                         |
| #549          | CoreDNS pods issue.                                        |          |        |                                         |
| #506          | Application pods are not communicating using service name  | H.Chang  |        |                                         |
| #504          | CoreDNS pods fail to start in Mizar                        |          |        |                                         |


***
