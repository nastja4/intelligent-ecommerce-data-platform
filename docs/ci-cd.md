# CI/CD and releases

[GitHub Actions](../.github/workflows/ci.yml) validates pull requests and pushes to `main`.

1. The Windows/Ubuntu Python 3.12 matrix verifies the hash lock, runs `pip check`, loads fixtures, and runs dbt and pytest. The separate Ubuntu frontend job uses Node 22.16.0, `npm ci`, ESLint, typechecking, tests, and a production build. Its npm download cache is keyed by `frontend/package-lock.json`. [Local frontend checks](../frontend/README.md)
2. After both jobs succeed, the container job builds and labels the image once, runs pytest with container networking disabled, and runs the Compose smoke test on that same image. The smoke test uses `.env.example` and a new project with temporary synthetic volumes. Cleanup runs after failures. Fixtures and usage are written to temporary volumes and are excluded from artifacts.
3. Passing main pushes save the tested image archive, checksum, and image ID for three days. Publication requires an exact match between `GHCR_APPROVED_SHA` and the main push SHA. The publish job checks the checksum, loads the artifact, and verifies the image ID and source revision label before pushing the same image to the lowercase repository path. Only this job has package write permission.

The smoke test verifies default-disabled Compose startup and recreates the app with dummy settings to check runtime propagation and volume persistence. Enabled request tests mock the Anthropic transport, so CI needs no API key or credits.

## Release an image

1. Push the reviewed feature branch and open a PR. Confirm the Python, frontend and production image jobs pass.
2. Decide which exact main commit to release. If repository rules allow pushing the merge, fetch main and create the reviewed merge locally. Set the Actions repository variable to the resulting full SHA **before** pushing main. Use **Settings → Secrets and variables → Actions → Variables**, or the GitHub CLI command below. A different merge or squash SHA requires a fresh approval.

```powershell
# Run after review, from a clean working tree.
git fetch origin
git switch main
git pull --ff-only origin main
git merge --no-ff FEATURE_BRANCH
$releaseSha = (git rev-parse HEAD).Trim()
gh variable set GHCR_APPROVED_SHA --repo OWNER/REPO --body $releaseSha
git push origin main
```

3. Open the main push run in **Actions** and confirm it used the approved SHA. Check the published digest in the publish job summary and independently pull the SHA tag. If branch rules require GitHub to create the merge, verify the actual main SHA after merging and use the rerun controls for that exact main push after recording approval. Confirm that the rerun evaluates the gate and finishes before treating it as a release. Private pulls require registry authentication with package read access. [GitHub workflow reruns](https://docs.github.com/en/actions/managing-workflow-runs/re-running-workflows-and-jobs)

```powershell
$env:ECOMMERCE_IMAGE = 'ghcr.io/owner/repo:COMMIT_SHA'
docker pull $env:ECOMMERCE_IMAGE
docker image inspect --format '{{json .RepoDigests}}' $env:ECOMMERCE_IMAGE
# Initialize once in an isolated release project. This replaces that project's warehouse.
docker compose --project-name ecommerce-release --env-file .env.example run --rm --no-deps --pull never refresh
docker compose --project-name ecommerce-release --env-file .env.example up --detach --no-build --pull never app
Start-Process 'http://127.0.0.1:8000'
# When finished, stop the service and retain both volumes.
docker compose --project-name ecommerce-release --env-file .env.example down
Remove-Item Env:ECOMMERCE_IMAGE
```

Keep port 8000 free and stop other instances of the Compose stack before starting the release project. On subsequent runs, skip initialization to retain the existing snapshot.
