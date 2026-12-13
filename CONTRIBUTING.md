# Contributing

Kubemoot is an independent open-source project under the Apache License 2.0. Contributing, support, governance, the code of conduct, security reporting, and releases are documented in one place: the [Community section of kubemoot.org](https://kubemoot.org/docs/community/). Ask questions and share ideas in [GitHub Discussions](https://github.com/orgs/kubemoot/discussions). Write to moot@kubemoot.org for anything else. Use security@kubemoot.org only to report a vulnerability, privately.

To report a bug or request a feature, open an issue on the repository using its template.
Report a vulnerability privately, as the
[Security page](https://kubemoot.org/docs/community/security/) describes.

Before you open a pull request:

- Read [Contributing](https://kubemoot.org/docs/community/contributing/) for the process,
  commit conventions, and testing expectations, and the
  [Development Guide](https://kubemoot.org/docs/community/development/) for how to build
  and test each component.
- Use a [Conventional Commits](https://www.conventionalcommits.org/) prefix; the prefix
  sets the version bump. See [Releases and Versioning](https://kubemoot.org/docs/community/releases/).
- Include tests with the change: new functionality gets tests in the component's
  automated test suite, and a bug fix gets a test that fails without it.
- Run the component's linter and fix what it reports. A false positive is suppressed on
  its line with the reason, never by turning a rule off. See
  [Linters and warnings](https://kubemoot.org/docs/community/contributing/#linters-and-warnings).

Contributions are licensed under the Apache License 2.0, the license of the repository
you contribute to. Sign off every commit with the
[Developer Certificate of Origin](https://developercertificate.org/) (`git commit -s`);
a pull request check verifies it. There is no CLA.

## Dependency updates

[Renovate](https://docs.renovatebot.com/) (Mend's hosted app) opens the pull requests that
keep dependencies and pinned versions current. Its configuration is `renovate.json`, which
extends the shared preset in `kubemoot/.github` (`default.json`). Dependabot version updates
are off; GitHub's Dependabot security alerts stay on.

- Renovate runs early on Mondays (US Eastern) and lists everything behind, pending or held
  in the "Dependency Dashboard" issue of the repository.
- Patch updates arrive as one grouped pull request per ecosystem, minor updates as another.
  Security fixes open at once, outside the schedule, with the `security` label.
- A pull request merges on its own only when it is a patch update or a security fix, its
  required checks pass, it touches nothing under `.github/workflows` or `.github/actions`,
  and no release sitting is under way (the organization variable `RELEASE_SITTING` is empty).
  Renovate's own auto-merge is off; a repository workflow turns on GitHub auto-merge.
- Minor updates wait for the maintainers' weekly pass. Major updates wait on the
  dashboard until a maintainer approves them there. Workflow-file updates take a maintainer's
  review and merge.
- Renovate pull requests are exempt from the sign-off check, as Dependabot's are; a
  maintainer reviews what they merge.
