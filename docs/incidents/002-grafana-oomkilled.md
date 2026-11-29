# Incident 002: Grafana container OOMKilled after monitoring stack install

## Summary
After installing kube-prometheus-stack with Helm on the local kind cluster, the
`monitoring-grafana` pod went into CrashLoopBackOff. The Grafana UI and
dashboards were unavailable, while Prometheus and the other monitoring
components were unaffected.

## Symptoms
- `kubectl get pods -n monitoring`: monitoring-grafana pod in CrashLoopBackOff
- Container readiness: `false,true,true` (only the `grafana` container not ready)
- Restart counts: `5,0,0` (only the `grafana` container restarting; the two
  sidecars `grafana-sc-dashboard` and `grafana-sc-datasources` had 0 restarts)

## Evidence
- `Last State: Terminated`, `Reason: OOMKilled`, `Exit Code: 137` on the
  `grafana` container
- Failure isolated to one container; the sidecars in the same pod were healthy
- Memory limit for Grafana in `deploy/monitoring/values.yaml` was 256Mi

## Root cause
The memory limit I set for Grafana (256Mi) was too low for the container's
startup (loading its configuration and provisioned dashboards). It exceeded the
limit, the kernel killed it, Kubernetes restarted it, and the same thing
happened each time, producing CrashLoopBackOff. This was a misconfiguration in
my own values file, not a fault in Grafana or the cluster.

## How this differs from Incident 001
Both incidents showed exit code 137, but the cause was different:

| | Incident 001 | Incident 002 |
|---|---|---|
| Exit code | 137 | 137 |
| Reason | `Error` | `OOMKilled` |
| Events | Liveness/readiness probe failures, "Killing" | Memory kill |
| Cause | Probe timeout too short for slow startup | Memory limit too low |

The exit code alone does not identify the cause. The reason field and the
events do.

## Fix
Raised Grafana's resources in `deploy/monitoring/values.yaml`:
- requests memory: 128Mi -> 256Mi
- limits memory: 256Mi -> 512Mi

Applied with:
`helm upgrade monitoring prometheus-community/kube-prometheus-stack -n monitoring -f deploy/monitoring/values.yaml`

## Result
Pending verification: new Grafana pod expected `3/3 Running` with 0 restarts.

## Follow-ups
- Treat resource limits as hypotheses to be checked against real usage, not
  guesses. Use the Grafana dashboards to see actual memory use before setting
  tighter limits.
- Reusable as a ground-truth test case for OpsPilot: fault type "memory limit
  too low", expected root cause "OOMKilled due to memory limit".
