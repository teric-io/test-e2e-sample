# test-e2e-sample

Test fixture repository for E2E testing infrastructure.

This repository serves as a target for the `app-e2e-tester` system (ARCH-022). It provides a minimal codebase that E2E tests can reference when validating test execution, result aggregation, and failure reporting workflows.

## Usage

This repo is referenced by E2E test payloads in `app-e2e-tester/E2E_TEST_PLAN.md`. Do not add production dependencies or complex code here.

## Guidelines

- Keep this repository minimal
- No production dependencies
- Branch protection is disabled for E2E branches
- Issues labeled `e2e-test` may be auto-created and auto-closed by the E2E test system
