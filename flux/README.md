# Flux Bootstrap

Bootstrap Flux on a cluster:
```bash
flux check --pre
flux bootstrap github --owner=<user> --repository=<repo> --path=clusters/dev
```

See: https://fluxcd.io/flux/installation/
