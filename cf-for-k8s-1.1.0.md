# Scalability tests on cf-for-k8s 1.1.0

## Goals

- Find Maximum number of application instances which can be handled by the system.
- Scalability limits of the control plane components.
- Resource Consumptions of control planes.
- Simulate production like system with applications generating logs and requests constantly.

## cf-for-k8s Setup:

 Version: [v-1.1.0](https://github.com/cloudfoundry/cf-for-k8s/releases/tag/v1.1.0-rc.1)

## Highlights:

* Error rate reduced from capi
* Consistent 1K application instances.

## Infra
 
### GKE 
* Kubernetes Version 1.16.15-gke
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

We used default configurations provided by default for all the components. When the components are at high in resource consumptions we scaled them. The following resource usages are taken on replicas at the point when we reached at 1000 apps.

<img src="https://github.com/perf-cfk8s/docs/blob/master/1.1.0/consumptions_v1.1.0.png" width="400">

## Observations:

<img src="https://github.com/perf-cfk8s/docs/blob/master/1.1.0/cf-control-plane-stats.png" width="850">

* Made 5 Initial Replicas of cf-api-server and istio-ingressgateway.
* Based on cpu of throttling of istio-ingressgateway scaled linearly.
* As when the load increases, the push become slow which can be observed from the above graph.
* We were able to sustain with 5 replicas of cf-api-server till 1000 application instances. The resource usage was within the limits. Beyond 1000 AI's we started getting timeouts and observed the following errors frequently.
```
	Post https://login.example.io/oauth/token: dial tcp xx.xxx.xx.xx:443: i/o timeout
	FAILED
```
```
	Failed to retrieve logs from Log Cache: unexpected status code 404
	FAILED
        Error staging application: StagingTimeExpired - Staging time expired: staging failed
```
```
	Error unmarshalling the following into a cloud controller error: upstream connect error or disconnect/reset before headers. reset 
         reason: local reset
	FAILED

```
<img src="https://github.com/perf-cfk8s/docs/blob/master/1.1.0/capi-error2.png" width="700">

* And usual No running instances from cf-api-server. <br />



* **After 1000 application instances we tried scaling cf-api-server to 10 replicas as shown in the graph but still the push was failing**. Even we scaled istio-ingressgateway to 25 replicas. 
So the scaling of cf-api-server doesn't help as reported in [#67](https://github.com/cloudfoundry/capi-k8s-release/issues/67).


## Improvements: 


* Previously we used to get many 500 responses from capi after crossing 500 application Instances. Now in this 1.1.0 release the error rate reduced drastically.

<img src="https://github.com/perf-cfk8s/docs/blob/master/1.1.0/success_rate.png" width="700">
