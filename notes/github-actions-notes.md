# GitHub Actions: Core Concepts & Architecture

## 1. What is GitHub Actions?
GitHub Actions is a continuous integration and continuous delivery (CI/CD) and workflow automation platform built directly into GitHub. It allows you to automate tasks across your software development lifecycle—such as building, testing, linting, containerizing, and deploying code—triggered by repository events or schedules.

---

## 2. Core Components
Every GitHub Actions setup revolves around five building blocks:

* **Workflow:** An automated process defined in a YAML file inside `.github/workflows/`. A repository can have multiple workflows (e.g., one for PR checks, one for releases, one for scheduled cleanup).
* **Event (`on`):** A specific activity that triggers a workflow run (e.g., `push`, `pull_request`, `workflow_dispatch`, `schedule`, `release`).
* **Job:** A set of steps that execute on the same runner. By default, multiple jobs in a workflow run **in parallel** unless ordered using `needs`. Each job runs in a fresh virtual environment, so files do not automatically persist between jobs.
* **Step:** An individual task within a job. A step is either a shell command (`run`) or a reusable packaged script (`uses`). Steps within the same job run **sequentially** and share the same filesystem.
* **Runner:** The server (VM or container) that executes your jobs.
  * **GitHub-hosted runners:** Managed by GitHub (`ubuntu-latest`, `windows-latest`, `macos-latest`). Created fresh for every job and destroyed afterward.
  * **Self-hosted runners:** Your own physical or cloud machines (e.g., an AWS EC2 instance or local server) registered to the repo/org for custom hardware, private network access, or persistent caching.

---

## 3. Execution Lifecycle & Data Flow
1. **Trigger:** An event occurs on GitHub (e.g., a commit is pushed to `main`).
2. **Provisioning:** GitHub spins up a clean runner VM for each eligible job.
3. **Checkout:** Because runners start empty, workflows typically run `actions/checkout@v4` first to clone your repository code onto the runner.
4. **Step Execution:** Steps run top-to-bottom. If any step exits with a non-zero exit code, the job fails and subsequent steps are skipped (unless `if: always()` or `if: failure()` is set).
5. **Cleanup:** Once the job finishes, GitHub-hosted runners are wiped.

### Sharing Data Across Steps vs. Jobs
* **Same Job (Step to Step):**
  * **Filesystem:** Write a file in Step 1, read it in Step 2 directly.
  * **Environment Variables:** Append `KEY=VALUE` to `$GITHUB_ENV` to expose it to later steps.
  * **Step Outputs:** Append `key=value` to `$GITHUB_OUTPUT` and reference it via `${{ steps.<step_id>.outputs.<key> }}`.
* **Different Jobs (Job to Job):**
  * **Job Outputs:** Map step outputs to `jobs.<job_id>.outputs` so downstream jobs (`needs:`) can read small strings/booleans via `${{ needs.<job_id>.outputs.<key> }}`.
  * **Artifacts (`actions/upload-artifact` & `actions/download-artifact`):** Package build outputs, binaries, logs, or test reports (`react-app/build/`, coverage reports) to pass files between jobs or download from the GitHub UI.
  * **Caching (`actions/cache`):** Speed up workflows across *different workflow runs* by caching dependency directories (like `node_modules` or `~/.npm`).

---

## 4. Contexts, Expressions & Functions
GitHub injects runtime metadata into **contexts** (JSON-like objects) that you evaluate using `${{ ... }}` expression syntax:

* **`github`:** Metadata about the workflow run, actor, event payload, branch (`github.ref_name`), commit SHA (`github.sha`), and repo (`github.repository`).
* **`env`:** Custom environment variables defined at workflow, job, or step scope.
* **`vars` & `secrets`:** Configuration variables and encrypted credentials stored in repository/environment settings (`${{ secrets.DOCKER_PASSWORD }}`).
* **`needs`:** Outputs and results of upstream jobs (`needs.build.result == 'success'`).
* **`steps`:** Outputs and outcomes of prior steps in the same job.
* **`runner`:** Info about the execution environment (`runner.os`, `runner.temp`).

### Common Built-in Functions
* **Status checks:** `success()`, `failure()`, `always()`, `cancelled()`
* **String/Array helpers:** `contains()`, `startsWith()`, `endsWith()`, `format()`, `join()`, `toJSON()`, `fromJSON()`
* **File hashing:** `hashFiles('**/package-lock.json')` (commonly used for cache keys)

---

## 5. Permissions & Security Essentials
* **`GITHUB_TOKEN`:** GitHub automatically generates a short-lived authentication token for every workflow run. Use the `permissions:` block to follow the principle of least privilege (e.g., `contents: read`, `pull-requests: write`).
* **Secrets Masking:** Values referenced via `${{ secrets.* }}` are automatically masked (`***`) in workflow logs.
* **Script Injection Prevention:** Never interpolate untrusted event inputs (like PR titles or commit messages) directly inside a `run:` bash block. Assign them to an `env:` variable first so the shell treats them as data, not executable code.