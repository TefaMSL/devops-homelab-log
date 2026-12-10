# Kubernetes & Helm Triage Runbook

## Pod & CrashLoopBackOff Diagnostics
```bash
kubectl get pods -A -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous --tail=100
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
```

## Networking & Resource Inspection
```bash
kubectl get svc,endpoints,ingress,networkpolicy -n <namespace>
kubectl top nodes
kubectl top pods -n <namespace> --sort-by=memory
```

## Helm Lifecycle & Safe Rollback
```bash
helm list -A
helm upgrade --install devops-api ./helm/devops-demo-api --atomic --timeout 3m
helm history devops-api
helm rollback devops-api 1
```
