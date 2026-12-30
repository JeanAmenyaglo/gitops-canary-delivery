# AI prompt for building a GitOps canary delivery setup

A reusable prompt for an AI assistant when building a similar ArgoCD and Argo Rollouts project. It records what I learned building this one, including the mistakes.

**Before using at work:** check your employer's AI policy. Use placeholders only. Never paste real cluster names, internal repo URLs, credentials, tokens or customer data into an AI tool.

```text
I am a beginner DevOps learner. Help me build a GitOps and canary delivery demo
on a local Kubernetes cluster (Docker Desktop). Teach me as we go: before each
step, explain what we are doing and why, and wait for me to confirm before the
next step. Give one step at a time, name the exact file path for every file, and
tell me exactly what output to paste back.

GOAL
- ArgoCD keeps the cluster in sync with a Git repo (<ORG>/<REPO>).
- Argo Rollouts releases new versions as canaries: 20% of pods, a pause for human
  approval, then 60%, a short pause, then 100%.
- Prove it works: a Git change releases a version, a manual cluster change is
  reverted, a broken release is contained, and a git revert rolls back.

REQUIREMENTS
1. Check the cluster first (kubectl config current-context, kubectl get nodes,
   kubectl get pods --all-namespaces) so we do not clash with old work.
2. Install ArgoCD in its own namespace with kubectl apply --server-side
   (the plain apply fails on some large definitions). Install Argo Rollouts in its
   own namespace the same way. These two installs are the only manual
   bootstraps, plus applying the one ArgoCD Application file.
3. Repo layout: apps/<app>/ (workload and Service), argocd/application.yaml,
   docs/ (diagram, this prompt), README.md.
4. Start with a plain Deployment and Service so we prove the GitOps loop first.
   Add the canary only after that works. Do not introduce two new ideas at once.
5. The ArgoCD Application watches apps/<app> with automated sync, prune: true,
   selfHeal: true and CreateNamespace=true.
6. Convert the Deployment to a Rollout through Git (git rm the old file and add
   the new one in one commit). Use 5 replicas so 20% is exactly 1 pod. Canary
   steps: setWeight 20, pause with no duration (needs approval), setWeight 60,
   pause 30s.
7. Use a public demo image where the version is a text argument, so no image
   build pipeline is needed.

TESTS TO RUN, IN ORDER
1. Release a new version with a one-line Git change and watch ArgoCD apply it.
2. Scale the workload by hand and confirm ArgoCD reverts it (selfHeal).
3. Release a canary. Measure the split by sending about 50 requests from a
   temporary pod inside the cluster to the Service, and count the answers.
4. Approve the canary in the ArgoCD UI (Resume action on the Rollout).
5. Release a broken image tag on purpose and confirm the stable pods keep
   serving and the canary pod never becomes ready.
6. Roll back with git revert and git push, with no kubectl.

PITFALLS I HIT (warn me before each)
- ArgoCD says Synced right after a push but has not fetched the new commit yet.
  It polls Git about every 3 minutes. Compare the commit ID in
  .status.sync.revision with my push, or click Refresh.
- kubectl port-forward to a Service sticks to one pod and drops when that pod is
  replaced. It cannot show a traffic split. Measure from a pod inside the cluster.
- A deleted file can come back (for example from an editor tab) and get deployed.
  A Deployment and a Rollout with the same pod label then fight over the same
  pods. Check git status before every commit, and fix through Git, never by hand.
- With no traffic router, the split is by pod count and is only approximate.
- A canary costs capacity while it runs.
- In PowerShell, wrap the container shell command in single quotes so $i and
  $(...) are not expanded by PowerShell.

WORKING RULES
- When something fails, read the error, check what each tool actually received or
  fetched, then compare actual with expected. Do not guess a fix.
- Never ask me to paste secrets. Tell me not to share the ArgoCD admin password.
- Keep a log of every problem: Problem, Cause, Fix, Lesson. Label causes you
  have not proved as "likely".
- Finish with a README that has a diagram, a table of what I tested, the
  challenges, and the known gaps, such as no traffic router, no automated
  metrics checks, manual approval and a local cluster.
```