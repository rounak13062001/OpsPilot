# OpsPilot

AI-assisted incident investigation for Kubernetes.

## The problem
When a production alert fires, engineers spend 20-60 minutes jumping between
Grafana, pod logs, Kubernetes events and recent deployments to work out what
broke. Most of that time goes on correlating evidence, not fixing the problem.

## What OpsPilot will do
Given an incident window, OpsPilot collects metrics, logs, Kubernetes events
and recent rollouts, then uses an LLM to produce an evidence-backed root cause
report: likely cause, supporting evidence, confidence and suggested next steps.

## Planned architecture
Demo app (Online Boutique) on Kubernetes
  -> Prometheus (metrics) + Loki (logs) + Kubernetes events
  -> Collector: gathers evidence for an incident window
  -> Investigator (FastAPI + LLM): evidence-backed root cause report
  -> Dashboard and notifications

## How it will be evaluated
Failures are injected on purpose (OOMKill, bad config, CPU throttle, network
latency, dependency down), so the true root cause is known. Results will be
reported as root-cause accuracy across repeated runs.

## Status
Phase 0 in progress: local kind cluster and Online Boutique are running.
Next: Prometheus, Grafana and Loki.
Incident write-ups: see `docs/incidents/`.

## Tech
Kubernetes (kind), Prometheus, Grafana, Loki, Python, FastAPI, Helm,
Terraform, GitHub Actions.

## Data
Uses only a public demo app and synthetic incidents. No real production data.
