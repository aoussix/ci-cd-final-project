# CI/CD Tools and Practices Final Project Template

ci-cd-final-project

CI/CD pipeline for a Python microservice: push → lint → test → build → deploy.
GitHub Actions runs linting and unit tests on every push; a Tekton pipeline on
OpenShift repeats the checks, builds a container image and deploys it.