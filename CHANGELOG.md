# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com),
and entries are generated from [Conventional Commits](https://www.conventionalcommits.org).

## [0.2.3] - 2026-12-20

### Bug Fixes
- Annotate marimo demo cells to satisfy ruff ANN rules
- Guard empty input and clarify proj_simplex
- Address rhiza v1.2.0 quality findings (#331-#334)
- *(test)* Raise hypothesis floor to >=6.112.0 for Python 3.12+
- Move bumpversion config into pyproject.toml
- Point MARIMO_FOLDER at book/marimo and unbreak notebook validation
- Repair the four broken links in README.md (#377)
- Exempt matplotlib from license compliance scan (#410)

### Documentation
- Add a paper on the simplex-constrained least-squares solver (#372)
- Link the compiled paper from the book nav (#373)

### Dependencies
- *(deps)* Use rhiza's downstream dependabot config (#405)

### Maintenance
- Bump rhiza to v1.0.2
- Apply rhiza sync v1.0.2
- Normalize .rhiza/template.yml (repository/ref notation, legal templates)
- Sync .rhiza with template v1.1.3
- Drop rhiza-tools tooling from make targets
- Remove rhiza benchmark and mutation workflows
- Remove .rhiza/make.d/releasing.mk
- Bump rhiza to v1.2.0
- Apply rhiza sync v1.2.0
- Pin reusable workflows to v1.2.0
- Bump rhiza to v1.2.1
- Apply rhiza sync v1.2.1
- Reduce prox_gradient cyclomatic complexity to A (#338)
- *(pyproject)* Drop License classifiers in favour of SPDX (PEP 639)
- Bump rhiza to v1.2.5
- Apply rhiza sync v1.2.5
- Chore(deps)(deps): bump the github-actions group with 6 updates
- Chore(deps-dev)(deps-dev): bump pytest from 9.0.2 to 9.0.3
- Chore(deps)(deps): bump starlette from 0.52.1 to 1.3.1
- Chore(deps)(deps): bump pillow from 12.1.0 to 12.3.0
- Chore(deps)(deps): bump idna from 3.11 to 3.15
- Chore(deps-dev)(deps-dev): bump marimo from 0.19.6 to 0.23.9
- Chore(deps)(deps): bump the python-dependencies group across 1 directory with 9 updates
- Drop pytest-cov and the lint dependency group
- Bump rhiza to v1.3.2
- Apply rhiza sync v1.3.2
- Chore(deps)(deps): bump pymdown-extensions from 10.21.3 to 11.0.1
- Chore(deps-dev)(deps-dev): bump hypothesis
- Bump rhiza to v1.3.3
- Apply rhiza sync v1.3.3
- Chore(deps)(deps): bump the github-actions group with 2 updates
- Chore(deps-dev)(deps-dev): bump hypothesis
- Bump rhiza to v1.3.4
- Apply rhiza sync v1.3.4
- Drop files retired by rhiza v1.3.4
- Drop .rhiza/.env and .rhiza/.gitignore
- Bump rhiza to v1.4.2
- Apply rhiza sync v1.4.2
- Drop the retired make layer
- Delete the newly excluded template files
- Restore the Makefile as a shim over rhiza-task
- Move the make layer's settings into [tool.rhiza-task]
- Own SECURITY.md and drop its false fuzzing claim
- Bump rhiza to v1.5.0
- Apply rhiza sync v1.5.0
- Prune exclude entries the template no longer ships
- Add the github-paper bundle (#370)
- Update rhiza to v1.5.1 (#371)
- Update rhiza to v1.5.2 (#374)
- Update rhiza to v1.6.0 (#375)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 2 updates (#376)
- Chore(deps)(deps): bump pygments from 2.19.2 to 2.20.0 (#378)
- Update rhiza to v1.7.1 (#379)
- Update rhiza to v1.8.0 (#380)
- Derive the version from the git tag with hatch-vcs (#381)
- Chore(deps-dev)(deps-dev): bump hypothesis (#382)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 3 updates (#383)
- Chore(deps)(deps): bump anyio from 4.12.1 to 4.14.2 (#384)
- Map hypothesis in the deptry module-name table (#385)
- Chore(deps-dev)(deps-dev): bump pandas in the python-dependencies group (#386)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 2 updates (#387)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 2 updates (#389)
- Chore(deps)(deps): bump the github-actions group with 8 updates (#388)
- Chore(deps)(deps): bump the github-actions group with 2 updates (#390)
- Chore(deps-dev)(deps-dev): bump hypothesis (#391)
- Chore(deps)(deps): bump the github-actions group with 8 updates (#392)
- Chore(deps-dev)(deps-dev): bump hypothesis (#393)
- Chore(deps)(deps): bump pillow from 12.3.0 to 13.0.0 (#394)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 3 updates (#396)
- Chore(deps)(deps): bump the github-actions group with 10 updates (#395)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 2 updates (#397)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 2 updates (#399)
- Chore(deps)(deps): bump the github-actions group with 9 updates (#398)
- Chore(deps)(deps): bump the github-actions group with 8 updates (#400)
- Chore(deps-dev)(deps-dev): bump hypothesis (#401)
- Update rhiza to v1.13.0 (#402)
- Chore(deps)(deps): bump the github-actions group with 5 updates (#403)
- Update rhiza to v1.14.0 (#406)
- Update rhiza to v1.14.1 (#407)
- Update rhiza to v1.14.2 (#408)
- Update rhiza to v1.14.3 (#409)
- Update rhiza to v1.15.0 (#411)
- Update rhiza to v1.15.1 (#412)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 3 updates (#413)
- Update rhiza to v1.15.2 (#414)
- Chore(deps-dev)(deps-dev): bump the python-dependencies group with 2 updates (#415)
- Update rhiza to v1.15.3 (#416)
- Drop support for Python 3.11 (#417)

### Other Changes
- Merge pull request #318 from tschm/rhiza_v1.0.2
- Merge pull request #323 from tschm/rhiza_v1.0.2_followup
- Merge pull request #325 from tschm/chore/remove-rhiza-tools-tooling
- Merge pull request #326 from tschm/chore/remove-rhiza-workflows
- Merge pull request #324 from tschm/chore/normalize-template-yml
- Merge branch 'main' into chore/normalize-template-yml
- Merge pull request #327 from tschm/chore/normalize-template-yml
- Delete .claude directory
- Merge pull request #329 from tschm/chore/remove-releasing-mk
- Update Python version support in pyproject.toml
- Merge pull request #335 from tschm/tschm-patch-1
- Merge branch 'main' into rhiza_v1.2.0
- Merge pull request #330 from tschm/rhiza_v1.2.0
- Merge pull request #336 from tschm/fix/open-issues-quality
- Merge pull request #337 from tschm/rhiza_v1.2.1
- Merge pull request #339 from tschm/fix/reduce-prox-gradient-complexity
- Add py.typed marker for PEP 561 type distribution
- Merge pull request #343 from tschm/fix/340-py-typed
- Align Python version support to a >=3.11 floor
- Merge pull request #344 from tschm/fix/342-python-311-floor
- Merge pull request #345 from tschm/chore/python-version-classifiers
- Merge pull request #347 from tschm/rhiza_v1.2.5_20260730
- Merge pull request #348 from tschm/dependabot/github_actions/github-actions-55f7c2d969
- Merge pull request #354 from tschm/dependabot/uv/pytest-9.0.3
- Merge pull request #352 from tschm/dependabot/uv/starlette-1.3.1
- Merge pull request #350 from tschm/dependabot/uv/pillow-12.3.0
- Merge branch 'main' into dependabot/uv/idna-3.15
- Merge pull request #353 from tschm/dependabot/uv/idna-3.15
- Merge pull request #351 from tschm/dependabot/uv/marimo-0.23.9
- Merge pull request #349 from tschm/dependabot/uv/python-dependencies-c11e405eb4
- Merge pull request #355 from tschm/chore/drop-pytest-cov-and-lint-group
- Merge pull request #356 from tschm/rhiza_v1.3.2_20260805
- Merge pull request #357 from tschm/dependabot/uv/pymdown-extensions-11.0.1
- Merge pull request #361 from tschm/rhiza_v1.3.3_20260811
- Merge branch 'main' into dependabot/uv/python-dependencies-9026de372a
- Merge pull request #359 from tschm/dependabot/uv/python-dependencies-9026de372a
- Merge branch 'main' into dependabot/github_actions/github-actions-a607513d76
- Merge pull request #358 from tschm/dependabot/github_actions/github-actions-a607513d76
- Merge pull request #362 from tschm/dependabot/uv/python-dependencies-09777c042b
- Merge pull request #363 from tschm/rhiza_v1.3.4_20260819
- Merge pull request #364 from tschm/chore/drop-rhiza-env
- Delete .rhiza/history
- Merge pull request #365 from tschm/rhiza_v1.4.2_20260821
- Merge pull request #366 from tschm/chore/retire-fuzzing
- Merge pull request #367 from tschm/rhiza_v1.5.0_20260822
- Delete .rhiza/make.d directory
- Merge pull request #368 from tschm/chore/prune-dead-excludes
- Clean up comments in template.yml
- Merge pull request #369 from tschm/tschm-patch-1

## [0.2.2] - 2026-06-06

### Maintenance
- Simplify rhiza template config to use github_project profile
- Update rhiza template ref to v0.18.6 and fix profile name
- Add lint dependency group to satisfy rhiza validation
- Add root-level mkdocs.yml inheriting from docs/mkdocs-base.yml

### Other Changes
- Sync rhiza
- Merge pull request #316 from tschm/rhiza
- Remove mypy settings from pyproject.toml
- Bump version 0.2.1 → 0.2.2

## [0.2.1] - 2026-01-27

### Maintenance
- Mark package as private in pyproject.toml

### Other Changes
- Bump version 0.2.0 → 0.2.1

## [0.2.0] - 2026-01-27

### Other Changes
- Sync
- Bump version 0.1.3 → 0.2.0

## [0.1.3] - 2026-01-27

### Bug Fixes
- Add mypy configuration to handle numpy imports
- Use explicit import path for conftest in test_rhiza_workflows

### Dependencies
- *(deps)* Lock file maintenance (#307)
- *(deps)* Update dependency marimo to v0.19.4 (#308)
- *(deps)* Update pre-commit hook pycqa/bandit to v1.9.3
- *(deps)* Lock file maintenance (#310)
- *(deps)* Update dependency marimo to v0.19.6 (#312)
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.27
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.36.1
- *(deps)* Update dependency astral-sh/uv to v0.9.27

### Maintenance
- Update via rhiza

### Other Changes
- Initial plan
- Merge branch 'main' into copilot/fix-package-module-name-map
- Add deptry package_module_name_map configuration to pyproject.toml
- Merge branch 'main' into copilot/fix-package-module-name-map
- Merge pull request #306 from tschm/copilot/fix-package-module-name-map
- Merge pull request #309 from tschm/renovate/pycqa-bandit-1.x
- Merge branch 'main' into rhiza/21341970021
- Update Python version badge to 3.11
- Merge branch 'main' into rhiza/21341970021
- Merge pull request #311 from tschm/rhiza/21341970021
- Merge pull request #315 from tschm/renovate/ghcr.io-astral-sh-uv-0.x
- Merge pull request #313 from tschm/renovate/python-jsonschema-check-jsonschema-0.x
- Merge pull request #314 from tschm/renovate/astral-sh-uv-0.x
- Bump version 0.1.2 → 0.1.3

## [0.1.2] - 2026-01-18

### Bug Fixes
- *(deps)* Update dependency marimo to v0.17.7 (#236)
- *(deps)* Update dependency pytest to v9
- *(deps)* Update dependency pre-commit to v4.4.0 (#240)
- *(deps)* Update dependency pytest to v9.0.1 (#243)
- *(deps)* Update dependency marimo to v0.18.0 (#252)
- *(deps)* Update dependency pre-commit to v4.5.0 (#253)
- *(deps)* Update dependency marimo to v0.18.1
- *(deps)* Update dependency marimo to v0.18.2
- *(deps)* Update dependency marimo to v0.18.3
- *(deps)* Update dependency pytest to v9.0.2
- *(deps)* Update dependency matplotlib to v3.10.8
- *(deps)* Update dependency marimo to v0.18.4
- *(deps)* Update dependency pre-commit to v4.5.1 (#283)
- Fix mypy type errors in proximal.py

### Dependencies
- *(deps)* Lock file maintenance
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.14.4
- *(deps)* Lock file maintenance (#238)
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.9 (#242)
- *(deps)* Lock file maintenance
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.35.0
- *(deps)* Lock file maintenance (#251)
- *(deps)* Lock file maintenance (#256)
- *(deps)* Update softprops/action-gh-release action to v2.5.0
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.14
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.15 (#265)
- *(deps)* Lock file maintenance
- *(deps)* Lock file maintenance (#268)
- *(deps)* Lock file maintenance (#275)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.36.0 (#278)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.14.10 (#282)
- *(deps)* Lock file maintenance
- *(deps)* Lock file maintenance (#287)
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.20 (#289)
- *(deps)* Update dependency astral-sh/uv to v0.9.20 (#290)
- *(deps)* Lock file maintenance
- *(deps)* Update dependency astral-sh/uv to v0.9.22 (#293)
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.22 (#294)
- *(deps)* Lock file maintenance (#295)
- *(deps)* Lock file maintenance (#296)
- *(deps)* Update dependency marimo to v0.19.2 (#298)

### Maintenance
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Sync template files
- Remove deprecated files
- Import rhiza templates
- Update via rhiza
- Update via rhiza
- Update via rhiza

### Other Changes
- Merge pull request #235 from tschm/renovate/astral-sh-ruff-pre-commit-0.x
- Merge branch 'main' into renovate/lock-file-maintenance
- Merge pull request #237 from tschm/renovate/lock-file-maintenance
- Merge pull request #239 from tschm/template-updates
- Merge pull request #241 from tschm/renovate/pytest-9.x
- Merge pull request #245 from tschm/renovate/lock-file-maintenance
- Merge pull request #244 from tschm/renovate/python-jsonschema-check-jsonschema-0.x
- Merge pull request #246 from tschm/template-updates
- Delete tests/test_docs.py
- Merge pull request #247 from tschm/template-updates
- Merge pull request #248 from tschm/template-updates
- Include example output in README (#249)
- Merge pull request #250 from tschm/template-updates
- Remove tests/test_taskfile.py Taskfile.yml taskfiles
- Merge pull request #255 from tschm/template-updates
- Merge branch 'main' into remove-file-6
- Merge pull request #254 from tschm/remove-file-6
- Exclude docker and devcontainer workflows from template
- Merge pull request #258 from tschm/tschm-patch-1
- Delete .github/workflows/devcontainer.yml
- Merge pull request #261 from tschm/template-updates
- Merge pull request #263 from tschm/renovate/marimo-0.x
- Merge pull request #264 from tschm/renovate/softprops-action-gh-release-2.x
- Merge pull request #262 from tschm/renovate/ghcr.io-astral-sh-uv-0.x
- Merge pull request #266 from tschm/renovate/marimo-0.x
- Merge pull request #267 from tschm/renovate/lock-file-maintenance
- Remove tests
- Moving tests
- Merge branch 'main' into template-updates
- Merge pull request #269 from tschm/template-updates
- Merge pull request #270 from tschm/template-updates
- Merge pull request #271 from tschm/renovate/marimo-0.x
- Merge pull request #272 from tschm/renovate/pytest-9.x
- Delete tests/test_config_templates directory
- Update template repository in template.yml
- Merge pull request #273 from tschm/template-updates
- Add script requirements and dependencies metadata
- Merge pull request #274 from tschm/template-updates
- Update LICENSE
- Merge pull request #277 from tschm/renovate/matplotlib-3.x
- Merge pull request #276 from tschm/renovate/marimo-0.x
- Update sync.yml
- Fix formatting of include and exclude sections
- Merge pull request #280 from tschm/template-updates
- Delete .github/scripts/build-extras.sh
- Delete .github/workflows/_devcontainer.yml
- Delete .github/workflows/devcontainer.yml
- Delete .github/workflows/structure.yml
- Rhiza
- Merge pull request #281 from tschm/cleanup/delete-files
- Merge pull request #284 from tschm/renovate/lock-file-maintenance
- Rename workflow and update branch handling
- New sync
- Remove files
- Add read permission for actions in security workflow
- Create SECURITY.md
- Update security.yml
- Delete .github/README.md
- Update sync.yml
- Rhiza
- Rhiza
- Move configuration files to rhiza directory
- Rhiza
- Renovate back
- Merge pull request #288 from tschm/rhiza/20561461297
- Sync
- Dependencies
- Dependencies
- Update README.md
- Merge pull request #292 from tschm/rhiza/20701229753
- Merge pull request #291 from tschm/renovate/lock-file-maintenance
- Rhiza
- Merge branch 'main' into rhiza/20904150317
- Merge pull request #297 from tschm/rhiza/20904150317
- Rhiza
- Rhiza
- Rhiza
- Uv.lock
- Rhiza
- Add CLAUDE.md for Claude Code guidance
- Improve repository to 10.0/10.0 quality across all categories
- Sync
- Delete .rhiza.env
- Merge pull request #302 from tschm/tschm-patch-1
- Merge branch 'main' into claude
- Merge pull request #303 from tschm/claude
- Merge branch 'main' into claude
- Sync
- Fmt
- Merge pull request #304 from tschm/claude
- Bump version: 0.0.0 → 0.1.1
- Bump version 0.1.1 → 0.1.2

## [0.0.41] - 2025-11-03

### Bug Fixes
- *(deps)* Update dependency matplotlib to v3.10.5 (#159)
- *(deps)* Update dependency pre-commit to v4.3.0 (#160)
- *(deps)* Update dependency marimo to v0.14.17 (#162)
- *(deps)* Update dependency pandas to v2.3.2 (#170)
- *(deps)* Update dependency marimo to v0.15.0 (#171)
- *(deps)* Update dependency marimo to v0.15.2 (#175)
- *(deps)* Update dependency matplotlib to v3.10.6 (#176)
- *(deps)* Update dependency pytest to v8.4.2 (#179)
- *(deps)* Update dependency pytest-cov to v6.3.0 (#180)
- *(deps)* Update dependency pytest-cov to v7 (#184)
- *(deps)* Update dependency marimo to v0.15.3 (#186)
- *(deps)* Update dependency marimo to v0.15.5 (#190)
- *(deps)* Update dependency marimo to v0.16.0 (#193)
- *(deps)* Update dependency marimo to v0.16.1 (#197)
- *(deps)* Update dependency marimo to v0.16.2 (#200)
- *(deps)* Update dependency marimo to v0.16.3 (#204)
- *(deps)* Update dependency pandas to v2.3.3 (#205)
- *(deps)* Update dependency marimo to v0.16.5 (#210)
- *(deps)* Update dependency matplotlib to v3.10.7 (#216)
- *(deps)* Update dependency marimo to v0.17.0 (#219)
- *(deps)* Update dependency marimo to v0.17.2 (#224)
- *(deps)* Update dependency marimo to v0.17.6

### Dependencies
- *(deps)* Update actions/checkout action to v5 (#163)
- *(deps)* Lock file maintenance (#164)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.33.3 (#166)
- *(deps)* Lock file maintenance (#167)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.12.10 (#169)
- *(deps)* Update actions/upload-pages-artifact action to v4 (#172)
- *(deps)* Lock file maintenance (#173)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.12.12 (#177)
- *(deps)* Update softprops/action-gh-release action to v2.3.3 (#178)
- *(deps)* Lock file maintenance (#181)
- *(deps)* Lock file maintenance (#185)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.13.0 (#183)
- *(deps)* Lock file maintenance (#187)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.13.1 (#191)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.34.0 (#192)
- *(deps)* Lock file maintenance (#194)
- *(deps)* Lock file maintenance (#195)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.13.2 (#199)
- *(deps)* Lock file maintenance (#201)
- *(deps)* Lock file maintenance (#206)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.13.3 (#208)
- *(deps)* Update softprops/action-gh-release action to v2.4.0 (#209)
- *(deps)* Lock file maintenance (#211)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.34.1 (#213)
- *(deps)* Update pre-commit hook rhysd/actionlint to v1.7.8 (#214)
- *(deps)* Update softprops/action-gh-release action to v2.4.1 (#215)
- *(deps)* Lock file maintenance (#217)
- *(deps)* Update dependency python to 3.14 (#220)
- *(deps)* Update ghcr.io/astral-sh/uv docker tag to v0.9.5 (#222)
- *(deps)* Lock file maintenance (#226)
- *(deps)* Lock file maintenance (#227)
- *(deps)* Lock file maintenance (#228)

### Maintenance
- Sync config files from .config-templates (#161)
- Sync config files from .config-templates (#165)
- Sync config files from .config-templates (#168)
- Sync config files from .config-templates (#174)
- Sync config files from .config-templates (#182)
- Sync config files from .config-templates (#188)
- Sync config files from .config-templates (#196)
- Sync template files (#198)
- Sync template files (#202)
- Sync template files (#203)
- Sync template files (#207)
- Sync template files (#212)
- Sync template files (#218)
- Sync template files (#221)
- Sync template files (#229)
- Sync template files
- Sync template files
- Sync template files
- Sync template files

### Other Changes
- Update sync.yml
- Update README.md
- Delete .github/taskfiles directory (#189)
- Delete .devcontainer directory
- Update sync.yml
- Update sync.yml
- Create template.yml for GitHub repository setup
- Refactor sync.yml workflow configuration
- Downgrade ruff-pre-commit version to v0.14.2
- Update sync_template action to use main branch
- Merge pull request #230 from tschm/template-updates
- Upgrade sync_template to v0.4.1 and enable automerge
- Downgrade ruff-pre-commit version to v0.14.2
- Merge pull request #231 from tschm/template-updates
- Merge pull request #232 from tschm/template-updates
- Downgrade ruff-pre-commit version to v0.14.2
- Merge pull request #234 from tschm/template-updates
- Merge pull request #233 from tschm/renovate/marimo-0.x

## [0.0.40] - 2025-08-11

### Dependencies
- *(deps)* Lock file maintenance (#139)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.12.7 (#140)
- *(deps)* Update tschm/.config-templates action to v0.1.8 (#141)
- *(deps)* Update pre-commit hook crate-ci/typos to v1.35.1 (#142)
- *(deps)* Update tschm/.config-templates action to v0.1.19 (#143)
- *(deps)* Lock file maintenance (#144)
- *(deps)* Lock file maintenance (#149)
- *(deps)* Update tschm/.config-templates action to v0.2.0 (#147)
- *(deps)* Update actions/download-artifact action to v5 (#148)
- *(deps)* Lock file maintenance (#152)

### Maintenance
- Sync config files from .config-templates (#145)
- Sync config files from .config-templates (#146)
- Sync config files from .config-templates (#150)
- Sync config files from .config-templates (#151)
- Sync config files from .config-templates (#153)
- Sync config files from .config-templates (#154)
- Sync config files from .config-templates (#158)

### Other Changes
- Delete .devcontainer/startup.sh
- Moving tests
- Update dependencies
- Delete tests/test_env.py
- Update demo.py
- Delete .env
- Update sync.yml
- Remove taskfiles not in .github
- Checkout before hashfile
- Task install
- Sync

## [0.0.39] - 2025-07-26

### Dependencies
- *(deps)* Lock file maintenance (#128)
- *(deps)* Update tschm/.config-templates action to v0.1.6 (#130)
- *(deps)* Update tschm/.config-templates action to v0.1.6 (#132)
- *(deps)* Update tschm/.config-templates action to v0.1.7 (#135)
- *(deps)* Update pre-commit hook astral-sh/ruff-pre-commit to v0.12.5 (#134)
- *(deps)* Lock file maintenance (#137)

### Maintenance
- Sync config files from .config-templates (#129)
- Sync config files from .config-templates (#131)
- Sync config files from .config-templates (#133)
- Sync config files from .config-templates (#138)

### Other Changes
- Bring python-dotenv
- Sync script
- Env

## [0.0.38] - 2025-07-16

### Other Changes
- Token for build

## [0.0.37] - 2025-07-16

### Bug Fixes
- Fix the book part
- *(deps)* Update dependency matplotlib to v3.10.3 (#125)

### Dependencies
- *(deps)* Update jebel-quant/marimushka action to v0.1.3 (#113)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.12.2 (#114)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.33.2 (#115)
- *(deps)* Lock file maintenance (#116)
- *(deps)* Update tschm/cradle action to v0.1.80 (#117)
- *(deps)* Lock file maintenance (#118)
- *(deps)* Update tschm/cradle action to v0.2.1 (#120)
- *(deps)* Update jebel-quant/marimushka action to v0.1.4 (#119)
- *(deps)* Update tschm/cradle action to v0.3.01 (#121)
- *(deps)* Lock file maintenance (#123)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.12.3 (#124)

### Other Changes
- Update README.md
- Update README.md
- Leastsquares (#122)
- Update README.md
- Towards working demo
- Remove pandas and numpy from dev dependencies (#127)

## [0.0.36] - 2025-07-02

### Other Changes
- Book without jupyter

## [0.0.35] - 2025-07-02

### Bug Fixes
- *(deps)* Update dependency pytest-cov to v6.2.1 (#100)
- *(deps)* Update dependency pytest to v8.4.1 (#101)

### Dependencies
- *(deps)* Lock file maintenance (#93)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.13 (#94)
- *(deps)* Update tschm/cradle action to v0.1.72 (#96)
- *(deps)* Lock file maintenance (#97)
- *(deps)* Update tschm/marimushka action to v0.0.22 (#98)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.12.0 (#99)
- *(deps)* Update tschm/marimushka action to v0.1.1 (#102)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.33.1 (#104)
- *(deps)* Lock file maintenance (#103)
- *(deps)* Update jebel-quant/marimushka action to v0.1.2 (#105)
- *(deps)* Update pre-commit hook crate-ci/typos to v1.34.0 (#107)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.12.1 (#106)
- *(deps)* Update tschm/cradle action to v0.1.73 (#108)
- *(deps)* Update tschm/cradle action to v0.1.75 (#110)
- *(deps)* Update tschm/cradle action to v0.1.75 (#112)

### Other Changes
- Update book.yml
- Fmt
- Update Makefile (#95)
- Fmt
- Read access for book
- Remove marimo.md
- Remove marimo.md
- Marimo with marimushka
- Update book.yml
- Delete book/marimo/__init__.py
- Update demo.py
- Fmt
- Update ci.yml
- Update book.yml
- 109 remove book (#111)

## [0.0.34] - 2025-06-03

### Bug Fixes
- *(deps)* Update dependency pytest to v8.4.0 (#89)

### Dependencies
- *(deps)* Update tschm/cradle action to v0.1.64
- *(deps)* Lock file maintenance (#78)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.10 (#79)
- *(deps)* Update pre-commit hook igorshubovych/markdownlint-cli to v0.45.0 (#80)
- *(deps)* Update tschm/cradle action to v0.1.68 (#81)
- *(deps)* Lock file maintenance (#82)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.11 (#83)
- *(deps)* Update pre-commit hook asottile/pyupgrade to v3.20.0 (#84)
- *(deps)* Update tschm/cradle action to v0.1.69 (#85)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.12 (#87)
- *(deps)* Update pre-commit hook crate-ci/typos to v1.33.1 (#88)
- *(deps)* Update tschm/cradle action to v0.1.71 (#91)
- *(deps)* Lock file maintenance (#92)

### Other Changes
- Merge pull request #77 from tschm/renovate/tschm-cradle-0.x
- Update book.yml
- Update book.yml (#90)
- Update book.yml
- Update book.yml
- Update book.yml

## [0.0.33] - 2025-05-13

### Dependencies
- *(deps)* Lock file maintenance (#66)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.6 (#67)
- *(deps)* Lock file maintenance (#68)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.7 (#69)
- *(deps)* Update tschm/cradle action to v0.1.63
- *(deps)* Update pre-commit hook crate-ci/typos to v1.31.2
- *(deps)* Lock file maintenance (#72)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.8 (#73)
- *(deps)* Update pre-commit hook crate-ci/typos to v1.32.0
- *(deps)* Lock file maintenance (#75)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.9 (#76)

### Other Changes
- Update README.md
- Update README.md
- Merge pull request #71 from tschm/renovate/tschm-cradle-0.x
- Merge pull request #70 from tschm/renovate/crate-ci-typos-1.x
- Merge pull request #74 from tschm/renovate/crate-ci-typos-1.x

## [0.0.32] - 2025-04-15

### Bug Fixes
- *(deps)* Pin dependencies (#48)
- *(deps)* Update dependency pytest to v8.3.5
- *(deps)* Update dependency pytest-cov to v6.1.0 (#57)
- *(deps)* Update dependency pytest-cov to v6.1.1 (#60)

### Dependencies
- *(deps)* Lock file maintenance
- *(deps)* Lock file maintenance (#52)
- *(deps)* Update tschm/cradle action to v0.1.59 (#55)
- *(deps)* Update pre-commit hook crate-ci/typos to v1.31.1
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.3 (#58)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.4 (#59)
- *(deps)* Lock file maintenance (#61)
- *(deps)* Update pre-commit hook charliermarsh/ruff-pre-commit to v0.11.5 (#62)
- *(deps)* Update tschm/cradle action to v0.1.60 (#64)
- *(deps)* Update pre-commit hook python-jsonschema/check-jsonschema to v0.33.0 (#65)

### Maintenance
- *(config)* Migrate config .github/renovate.json

### Other Changes
- Update cvxgrp/.github action to v2.2.7 (#32)
- Lock file maintenance (#33)
- Update cvxgrp/.github action to v2.2.8 (#34)
- Lock file maintenance (#35)
- Update environment/uv
- Update tschm/cradle action to v0.1.56 (#36)
- Update tschm/cradle action to v0.1.57
- Merge pull request #37 from tschm/renovate/tschm-cradle-0.x
- Update release.yml
- Merge pull request #38 from tschm/tschm-patch-1
- Update pre-commit.yml
- Merge pull request #39 from tschm/tschm-patch-2
- Update ci.yml
- Merge pull request #40 from tschm/tschm-patch-3
- Update tschm/cradle action to v0.1.57
- Merge pull request #41 from tschm/renovate/tschm-cradle-0.x
- Update book.yml
- Merge pull request #42 from tschm/tschm-patch-2
- Update book.yml
- Update book.yml
- Fmt
- Merge pull request #43 from tschm/tschm-patch-4
- Update tschm/cradle action to v0.1.57
- Merge pull request #44 from tschm/renovate/tschm-cradle-0.x
- Lock file maintenance (#45)
- Update pre-commit hooks
- Merge pull request #46 from tschm/renovate/pre-commit
- Update renovate.json
- Pep621
- Merge pull request #47 from tschm/renovate/lock-file-maintenance
- Update pyproject.toml
- Deps
- Update renovate.json
- Update only dev dependencies
- Merge pull request #49 from tschm/renovate/pytest-8.x
- Update renovate.json
- Merge pull request #50 from tschm/tschm-patch-1
- Update book.yml
- Merge pull request #53 from tschm/tschm-patch-2
- Update book.yml
- Merge pull request #54 from tschm/tschm-patch-3
- Update book.yml
- Merge pull request #56 from tschm/renovate/crate-ci-typos-1.x
- Update renovate.json
- Merge pull request #63 from tschm/renovate/migrate-config

## [0.0.31] - 2025-03-09

### Maintenance
- Test with updated workflow
- Test with updated workflow
- Test with updated workflow
- Test with updated workflow
- Ci

### Other Changes
- Merge pull request #12 from tschm/test
- Release
- Book
- Book
- Book
- Book
- Book
- Book
- Merge pull request #14 from tschm/workflows
- Update release.yml
- Update cvxgrp/.github action to v2.1.1 (#13)
- Update cvxgrp/.github action to v2.1.2 (#15)
- Update environment/uv
- Update pre-commit.yml
- Merge pull request #16 from tschm/tschm-patch-1
- Update ci.yml
- Merge pull request #18 from tschm/tschm-patch-2
- Update book.yml
- Merge pull request #19 from tschm/tschm-patch-3
- Update cvxgrp/.github action to v2.2.1
- Merge pull request #17 from tschm/renovate/cvxgrp-.github-2.x
- Update cvxgrp/.github action to v2.2.2
- Merge pull request #20 from tschm/renovate/cvxgrp-.github-2.x
- Update cvxgrp/.github action to v2.2.3 (#21)
- Lock file maintenance (#22)
- Update cvxgrp/.github action to v2.2.4 (#23)
- Lock file maintenance (#24)
- Update cvxgrp/.github action to v2.2.5 (#25)
- Lock file maintenance (#26)
- Update pre-commit hooks (#27)
- Lock file maintenance (#28)
- Update cvxgrp/.github action to v2.2.6 (#29)
- Lock file maintenance
- Merge pull request #31 from tschm/renovate/lock-file-maintenance
- Update pre-commit hooks
- Merge pull request #30 from tschm/renovate/pre-commit

## [0.0.30] - 2025-02-02

### Other Changes
- Fancy Makefile

## [0.0.29] - 2025-02-01

### Other Changes
- Update cvxgrp/.github action to v2.0.13 (#10)

## [0.0.28] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.27] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.26] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.25] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.24] - 2025-01-31

### Other Changes
- Fmt

## [0.0.23] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.22] - 2025-01-31

### Other Changes
- Update marimo.md

## [0.0.21] - 2025-01-31

### Other Changes
- Update __init__.py

## [0.0.20] - 2025-01-31

### Other Changes
- Delete .copier-answers.yml

## [0.0.19] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.18] - 2025-01-31

### Other Changes
- Migrate config .github/renovate.json
- Merge pull request #9 from tschm/renovate/migrate-config

## [0.0.17] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.16] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.15] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.14] - 2025-01-31

### Other Changes
- Schedule for pre-commit

## [0.0.13] - 2025-01-31

### Other Changes
- Update mcr.microsoft.com/devcontainers/python Docker tag to v3.13 (#7)

## [0.0.12] - 2025-01-31

### Other Changes
- Update pre-commit hooks (#5)

## [0.0.11] - 2025-01-31

### Other Changes
- Original paper

## [0.0.10] - 2025-01-31

### Other Changes
- Update cvxgrp/.github action to v2.0.12 (#4)

## [0.0.9] - 2025-01-31

### Other Changes
- Update renovate.json

## [0.0.8] - 2025-01-28

### Other Changes
- Original paper

## [0.0.7] - 2025-01-28

### Other Changes
- Index link

## [0.0.6] - 2025-01-28

### Other Changes
- Update demo.py

## [0.0.5] - 2025-01-28

### Other Changes
- Delete .github/dependabot.yml

## [0.0.4] - 2025-01-28

### Other Changes
- Update README.md
- Update ci.yml

## [0.0.3] - 2025-01-28

### Maintenance
- Tests for proximal
- Tests for proximal

## [0.0.2] - 2025-01-28

### Other Changes
- Don't publish yet

## [0.0.1] - 2025-01-28

### Other Changes
- Initial commit by the Cradle
- Update release.yml
- Coveralls for private
- Merge pull request #1 from tschm/tschm-patch-1
- Bump cvxgrp/.github from 2.0.6 to 2.0.8
- Merge pull request #2 from tschm/dependabot/github_actions/cvxgrp/dot-github-2.0.8
- Bump cvxgrp/.github from 2.0.8 to 2.0.9
- Merge pull request #3 from tschm/dependabot/github_actions/cvxgrp/dot-github-2.0.9
- Dispatch

<!-- generated by git-cliff -->
