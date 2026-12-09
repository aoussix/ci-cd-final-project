# CI/CD pipeline for a Python microservice

[![CI workflow](https://github.com/aoussix/ci-cd-final-project/actions/workflows/workflow.yml/badge.svg)](https://github.com/aoussix/ci-cd-final-project/actions/workflows/workflow.yml)

Continuous integration with **GitHub Actions** and continuous deployment with **Tekton on Red Hat OpenShift** for a small RESTful counter service written in Python and Flask.

*Capstone project of the IBM DevOps and Software Engineering Professional Certificate (Coursera), completed in December 2026 in the IBM Skills Network lab environment. Result: passed, 19/20 (95%). The project report is in [`CICD_Final_Project_Report.docx`](CICD_Final_Project_Report.docx).*

## Pipeline

```mermaid
flowchart LR
    dev([Push or pull request<br/>to main]) --> ci

    subgraph ci[CI: GitHub Actions]
        c1[Install dependencies] --> c2[Lint<br/>flake8] --> c3[Unit tests<br/>nose + coverage]
    end

    subgraph cd[CD: Tekton on OpenShift]
        t1[cleanup] --> t2[git-clone] --> t3[flake8] --> t4[nose tests] --> t5[buildah<br/>build image] --> t6[deploy<br/>openshift-client]
    end

    ci --> cd
    t6 --> app[(Running service<br/>on OpenShift)]
```

### Continuous integration (`.github/workflows/workflow.yml`)

Runs on every push and pull request to `main`, inside a `python:3.9-slim` container:

1. Install the dependencies from `requirements.txt`.
2. **Lint** with flake8: a strict pass that fails on syntax errors and undefined names, then a full pass with complexity and line-length limits.
3. **Unit tests** with nose, including code coverage.

### Continuous deployment (`.tekton/`)

A Tekton pipeline (`pipeline.yml`) with custom tasks (`tasks.yml`) that runs on OpenShift:

| Task | What it does |
|---|---|
| `cleanup` | Empties the shared workspace so every run starts clean |
| `git-clone` | Clones the repository at the chosen branch |
| `flake8` | Lints the code again inside the cluster |
| `nose` | Runs the unit tests again inside the cluster |
| `buildah` | Builds the container image and pushes it to the OpenShift internal registry |
| `deploy` | Deploys the image with the OpenShift client |

Running the same checks in CI and CD means a broken change is caught before an image is ever built.

## The service

A Flask microservice that manages named counters, served by gunicorn.

| Method | Endpoint | Action |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/` | Service information |
| GET | `/counters` | List all counters |
| POST | `/counters/<name>` | Create a counter |
| GET | `/counters/<name>` | Read a counter |
| PUT | `/counters/<name>` | Increment a counter |
| DELETE | `/counters/<name>` | Delete a counter |

The `Dockerfile` uses a slim Python base image, installs dependencies before copying the code (so layers cache well), and runs the service as a **non-root user**.

## Issues met and how they were fixed

| Issue | Resolution |
|---|---|
| First workflow run failed | Expected: the template's workflow file is empty on the first commit. Every run after the workflow was written passed. |
| `git push` rejected with HTTP 403 | The personal access token was scoped to another repository. Replaced it with a token covering this repository, with **workflow** permission, which is required to push files under `.github/workflows`. |
| Indentation errors after pasting code | Mixed tabs and spaces. Converted indentation to spaces before saving. |
| Git saw no changes | The terminal was in an old local copy. Removed it and cloned the repository again. |
| flake8 task failed installing requirements | The task's default image had an old pip. Set the image parameter to `python:3.9-slim`. |
| flake8 rejected its arguments | The task already adds the target folder, so a folder name in the arguments clashed with it. Removed the folder name. |

## Repository structure

```
.github/workflows/workflow.yml   CI: lint and unit tests
.tekton/pipeline.yml             CD pipeline definition
.tekton/tasks.yml                Custom Tekton tasks (cleanup, nose)
service/                         Flask application and error handling
tests/test_routes.py             Unit tests for the API
Dockerfile                       Container image (non-root)
Procfile                         gunicorn start command
CICD_Final_Project_Report.docx   Project report with evidence and results
```

## Run the tests locally

```bash
python -m pip install -r requirements.txt
flake8 service --count --select=E9,F63,F7,F82 --show-source --statistics
nosetests -v --with-spec --spec-color --with-coverage --cover-package=service
```

The OpenShift cluster was part of the temporary course lab environment, so the CD pipeline is kept here as code and documented with evidence in the project report.

## Related project

[iac-devsecops](https://github.com/aoussix/iac-devsecops): a secure, passwordless Azure infrastructure pipeline with Terraform, GitHub Actions, OIDC, Checkov, Azure Policy and drift detection.
