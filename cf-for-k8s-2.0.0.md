# Scalability tests on cf-for-k8s 2.0.0

## Goals

- Find Maximum number of application instances which can be handled by the system.
- Scalability limits of the control plane components.
- Resource Consumptions of control planes.
- Simulate production like system with applications generating logs and requests constantly.

## cf-for-k8s Setup:

 Version: [v2.0.0](https://github.com/cloudfoundry/cf-for-k8s/releases/tag/v2.0.0)

## Highlights:

* Consistent 1K application instances.
* No major performance improvements compared to previous releases.
* Bottlenecks still exists from cf-api-server. 

## Infra
 
### [Gardener](https://gardener.cloud): 
 * AWS
* Kubernetes Version 1.19.4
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

<img src="https://github.com/perf-cfk8s/docs/blob/master/2.0.0/resource_usage.png" width="400">

## Observations:

From our previous experiments we increased memory limits of eirini components and kpack controller to 500Mi as the default ones will not be sufficient for high loads. All other components were left with default resources.

From the below graph it's clearly evident that within a span of one hour 700 applications were pushed having 20 concurrent pushes. Based on CPU throttling we scaled istio-ingressgateway horizontally till 20 replicas.

Beyond which we face instability from cf-api-server. We face the same issues of `Error staging application: StagingTimeExpired - Staging time expired: staging failed`. By restarting of cf-api-servers several times, we were able to deploy till 1000 applications.

<img src="https://github.com/perf-cfk8s/docs/blob/master/2.0.0/linear_scale.png">

<br />

## Known Issues:

1. Horizontal scaling of cf-api-server doesn't help because of which we couldn't go beyond 1000 applications. Facing same issues briefed in [#67](https://github.com/cloudfoundry/capi-k8s-release/issues/67)
2. cf-api-server runs out of DB connections even if we try to scale [#36](https://github.com/cloudfoundry/capi-k8s-release/issues/36)


**Note:** 
All Grafana screenshots are placed [here](https://github.com/perf-cfk8s/docs/tree/master/2.0.0) for reference.
