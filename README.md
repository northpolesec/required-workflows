# required-workflows

Workflows that GitHub runs on pull requests in every North Pole Security repository. An organization ruleset makes each workflow a required check.

## Linked Issue Requirement

The `linked-issue` check fails when a pull request has no Linear issue key, for example `WS-123`. The check looks in the pull request title, the body, and the branch name. It ignores case.

Pull requests from GitHub App bots, such as Dependabot, pass.

If a pull request has no issue, add a line to the body that starts with `No-Issue:` and gives the reason, for example `No-Issue: fix a typo in the README`. The check passes and shows the reason as a notice. A `No-Issue:` line with no reason does not count.

If the check fails, add the key to the title or the body, or add a `No-Issue:` line to the body. Then push a commit or run the check again. GitHub does not run the check again when you only edit the title or the body.

## Required CI Gate

The `required-ci` job is a fan-in gate. It passes only when every job that it needs succeeded or was skipped. One organization ruleset can then require the `required-ci` check in every repository, so each repository lists its own gating jobs.

To adopt the gate:

1. Copy [`templates/ci.yml`](templates/ci.yml) and [`templates/called.yml`](templates/called.yml) to `.github/workflows/` in your repository.
2. Replace the example jobs with your jobs. If you remove `example-called`, delete `called.yml`.
3. Put the job ID of each gating job defined in `ci.yml` in the `needs` list of `required-ci`.
4. If a gating workflow is in a different file, change its trigger to `workflow_call`. Then call it from a job in `ci.yml`, as the `example-called` job calls [`templates/called.yml`](templates/called.yml).
5. Add this rule to the `AGENTS.md` file of your repository:

   > When you add a required job to `ci.yml`, add its job ID to `required-ci` `needs`. For a called workflow, add its caller job ID from `ci.yml`, such as `example-called`. That caller covers all jobs inside the called workflow.

Optional jobs in `ci.yml` are the jobs that are not in `needs`. A failed optional job in `ci.yml` does not block a merge. Keep optional jobs outside called workflows that the gate needs.

When a job inside a called workflow fails, the result of the caller job is `failure`. As a result, the gate fails.

A skipped job passes the gate, because job `if:` conditions skip jobs on purpose, for example after a path filter step. If a gating job is skipped because a gating job before it failed, the failed job is in the `needs` of the gate too. As a result, the gate still fails. Do not make a gating job depend on an optional job.

Do not put `paths` or `paths-ignore` on the `ci.yml` triggers. If the workflow does not run, `required-ci` never reports, and the merge stays blocked.

Do not change the gate job when you copy it. The comments in the template give the reasons for the lines that are not obvious.

## Test

```sh
node .github/scripts/linked-issue.test.js
```

## License

MIT. See [LICENSE](LICENSE).
