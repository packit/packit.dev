---
title: in-copr
date: 2019-07-16
sidebar_position: 35
---

# `packit build in-copr`

Submit a [Copr](https://copr.fedorainfracloud.org) build of the present content in the upstream repository.

## Requirements

* Upstream git repository on GitHub.
* Packit config file placed in the upstream repository.
* `~/.config/copr`

A minimum copr configure file is:
```
[copr-cli]
copr_url = https://copr.fedorainfracloud.org
gssapi = true
```
This uses GSSAPI (see [`fkinit`](https://fedoraproject.org/wiki/Infrastructure/Kerberos#How_to_use_kerberos_auth_with_Fedora_Infrastructure)
for more details). Alternatively you can use copr API token available [here](https://copr.fedorainfracloud.org/api/).

## Tutorial

1. [Place a config file for packit in the root of your upstream repository.](/docs/configuration/)

2. The command below would create a SRPM from the present content of a repo and perform `copr-cli build` with it. If you need to specify a project name/owner or chroots, see the options in help.
    ```
    $ cd my/ustream/project/
    $ packit build in-copr
    ```

## Periodic builds

Packit Service can't run jobs on a schedule, but you can run `packit build in-copr` periodically in your CI.
This GitHub Actions workflow submits a build of the default branch every day and can also be started manually:

```yaml
name: Daily Copr build

on:
  schedule:
    - cron: "42 3 * * *"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  copr-build:
    runs-on: ubuntu-latest
    container: quay.io/packit/packit
    steps:
      - name: Set up the Copr config
        env:
          COPR_CONFIG: ${{ secrets.COPR_CONFIG }}
        run: |
          mkdir -p ~/.config
          echo "$COPR_CONFIG" > ~/.config/copr
      - uses: actions/checkout@v7
        with:
          # Packit gets the version and changelog from the Git history and tags.
          fetch-depth: 0
      - name: Let Git use the repository
        # Git refuses to work in a repository owned by a different user.
        run: git config --global --add safe.directory "$GITHUB_WORKSPACE"
      - name: Submit the Copr build
        run: packit build in-copr --project my-project --preserve-project --no-wait
```

1. Save the workflow in `.github/workflows/` on the default branch and replace `my-project` with the name of your Copr project.
   In public repositories, GitHub [disables the schedule](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
   after 60 days without repository activity.

2. [Create a repository secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#creating-secrets-for-a-repository)
   named `COPR_CONFIG` with the whole config, including `[copr-cli]`, from the [Copr API page](https://copr.fedorainfracloud.org/api/).
   The token expires 180 days after it was generated, so update the secret before then.

3. The SRPM is created in the container. If that needs more packages, such as those in
   [`srpm_build_deps`](/docs/configuration#srpm_build_deps), add a step with `dnf install -y <packages>` before the build.
   The command does not install them.

A few things to know:

* Apart from `project`, the command [ignores the settings](/docs/configuration/jobs#cli-configuration) of the `copr_build` jobs in your Packit config.
  Use the matching options where they exist, such as `--owner`, `--targets` or `--enable-net`. Without `--targets`, the build runs for `fedora-rawhide-x86_64`.
  It always runs for the chroots already enabled in the Copr project, too.
* If the project does not exist, the first run creates it. Without `--preserve-project`, Copr would
  [delete it](https://docs.copr.fedorainfracloud.org/user_documentation.html#temporary-projects) after 60 days, even with daily builds.
  The option has no effect on an existing project: clear "Delete after days" in its Copr settings instead.
* In an existing project, a run enables the missing targets, hides the project from the Copr homepage and turns off module hotfixes.
  To keep it on the homepage, add `--list-on-homepage`. To keep module hotfixes on, add `--module-hotfixes`.
  Leave out the option if the project has that setting off, because it would turn it on.
  If something needs to be changed and the user from the Copr config can't edit the project settings, the run fails.
* A successful run only means that the build was submitted, so check the result in Copr.
  Even with `--wait`, the command succeeds when the build fails.
* By default, the release contains a timestamp, so each run produces a newer package even if nothing has changed.
  If your Packit config sets [`release_suffix`](/docs/configuration#release_suffix), add `--default-release-suffix` to keep this.
  With [`update_release: false`](/docs/configuration#update_release), the release stays as it is in the spec file.

## Help

    Usage: packit build in-copr [OPTIONS] [PATH_OR_URL]

      Build selected upstream project in Copr.

      PATH_OR_URL argument is a local path or a URL to the upstream git
      repository, it defaults to the current working directory.

      Copr configuration needs to be set before usage.
      https://docs.copr.fedorainfracloud.org/user_documentation.html#quick-start

    Options:
      --wait / --no-wait              Wait for the build to finish
      --owner TEXT                    Copr user, owner of the project. (defaults
                                      to username from copr config)
      --project TEXT                  Project name to build in. Will be created if
                                      does not exist. (defaults to the first found
                                      project value in the config file or 'packit-
                                      cli-{repo_name}-{branch/commit}')
      --targets TEXT                  Comma separated list of chroots to build in.
                                      (defaults to 'fedora-rawhide-x86_64')
      --description TEXT              Description of the project to build in.
      --instructions TEXT             Installation instructions for the project to
                                      build in.
      --list-on-homepage              Created copr project will be visible on
                                      copr's home-page.
      --preserve-project              Created copr project will not be removed
                                      after 60 days.
      --additional-repos TEXT         URLs to additional yum repos, which can be
                                      used during build. Comma separated. This
                                      should be baseurl from .repo file. E.g.:
                                      http://copr-be.cloud.fedoraproject.org/resul
                                      ts/rhughes/f20-gnome-3-12/fedora-$releasever
                                      -$basearch/
      --bootstrap [default|on|off|image]
                                      mock bootstrap feature setup.
      --upstream-ref TEXT             Git ref of the last upstream commit in the
                                      current branch from which packit should
                                      generate patches (this option implies the
                                      repository is source-git).
      --request-admin-if-needed       Ask for admin permissions when we need to
                                      change settings of the copr project and are
                                      not allowed to do so.
      --enable-net / --disable-net    Copr build is built with explicitly enabled
                                      network access or disabled
      --release-suffix TEXT           Specifies release suffix. Allows to override
                                      default generated:{current_time}.{sanitized_
                                      current_branch}{git_desc_suffix}
      --default-release-suffix        Allows to use default, packit-generated,
                                      release suffix when some release_suffix is
                                      specified in the configuration.
      --module-hotfixes               Created copr project will have
                                      module_hotfixes set to True
      -p, --package TEXT              Package to build, if more than one
                                      available, like in a monorepo configuration.
                                      Use it multiple times to select multiple
                                      packages.Defaults to all the packages listed
                                      inside the config.
      -h, --help                      Show this message and exit.
