# Routing-group comparison: sandbox-router PoC vs native OpenShift routing

## Goal

Compare two ways of distributing HTTP requests across a group of already claimed Sandboxes running the same workload.

The two paths use the same client, OpenShift ingress router, backend workload, payload, and set of Sandbox Pods.

### Path A: native OpenShift

```text
client -> OpenShift HAProxy -> Sandbox Pod selected from Service endpoints
```

The Service selects claimed Sandboxes through the routing-group label propagated from the `SandboxClaim`:

```text
sandbox.users.io/routing-group: test-group
```

An OpenShift Route provides HTTP request distribution using `roundrobin` with cookies disabled.

### Path B: sandbox-router PoC

```text
client -> OpenShift HAProxy -> sandbox-router -> Sandbox Pod
```

The client sends:

```text
X-Sandbox-Group: test-group
X-Sandbox-Namespace: default
X-Sandbox-Port: 8080
```

The PoC extends the sandbox-router's existing Pod cache with a routing-group index and selects a Ready group member using round robin.

## Environment

| Item | Value |
|---|---|
| Date/time | 2026-09-15 ~06:00-08:30 UTC |
| Cluster | virtlab2400 (SNO) |
| OpenShift version | 4.22.13 (Kubernetes v1.35.6) |
| Node | virtlab2400, RHEL CoreOS 9.8, kernel 5.14.0-687.44.1.el9_8.x86_64, cri-o 1.35.6 |
| Agent Sandbox version | v1.0.2 (controller: `registry.k8s.io/agent-sandbox/agent-sandbox-controller:v1.0.2`) |
| Agent Sandbox git base | `main` @ `020634d` |
| PoC branch/commit | `routing-group-poc` @ `1abd1a4` (fork: `jensfr`) |
| Sandbox router image | `quay.io/jensfr/sandbox-router:routing-group-v2` |
| Sandbox router replicas | 1 |
| Backend image | `registry.k8s.io/e2e-test-images/agnhost:2.54` |
| Backends | 3 claimed sandboxes (demo-a, demo-b, demo-c) |
| Routing group | `test-group` |
| Client location (primary) | Python pod inside cluster, connecting to `router-internal-default.openshift-ingress.svc.cluster.local:80` |
| Client location (cross-check) | local Mac via `oc port-forward` to same internal router |
| Protocol | HTTP/1.1 keep-alive |
| Requests per run | 2000 |
| Warmup requests | 200 |
| Paired rounds | 6 (alternating run order to cancel temporal bias) |

## Steady-state request latency

### Primary: in-cluster client (12,000 requests per path)

| Path | Mean | p50 | p95 | p99 | Requests/s |
|---|---:|---:|---:|---:|---:|
| Service + Route | 1.40 ms | 1.49 ms | 1.77 ms | 1.83 ms | 648 |
| Route + sandbox-router | 2.39 ms | 2.47 ms | 2.77 ms | 3.19 ms | 379 |
| **Observed difference** | **+0.99 ms** | **+0.98 ms** | **+1.00 ms** | **+1.36 ms** | **-269** |

On this cluster and with this workload, the path through sandbox-router was approximately 1 ms slower at p50 and p95.

The test changes the end-to-end request path: Path B adds an additional HTTP reverse-proxy hop. The numbers therefore describe the observed difference between these two tested paths, not an isolated benchmark of sandbox-router itself.

The requests were sent serially over a single connection. The Requests/s values should not be interpreted as maximum throughput of either approach.

### Cross-check: port-forward client (1,500 requests per path)

| Path | Mean | p50 | p95 | p99 | Requests/s |
|---|---:|---:|---:|---:|---:|
| Service + Route | 121.5 ms | 119.5 ms | 129.1 ms | 142.6 ms | 7.5 |
| Route + sandbox-router | 123.5 ms | 121.6 ms | 132.8 ms | 143.2 ms | 7.3 |
| **Observed difference** | **+2.0 ms** | **+2.1 ms** | **+3.8 ms** | **+0.6 ms** | **-0.2** |

The ~120 ms absolute latency is dominated by the local SSH/VPN/port-forward path and is not representative of normal in-cluster or production latency.

The cross-check showed the same direction as the primary measurement, but with substantially more network jitter. The in-cluster measurement is the more relevant result for comparing the two request paths.

Both routes traverse the same OpenShift HAProxy ingress router and reach the same backend Sandboxes.

## Membership convergence

### Claim delete

Target: `demo-pool-4dcmn` (claim `demo-b`). 4 members active before delete. Polling interval: 20 ms.

| Metric | Service + Route | sandbox-router |
|---|---:|---:|
| Target seen before delete | yes | yes |
| Post-delete hits to target | 1 | 0 |
| Last hit to deleted pod after delete | 226 ms | n/a (never hit) |
| First probe after delete | 78 ms | 104 ms |

During this run, the native path sent one request to the target 226 ms after claim deletion was initiated. No post-delete request to that target was observed through the sandbox-router PoC.

At that point the Kubernetes state showed:

```text
Pod: Ready=True, DeletionTimestamp=<set>
EndpointSlice: ready=false, serving=true, terminating=true
sandbox-router cache: evicted on DeletionTimestamp
```

Both mechanisms removed the terminating member, but they did not converge at exactly the same time in this run.

The sandbox-router PoC explicitly removes a Pod from its group when its informer observes `DeletionTimestamp`. The native path depends on the normal EndpointSlice and OpenShift routing update path.

This is a single convergence measurement. It should not be treated as a general 226 ms bound for the native path or as a zero-latency removal guarantee for sandbox-router.

### Claim add

Target: `demo-pool-5h2hg` (claim `demo-d`). 3 members active before add. Polling interval: 20 ms.

| Metric | Service + Route | sandbox-router |
|---|---:|---:|
| Claim create -> Claim Ready | 1,561 ms | 1,561 ms |
| Claim Ready -> first request routed to new sandbox | 936 ms | 790 ms |
| Claim create -> first request routed to new sandbox | 2,497 ms | 2,351 ms |

Both paths picked up the new member within approximately one second of the claim becoming Ready. In this run the sandbox-router observed the new member 146 ms earlier than the native path.

## Functional comparison

The routing-group PoC was intended to validate three behaviors.

| Behavior | Service + Route | sandbox-router PoC |
|---|---:|---:|
| Distribute requests across claimed group members | yes | yes |
| Stop routing to a terminating member | yes | yes |
| Pick up newly claimed group members automatically | yes | yes |

For the tested use case, both implementations provided the required routing-group behavior.

The existing `additionalPodMetadata` field on `SandboxClaim` is sufficient to propagate the group label to the adopted Sandbox Pod:

```yaml
additionalPodMetadata:
  labels:
    sandbox.users.io/routing-group: test-group
```

The same label can be consumed either by the Service selector or by the sandbox-router PoC.

## What this experiment shows

For this specific OpenShift setup and workload:

- both approaches implemented the three routing-group behaviors tested;
- the native Service + Route path avoided the additional sandbox-router HTTP proxy hop;
- the path through sandbox-router was approximately 1 ms slower at p50/p95 in the primary in-cluster measurement;
- in the deletion test, the sandbox-router stopped selecting the terminating member earlier than the native path;
- member addition was comparable in this run: 790 ms versus 936 ms from Claim Ready to first observed traffic;
- a claimed-Sandbox group can be represented using existing `SandboxClaim.additionalPodMetadata` and normal Kubernetes labels.

## What this experiment does not show

This experiment does not establish:

- production latency through an external load balancer or TLS termination;
- large-group scalability;
- behavior with high membership churn;
- behavior with multiple sandbox-router replicas and independent round-robin cursors;
- maximum throughput under concurrent client load;
- session or conversation affinity;
- weighted or load-aware backend selection.

The test used three to four group members on a single-node OpenShift cluster.

## Try both approaches on your cluster

The easiest way to decide whether either path fits your workload is to run both against the same claimed Sandboxes.

### 1. Deploy the routing-group PoC

Follow [README.md](README.md) in this directory.

The demo creates three claims carrying the same routing-group label and shows how to test the PoC router with:

```text
X-Sandbox-Group: test-group
X-Sandbox-Namespace: default
X-Sandbox-Port: 8080
```

Run the normal routing and delete/failover tests from the README first. This validates whether the PoC semantics match the application requirement before comparing performance.

### 2. Add a native Service + Route over the same claimed Sandboxes

The same demo workload can be used unchanged because `demo.yaml` already places this label on the claimed Sandbox Pods:

```text
sandbox.users.io/routing-group: test-group
```

Apply:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-routing-group
  namespace: default
spec:
  selector:
    sandbox.users.io/routing-group: test-group
  ports:
  - name: http
    port: 8080
    targetPort: 8080
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: demo-routing-group
  namespace: default
  annotations:
    haproxy.router.openshift.io/balance: roundrobin
    haproxy.router.openshift.io/disable_cookies: "true"
spec:
  to:
    kind: Service
    name: demo-routing-group
  port:
    targetPort: http
```

Check the selected endpoints:

```bash
oc get endpointslice \
  -l kubernetes.io/service-name=demo-routing-group \
  -o wide
```

You should see the claimed Sandbox Pods that carry the routing-group label.

### 3. Test native request distribution

Get the Route hostname:

```bash
NATIVE_HOST=$(oc -n default get route demo-routing-group \
  -o jsonpath='{.spec.host}')
```

On clusters where the Route hostname is not resolvable from the test client, send requests through the internal OpenShift router while preserving the Route `Host` header:

```bash
oc run routing-test-native \
  --rm -i --restart=Never \
  --image=curlimages/curl -- \
  sh -c "for i in \$(seq 12); do \
    printf 'request %02d: ' \"\$i\"; \
    curl -s -H 'Host: ${NATIVE_HOST}' \
      http://router-internal-default.openshift-ingress.svc.cluster.local:80/invoke-agent; \
    echo; \
  done"
```

With three eligible members, responses should rotate across their pod names.

### 4. Test removal

Resolve and delete one claim, for example:

```bash
oc get sandboxclaim demo-b
oc delete sandboxclaim demo-b --wait=false
```

Inspect the EndpointSlice while the pod is terminating:

```bash
oc get endpointslice \
  -l kubernetes.io/service-name=demo-routing-group \
  -o jsonpath='{range .items[0].endpoints[*]}{.targetRef.name}: ready={.conditions.ready} serving={.conditions.serving} terminating={.conditions.terminating}{"\n"}{end}'
```

Repeat the request loop and verify that the deleted Sandbox stops receiving new traffic.

Run the equivalent PoC-router test with:

```bash
./routing-group-failover-test.sh demo-b
```

### 5. Test dynamic addition

Create another claim with the same group label:

```yaml
apiVersion: extensions.agents.x-k8s.io/v1beta1
kind: SandboxClaim
metadata:
  name: demo-d
  namespace: default
spec:
  warmPoolRef:
    name: demo-pool
  additionalPodMetadata:
    labels:
      sandbox.users.io/routing-group: test-group
```

Wait for it to become Ready:

```bash
oc wait --for=condition=Ready sandboxclaim/demo-d --timeout=60s
```

Then repeat the request tests. The new claimed Sandbox should become eligible without changing the Service, Route, or sandbox-router group configuration.

### 6. Compare latency in your environment

For a useful A/B comparison:

1. use the same client location for both paths;
2. use the same backend Sandboxes and request payload;
3. send traffic through the same OpenShift ingress router;
4. warm both paths before measuring;
5. alternate the order of the two tests to reduce temporal bias;
6. record at least p50, p95, and p99 latency;
7. test with the concurrency and connection behavior expected from the real application.

The numbers above used serial HTTP/1.1 keep-alive traffic and should not be assumed to represent another deployment.

## Conclusion

For the routing-group behavior tested here, both approaches worked.

On this SNO cluster, the native Service + Route path measured approximately 1 ms lower p50/p95 request latency than the path through the sandbox-router PoC. The sandbox-router PoC removed the deleted group member earlier in the single deletion test, while both approaches added a new member within approximately one second after the claim became Ready.

These results are intended as input for evaluating the two approaches against the real workload. They do not imply that either implementation is the right choice for every deployment. The most useful next step is to validate the routing semantics and latency with the actual application traffic pattern and operational requirements.
