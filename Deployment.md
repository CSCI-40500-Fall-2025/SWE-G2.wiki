# Deployment

This page describes the Continuous Integration (CI) continuous Deployment (CD) process for the app. The deployment is automated such that every commit to the main branch triggers a build and release of the latest APK. 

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

- CI/CD workflow file: [android-cd.yml](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/main/.github/workflows/android-cicd.yml)
- Tests workflow file: [tests.yml](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/main/.github/workflows/tests.yml)

## Uses the following actions:

- actions/checkout@v4: Checks out the repository.
- actions/setup-java@v4: Sets up the JDK for Gradle.
- actions/setup-node@v4: Sets up Node.js for React Native.
- gradle/gradle-build-action@v3: Builds the Android app.
- actions/create-release@v1: Creates the new snapshot GitHub Release.
- actions/upload-release-asset@v1: Uploads the built .apk file to the release.

# Requirements:

- [Deployment Area](https://github.com/CSCI-40500-Fall-2025/SWE-G2/deployments)
- [Permalink to Deployment Workflow](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/main/.github/workflows/android-cicd.yml)
- [live URL of your deployment](https://github.com/CSCI-40500-Fall-2025/SWE-G2/releases)
- automatically updated with every commit to main.

## Cross-Platform Roadmap

- Current Status: This automated deployment pipeline is configured to build and release the Android (.apk) version.
- Future Work: We might expand the CI/CD pipeline to include a parallel build job for the iOS app (.ipa) to automate its deployment.