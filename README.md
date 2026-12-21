# my-app-argocd

Kubernetes deployment manifests for a Red Hat UBI 9 workload, managed with Argo CD.

## Helm chart

The chart is in `charts/my-app`. Check and render it locally with:

```sh
helm lint charts/my-app
helm template my-app charts/my-app
```

Install or upgrade it in a cluster with:

```sh
helm upgrade --install my-app charts/my-app --namespace my-app --create-namespace
```

For Argo CD, set the source path to `charts/my-app`. The original plain Kubernetes manifest remains in `manifests/`.
