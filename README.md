# GitHub Actions Matrix Build with Artifacts

This repository demonstrates a modern CI/CD pipeline using GitHub Actions matrix build strategy with artifact management.

## Features

- **Matrix Strategy**: Builds across 3 different Python versions (3.9, 3.10, 3.11)
- **Parallel Execution**: All matrix variants run simultaneously
- **Artifact Management**: Each build generates and uploads unique artifacts
- **Cross-platform**: Demonstrates scalable build patterns

## Workflow

The workflow automatically runs on:
- Push to main/master branch
- Pull requests
- Manual trigger via workflow_dispatch

Each matrix job:
1. Sets up the specified Python version
2. Generates a unique build artifact with build information
3. Uploads the artifact with naming pattern: `build-939bd23-<variant>`

## Contact

**Email**: 23f2003700@ds.study.iitm.ac.in

## Repository

GitHub: [23f2003700/tds-matrix-build](https://github.com/23f2003700/tds-matrix-build)

---

*Challenge: GitHub Actions Multi-Platform Matrix Build with Artifacts*
