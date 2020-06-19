# Scalability tests on cf-for-k8s alpha release.

## Infra
 
### [Gardener](https://gardener.cloud): 
 * GCP
* Kubernetes Version 1.17
* Worker Nodes - 30 
* Machine type - 8cpu_30gb


## cf-for-k8s Setup:

 Version: [v-0.1.0](https://github.com/cloudfoundry/cf-for-k8s/releases/tag/v0.1.0)

* Increased DB max_connections to [100](https://github.com/cloudfoundry/capi-k8s-release/blob/master/templates/ccng-config.lib.yml#L117) and scaled to 5 replicas of capi-apiserver. 
*  log-cache --> 5 replicas
* All other control planes(eirini,capi-worker,kpack-watcher,cfroutesync) to 2 replicas for HA.


## Monitoring

* Deployed Prometheus and grafana for monitoring.
* Configured basic Kubernetes monitoring (Kube-state-metrics,node-exporter ,cadivsor).
* Istio control plane components montoring. Added pilot metrics port in networkpolicy to fetch metrics.[PR to fix](https://github.com/cloudfoundry/cf-k8s-networking/pull/39)
* Scraped metrics for cf-k8s-networking,capi 
* Configured a script and pushgateway to collect push,start and route time metrics.

## Load Pattern:

* Used [Diego stress tests](https://github.com/cloudfoundry/diego-stress-tests) framework  to push applications.
Tweaked to push source code apps [stress](https://github.com/cloudfoundry/diego-stress-tests/tree/master/cedar/assets/stress-app) instead of binary.
* The framework pushes source code based Golang app. 
* Start Timeout is set to 10 mins
* Configured each application to generate 1 req/sec and 1 log/sec to simulate real workload scenario.
* Max in flight --> 10 (Concurrent pushes)

## Route Availability:

* To have an eye on push, start and route availability time. We created a script which will push --> a nodejs app with `--no-start` --> start the application --> check for route available --> Delete the application. Time is measured for each operation and using [pushgateway](https://github.com/prometheus/pushgateway) pushed the metrics to prometheus.
* Handled exceptions for push,start and route failures and made a timeout of 5 mins. 

 **Average Time**



|       Push_time    | Start_time  |Route_avail_time    |  Delete_time |
|----------------|-------------------------------|------------------| -------------|
|6s      |      100s     |       1s  |      2s |


[Grafana View](https://github.com/perf-cfk8s/docs/blob/master/source_images/route_availability.png). All minus -1 values in the graph represents failures.

## Control Planes Resource Consumption

The following resource usages are taken on replicas at the point when we reached at 800 apps.

<img src="https://github.com/perf-cfk8s/docs/blob/master/source_images/Screen%20Shot%202020-04-30%20at%201.54.48%20PM.png" width="948">


## Results:

**We were able to push 800 applications**, after that we faced Internal Server Error `500` from capi. The consumption of memory was around 2.5GB for all the capi-apiserver replicas.

Initial ~500 apps were pushed without any errors from control plane components. Then we slowly started to see 
`Staging time expired: staging failed`. After lot many staging failures we could reach upto 800 apps. 

* Verified K8s control plane failures. If Kube-apiserver is down, as expected, developer can't push new applications but can access cf-apiserver and running workload applications. Can view logs and metrics of the applications.

* We faced lot of staging timeouts and inconsistent push experience.

The issues which we faced during our tests are reported in relevant component repos..

## Issues Raised:

* **capi-k8s-release**

    * The number of DB connections is limited to 500 because of which can't able to scale capi-api-server.[Issue 36](https://github.com/cloudfoundry/capi-k8s-release/issues/36)
  
     * Under High loads we could see Droplet Not found 404 Errors from capi. [Issue 38](https://github.com/cloudfoundry/capi-k8s-release/issues/38) 
     * Frequent restarts of capi-kpack-watcher. Index out of range Error. [Issue 39](https://github.com/cloudfoundry/capi-k8s-release/issues/39)

* **kpack-controller**

    * Operation cannot be fulfilled on builds,images-> Apply your latest changes. [Issue 364](https://github.com/pivotal/kpack/issues/364)
* **Eirini**
      
     *  We make sure that everytime we push apps with unique appname. But getting error app guid already exists on high loads. [Issue 92](https://github.com/cloudfoundry-incubator/eirini/issues/92)
* **cf-k8s-networking**
     *    We have seen some cases where route was unavailable. [Issue 40](https://github.com/cloudfoundry/cf-k8s-networking/issues/40)

Grafana Dashboards of all the components are maintained in this [repo](https://github.com/perf-cfk8s/docs/tree/master/source_images)













