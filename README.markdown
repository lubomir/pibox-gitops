# Accessing ArgoCD

Use <https://argocd.paas.lsedlar.cz> and sign in with Rauthy SSO.

For break-glass access, port-forward the plain HTTP port (the server runs with
`server.insecure: "true"` because Traefik terminates TLS):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:80
# then open http://localhost:8080
```

# Bootstrapping a new cluster

## 1. Install k3s and ArgoCD

From the `ansible/` directory:

```bash
ansible-playbook -i inventory.ini cluster.yml
```

Versions are pinned in `ansible/versions.yml` (bumped by Renovate). Re-running
the playbook upgrades the cluster to the pinned versions.

## 2. Restore the Sealed Secrets signing key

```bash
kubectl create namespace kube-system 2>/dev/null || true
kubectl apply -f sealed-secrets-key.yaml
```

This must be done before the root app is applied. Without the original key,
the sealed-secrets controller will generate a new key pair and won't be able
to decrypt the existing SealedSecret resources in this repo.

## 3. Apply the root application

```bash
kubectl apply -f clusters/pibox/argocd/root-app.yaml
```

This creates the `pi-root` app-of-apps, which syncs all applications from
`clusters/pibox/apps/`. Sealed-secrets and cert-manager deploy first
(sync-wave `-1`), then the remaining apps.

## Backing up the signing key

```bash
kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key.yaml
```

Store this file securely outside the repository.
