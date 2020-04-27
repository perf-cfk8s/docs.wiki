# Scalability tests on cf-for-k8s alpha release.

## Infra
 
### Gardener: 
 * GCP
* Kubernetes Version 1.17
* Worker Nodes - 30 
* Machine type - 8cpu_16gb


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

* Configured Each application will generate 1 req/sec and 1 log/sec to simulate real workload scenario.

* Max in flight --> 10 (Concurrent pushes)

## Route Availability:

To have an eye on push, start and route availability time. We created a script which will push --> a nodejs app with `--no-start` --> start the application --> check for route available --> Delete the application. Time is measured for each operation and using pushgateway pushed to prometheus.

## Results:

**We were able to push 800 applications**, after that we faced Internal Server Error `500` from capi. The consumption of memory was around 2.5GB for all the replicas.

Initial ~500 apps were pushed without any errors from control plane components. Then we slowly started to see 
`Staging time expired: staging failed`. After lot many staging failures we could reach upto 800 apps. 

The issues which we faced during our tests are reported in relevant component repos..

Issues Raised:

* capi-k8s-release
    * https://github.com/cloudfoundry/capi-k8s-release/issues/39
    * https://github.com/cloudfoundry/capi-k8s-release/issues/38
    * https://github.com/cloudfoundry/capi-k8s-release/issues/36
* kpack-controller
    * https://github.com/pivotal/kpack/issues/364
* Eirini
     * https://github.com/cloudfoundry-incubator/eirini/issues/92
* cf-k8s-networking
     * https://github.com/cloudfoundry/cf-k8s-networking/issues/40













