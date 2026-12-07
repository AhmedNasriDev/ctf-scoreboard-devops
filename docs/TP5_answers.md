# TP05 — GitOps, Error Budgets and Canary Deployments

## Exercise 1 — GitOps Architecture and Security

**1. In which direction does the connection go?**

Argo CD runs inside the Kubernetes cluster and continuously monitors the Git repository. It pulls the desired configuration from Git and applies changes to the cluster. This is a pull-based GitOps approach.

**2. How is this different from GitHub Actions running `kubectl apply`?**

With GitHub Actions, the CI runner needs credentials and network access to the Kubernetes API server to push changes into the cluster. With Argo CD, the cluster initiates the connection to Git and reconciles its own state.

**3. Which approach presents a smaller attacker target?**

Argo CD's pull-based approach reduces the need to expose Kubernetes credentials to external CI runners. However, Argo CD itself and its repository credentials must still be secured.

---

## Exercise 2 — Self-Healing

**1. What happened after manually scaling the stable deployment to five replicas?**

After approximately 20 seconds, Argo CD detected that the cluster differed from the desired configuration in Git and restored the deployment to one replica.

**2. Which setting caused this behavior?**

The `selfHeal: true` setting in the Argo CD Application configuration.

**3. What does this tell us about manual cluster changes?**

Manual changes are not permanent when self-healing is enabled. Argo CD continuously reconciles the cluster with the desired state stored in Git.

**4. How should an engineer make a permanent change?**

The engineer should modify the Kubernetes manifest in Git, commit the change, and push it to the monitored branch. Argo CD will then apply the updated desired state.

---

## Exercise 3 — Error Budgets and SLOs

**1. What is the error budget for a 99.5% availability SLO over 30 days?**

The allowed error rate is:

100% - 99.5% = 0.5%

A 30-day month contains 43,200 minutes.

Error budget:

43,200 × 0.005 = 216 minutes

Therefore, the monthly error budget is **216 minutes (3 hours and 36 minutes)**.

**2. What was the observed error rate during the experiment?**

Out of 200 requests:

- Successful requests (2xx): 167
- Failed requests (5xx): 33

Error rate:

(33 / 200) × 100 = **16.5%**

This is significantly higher than the allowed 0.5% error rate.

**3. How quickly would the error budget be consumed if this error rate continued?**

The observed error rate is:

16.5 / 0.5 = 33 times the allowed error rate.

Assuming the same request volume and error ratio continue, the 30-day error budget would be consumed in:

30 days / 33 ≈ 0.91 days

That is approximately **21 hours and 49 minutes**.

**4. Which metric was used to observe HTTP errors?**

The metric was `scoreboard_http_requests_total`, with the route and HTTP status labels.

**5. Give an example of a Prometheus alert expression for an error rate above 0.5%.**

```promql
sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m]))
/
sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))
> 0.005
```

This expression calculates the five-minute HTTP 5xx error ratio for `/scoreboard` and triggers when it exceeds 0.5%.

---

## Exercise 4 — Git Revert vs Kubernetes Rollback

**1. What is the difference between `git revert` and `kubectl rollout undo`?**

- `git revert` creates a new Git commit that reverses a previous change. It preserves the history of the change and updates the desired configuration in Git.
- `kubectl rollout undo` rolls a Kubernetes Deployment back to a previous revision directly in the cluster.

**2. Why is Git revert more appropriate in a GitOps workflow?**

Git is the source of truth in GitOps. Reverting the change in Git ensures that the desired state is corrected and that Argo CD will maintain the correct configuration.

A manual Kubernetes rollback may be overwritten by Argo CD if Git still contains the newer configuration and self-healing is enabled.

---

## Exercise 5 — Canary Deployment

**1. How were responses distributed between stable and canary deployments?**

The stable deployment used `SCORING_MODE=decay`, while the canary deployment used `SCORING_MODE=static`.

The `/version` endpoint exposed the scoring mode, allowing the responses to be identified.

After sending 100 requests, the observed results were:

- Stable (decay): 78 responses (78%)
- Canary (static): 22 responses (22%)

**2. What determined the traffic distribution?**

The Kubernetes Service selected pods using the shared `app: scoreboard` label.

There were three stable replicas and one canary replica, giving an expected endpoint distribution of approximately 75% stable and 25% canary. The measured 78/22 distribution was close to this expectation.

**3. How could approximately 10% of traffic be sent to the canary?**

A traffic-management solution that supports weighted routing, such as an ingress controller or service mesh, can explicitly assign 90% of traffic to stable and 10% to canary.

Changing replica counts alone only provides an approximate distribution and does not guarantee an exact percentage.

**4. Why should the canary be removed using `git rm` instead of `kubectl delete`?**

Removing the canary manifest from Git updates the desired state. Argo CD detects the deletion and, because `prune: true` is enabled, automatically removes the canary Deployment from Kubernetes.

Deleting it manually with `kubectl delete` does not update Git, so Argo CD may recreate it during reconciliation.

**5. Which metric could be used for automated canary analysis?**

The HTTP error rate is a useful metric. Prometheus can monitor the 5xx error ratio for canary traffic and compare it with the stable deployment.

For reliable comparison, metrics must distinguish stable and canary traffic, for example through a deployment or track label. An automated rollout analysis can reject the canary if its error rate exceeds an agreed threshold.

---

## Conclusion

This practical demonstrated how GitOps can manage Kubernetes deployments through Git and Argo CD. It covered automated synchronization, self-healing, error-budget calculations, rollback strategies, and canary deployments.

The experiments showed that Git should remain the source of truth, that monitoring is essential for evaluating reliability, and that canary deployments allow a new configuration to be tested alongside a stable version before wider adoption.
