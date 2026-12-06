# autoremedy-gitops

GitOps repository for the AutoRemedy demo on Amazon EKS.

- `charts/onlineboutique/` – Online Boutique Helm chart (Google, Apache-2.0, v0.10.6) with an added per-service `replicas` value.
- `charts/onlineboutique/values-demo.yaml` – the desired state. Faults and fixes both arrive as commits to this file.
- `argocd/onlineboutique.yaml` – Argo CD Application (automated sync, prune, self-heal).

AutoRemedy opens pull requests on branches `autoremedy/<experiment-id>` that change only `replicas` keys. A human merges the PR (the approval); Argo CD then syncs the Helm release.
