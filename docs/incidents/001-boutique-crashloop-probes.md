# Incident 001: emailservice and recommendationservice in CrashLoopBackOff

## Summary
Two Online Boutique services (emailservice, recommendationservice) kept
restarting after the first deploy on a local kind cluster. The shop loaded,
but email and recommendation features were unavailable.

## Symptoms
- `kubectl get pods`: both pods in CrashLoopBackOff, restart counts climbing
- Last state: Reason `Error`, exit code 137 (SIGKILL), not OOMKilled

## Evidence
- Events: "Readiness probe failed ... within 1s" and
  "Liveness probe failed ... within 1s"
- Event: "Container server failed liveness probe, will be restarted"
- No OOMKilled events; no application errors before the kill

## Root cause
The liveness probe (1s timeout) killed the containers before the slow-starting
Python services finished starting on a loaded laptop. The restart repeated the
same failure, and Kubernetes backed off longer each time.

## Fix
Added a startupProbe (up to ~150s to start) and raised probe timeouts to 5s.
Patch: `deploy/boutique/patches/probe-tuning.yaml`, applied with
`kubectl patch deployment <name> --patch-file ...`

## Result
Both pods Running with 0 new restarts; shop fully working.

## Follow-ups
- The patch is applied to the cluster but not merged into
  `kubernetes-manifests.yaml`, so a rebuild needs it reapplied (config drift).
  Consider Kustomize.
- Reusable as a ground-truth test case for OpsPilot: fault type
  "probe too aggressive", expected root cause "liveness probe timeout".
