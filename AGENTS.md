# AGENTS.md

When you add a required job to `ci.yml`, add its job ID to `required-ci` `needs`. For a called workflow, add its caller job ID from `ci.yml`, such as `example-called`. That caller covers all jobs inside the called workflow. In this repository, `ci.yml` is `templates/ci.yml`.
