# GitOps Bootstrap

> A hands-on DevOps portfolio project demonstrating GitOps setup with ArgoCD and Flux. Built for learning and GSoC preparation.

Scripts and manifests to bootstrap a GitOps setup - ArgoCD or Flux installation and configuration.

## Structure

```
├── argocd/     # ArgoCD install manifests
├── flux/       # Flux bootstrap scripts
└── apps/       # Sample application definitions
```

## Usage

### ArgoCD
```bash
kubectl apply -f argocd/
```

### Flux
```bash
flux bootstrap github --owner=YOUR_USER --repository=YOUR_REPO
```

## License

MIT
