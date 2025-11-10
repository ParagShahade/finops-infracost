---
title: Automate Cloud Cost Visibility in PRs with Infracost and GitHub Actions
description: A practical walkthrough of a GitHub Actions workflow that comments cloud cost diffs on pull requests and keeps your default branch in sync with Infracost Cloud.
---

## Why show costs in your PRs
Infra changes can increase your cloud bill, but you often find out too late. Infracost adds a cost “diff” next to your code diff in pull requests. This helps reviewers see the price impact before merging.

This post explains a simple GitHub Actions setup that:
- Adds/updates a cost comment on every PR
- Uploads cost data from `main`/`master` to Infracost Cloud
- Marks PRs as merged or closed in Infracost Cloud

## What’s in this workflow
The repo has one workflow file: `infra.yml`. It has three jobs:

1) Infracost Pull Request Checks
- Runs when a PR is opened, new commits are pushed, or the PR is reopened
- Creates a baseline from the base branch, compares the PR branch, and posts/updates a PR comment

2) Infracost Default Branch Update
- Triggers on pushes to `main` or `master`
- Runs a fresh cost breakdown and uploads results to Infracost Cloud

3) Infracost PR Status Update
- Triggers when a PR is closed
- Marks the PR status in Infracost Cloud as MERGED or CLOSED

## Prerequisites
- Infracost account and API key
- GitHub repository secret: `INFRACOST_API_KEY`
  - In GitHub: Settings → Secrets and variables → Actions → New repository secret
  - Name: `INFRACOST_API_KEY`, Value: Your key from Infracost

If you use Terraform or Terragrunt, make sure the workflow can access your code and modules. The examples below run from the repo root with `--path=.`.

## Install locally (optional but helpful)
You can try Infracost on your machine before wiring CI.

1) Install the CLI
```bash
# macOS (Homebrew)
brew install infracost

# Or with curl (all platforms)
curl -fsSL https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh
```

2) Authenticate and get your API key
```bash
infracost auth login
# Follow the prompt; this sets your API key locally.
```

3) Set the API key as an env var (if needed)
```bash
export INFRACOST_API_KEY=$(infracost configure get api_key)
```

4) Verify
```bash
infracost --version
infracost breakdown --path=.
```

Notes:
- Have Terraform/Terragrunt installed if your project needs them.
- For monorepos, run `--path` from the right directory or use a config file.

## How the PR checks work
The PR job has three steps:
1) Set up Infracost
```yaml
- name: Setup Infracost
  uses: infracost/actions/setup@v3
  with:
    api-key: ${{ secrets.INFRACOST_API_KEY }}
```

2) Create a baseline from the base branch
```yaml
- name: Checkout base branch
  uses: actions/checkout@v4
  with:
    ref: '${{ github.event.pull_request.base.ref }}'

- name: Generate Infracost cost estimate baseline
  run: |
    infracost breakdown --path=. \
                        --format=json \
                        --out-file=/tmp/infracost-base.json
```

3) Compare against the PR branch and post a comment
```yaml
- name: Checkout PR branch
  uses: actions/checkout@v4

- name: Generate Infracost diff
  run: |
    infracost diff --path=. \
                    --format=json \
                    --compare-to=/tmp/infracost-base.json \
                    --out-file=/tmp/infracost.json

- name: Post Infracost comment
  run: |
    infracost comment github --path=/tmp/infracost.json \
                              --repo=$GITHUB_REPOSITORY \
                              --github-token=${{ github.token }} \
                              --pull-request=${{ github.event.pull_request.number }} \
                              --behavior=update
```

`--behavior=update` updates the same comment instead of adding new ones.

## Keep your default branch in sync
On pushes to `main` or `master`, we run a full breakdown and upload to Infracost Cloud:
```yaml
- name: Run Infracost on default branch and update Infracost Cloud
  run: |
    infracost breakdown --path=. \
                        --format=json \
                        --out-file=infracost.json

    infracost upload --path=infracost.json || echo "Always pass main branch runs even if there are policy failures"
```

The `|| echo ...` part prevents your default branch build from failing if policies fail. You can still see and fix them in Infracost Cloud.

## Update PR status in Infracost Cloud
When a PR closes, this job marks it as MERGED or CLOSED:
```yaml
- name: Update PR status in Infracost Cloud
  run: |
    PR_STATUS="MERGED"
    if [[ ${{ github.event.pull_request.merged }} = false ]]; then PR_STATUS="CLOSED"; fi
    echo "Updating status of ${{ github.event.pull_request.html_url }} to $PR_STATUS"
    curl -i \
      --request POST \
      --header "Content-Type: application/json" \
      --header "X-API-Key: $INFRACOST_API_KEY" \
      --data "{ \"query\": \"mutation {updatePullRequestStatus( url: \\\"${{ github.event.pull_request.html_url }}\\\", status: $PR_STATUS )}\" }" \
      "https://dashboard.api.infracost.io/graphql";
  env:
    INFRACOST_API_KEY: ${{ secrets.INFRACOST_API_KEY }}
```

## Common Adaptations
- Monorepos or many Terraform projects
  - Run `infracost` multiple times with different `--path` values
  - Or use an Infracost config that lists multiple projects
- Terraform variables and workspaces
  - Use `--terraform-plan-flags`, `--terraform-var-file`, or `--terraform-workspace`
- Terragrunt
  - Point `--path` at your Terragrunt folder; Infracost auto-detects it
- Private modules/providers
  - Make sure auth is set (e.g., `GITHUB_TOKEN`, cloud creds)

## Security Notes
- Store the API key as a secret (`INFRACOST_API_KEY`). Never commit it.
- Use least-privilege IAM for the cloud creds your IaC needs.
- Consider GitHub OIDC for short‑lived credentials.

## Troubleshooting
- No comment appears on PRs
  - Check the logs for the `comment github` step and that the token has `pull-requests: write`
  - Confirm `INFRACOST_API_KEY` is set and valid
- Diff shows “no changes” unexpectedly
  - Make sure the baseline is from the PR base branch and your IaC paths are correct
  - Check if your changes are outside `--path=.` scope
- Upload to Infracost Cloud fails
  - Check network egress restrictions and API key permissions

## Conclusion
Adding cost diffs to PRs helps you catch surprises early. This workflow gives you quick feedback in PRs and keeps your main branch in sync with Infracost Cloud. Start with this file, then adjust paths, flags, and policies to fit your repo. The result: clearer reviews and fewer billing surprises.


