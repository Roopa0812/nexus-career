# My Contributions: DevOps and Security

**Roopa Sri** ([@Roopa0812](https://github.com/Roopa0812))

Nexus Career is a jobs, internships and alumni referral platform built by a
19-person class team at Sai University from a shared SRS. This is my fork of
the team repository. This page covers only my part.

**Project stack:** Django, Django REST Framework, PostgreSQL, React, Vite,
TypeScript, Docker Compose, GitHub Actions

## Security
- Reviewed resume and document upload paths: PDF validation, random stored
  file names and no public file URLs
- Wrote automated access-control tests for private files
  ([test_private_file_access.py](backend/apps/alumni/test_private_file_access.py))
- Wrote the [security review](docs/security-review.md): ten findings with
  severity, acceptance criteria and suggested owners
- Defined safety requirements for resume parsing (not yet built at review time)
- Added secret scanning (gitleaks) and dependency auditing (pip-audit)

## DevOps
- Docker setup for backend, frontend and database
- Makefile commands for startup, migrations, backup and restore
- CI workflows, compose validation and code checks with ruff
- Dependabot configuration
- Health check endpoint with a test
- Vercel frontend config and Node version fix to match CI
- PR and issue templates, contributing guide and environment docs
