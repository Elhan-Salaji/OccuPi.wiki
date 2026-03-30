Title: Git Workflow

Status: Accepted

Context: Git


Workflow: Git Flow or Trunk-based
Standardize Branch Naming: e.g., feature-description-issue_id
Commit Message Standard


Decision:

1. Workflow: Git Flow
Reason: Due to regular releases/milestones of the project, clarity
2. Branch Naming Standard: 'Featurename'
Reason: Simplicity
3. Commit Message Standard: 'Feature added/changed/fixed #IssueNumber', e.g., 'add: Readme [#1](https://github.com/es171/media-tracker-3/-/work_items/1)' 'update: Readme [#2](https://github.com/es171/media-tracker-3/-/work_items/2)' 'build: Readme [#3 (closed)](https://github.com/es171/media-tracker-3/-/work_items/3)' 'fix: Readme [#4 (closed)](https://github.com/es171/media-tracker-3/-/work_items/4)'
Reason: Clarity and traceability


Consequences:
-> Uniform names for commits and branches with links to GitLab Issues