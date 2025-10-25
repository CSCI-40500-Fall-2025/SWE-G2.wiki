# Test Suite #1: validation.test.js

## Description:
Tests the validation functions used throughout the app (email, password, username, confirm password). Ensures input validation is working correctly.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/31ffa9ab8ea3a32558d7defcedf54b49f62432c5/Capture/__tests__/validation.test.tsx)

# Test Suite #2: signin.test.js

## Description:
Tests the sign-in form validation logic (email and password). Ensures sign-in errors are caught before navigating.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/31ffa9ab8ea3a32558d7defcedf54b49f62432c5/Capture/__tests__/signin.test.tsx)

# Test Harness (runner)

## Description:
Script that runs the full test suite automatically. Can be run locally or in CI. (Technically Jest has a test runner and harness but I coded a harness it just incase)

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/31ffa9ab8ea3a32558d7defcedf54b49f62432c5/Capture/scripts/run-tests.js)

# Continuous Integration / Recent Test Run

## Workflow:
The project uses GitHub Actions to run tests on every push or pull request.

[Here](https://github.com/CSCI-40500-Fall-2025/SWE-G2/actions/runs/18807293763)

# README Test Badge

## Description:
The README includes a badge showing the current status of the test suite.

Badge:
![Tests](https://github.com/CSCI-40500-Fall-2025/SWE-G2/actions/workflows/tests.yml/badge.svg)

[README](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/31ffa9ab8ea3a32558d7defcedf54b49f62432c5/README.md)
