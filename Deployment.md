# Deployment

This page describes the continuous deployment (CD) process for our Android app. The deployment is automated such that every commit to the main branch triggers a build and release of the latest APK.

# Deployment Workflow

## Repository and Branch

- The branch: main
- Commits to main trigger the CI/CD pipeline automatically.

## Continuous Integration (CI)

- Runs tests on every commit.
- Deployment only occurs if all tests pass.

## Continuous Deployment (CD)

- The pipeline builds the Android APK automatically using GitHub Actions.
- On successful build and test pass, the APK is automatically attached to a GitHub Release.

## GitHub Actions Workflow

- CI/CD workflow file: .github/workflows/android-cd.yml
- Tests workflow file: .github/workflows/tests.yml

## Uses the following actions:

- actions/checkout@v3 – to checkout the repository
- actions/setup-java@v3 – to set up the JDK for gradle
- actions/upload-artifact@v4 – to attach the APK to the release

# Releases:

- [Deployment](https://github.com/CSCI-40500-Fall-2025/SWE-G2/releases/latest)
- [Permalink to Deployment]()
- [Live APK URL]()
- automatically updated with every commit to main.
