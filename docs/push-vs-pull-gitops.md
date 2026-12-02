# Push-based vs pull-based GitOps

## How push-based deployment works

In a push-based pipeline the CI system is what changes the cluster. A commit
lands in Git, the pipeline runs its build and test stages, and a final deploy
stage reaches out to the cluster — `kubectl apply`, `helm upgrade` or similar.
Control flows outward, from the pipeline into the cluster: the pipeline decides
when a deployment happens, and the cluster is a passive target that accepts
whatever arrives. Jenkins, GitHub Actions and GitLab CI deploy jobs are the
familiar examples.

Deployment is also a single event. Once the deploy job exits, nothing is
watching. If someone later edits a live object by hand, the pipeline neither
knows nor cares, and the cluster quietly diverges from Git until the next run.

## How pull-based deployment works

In a pull-based model an agent runs *inside* the cluster and watches the Git
repository. ArgoCD compares the manifests on the tracked branch against the live
objects in the cluster and reconciles any difference it finds. Nothing outside
the cluster initiates a deployment.

That is what happened in this exercise. I changed `replicas` from 2 to 3 in
`k8s/deployment.yaml`, committed, and pushed. The only command I ran was
`git push`. ArgoCD detected revision `48689b3` and applied it by itself:

```
15:50:44  syncRev=35bdcf6  Synced  spec.replicas=2  ready=2
15:50:54  syncRev=48689b3  Synced  spec.replicas=3  ready=2
15:51:04  syncRev=48689b3  Synced  spec.replicas=3  ready=3
```

ArgoCD's own record of that sync confirms no human triggered it:

```
$ kubectl get application week9-app -n argocd \
    -o jsonpath='{.status.operationState.operation.initiatedBy}'
{"automated":true}
```

Reconciliation is continuous rather than one-shot. Because ArgoCD keeps
comparing desired state against live state, drift introduced by hand is detected
and, with self-heal enabled, reverted.

## Which side holds the cluster credentials

This is the sharpest difference between the two models.

In **push-based** deployment the credentials live outside the cluster, in the CI
system. A kubeconfig or service-account token with write access to the cluster is
stored as a CI secret and loaded by every pipeline run. The API server must also
be reachable from wherever the runners execute, which usually means exposing it
beyond the cluster's own network.

In **pull-based** deployment the credentials never leave the cluster. ArgoCD runs
as a workload inside it and reaches the API server through its own in-cluster
service account — `argocd-application-controller`, bound to a ClusterRole of the
same name. There is no kubeconfig to export, and the cluster held no stored
cluster credential at all: the only secrets in the `argocd` namespace were
ArgoCD's own internal ones (admin password, Redis, notifications).

Credentials for the *other* direction were not needed either. `argocd repo list`
returned an empty table throughout this exercise — because the repository is
public, ArgoCD read it anonymously and held no Git credential whatsoever. In the
general case a pull-based agent needs only *read* access to the repository.

The direction of the connection is reversed: the cluster reaches out to Git,
rather than Git reaching into the cluster.

## One advantage of the pull model

The credential handling above is the advantage worth naming. Because no external
system holds write access to the cluster, a compromised CI pipeline has a much
smaller blast radius. An attacker who breaks into a push-based CI system inherits
working cluster credentials and can deploy whatever they like, immediately and
directly. An attacker who breaks into a pull-based CI system has no path to the
cluster API at all — the most they can do is try to get a malicious commit
merged into the watched branch, which passes through code review and leaves an
auditable record in Git.

A second benefit follows from the same design: the API server never has to be
exposed to the CI network, so a private cluster stays private.
