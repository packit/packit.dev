---
title: Week 49 in Packit
date: 2026-12-08
authors: lbarczio
tags:
  - 2026-December
  - 2026
  - December
---

## Week 49 (December 1st – December 7th)

- `copr_build` jobs will now configure `runtime_dependencies` in the Copr project. By default it will use the values of `additional_repos`. You may explicitly set it to an empty list or another value to opt-out. ([packit-service#3222](https://github.com/packit/packit-service/pull/3222))
