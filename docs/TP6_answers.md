# TP06 — Supply Chain and Measurement

**Repository:** `AhmedNasriDev/ctf-scoreboard-devops`
**Evidence:** 12 terminal screenshots in [`docs/images/`](images/).

### Figure 1 — Repository setup
![Repository setup](images/01_repository_setup.png)

---

## Exercise 1 — Software Bill of Materials (SBOM)

###  Generate and inspect the SBOM

The container image was scanned with Syft and exported in SPDX JSON format:

```bash
syft scan "$IMG" -o spdx-json=sbom.spdx.json
jq '.packages | length' sbom.spdx.json
syft scan "$IMG" -o json | jq -r '.artifacts[].type' | sort | uniq -c
grep -cvE '^\s*(#|$)' requirements.txt
```

**(a)** The SBOM contains 126 SPDX package entries. Syft identifies 13 `binary`, 87 `deb`, and 25 `python` artifacts, while `requirements.txt` declares 7 non-comment entries. The artifact counts add up to 125 because the SBOM also includes the container image itself.

**(b)** The `requirements.txt` file contains only the application's explicitly declared Python dependencies. However, the image includes additional transitive Python packages, Debian operating-system packages, and binaries inherited from the base image. Syft scans the entire container image rather than only the declared requirements.

**(c)** The `pip-audit` gate can inspect Python dependencies and their associated vulnerabilities. It cannot detect vulnerabilities in Debian packages or other operating-system binaries.

**Evidence — Figures 2–3:**

![Container image pull and SBOM generation](images/02_image_pull_and_sbom.png)

![SBOM inventory and requirements](images/03_sbom_inventory_and_requirements.png)

## Exercise 2 — Vulnerability scanning with Grype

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

**(a)** Grype detected 0 critical and 82 high vulnerabilities in the deployed image's SBOM. In comparison, the Trivy results from TP3 showed 0 critical and 2 high vulnerabilities. Both scanners agree on the critical findings but report different numbers of high-severity vulnerabilities.

**(b)** Different scanners may rely on different vulnerability databases, package identification techniques, and severity classification methods. Differences in database versions and scan dates can also produce different results.

**(c)** Keeping the SBOM provides a record of all components and their versions within the image. If a new security advisory appears later, the existing SBOM can be scanned again to determine whether the image contains affected components without rebuilding it.

**Evidence — Figures 4–5:**

![Grype vulnerability scan — part 1](images/04_grype_vulnerability_scan_part1.png)

![Grype vulnerability scan — part 2](images/05_grype_vulnerability_scan_part2.png)


---

## Exercise 3 — Build provenance and attestations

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

**a)** The verified GHCR image is associated with commit `74420147676ced054636a465ed2f935eba6e94dd` and digest `sha256:c4e5ee57f4e27633aa480f7c939de0aec461edeb92ce40479547ee24e5b48590`. Its SLSA provenance identifies `AhmedMasriDev/ctf-scoreboard-devops` as the build and signer repository, `.github/workflows/ci.yml` on the `main` branch as the workflow, and GitHub Actions as the OIDC issuer.

**(b)** An attestation does not guarantee that the image is secure or that it contains no vulnerabilities.

**(c)** The `id-token: write` permission allows the GitHub Actions workflow to obtain a short-lived identity token. The attestation action uses this identity to perform keyless signing, eliminating the need to store a permanent signing key in the repository.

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

**(a)** Unlike a tag, which can be reassigned to reference different image contents, a digest uniquely identifies the exact image. Therefore, modifying a tag cannot change the image referenced by a digest-pinned deployment.

**(b)** To make the manifest easier to understand, the commit tag can be included alongside the digest, either as a YAML comment or directly in the image reference using `name:tag@sha256:digest`. The digest guarantees the exact image version, while the tag provides a readable identifier.

**Evidence — Figures 9–11:**

![Container image pull](images/09_container_image_pull.png)

![Kubernetes rollout and digest](images/10_kubernetes_rollout_and_digest.png)

![Application version endpoint](images/11_application_version_endpoint.png)

---

## Exercise 5 — DORA metrics

![DORA Metrics](images/12_dora_git_and_ci_evidence.png)


**a)** **DORA Metrics:**

- **Deployment frequency:** The Git history contains 7 commits with subjects beginning with `deploy:` across December 7 and 12. This provides an approximate deployment frequency, assuming each deployment-related commit represents an actual deployment. However, Git history alone cannot confirm that every deployment was successful in production.

- **Lead time for changes:** This metric cannot be reliably calculated using the available information. The Git logs do not provide the necessary connection between when a change was introduced or merged and when its production deployment was completed.

- **Change failure rate:** The history includes an intentional error-injection change followed by a revert. Assuming all five deployment-related commits represent deployments and this was the only failure, the estimated failure rate would be 2 out of 7 (28%). However, the available history does not confirm these assumptions, so this value cannot be considered an accurate DORA measurement.

- **Time to restore:** The error-injection commit and its corresponding revert are separated by 4 minutes and 12 seconds according to their commit timestamps. This is only an approximation based on Git history, not an actual measurement of the time between incident detection and service recovery.


Additionally, the `gh run list` command returned 19 successful CI runs in the selected sample. However, successful CI executions do not necessarily indicate successful production deployments.

**(b)** Time to restore cannot be measured accurately from the available history because the team did not record when the incident was detected and when the service was confirmed to be operational again. Lead time also requires timestamps connecting the beginning or merge of a change to its successful production deployment.

**(c)** A team could increase deployment frequency while reducing software quality by skipping automated tests or deploying changes without proper reviews. Another possibility is bypassing canary deployments and monitoring checks, allowing faulty changes to reach users more frequently.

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
