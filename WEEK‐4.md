# Week 4 – CI, Testing, Documentation & Finalization

## Overview

Week 4 focuses on finalizing the project by introducing Continuous Integration (CI),
validating application stability with smoke tests, cleaning the codebase, and
consolidating all documentation.

The goal of this week is to ensure the project is:
- Buildable on every pull request
- Testable and verifiable
- Properly documented
- Ready for final submission

---

## Objectives

- Set up GitHub Actions CI pipeline
- Ensure C++ application builds successfully
- Validate Docker images
- Perform smoke tests for application startup and database connectivity
- Finalize README and supporting documentation
- Enforce pull request review policy
- Prepare final checklist for submission

---

## Continuous Integration (CI)

### CI Workflow

A GitHub Actions workflow was added at:

.github/workflows/ci.yml

CI runs automatically on:
- Pull requests to `develop`
- Pushes to `develop`

### CI Responsibilities

- Install required C++ build dependencies
- Configure project using CMake
- Build the C++ application
- Build Docker images for application and database

### CI Acceptance Criteria

- CI runs on every pull request
- CMake build completes successfully
- Docker image build does not fail

---

## Smoke Testing

### Purpose

Smoke tests ensure that:
- The application starts without crashing
- The database connection is successfully established

### Manual Smoke Test Steps

1. Start containers:

docker compose up

2. Verify containers are running:

docker compose ps

Expected:
- app container is running
- db container is running and healthy

3. Check application logs:

docker compose logs --tail=200 app

Expected:
- No runtime crash
- Successful PostgreSQL connection

### Result

Smoke test completed successfully.
The application starts without crashing and establishes a PostgreSQL connection.
Test was verified manually using Docker Compose.

---

## Architecture Documentation

An architecture section was added to the README explaining how:

- The C++ application handles business logic and database access
- PostgreSQL stores persistent student data
- Docker Compose orchestrates services, networking, and environment variables

The explanation is concise and avoids unnecessary implementation detail.

---

## Documentation Finalization

### README

The README was reviewed and finalized to clearly explain:

- Project purpose
- System architecture
- How to run the project
- How to validate functionality
- Current project status
- Week-based progress summary

### Additional Documents

- INSTALL.md: Installation and setup guide
- MANUAL.md: Usage, validation, and verification guide

---

## Codebase Cleanup

The codebase was reviewed to ensure:

- No unused files or dead code remain
- Naming conventions are consistent
- Small clarifying comments are added where needed
- Overall readability is improved

---

## Pull Request Review Policy

To ensure code quality:

- Every pull request requires at least one reviewer
- Reviewers are explicitly assigned
- Pull requests are merged only after review approval

This policy is enforced manually by the project manager.

---

## Final Checklist

The following checklist was prepared and verified:

- Build instructions documented
- Validation steps documented
- Known limitations listed
- Project status clearly stated
- All course submission requirements covered

---

## Week 4 Status

All Week 4 objectives have been completed successfully.

The project is now:
- CI-enabled
- Fully containerized
- Tested
- Documented
- Ready for final submission
