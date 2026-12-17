---
title: "Packit in 2026: Fedora CI for everyone, Forgejo, and Log Detective v5"
date: 2026-12-17T00:00:00+01:00
authors: msuchy
---

# Packit in 2026: Fedora CI for everyone, Forgejo, and Log Detective v5

2026 was the year Packit became the CI for all of Fedora dist-git, the year Log Detective grew up into an agentic service with its own API and a Testing Farm integration, and the year we started getting ready for Fedora's move to Forgejo. Here's what changed for you.

<!-- truncate -->

## Packit is now Fedora CI — for every package

The headline:

> **Packit is running as Fedora CI for all packages since 16 February 2026. The old Jenkins solution was disabled.**

This was the end of a long migration. January was spent on the final phase — a config switch to make Fedora CI the default, a [community blog announcement](https://communityblog.fedoraproject.org/packit-as-fedora-dist-git-ci-final-phase/), docs for [tmt integration](https://packit.dev/fedora-ci/tmt-integration), and reporting direct URLs instead of links back to our dashboard. After the switch we monitored the transition closely, answered a lot of questions, and fixed the issues that only show up at full Fedora scale.

Related Fedora CI work through the year:

- **ELN**: scratch builds triggered from `rawhide` pull requests for ELN packages that don't have an `eln` branch, independent retriggering of those jobs, and a context variable so tests can distinguish Rawhide from ELN builds off the same branch.
- **Status checks**: fixed checks that were shared between multiple builds or test jobs and appeared to change status at random; made check names more compact; made them deployment-aware.
- The **`custom` check** in the `tests` namespace of `src.fedoraproject.org`, which had been missed in the transition from the old implementation.
- **EL10 minor versions**: dynamic default mapping of build targets to Testing Farm composes for branched minor versions, so `epel10.1` and its successors work without explicit configuration.
- **`fedora-review`** and **`license-validate`** integrated into dist-git CI, and per-project opt-out for ELN builds, tests and Log Detective.
- Metrics and alerting for Fedora CI, so we notice breakage before you report it.

## Security: the spec file parsing problem

In March we identified a **remote code execution attack surface** in Packit: the `specfile` library parses spec files with `rpm`, and `rpm` happily executes shell expansions. A malicious spec file could therefore run arbitrary code in our workers.

Nikola Forro implemented sanitisation of spec files as a short-term fix, and then spent weeks on the long tail of it: shell expansions producing macros with arguments, backslashes in shell string literals, string processing on constants rather than macros, nested macros parsed the way RPM actually parses them, and multi-pipe expansions (single-pipe was supported, but packages like `gnome-shell` use several). Where the new sanitisation broke an upstream project's build, we opened workaround PRs there too.

We also audited the rest of the codebase and started research on the robust long-term fix: parsing spec files in an isolated, dedicated service. Separately, unsafe `fedpkg`/`centpkg` subcommands were moved into Sandcastle, and the `build` subcommand replaced with a direct Koji client call that avoids spec file parsing entirely.

## New and improved Packit features

A selection of what landed in `packit`, `packit-service`, `ogr` and the dashboard this year:

- **Multiple release streams.** `pull-from-upstream` can now be configured per release stream, driven by `the-new-hotness` messages, with a `version_update_specifiers` config option for filtering and support for `monitoring.toml`. There's a [blog post](https://packit.dev/posts/multiple-release-streams) with the details.
- **`/packit help`** — a real help command, with subcommands, and Packit now responds when you type a command it doesn't recognise instead of silently ignoring you.
- **`/packit test`** accepts multiple PR arguments.
- **Koji build cancellation**, in both the library and the service.
- **Configurable Bodhi update parameters.**
- **`version_suffix`** and **`--preserve-source`** config/CLI options.
- **`skip_missing_branched_composes`** — skip test jobs for freshly branched Fedora versions that don't have a Testing Farm compose yet.
- **EPEL 10** added to supported distros.
- **Copr builds from dist-git repos**, including from forks, via Copr's `BuildProxy.create_from_distgit` and a new `use_copr_dist_git_build` option.
- A great deal of race-condition and rate-limit work under the hood: atomic updates for Testing Farm run groups, a dedicated queue for tasks approaching the GitHub rate limit, Valkey memory limits and cleanup of orphaned Celery queues, periodic cleanup of orphaned Sandcastle PVCs, and a database cleanup of data older than a year that made the API and dashboard noticeably faster.

## Getting ready for Forgejo

[Fedora dist-git is moving to Forgejo](https://communityblog.fedoraproject.org/fedoras-dist-git-on-forgejo-what-a-proof-of-concept-found/), and Packit [has been preparing](https://github.com/packit/packit/issues/2681) all year.

[ogr](https://github.com/packit/ogr) gained Forgejo support for issues, comments and comment reactions, commit statuses, and the `allow_maintainer_edit` option. `packit-service-fedmsg` learned to capture Forgejo dist-git events while filtering out upstream Forgejo events until support lands. Event parsers were written and verified against the staging Forgejo dist-git instance the Fedora Forge team deployed.

On top of that: sync-release job support, Koji build and Bodhi update handlers, cloning via `fedpkg`, integration tests against the staging instance for release sync, Koji builds, Bodhi updates and event parsing, and Fedora CI job support now in progress. We published our requirements for the messages dist-git should emit and worked through them with the Fedora Forge team, and reviewed the ACL design proposal in detail — we have concerns about its long-term maintainability and said so.

## Log Detective: agentic

Log Detective had a transformative year.

**April — v4.0, agentic.** Log Detective stopped being a single-shot analyser and became an agent with tools. Along the way we forked Drain3 as [`drain3-improved`](https://pypi.org/project/drain3-improved/) with numerous fixes, which got our PyPI builds working again.

**May — in production for Packit.** Log Detective analysis was enabled in Packit production, with a new analysis frontend on the website and a [Fedora Magazine article](https://fedoramagazine.org/log-detective-in-packit/) explaining it. Log Detective has its own section in Packit Dashboard, showing the analysis and some relevant metadata.

**June — the MCP server.** The [Log Detective MCP server](https://github.com/fedora-copr/logdetective-mcp) was published, so an agent can run Log Detective's snippet-extraction algorithms locally instead of shipping giant log files to a server. A Python traceback extractor was added to it. It has been frequently used over the year by our internal SDLC agent.

**October — v5.0.** A new asynchronous API, a task queue, the CLI removed in favour of the server, a major refactor and simpler configuration, more granular authentication, and a reworked skip-patterns configuration in TOML that allows per-file pattern filtering. The website shipped 0.43.0 with matching API support.

**November — Testing Farm.** Log Detective now has its own deployment for Testing Farm, fully independent of the Packit deployment, analysing failed GitLab jobs — not just RPM build failures, but Koji failures, pipeline failures and download failures, falling back to the job trace log when no build log exists. A custom Testing Farm analysis agent went in alongside it.

Under the hood, Log Detective also got: a general threat analysis and mitigation; a vector database of user-annotated log snippets — 2,259 snippets across 1,170 builds — feeding an annotation lookup tool for the agent; automated certificate renewal and production credentials handed over to Fedora infrastructure; Anubis in front of the website; and publication of the MCP server in the official registry.

## Giving back to upstreams

Not everything we shipped was ours:

- **Fedora Infrastructure** — a refactor of the `certbot` Ansible role to support custom authenticators, restoration of the linters, and ongoing progressive work bringing the Ansible repository into compliance with `ansible-lint` best practices.
- **Copr** — support for building from dist-git-format repositories, developed jointly.
- **[Fedora skills library](https://forge.fedoraproject.org/ai-ml/skills-library)** — contributed an AI skill and drafted its reviewer guide.
- **[Fedora Packager's Dashboard](https://packager-dashboard.fedoraproject.org)** now reports when your package is missing entry at [release-monitoring.org](https://release-monitoring.org/). Because without notification from release-monitoring, Packit automation in dist-git does not work.
- **Fedora Misc Package Utilities** - we [added a script](https://forge.fedoraproject.org/packaging/fedora-misc-package-utilities/src/branch/master/create-packit-pull-from-upstream) that generates `packit.yaml` for you. It uses data from release-monitoring.org.

## Writing and speaking

We published on [packit.dev](https://packit.dev/) about [our experience with AI code review tools](https://packit.dev/posts/code-review) (February) and a [comparison of frontier models](https://packit.dev/posts/comparing-frontier-models-june2026) (June), plus a Fedora Magazine piece on Log Detective in Packit and a Copr blog announcement for Log Detective v5.

In person, you may have caught us at **DevConf 2026** (Ymir, and a talk on the A2A agentic protocol), **Flock 2026** (including the immutable/pipeline F2F), and **OpenAlt 2026** (local agents).

## Thanks

Thank you to everyone who filed an issue, sent a pull request, annotated a build log on logdetective.com, or put up with us while we switched Fedora CI over. Particular thanks to our external contributors, to the Fedora Forge team for the staging instance and the patient message-format discussions, to the Copr team, and to Fedora Infrastructure.

See you in 2027 — when dist-git will, we hope, be on Forgejo.
