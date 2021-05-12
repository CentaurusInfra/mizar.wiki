# Mizar Cluster Health Criteria

The following criteria defines the parameters that measure health of a single Kubernetes or single Arktos cluster with Mizar.

1. The following CRDs have been created and are in Provisioned state for a cluster that has N nodes.

    |     Resource Name     |         Notes       | 
    |-----------------------|---------------------|
    |  vpcs.mizar.com       |  1 per cluster      |
    |  subnets.mizar.com    |  1 per cluster      |
    |  droplets.mizar.com   |  1 per node         |
    |  dividers.mizar.com   |  1 per cluster      |
    |  bouncers.mizar.com   |  N/2 per cluster    |
    |  endpoints.mizar.com  |  1 per running pod  |

1. A Kubernetes or Arktos cluster that containing 1 master node and at-least 5 worker nodes is successfully deployed. Successful deployment with Mizar implies the following conditions are met:
    - All the nodes in the cluster are in **Ready** state, have internal IP, and optionally have external IP.
    - All the kube-system Pods (kube-apiserver, kube-controller-manager, kube-scheduler, etcd, coredns) have been deployed, have IP address, and are in **Running** state without any restarts.
    - Mizar daemonset has been deployed, and mizar-daemon pods have been created on each node, have IP address, and are in **Running** state without restarts. 
    - Mizar operator deployment has been deployed, mizar-operator pod has been created, has IP accress, and is in **Running** state without restarts.

1. Pod connectivity has been verified by successfully deploying netpod.yaml and ensuring that netpod1, netpod2, and netpod3 can ping each other.

1. Service connectivity has been verified after deploying netpod.yaml and ensuring the following:
    - curl <service ip>:7000 can load-balance HTTP to all three pods - netpod1, netpod2, netpod3
    - nc <service ip> 9001 can load-balance TCP to all three pods - netpod1, netpod2, netpod3
    - nc -u <service ip> 5001 can load-balance TCP to all three pods - netpod1, netpod2, netpod3
