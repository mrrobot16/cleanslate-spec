# Spec — 001: Multi-Repo Architecture & Secret Hygiene

## Technical Design & Acceptance Criteria
Each service has its own git history, CI/CD, and `.gitignore` without leaking secrets or generated Xcode files.
