# CodeRabbit configuration for credinvest

This repository holds the shared [CodeRabbit](https://www.coderabbit.ai/) configuration for the `credinvest` GitHub organization. CodeRabbit's [central configuration](https://docs.coderabbit.ai/configuration/central-configuration) feature applies [`.coderabbit.yaml`](./.coderabbit.yaml) to every repository in the organization that has no `.coderabbit.yaml` of its own.

## Current policy

- `reviews.auto_review.enabled: true`: review pull requests automatically.
- `reviews.auto_review.drafts: false`: skip drafts, because they are not ready for review.
- `reviews.auto_review.ignore_usernames: []`: review every author, bots included.

## Change the policy

Open a pull request against `main` that edits `.coderabbit.yaml`. Once merged, it applies to the next pull request in each repository.

## Override it for one repository

Add a `.coderabbit.yaml` at the root of that repository. It takes priority over this one.

## Troubleshooting

The CodeRabbit GitHub App must be installed on this repository so that it can read the file. If a review does not name this configuration as its source, check the installation first.
