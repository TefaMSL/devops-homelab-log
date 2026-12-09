# Kubernetes & Helm Production Troubleshooting Runbook

## Cluster & Node Health
```bash
kubectl get nodes -o wide
kubectl describe node worker-01.corp.example.com | grep -A 15 "Conditions:"
kubectl top nodes
kubectl get events -A --sort-by='.lastTimestamp' | tail -n 30
```

## Pod CrashLoopBackOff & ImagePullBackOff Triage
```bash
# List non-running pods across all namespaces
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded

# Inspect events, probes, and container exit codes
kubectl describe pod <pod-name> -n <namespace>

# View logs from the previous crashed container instance
kubectl logs <pod-name> -n <namespace> --previous --tail=100

# Ephemeral debug container (distroless / minimal images)
kubectl debug -it <pod-name> -n <namespace> --image=busybox:1.36 --target=<container-name>
```

## Networking, Services & Ingress Verification
```bash
# Verify Service has active Endpoints
kubectl get svc,endpoints -n <namespace>

# Test CoreDNS and internal service resolution from a temporary pod
kubectl run netdebug --rm -it --restart=Never --image=nicolaka/netshoot -- \
  dig +short app-svc.prod.svc.cluster.local

# Check NetworkPolicies affecting a namespace
kubectl get networkpolicy -n <namespace> -o yaml
```

## Helm Release & Rollback Operations
```bash
# Inspect release history and current status
helm list -A
helm history <release-name> -n <namespace>

# Dry-run diff / manifest verification before upgrading
helm upgrade --install <release-name> ./chart -n <namespace> --dry-run --debug

# Roll back to a known-good revision
helm rollback <release-name> <revision> -n <namespace> --wait
```
