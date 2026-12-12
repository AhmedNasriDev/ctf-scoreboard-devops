# TP06 — Supply Chain and Measurement

**Repository:** `AhmedNasriDev/ctf-scoreboard-devops`
**Evidence:** 12 terminal screenshots in [`docs/images/`](images/).

### Figure 1 — Repository setup
![Repository setup](images/01_repository_setup.png)

---

## Exercise 1 — Software Bill of Materials (SBOM)

### A. Generate and inspect the SBOM

The container image was scanned with Syft and exported in SPDX JSON format:

```bash
syft scan "$IMG" -o spdx-json=sbom.spdx.json
jq '.packages | length' sbom.spdx.json
syft scan "$IMG" -o json | jq -r '.artifacts[].type' | sort | uniq -c
grep -cvE '^\s*(#|$)' requirements.txt
```

The SPDX file contained **126 packages** according to the `jq` query. The Syft scan summary displayed **125 packages**. These are the two observed outputs; the difference is retained rather than assumed to be an error or silently reconciled.

The artifact-type breakdown displayed:

- 13 binary artifacts
- 87 Debian (`deb`) packages
- 25 Python packages

The active, non-comment lines in `requirements.txt` totalled **7**.

The SBOM contains a broader inventory than `requirements.txt` because Syft inspects the image contents, including operating-system packages, Python packages, and binary artifacts. `requirements.txt` describes only the Python dependencies explicitly listed by the project.

**Evidence — Figures 2–3:**

![Container image pull and SBOM generation](images/02_image_pull_and_sbom.png)

![SBOM inventory and requirements](images/03_sbom_inventory_and_requirements.png)

### B. Vulnerability scanning with Grype

The generated SBOM was scanned using:

```bash
grype sbom:./sbom.spdx.json --only-fixed
```

The captured output reported **84 vulnerability matches**. The displayed severity summary was:

| Severity | Reported count |
|---|---:|
| Critical | 0 |
| High | 89 |
| Medium | 95 |
| Low | 18 |
| Negligible | 55 |

The output also displayed status counts of **84 fixed**, **173 not-fixed**, and **173 ignored**. These fields are reproduced as displayed and are not added together as if they were mutually exclusive categories.

The severity gate was tested with:

```bash
grype sbom:./sbom.spdx.json --only-fixed --fail-on high
echo "exit=$?"
```

The command reported vulnerabilities at or above the configured threshold and returned **exit code 2**. This is an expected gate failure when the scan finds High or Critical findings; it is not evidence that Grype failed to run.

A comparison with the Trivy result from TP3 should use the actual TP3 scan output and the same image/scope and severity criteria. That TP3 numeric result is not included in this evidence package, so no Trivy count is invented here.

**Evidence — Figures 4–5:**

![Grype vulnerability scan — part 1](images/04_grype_vulnerability_scan_part1.png)

![Grype vulnerability scan — part 2](images/05_grype_vulnerability_scan_part2.png)

---

## Exercise 2 — Vulnerability gates and interpretation

The Grype scan demonstrates why a vulnerability gate is useful: it turns scan findings into a pipeline decision. With `--fail-on high`, the command exits unsuccessfully when findings meet or exceed the High threshold.

A vulnerability count alone does not fully describe risk. Results depend on the scanner, vulnerability database version, package identification, image contents, severity mapping, and whether the scan is limited to fixed vulnerabilities. Therefore, a fair Grype-versus-Trivy comparison requires equivalent scan scope and recorded tool/database versions.

The available screenshots support the Grype findings and the non-zero gate result. They do not provide the numerical Trivy output from TP3.

---

## Exercise 3 — Build provenance and attestations

### A. Generate an attestation in CI

The CI workflow was updated to grant the permissions required for publishing the image and its attestation:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write
  attestations: write
```

The workflow uses `actions/attest@v4` with the pushed image name and the digest returned by the image-push step:

```yaml
- uses: actions/attest@v4
  with:
    subject-name: ${{ steps.name.outputs.image }}
    subject-digest: ${{ steps.push.outputs.digest }}
    push-to-registry: true
```

The workflow run associated with the merge to `main` completed successfully. The image build/push and attestation steps were successful.

### B. Verify the project image

The image attestation was verified with:

```bash
gh attestation verify "oci://$IMG" -R AhmedNasriDev/ctf-scoreboard-devops
```

The captured verification output reported:

- One attestation loaded.
- Predicate type: `https://slsa.dev/provenance/v1`.
- Source repository: `AhmedNasriDev/ctf-scoreboard-devops`.
- OIDC issuer: `https://token.actions.githubusercontent.com`.
- Build and signer workflow: `.github/workflows/ci.yml@refs/heads/main`.
- Verification succeeded with exit code **0**.

This verifies the provenance statement against the repository and workflow identity shown by GitHub CLI. An attestation provides evidence about the image's build provenance; it does **not** prove that the image is vulnerability-free or that the application is completely secure.

### C. Negative verification test

A verification attempt was also made against the public `nginx:latest` image while specifying this project's repository:

```bash
gh attestation verify oci://docker.io/library/nginx:latest \
  -R AhmedNasriDev/ctf-scoreboard-devops
echo "exit=$?"
```

The command received an HTTP 404 while attempting to load attestations from the specified GitHub repository and returned exit code **1**. This means that no matching attestation was found through the specified repository lookup for that image digest. It does not establish that the nginx image has no attestation anywhere.

**Evidence — Figures 6–8:**

![Attestation workflow and pull request](images/06_attestation_workflow_and_pr.png)

![Successful attestation verification](images/07_attestation_verification_success.png)

![Negative attestation verification test](images/08_attestation_negative_test.png)

---

## Exercise 4 — Kubernetes deployment using an immutable digest

The image was deployed using its immutable SHA-256 digest rather than a mutable tag:

```yaml
image: ghcr.io/ahmednasridev/ctf-scoreboard-devops@sha256:c4e5ee57f4e27633aa480f7c939de0aec461edeb92ce40479547ee24e5b48590
```

The deployment manifest was committed on the `deploy` branch. The deployment was applied to the existing `scoreboard` Kubernetes namespace:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/scoreboard -n scoreboard --timeout=120s
kubectl get pods -n scoreboard
kubectl get deployment scoreboard -n scoreboard
```

The rollout completed successfully. The observed deployment state was **3/3 Ready**, with three running pods and zero restarts in the captured output. The deployment's configured image was confirmed to use the digest shown above.

The lab environment did not have an `argocd` namespace or Argo CD application resources installed. Therefore, the manifest was applied directly with `kubectl`. This is an environment-specific adaptation; the work should not be described as an Argo CD-managed deployment.

The application endpoint was tested through port forwarding:

```bash
kubectl port-forward -n scoreboard service/scoreboard 8080:80
curl -s localhost:8080/version
```

The endpoint returned:

```json
{
  "version": "1.0.0",
  "commit": "74420147676ced054636a465ed2f935eba6e94dd",
  "built": "unknown",
  "environment": "local",
  "scoring_mode": "decay"
}
```

This confirms that the application responded through the Kubernetes Service and exposed the expected version and commit information.

**Evidence — Figures 9–11:**

![Container image pull](images/09_container_image_pull.png)

![Kubernetes rollout and digest](images/10_kubernetes_rollout_and_digest.png)

![Application version endpoint](images/11_application_version_endpoint.png)

---

## Exercise 5 — DORA metrics

### A. Deployment frequency estimate

The following command was used to count commits on `origin/deploy` whose messages begin with `deploy:`:

```bash
git log origin/deploy --grep='^deploy:' \
  --format='%ad' --date=short | sort | uniq -c
```

Observed result:

| Date | Matching commits |
|---|---:|
| 2026-12-07 | 4 |
| 2026-12-12 | 1 |
| **Total** | **5** |

This is a **proxy for deployment frequency**, not a verified count of production deployments. It assumes each matching commit corresponds to an actual deployment, which cannot be confirmed from commit messages alone.

The detailed history also showed a canary change, a rejection of that canary, an injected-error experiment followed by a revert, and the later digest-pinning change. A Git revert is evidence that a change was reversed; it does not by itself prove that a production deployment failed.

### B. CI results

The following command inspected the latest 50 workflow runs for `ci.yml` on `main`:

```bash
gh run list --workflow=ci.yml --branch=main --limit 50 \
  --json conclusion --jq '.[].conclusion' | sort | uniq -c
```

The observed output contained **12 successful runs**. No other conclusion values appeared in the returned list. This is a CI result, not a deployment success/failure rate.

### C. The four DORA metrics and measurement limitations

| DORA metric | What the available evidence shows | Measurement status |
|---|---|---|
| Deployment frequency | Five `deploy:` commits on two dates | Approximation only; actual deployment events must be recorded |
| Lead time for changes | Git commit timestamps are available for some changes | Cannot be calculated reliably without linking change/merge time to actual deployment time |
| Change failure rate | One relevant revert is visible; 12 CI runs succeeded | Cannot be calculated; actual failed deployments and total deployments are not established |
| Time to restore service | No incident start and recovery timestamps are present | Cannot be calculated from the available Git and CI evidence |

To measure these metrics reliably, the team should record deployment events and their timestamps, the commit included in each deployment, deployment outcomes, incidents caused by changes, incident start times, and service restoration times.

### D. Two ways to increase deployment frequency while making software worse

1. **Deploy smaller changes more frequently without adequate testing or review.** This can increase the number of deployments while allowing defects and security regressions to reach users.
2. **Split work into frequent deployments that reduce quality controls.** For example, bypassing vulnerability gates, automated tests, or staged rollout checks can make deployment frequency look better while increasing operational and security risk.

**Evidence — Figure 12:**

![DORA Git and CI evidence](images/12_dora_git_and_ci_evidence.png)

---

## Evidence index

| Figure | Screenshot | Evidence |
|---|---|---|
| 1 | `01_repository_setup.png` | Repository setup and branch preparation |
| 2 | `02_image_pull_and_sbom.png` | Container image and SBOM generation |
| 3 | `03_sbom_inventory_and_requirements.png` | SBOM artifact types and requirements count |
| 4 | `04_grype_vulnerability_scan_part1.png` | Grype vulnerability scan |
| 5 | `05_grype_vulnerability_scan_part2.png` | Additional Grype findings and severity output |
| 6 | `06_attestation_workflow_and_pr.png` | Attestation workflow changes and pull request |
| 7 | `07_attestation_verification_success.png` | Successful project image verification |
| 8 | `08_attestation_negative_test.png` | Negative verification attempt |
| 9 | `09_container_image_pull.png` | Container image retrieval for deployment |
| 10 | `10_kubernetes_rollout_and_digest.png` | Kubernetes rollout and digest-pinned image |
| 11 | `11_application_version_endpoint.png` | Application `/version` response |
| 12 | `12_dora_git_and_ci_evidence.png` | Git deployment proxy and CI run counts |

---

## Conclusion

The lab produced an SPDX SBOM, scanned it with Grype, tested a severity-based vulnerability gate, generated and verified build provenance for the project image, deployed the image by immutable digest to Kubernetes, and examined the available Git and CI history for DORA measurement.

The evidence also identifies measurement limits: the deployment-commit count is only a proxy, CI success is not equivalent to deployment success, and the available records are insufficient to calculate all four DORA metrics accurately.
