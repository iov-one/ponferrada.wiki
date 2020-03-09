The applications are built and deployed using from Travis for every tag build.

All 6 application (Extension, Wallet, Governance in both staging and production config) are released together in one step. Separate releases of some applications or configurations could potentially be realized with a more advanced CI setup.

## Prerequisites

1. The person triggering the release needs direct push access to the master branch (See Github branch potention settings at https://github.com/iov-one/ponferrada/settings/branch_protection_rules/4371646, block "Restrict who can push to matching branches")
2. All the PRs that constitute the feature that needs to be released are to be merged into a milestone branch, which are branches with the name `milestone/<feature-name>`. This milestone branch should integrate the PRs from the tickets that are assigned to the corresponding GitHub milestone.

## Performing a release

1. Choose a version number for the next release. There are no strict rules for that but as a rule of thumb you can say that minor versions are for new features and patch releases are for bugfixes. If you want to perform staging deployment only you should add `-` after version number with pre-release version, like `1.1.0-alpha.0`. In this case application will be deployed into staging environment only. In other case application will de deployed into staging and into production environments simultaneously.
2. Change to the `milestone` branch that you want to release.
2. Update the [CHANGELOG.md](https://github.com/iov-one/ponferrada/blob/master/CHANGELOG.md) to ensure all changes are included in a block titled with the new version number.
3. Run `yarn install` to ensures Lerna is installed and up-to-date
4. Run `yarn lerna version`. This lets you select the new version and updates projects. This automatically pushes commits and tags.