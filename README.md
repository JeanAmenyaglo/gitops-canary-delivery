# GitOps Canary Delivery

A hands-on demonstration of GitOps and canary releases on Kubernetes. Git is the single source of truth: ArgoCD keeps the cluster matching the repo, and Argo Rollouts releases each new version to a small share of pods first, then waits for a human to approve it.

Built as a DevOps learning project. It runs on the local Kubernetes cluster in Docker Desktop, so it has no cloud cost.

## What it does

- **GitOps with ArgoCD:** the cluster is deployed and updated only from this repo. A change is a commit, and rolling back is another commit.
- **Self-healing:** manual changes to the cluster are reverted to match Git.
- **Canary releases with Argo Rollouts:** a new version goes to 20% of pods, pauses for approval, moves to 60%, then 100%.
- **Safe failure:** a broken release never became ready, so the stable pods kept serving.

## Architecture

![Architecture diagram](docs/architecture.svg)

## Repository layout

```
apps/
  demo-app/
    rollout.yaml     the app and its canary steps (5 pods, 20% -> pause -> 60% -> 100%)
    service.yaml     one stable address in front of all the pods
argocd/
  application.yaml   tells ArgoCD which folder of this repo to watch and where to deploy it
docs/
  architecture.svg   architecture diagram
  ai-prompt.md       reusable prompt and lessons for building a similar setup
```

## How it works

1. **Change:** edit `rollout.yaml` (for example, the version text), commit and push.
2. **Sync:** ArgoCD notices the new commit (it polls about every three minutes) and applies it. `prune` removes things deleted from Git, and `selfHeal` reverts manual edits.
3. **Canary:** Argo Rollouts starts one pod on the new version (20% of 5) and pauses.
4. **Approve:** a person checks the new version and resumes the rollout in ArgoCD. It moves to 60%, waits 30 seconds, then 100%. The old ReplicaSet is kept at zero pods for rollback.
5. **Roll back:** `git revert` the release commit and push. ArgoCD puts the old version back.

The Service sends traffic to every pod with the label `app: demo-app`, so the share of traffic a version gets is roughly its share of pods. I measured 8 of 50 requests (16%) on the canary against a 20% target. The spread is random, so it is never exact.

## What I tested

| Test | Result |
|---|---|
| Release version 2 by changing one line in Git | ArgoCD replaced the pods with no manual step |
| Scale to 5 pods by hand | ArgoCD reverted it to match Git |
| Canary release of version 3 | Paused at 20%, then promoted to 100% after approval |
| Broken release (image tag that does not exist) | The new pod stayed in `ImagePullBackOff`, 4 pods kept serving, no user impact |
| Roll back with `git revert` | Back to the good version with no `kubectl` |

## Challenges and what I learned

- **"Synced" right after a push.** ArgoCD reported Synced and Healthy while the new Rollout did not exist yet. Synced means "matches the last commit ArgoCD fetched", and it polls Git. I compared the commit ID in the Application's status with my push, then waited for the sync.
- **Port-forward died on release.** `kubectl port-forward` to a Service attaches to a single pod, so it dropped when that pod was replaced. It also cannot show a traffic split. I measured the split by sending 50 requests from a temporary pod inside the cluster instead.
- **A deleted file came back.** After replacing the Deployment with a Rollout, a later commit re-created `deployment.yaml` (probably an editor tab saving it back). A Deployment and a Rollout then managed pods with the same label, and the canary showed 3 of 7 pods instead of 1 of 5. I found the extra ReplicaSet with `kubectl get rs`, traced it to a Deployment, and removed the file through Git. ArgoCD pruned it. The lesson is that in GitOps a stray file in the repo gets deployed, so I check `git status` before committing and fix things through Git, not in the cluster.

## Known gaps (deliberate, for scope)

- **No traffic router.** Traffic is split by pod count, which is approximate and needs enough pods. Exact percentages need an ingress or service mesh.
- **Manual approval, no metrics.** The pause waits for a person. A real setup would check error rates and latency automatically (Argo Rollouts supports analysis for this).
- **A canary costs capacity.** During the failed release only 4 of 5 pods were available.
- **No image build pipeline.** The app uses a public demo image, and the "version" is a text argument. A real app repo would build and push its own images.
- **Local cluster and public repo.** Production would use a managed cluster, a private repo and proper ArgoCD authentication instead of the generated admin password.

## Running it

Needs Docker Desktop with Kubernetes enabled, and `kubectl`.

```
kubectl create namespace argocd
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl create namespace argo-rollouts
kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
kubectl apply -f argocd/application.yaml
```

After that, everything in `apps/demo-app` deploys from Git. Open the ArgoCD page with `kubectl port-forward svc/argocd-server -n argocd 8080:443`.

## Tools

Kubernetes (Docker Desktop), ArgoCD, Argo Rollouts, Git and GitHub.