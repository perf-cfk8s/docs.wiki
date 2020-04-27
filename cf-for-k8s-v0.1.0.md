## Setup

### cf-for-k8s Version: [v-0.1.0](https://github.com/cloudfoundry/cf-for-k8s/releases/tag/v0.1.0)
 
### Gardener Cluster: 
 * GCP
* Kubernetes Version 1.17
* Worker Nodes - 30 
* Machine type - 8cpu_16gb

### Load Pattern:

Used [Diego stress tests](https://github.com/cloudfoundry/diego-stress-tests) framework  to push applications.
Tweaked to push source code apps [stress](https://github.com/cloudfoundry/diego-stress-tests/tree/master/cedar/assets/stress-app) instead of binary.

cf-for-k8s Deployments:









