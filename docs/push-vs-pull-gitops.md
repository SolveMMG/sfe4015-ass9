# Push-based vs pull-based GitOps

## How push-based deployment works

In a push-based pipeline the CI system is the thing that changes the cluster. A
commit lands in Git, the pipeline runs build and test stages, and a final deploy
stage calls out to the cluster — `kubectl apply`, `helm upgrade`, or an
equivalent. The flow of control runs outward from the pipeline into the cluster:
the pipeline decides when a deployment happens and the cluster is a passive
target that accepts whatever arrives. Jenkins, GitHub Actions and GitLab CI
deploy jobs are the usual examples.

## How pull-based deployment works

In a pull-based model, which is what I used in this exercise, an agent runs
*inside* the cluster and watches the Git repository. ArgoCD polls the repo (by
default roughly every three minutes, or immediately on a webhook), compares the
manifests on the tracked branch against the live objects in the cluster, and
reconciles any difference it finds. Nothing outside the cluster initiates a
deployment. I committed a replica change and pushed it, and the only thing that
happened externally was a Git push — ArgoCD noticed the new revision and applied
it on its own.

The reconciliation is also continuous rather than one-shot. Because ArgoCD keeps
comparing desired state against live state, drift introduced by hand is detected
and, with self-heal enabled, reverted. A push pipeline has no equivalent: once
the deploy job exits, nothing is watching.

## Which side holds the cluster credentials

This is the sharpest difference between the two models.

In **push-based** deployment the credentials live outside the cluster, in the CI
system. A kubeconfig or service-account token with permission to modify the
cluster is stored as a CI secret, and every pipeline run loads it. The cluster's
API server must also be reachable from wherever the CI runners execute, which
usually means exposing it beyond the cluster's own network.

In **pull-based** deployment the credentials never leave the cluster. ArgoCD runs
as a workload inside the cluster and talks to the API server through its own
in-cluster service account, so there is no kubeconfig to export. What ArgoCD
needs externally is only *read* access to the Git repository — and for a public
repo like this one, not even that. The direction of the connection is reversed:
the cluster reaches out to Git, rather than Git reaching into the cluster.

## One advantage of the pull model

The credential handling above is the advantage worth naming. Because no external
system holds write access to the cluster, the blast radius of a compromised CI
pipeline shrinks considerably. An attacker who gets into a push-based CI system
inherits a working set of cluster-admin credentials and can deploy anything they
like, directly. An attacker who gets into a pull-based CI system can tamper with
build artifacts, but has no path to the cluster API at all — the worst they can
do is try to get a malicious commit merged into the watched branch, which is a
change that goes through code review and leaves a signed, auditable record in
Git.

A second benefit falls out of the same design: the cluster's API server does not
need to be exposed to the CI network, so a private cluster stays private.
