# Scalability tests on cf-for-k8s 2.1.0

## Goals

- Find Maximum number of application instances which can be handled by the system.
- Scalability limits of the control plane components.
- Resource Consumptions of control planes.
- Simulate production like system with applications generating logs and requests constantly.

## cf-for-k8s Setup:

 Version: [v2.1.0](https://github.com/cloudfoundry/cf-for-k8s/releases/tag/v2.1.0)

## Highlights:

Consistent 700 application instances.

<img src="https://github.com/perf-cfk8s/docs/blob/master/2.1.0/linear_scale.png" >



## Infra
 
### [Gardener](https://gardener.cloud): 
 * AWS
* Kubernetes Version 2.20.4
* Worker Nodes - 30 
* Machine type - 8cpu_30gb


## Monitoring

* Deployed Prometheus and grafana for monitoring.
* Configured basic Kubernetes monitoring (Kube-state-metrics,node-exporter ,cadivsor).
* Istio control plane components monitoring. 
* Scraped metrics for capi,uaa and metrics-proxy.
* Configured a script and pushgateway to collect push,start and route time metrics.

## Load Pattern:

* Used [Diego stress tests](https://github.com/cloudfoundry/diego-stress-tests) framework  to push applications. Setup the diego-stress-tests on a separate virtual machine of 8cpu_30gb. Made the tests to push source [code apps](https://github.com/cloudfoundry/diego-stress-tests/tree/master/cedar/assets/stress-app) instead of binary.
* Start Timeout is set to 10 mins. This is set to handle application staging failures.
* Configured each application to generate **10 req/sec and 10 log/sec** to simulate real workload scenario.
* It deploys mixed application sizes  and frequent crashing apps in 1:20 ratio.
* Max in flight --> **20** (Concurrent pushes).


## Route Availability:

* To have an eye on push, start and route availability, we created a script which will push --> a nodejs app with `--no-start` --> start the application --> check for route available --> Delete the application. Time is measured for each operation and using [pushgateway](https://github.com/prometheus/pushgateway) we push the metrics to prometheus.

## Resource Utilization of Control planes.

We used default configurations provided by default for all the components. When the components are at high in resource consumptions we scaled them. The following resource usages are taken on replicas at the point when we reached at 700 apps.

<img src="https://github.com/perf-cfk8s/docs/blob/master/2.1.0/usage.png" width="400">

## Observations:

From our previous experiments we increased memory limits of eirini components to 500Mi as the default ones will not be sufficient for high loads. All other components were left with default resources.

Started the scale tests with 5 replicas of cf-api-server and istio-ingressgateway. Whenever we observe a stagnate in deployment of apps, we scale the istio-ingressgateway horizontally and were able to successfully push till 700 application instances. Beyond which scaling of cf-apiserver (> 5 replicas) or istio-ingressgateway (>15 replicas) doesn't help. 

<img src="https://github.com/perf-cfk8s/docs/blob/master/2.1.0/stats.png" >

Push fails with 

`Error staging application: StagingTimeExpired - Staging time expired: staging failed`

 `500 internal server error`

`Post https://login.example.com/oauth/token: dial tcp 3.120.71.241:443: i/o timeout
FAILED`

<br />


**Note:** 
All Grafana screenshots are placed [here](https://github.com/perf-cfk8s/docs/tree/master/2.1.0) for reference.
