# Contributing to Locus

Thank you for taking the time to improve Locus. Contributions are welcome when they are focused, understandable, and aligned with the project's direction.

## The responsibility rule

You must understand everything you submit.

Using AI tools to explore ideas, write code, create tests, or prepare documentation is welcome. However, the contributor—not the tool—is responsible for the final change. You must be able to explain:

- what the change does and why it is needed;
- how it fits the existing design;
- which relevant edge cases were considered; and
- how the change was verified.

A maintainer may ask about any part of a contribution during review. A pull request that the contributor cannot reasonably explain will not be merged and may be closed. Passing automated checks does not replace understanding or ownership.

## Before starting

Start with [Development](docs/development.md) for setup and the [design index](docs/designs/SITEMAP.md) for architecture. The standalone public site is in [`website/`](website/README.md).

Read [Progress & plans](https://locus.hyperoot.dev/roadmap/) for the planned scope and current implementation status.

Search the existing issues before beginning work.

- Use the appropriate issue form for a reproducible bug or feature proposal.
- Refine unclear or significant proposals with the maintainer in the issue before implementation.
- Wait for maintainer agreement before investing in a substantial change.
- Small corrections, such as an obvious documentation typo, may be submitted directly.

Agreement to begin work does not grant repository access or guarantee that the result will be merged. External
contributors should work from a fork; collaborator access is reserved for maintainers with ongoing repository
responsibilities.

Keeping the scope agreed in advance prevents duplicated work and makes reviews faster.

An issue is ready for implementation when it has one observable outcome, relevant evidence and constraints,
testable acceptance criteria, exact available verification, explicit dependencies, no unresolved material decision,
and clear non-goals. Newly tracked work begins in the configured GitHub Project's `Backlog` state.

## Work with a coding agent

Give the agent the issue URL, agreed scope, acceptance criteria, and required verification. Resolve material
product or technical decisions with the maintainer before implementation, and review the agent's changes and
verification results before submitting a pull request.

Use your own fork unless you have collaborator access. Agent assistance does not grant repository permissions
or replace maintainer approval; you remain responsible for the contribution under the responsibility rule above.

## Set up the project

Follow [Development setup](docs/development.md#setup) to install Mise, configure the project tools, and set up Git hooks. Fork the repository unless you have write access, then verify the environment:

```bash
mise doctor
mise ls --current
prek run --all-files
```

Create a branch from the latest remote default branch. For an accepted issue, use the traceable
`issue-<number>-<short-description>` convention:

```bash
git fetch origin
git switch -c issue-<number>-<short-description> origin/main
```

For a permitted small correction without an issue, use a concise conventional prefix such as `docs/` or `fix/`.

## Make a focused change

- Address one problem per pull request.
- Prefer the smallest complete solution that satisfies the agreed requirement.
- Follow the existing structure, naming, and style.
- Avoid unrelated formatting, refactoring, dependency, or generated-file changes.
- Add or update tests when behavior changes and the project provides a test suite.
- Update documentation when setup, behavior, interfaces, or contributor workflows change.
- Record completed user-visible changes under Unreleased in `CHANGELOG.md`; keep future plans on the website.
- Never include credentials, tokens, private data, or unrelated machine-generated files.

Comments and documentation should explain intent, constraints, or non-obvious decisions. Do not restate code that is already clear.

## Verify the change

Run the repository checks before pushing:

```bash
prek run --all-files
```

Also run any language-specific tests, builds, or checks documented by the project. Do not bypass failing hooks or disable checks to make a contribution pass.

## Write clear commits

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <short description>
```

Keep commits understandable and free from unrelated changes. Examples include `fix: handle missing configuration` and `docs: clarify container setup`.

## Open a pull request

Complete the pull request template and include:

- the related issue, when applicable;
- the observable behavior and important implementation decisions;
- criterion-level evidence for accepted work;
- exact verification and unavailable checks;
- relevant risks, limitations, review hotspots, or follow-up work; and
- the documentation impact.

Keep the pull request current, respond to review questions, and ensure the required CI checks pass. Review feedback is part of the contribution process; approval and merge remain at the maintainers' discretion.

For pull requests from external forks, GitHub Actions may wait for a maintainer to inspect the changes and approve
the workflow run. That approval permits CI execution only; it is not approval of the contribution itself.

## Security and community

Do not report security vulnerabilities in a public issue. Follow the private reporting instructions in [Security Policy](SECURITY.md).

All participation must follow the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contribution will be licensed under the same terms as this project. See [LICENSE](LICENSE).

## Thank you

Thoughtful contributions make a project stronger. Whether you improve code, tests, documentation, or an idea, thank you for bringing care, curiosity, and ownership to the work.
