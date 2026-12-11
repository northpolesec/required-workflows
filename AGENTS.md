# AGENTS.md

When you add a job to `ci.yml` or to a workflow it calls, add it to `required-ci` `needs`, unless the job is optional. In this repository, `ci.yml` is `templates/ci.yml`.
