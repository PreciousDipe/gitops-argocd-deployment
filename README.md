# Installing ArgoCD

## 1. Create the namespace

```bash
kubectl apply -f argocd-install/namespace.yaml
```

## 2. Install ArgoCD

```bash
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
```

## 3. Get the admin password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

## 4. Access the UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
