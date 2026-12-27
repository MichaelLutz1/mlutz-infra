# mlutz-infra

GitOps configuration for a Kubernetes homelab managed by Argo CD.

## How it fits together

Argo CD uses an **app-of-apps** setup. The `root` Application watches `argocd/apps/` on `main` in this public repo. The `root-private` Application watches the same path in a separate private repo. Each root reads a Kustomize list of child Applications, and each child tells Argo CD where to find its manifests or Helm chart and where to deploy them.

The public root manages Argo CD's own configuration after the initial install. The private root keeps private Application definitions and manifests out of this repo. The repository credential grants Argo CD read access; the root Application tells it what to sync.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`bootstrap/root-app/`](bootstrap/root-app/) | Root Applications applied once when setting up a cluster. |
| [`bootstrap/repos/`](bootstrap/repos/) | Sealed credentials for private repository access. |
| [`argocd/apps/`](argocd/apps/) | Child Application definitions and the Kustomize list that registers them with the public root. |
| [`apps/`](apps/) | Kubernetes manifests, Kustomize configurations, and Helm values. |
| [`docker-apps/`](docker-apps/) | Standalone Docker Compose configurations, outside the Argo CD deployment flow. |

## Onboard a Kubernetes app

1. **Choose the repo.** Use this repo for public configuration or the private repo if the Application definition or manifests should stay private. Make the following changes in the repo you chose.
2. **Add the deployment configuration.** Put manifests, Kustomize configuration, or version-controlled Helm values under `apps/<app-name>/` as appropriate. Use Sealed Secrets for credentials stored in Git; never commit plaintext secrets.
3. **Define the Application.** Add `argocd/apps/<app-name>.yaml`. Set its source to the repo, revision, and manifest path, or to the Helm chart and version. Set the destination cluster and namespace, and choose whether the app should sync automatically. If Argo CD should create the destination namespace, set `CreateNamespace=true`.
4. **Register it.** Add `<app-name>.yaml` to `resources` in `argocd/apps/kustomization.yaml`. Adding the file alone won't make the root pick it up. Run `kubectl kustomize argocd/apps` from that repo to check that the Application list builds.
5. **Merge and verify.** After merging to `main`, confirm that the child Application appears in Argo CD. If it uses manual sync, review the diff and sync it, then check that it reports `Synced` and `Healthy`.

## Bootstrap a new cluster

With Argo CD already installed, apply [`root-app.yaml`](bootstrap/root-app/root-app.yaml). Sync the Sealed Secrets controller and wait for it to be ready. Then run `kubectl apply -k bootstrap/repos` and wait for the repository Secret to appear in the `argocd` namespace before applying [`root-app-private.yaml`](bootstrap/root-app/root-app-private.yaml).

When rebuilding a cluster, restore the sealing key or reseal the credentials for the new controller. Day-to-day app changes go through Git; they don't require rerunning bootstrap.
