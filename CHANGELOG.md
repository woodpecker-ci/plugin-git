# Changelog

## [2.12.2](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.12.2) - 2027-01-02

### ❤️ Thanks to all contributors! ❤️

@kayaal34

### 📚 Documentation

- docs: document umask and safe-directory settings [[#415](https://github.com/woodpecker-ci/plugin-git/pull/415)]

### 📦️ Dependency

- chore(deps): update pre-commit hook hadolint/hadolint to v2.20.0 [[#430](https://github.com/woodpecker-ci/plugin-git/pull/430)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.17.1 [[#429](https://github.com/woodpecker-ci/plugin-git/pull/429)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.16.3 [[#428](https://github.com/woodpecker-ci/plugin-git/pull/428)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.16.2 [[#427](https://github.com/woodpecker-ci/plugin-git/pull/427)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.16.0 [[#426](https://github.com/woodpecker-ci/plugin-git/pull/426)]
- chore(deps): update pre-commit hook hadolint/hadolint to v2.17.0 [[#425](https://github.com/woodpecker-ci/plugin-git/pull/425)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.15.2 [[#424](https://github.com/woodpecker-ci/plugin-git/pull/424)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.15.0 [[#423](https://github.com/woodpecker-ci/plugin-git/pull/423)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4.2.0 [[#422](https://github.com/woodpecker-ci/plugin-git/pull/422)]
- chore(deps): update pre-commit non-major [[#421](https://github.com/woodpecker-ci/plugin-git/pull/421)]
- chore(deps): update docker.io/freebsd/freebsd-runtime docker tag to v15.2 [[#420](https://github.com/woodpecker-ci/plugin-git/pull/420)]
- chore(deps): update go toolchain directive to v1.27.5 [[#419](https://github.com/woodpecker-ci/plugin-git/pull/419)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4.1.5 [[#417](https://github.com/woodpecker-ci/plugin-git/pull/417)]
- chore(deps): update alpine docker tag to v3.25 [[#418](https://github.com/woodpecker-ci/plugin-git/pull/418)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.50.1 [[#414](https://github.com/woodpecker-ci/plugin-git/pull/414)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4.1.4 [[#413](https://github.com/woodpecker-ci/plugin-git/pull/413)]
- chore(deps): update go toolchain directive to v1.27.4 [[#410](https://github.com/woodpecker-ci/plugin-git/pull/410)]

## [2.12.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.12.1) - 2026-11-07

### ❤️ Thanks to all contributors! ❤️

@6543

### 🔒 Security

- Quote SSH key paths in core.sshCommand [[#408](https://github.com/woodpecker-ci/plugin-git/pull/408)]

## [2.12.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.12.0) - 2026-11-04

### ❤️ Thanks to all contributors! ❤️

@JohnKiller

### ✨ Features

- Add sparse checkout option [[#396](https://github.com/woodpecker-ci/plugin-git/pull/396)]

### 📈 Enhancement

- Refactor: split Plugin.Exec into smaller functions [[#405](https://github.com/woodpecker-ci/plugin-git/pull/405)]

### 📦️ Dependency

- chore(deps): update woodpeckerci/plugin-release docker tag to v1 [[#407](https://github.com/woodpecker-ci/plugin-git/pull/407)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4.1.3 [[#406](https://github.com/woodpecker-ci/plugin-git/pull/406)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.50.0 [[#404](https://github.com/woodpecker-ci/plugin-git/pull/404)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.3.3 [[#403](https://github.com/woodpecker-ci/plugin-git/pull/403)]
- chore(deps): update go toolchain directive to v1.27.3 [[#401](https://github.com/woodpecker-ci/plugin-git/pull/401)]

## [2.11.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.11.0) - 2026-10-17

### ❤️ Thanks to all contributors! ❤️

@6543

### 📈 Enhancement

- Print git commands as Woodpecker output group headings for >=3.19.0 [[#398](https://github.com/woodpecker-ci/plugin-git/pull/398)]

### 📦️ Dependency

- chore(deps): update pre-commit hook golangci/golangci-lint to v2.15.0 [[#400](https://github.com/woodpecker-ci/plugin-git/pull/400)]
- chore(deps): update go toolchain directive to v1.27.2 [[#399](https://github.com/woodpecker-ci/plugin-git/pull/399)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.14.0 [[#393](https://github.com/woodpecker-ci/plugin-git/pull/393)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.14.0 [[#392](https://github.com/woodpecker-ci/plugin-git/pull/392)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.3.2 [[#391](https://github.com/woodpecker-ci/plugin-git/pull/391)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.1.2 [[#390](https://github.com/woodpecker-ci/plugin-git/pull/390)]

## [2.10.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.10.1) - 2026-09-08

### ❤️ Thanks to all contributors! ❤️

@mashizora, @qwerty287

### 🐛 Bug Fixes

- Fix netrc not being picked up on Windows local agents [[#383](https://github.com/woodpecker-ci/plugin-git/pull/383)]
- Fix git flag names [[#378](https://github.com/woodpecker-ci/plugin-git/pull/378)]

### 📦️ Dependency

- chore(deps): update go toolchain directive to v1.27.1 [[#382](https://github.com/woodpecker-ci/plugin-git/pull/382)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.13.2 [[#381](https://github.com/woodpecker-ci/plugin-git/pull/381)]
- chore(deps): update golang docker tag to v1.27 [[#379](https://github.com/woodpecker-ci/plugin-git/pull/379)]
- chore(deps): update go toolchain directive to v1.27.0 [[#376](https://github.com/woodpecker-ci/plugin-git/pull/376)]

## [2.10.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.10.0) - 2026-08-17

### ❤️ Thanks to all contributors! ❤️

@qwerty287

### 🔒 Security

- Separate command argument with `--` [[#371](https://github.com/woodpecker-ci/plugin-git/pull/371)]

### 📦️ Dependency

- fix(deps): update module github.com/urfave/cli/v3 to v3.11.0 [[#374](https://github.com/woodpecker-ci/plugin-git/pull/374)]
- chore(deps): update go toolchain directive to v1.26.6 [[#372](https://github.com/woodpecker-ci/plugin-git/pull/372)]

## [2.9.3](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.9.3) - 2026-08-05

### ❤️ Thanks to all contributors! ❤️

@kastl-ars, @qwerty287

### 🐛 Bug Fixes

- Remove cat command [[#368](https://github.com/woodpecker-ci/plugin-git/pull/368)]
- allow running as unprivileged user [[#370](https://github.com/woodpecker-ci/plugin-git/pull/370)]

### 📦️ Dependency

- chore(deps): update pre-commit hook hadolint/hadolint to v2.15.1 [[#366](https://github.com/woodpecker-ci/plugin-git/pull/366)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4.1.2 [[#363](https://github.com/woodpecker-ci/plugin-git/pull/363)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.49.1 [[#362](https://github.com/woodpecker-ci/plugin-git/pull/362)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.1.1 [[#361](https://github.com/woodpecker-ci/plugin-git/pull/361)]
- chore(deps): update go toolchain directive to v1.26.5 [[#360](https://github.com/woodpecker-ci/plugin-git/pull/360)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.10.1 [[#358](https://github.com/woodpecker-ci/plugin-git/pull/358)]
- chore(deps): update pre-commit non-major to v0.49.0 [[#357](https://github.com/woodpecker-ci/plugin-git/pull/357)]
- fix(deps): update golang deps non-major to v3.10.0 [[#356](https://github.com/woodpecker-ci/plugin-git/pull/356)]
- chore(deps): update alpine docker tag to v3.24 [[#354](https://github.com/woodpecker-ci/plugin-git/pull/354)]
- chore(deps): update docker.io/freebsd/freebsd-runtime docker tag to v15.1 [[#355](https://github.com/woodpecker-ci/plugin-git/pull/355)]
- fix(deps): update golang deps non-major to v3.9.1 [[#353](https://github.com/woodpecker-ci/plugin-git/pull/353)]
- chore(deps): update golang deps non-major to v1.26.4 [[#351](https://github.com/woodpecker-ci/plugin-git/pull/351)]

## [2.9.2](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.9.2) - 2026-05-28

### ❤️ Thanks to all contributors! ❤️

@6543

### Misc

- Build release binaries for FreeBSD and OpenBSD [[#349](https://github.com/woodpecker-ci/plugin-git/pull/349)]

## [2.9.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.9.1) - 2026-05-15

### ❤️ Thanks to all contributors! ❤️

@h3kker

### 🐛 Bug Fixes

- hex permissions should be octal [[#348](https://github.com/woodpecker-ci/plugin-git/pull/348)]

### 📦️ Dependency

- fix(deps): update module github.com/urfave/cli/v3 to v3.9.0 [[#347](https://github.com/woodpecker-ci/plugin-git/pull/347)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.12.2 [[#345](https://github.com/woodpecker-ci/plugin-git/pull/345)]
- chore(deps): update go toolchain directive to v1.26.3 [[#344](https://github.com/woodpecker-ci/plugin-git/pull/344)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.1.0 [[#341](https://github.com/woodpecker-ci/plugin-git/pull/341)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.3.1 [[#338](https://github.com/woodpecker-ci/plugin-git/pull/338)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.12.1 [[#339](https://github.com/woodpecker-ci/plugin-git/pull/339)]

## [2.9.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.9.0) - 2026-04-18

### ❤️ Thanks to all contributors! ❤️

@TLINDEN, @jrvidal, @qwerty287, @shuhaowu

### ✨ Features

- Made umask configurable [[#323](https://github.com/woodpecker-ci/plugin-git/pull/323)]

### 📈 Enhancement

- Make ssh config global so it is not persisted [[#308](https://github.com/woodpecker-ci/plugin-git/pull/308)]

### 📦️ Dependency

- chore(deps): update dependency go to v1.26.2 [[#335](https://github.com/woodpecker-ci/plugin-git/pull/335)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4.1.0 [[#333](https://github.com/woodpecker-ci/plugin-git/pull/333)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.11.4 [[#331](https://github.com/woodpecker-ci/plugin-git/pull/331)]
- chore(deps): update docker.io/freebsd/freebsd-runtime docker tag to v15 [[#330](https://github.com/woodpecker-ci/plugin-git/pull/330)]
- chore(deps): update docker.io/freebsd/freebsd-runtime docker tag to v14.4 [[#329](https://github.com/woodpecker-ci/plugin-git/pull/329)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.11.3 [[#326](https://github.com/woodpecker-ci/plugin-git/pull/326)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.11.2 [[#321](https://github.com/woodpecker-ci/plugin-git/pull/321)]
- chore(deps): update dependency go to v1.26.1 [[#319](https://github.com/woodpecker-ci/plugin-git/pull/319)]
- chore(deps): update pre-commit non-major [[#320](https://github.com/woodpecker-ci/plugin-git/pull/320)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.7.0 [[#317](https://github.com/woodpecker-ci/plugin-git/pull/317)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v4 [[#316](https://github.com/woodpecker-ci/plugin-git/pull/316)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.10.1 [[#315](https://github.com/woodpecker-ci/plugin-git/pull/315)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.9.0 [[#314](https://github.com/woodpecker-ci/plugin-git/pull/314)]
- chore(deps): update golang docker tag to v1.26 [[#313](https://github.com/woodpecker-ci/plugin-git/pull/313)]
- chore(deps): update dependency go to v1.26.0 [[#312](https://github.com/woodpecker-ci/plugin-git/pull/312)]
- chore(deps): update dependency go to v1.25.7 [[#311](https://github.com/woodpecker-ci/plugin-git/pull/311)]

### Misc

- fix(deps): update module github.com/urfave/cli/v3 to v3.8.0 [[#332](https://github.com/woodpecker-ci/plugin-git/pull/332)]
- Add freebsd dockerfile to be used with podman [[#296](https://github.com/woodpecker-ci/plugin-git/pull/296)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.3.0 [[#327](https://github.com/woodpecker-ci/plugin-git/pull/327)]
- Only build amd64 when dryrunning [[#325](https://github.com/woodpecker-ci/plugin-git/pull/325)]
- Update node for mdlint [[#324](https://github.com/woodpecker-ci/plugin-git/pull/324)]

## [2.8.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.8.1) - 2026-01-24

### ❤️ Thanks to all contributors! ❤️

@qwerty287

### 🐛 Bug Fixes

- Fix host key verification [[#306](https://github.com/woodpecker-ci/plugin-git/pull/306)]

### 📦️ Dependency

- fix(deps): update module github.com/urfave/cli/v3 to v3.6.2 [[#304](https://github.com/woodpecker-ci/plugin-git/pull/304)]
- chore(deps): update dependency go to v1.25.6 [[#303](https://github.com/woodpecker-ci/plugin-git/pull/303)]
- chore(deps): update pre-commit hook mrtazz/checkmake to v0.3.2 [[#301](https://github.com/woodpecker-ci/plugin-git/pull/301)]

## [2.8.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.8.0) - 2026-01-10

### ❤️ Thanks to all contributors! ❤️

@CosmicHorrorDev, @Javex, @MartinSchmidt, @qwerty287

### 📈 Enhancement

- Directly set private key [[#293](https://github.com/woodpecker-ci/plugin-git/pull/293)]
- Feature - enable fetch-target-branch on PRs [[#291](https://github.com/woodpecker-ci/plugin-git/pull/291)]

### 🐛 Bug Fixes

- Fix mdlint [[#285](https://github.com/woodpecker-ci/plugin-git/pull/285)]

### 📚 Documentation

- docs: fix `recursive` settings docs [[#294](https://github.com/woodpecker-ci/plugin-git/pull/294)]
- Fix plugin URL [[#284](https://github.com/woodpecker-ci/plugin-git/pull/284)]

### 📦️ Dependency

- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.4.1 [[#299](https://github.com/woodpecker-ci/plugin-git/pull/299)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.0.4 [[#298](https://github.com/woodpecker-ci/plugin-git/pull/298)]
- chore(deps): update pre-commit non-major [[#297](https://github.com/woodpecker-ci/plugin-git/pull/297)]
- chore(deps): update alpine docker tag to v3.23 [[#287](https://github.com/woodpecker-ci/plugin-git/pull/287)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.47.0 [[#290](https://github.com/woodpecker-ci/plugin-git/pull/290)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.7.2 [[#289](https://github.com/woodpecker-ci/plugin-git/pull/289)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.7.1 [[#288](https://github.com/woodpecker-ci/plugin-git/pull/288)]
- chore(deps): update dependency go to v1.25.5 [[#286](https://github.com/woodpecker-ci/plugin-git/pull/286)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.46.0 [[#283](https://github.com/woodpecker-ci/plugin-git/pull/283)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.6.1 [[#282](https://github.com/woodpecker-ci/plugin-git/pull/282)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.6.2 [[#281](https://github.com/woodpecker-ci/plugin-git/pull/281)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.6.0 [[#280](https://github.com/woodpecker-ci/plugin-git/pull/280)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.6.1 [[#279](https://github.com/woodpecker-ci/plugin-git/pull/279)]
- chore(deps): update dependency go to v1.25.4 [[#278](https://github.com/woodpecker-ci/plugin-git/pull/278)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.6.0 [[#277](https://github.com/woodpecker-ci/plugin-git/pull/277)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.5.0 [[#276](https://github.com/woodpecker-ci/plugin-git/pull/276)]
- chore(deps): update dependency go to v1.25.3 [[#275](https://github.com/woodpecker-ci/plugin-git/pull/275)]
- chore(deps): update dependency go to v1.25.2 [[#274](https://github.com/woodpecker-ci/plugin-git/pull/274)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.2.6 [[#272](https://github.com/woodpecker-ci/plugin-git/pull/272)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.0.3 [[#271](https://github.com/woodpecker-ci/plugin-git/pull/271)]

### Misc

- Added support for devcontainers [[#292](https://github.com/woodpecker-ci/plugin-git/pull/292)]

## [2.7.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.7.0) - 2025-10-02

### ❤️ Thanks to all contributors! ❤️

@johanvdw

### 📈 Enhancement

- Merge pull request: initial implementation [[#253](https://github.com/woodpecker-ci/plugin-git/pull/253)]

### 📚 Documentation

- docs: Fix README env vars [[#252](https://github.com/woodpecker-ci/plugin-git/pull/252)]

### 📦️ Dependency

- chore(deps): update pre-commit hook hadolint/hadolint to v2.14.0 [[#270](https://github.com/woodpecker-ci/plugin-git/pull/270)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.5.0 [[#269](https://github.com/woodpecker-ci/plugin-git/pull/269)]
- chore(deps): update dependency go to v1.25.1 [[#268](https://github.com/woodpecker-ci/plugin-git/pull/268)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.4.0 [[#267](https://github.com/woodpecker-ci/plugin-git/pull/267)]
- chore(deps): update golang docker tag to v1.25 [[#266](https://github.com/woodpecker-ci/plugin-git/pull/266)]
- fix(deps): update golang deps non-major [[#265](https://github.com/woodpecker-ci/plugin-git/pull/265)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.4.0 [[#264](https://github.com/woodpecker-ci/plugin-git/pull/264)]
- chore(deps): update pre-commit hook pre-commit/pre-commit-hooks to v6 [[#263](https://github.com/woodpecker-ci/plugin-git/pull/263)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.4.0 [[#262](https://github.com/woodpecker-ci/plugin-git/pull/262)]
- chore(deps): update dependency go to v1.24.6 [[#261](https://github.com/woodpecker-ci/plugin-git/pull/261)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.3.1 [[#260](https://github.com/woodpecker-ci/plugin-git/pull/260)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.3.0 [[#259](https://github.com/woodpecker-ci/plugin-git/pull/259)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.2.2 [[#258](https://github.com/woodpecker-ci/plugin-git/pull/258)]
- chore(deps): update dependency go to v1.24.5 [[#257](https://github.com/woodpecker-ci/plugin-git/pull/257)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.3.0 [[#256](https://github.com/woodpecker-ci/plugin-git/pull/256)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.0.2 [[#255](https://github.com/woodpecker-ci/plugin-git/pull/255)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.2.1 [[#254](https://github.com/woodpecker-ci/plugin-git/pull/254)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.2.0 [[#250](https://github.com/woodpecker-ci/plugin-git/pull/250)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.3.8 [[#249](https://github.com/woodpecker-ci/plugin-git/pull/249)]
- chore(deps): update dependency go to v1.24.4 [[#246](https://github.com/woodpecker-ci/plugin-git/pull/246)]

## [2.6.5](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.6.5) - 2025-05-31

### ❤️ Thanks to all contributors! ❤️

@qwerty287

### 🐛 Bug Fixes

- Always chmod workspace [[#240](https://github.com/woodpecker-ci/plugin-git/pull/240)]
- Fix submodule override flag [[#241](https://github.com/woodpecker-ci/plugin-git/pull/241)]
- Fix windows build [[#239](https://github.com/woodpecker-ci/plugin-git/pull/239)]

### 📦️ Dependency

- chore(deps): update alpine docker tag to v3.22 [[#244](https://github.com/woodpecker-ci/plugin-git/pull/244)]

## [2.6.4](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.6.4) - 2025-05-27

### ❤️ Thanks to all contributors! ❤️

@qwerty287, @xoxys

### 🐛 Bug Fixes

- Set umask to 0 before cloning [[#236](https://github.com/woodpecker-ci/plugin-git/pull/236)]

### 📚 Documentation

- Clarify SSH key docs [[#235](https://github.com/woodpecker-ci/plugin-git/pull/235)]
- Explain usage of chmod more detailed [[#216](https://github.com/woodpecker-ci/plugin-git/pull/216)]

### 📦️ Dependency

- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.45.0 [[#234](https://github.com/woodpecker-ci/plugin-git/pull/234)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.3.3 [[#233](https://github.com/woodpecker-ci/plugin-git/pull/233)]
- chore(deps): update dependency go to v1.24.3 [[#232](https://github.com/woodpecker-ci/plugin-git/pull/232)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.1.6 [[#230](https://github.com/woodpecker-ci/plugin-git/pull/230)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6.0.1 [[#229](https://github.com/woodpecker-ci/plugin-git/pull/229)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v6 [[#228](https://github.com/woodpecker-ci/plugin-git/pull/228)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.3.2 [[#227](https://github.com/woodpecker-ci/plugin-git/pull/227)]
- fix(deps): update module github.com/urfave/cli/v3 to v3.3.1 [[#226](https://github.com/woodpecker-ci/plugin-git/pull/226)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.1.5 [[#225](https://github.com/woodpecker-ci/plugin-git/pull/225)]
- fix(deps): update module github.com/urfave/cli/v2 to v3 [[#220](https://github.com/woodpecker-ci/plugin-git/pull/220)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.2.0 [[#223](https://github.com/woodpecker-ci/plugin-git/pull/223)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.1.2 [[#222](https://github.com/woodpecker-ci/plugin-git/pull/222)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2.1.1 [[#221](https://github.com/woodpecker-ci/plugin-git/pull/221)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v2 [[#219](https://github.com/woodpecker-ci/plugin-git/pull/219)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.1.4 [[#218](https://github.com/woodpecker-ci/plugin-git/pull/218)]

## [2.6.3](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.6.3) - 2025-03-27

### ❤️ Thanks to all contributors! ❤️

@xoxys

### 🐛 Bug Fixes

- Ensure fs mode for path is set correctly [[#215](https://github.com/woodpecker-ci/plugin-git/pull/215)]

### 📦️ Dependency

- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v5.2.2 [[#214](https://github.com/woodpecker-ci/plugin-git/pull/214)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.2.5 [[#213](https://github.com/woodpecker-ci/plugin-git/pull/213)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v1.64.8 [[#212](https://github.com/woodpecker-ci/plugin-git/pull/212)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v1.64.7 [[#211](https://github.com/woodpecker-ci/plugin-git/pull/211)]
- fix(deps): update module github.com/urfave/cli/v2 to v2.27.6 [[#210](https://github.com/woodpecker-ci/plugin-git/pull/210)]

### Misc

- [pre-commit.ci] pre-commit autoupdate [[#208](https://github.com/woodpecker-ci/plugin-git/pull/208)]

## [2.6.2](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.6.2) - 2025-02-26

### ❤️ Thanks to all contributors! ❤️

@pat-s

### Misc

- Use alpine release to fix tag fetching [[#206](https://github.com/woodpecker-ci/plugin-git/pull/206)]

## [2.6.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.6.1) - 2025-02-21

### ❤️ Thanks to all contributors! ❤️

@miry

### 📦️ Dependency

- chore(deps): update pre-commit hook golangci/golangci-lint to v1.64.5 [[#204](https://github.com/woodpecker-ci/plugin-git/pull/204)]
- chore(deps): update golang docker tag to v1.24 [[#203](https://github.com/woodpecker-ci/plugin-git/pull/203)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.2.4 [[#202](https://github.com/woodpecker-ci/plugin-git/pull/202)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v5.2.1 [[#201](https://github.com/woodpecker-ci/plugin-git/pull/201)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v5.2.0 [[#200](https://github.com/woodpecker-ci/plugin-git/pull/200)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.1.3 [[#198](https://github.com/woodpecker-ci/plugin-git/pull/198)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.44.0 [[#199](https://github.com/woodpecker-ci/plugin-git/pull/199)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.2.3 [[#196](https://github.com/woodpecker-ci/plugin-git/pull/196)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v1.63.4 [[#195](https://github.com/woodpecker-ci/plugin-git/pull/195)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.1.1 [[#194](https://github.com/woodpecker-ci/plugin-git/pull/194)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3.1.0 [[#192](https://github.com/woodpecker-ci/plugin-git/pull/192)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v5.1.0 [[#191](https://github.com/woodpecker-ci/plugin-git/pull/191)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v3 [[#190](https://github.com/woodpecker-ci/plugin-git/pull/190)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.2.2 [[#189](https://github.com/woodpecker-ci/plugin-git/pull/189)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v1.62.2 [[#188](https://github.com/woodpecker-ci/plugin-git/pull/188)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.43.0 [[#186](https://github.com/woodpecker-ci/plugin-git/pull/186)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v1.62.0 [[#184](https://github.com/woodpecker-ci/plugin-git/pull/184)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v2.1.1 [[#183](https://github.com/woodpecker-ci/plugin-git/pull/183)]
- fix(deps): update module github.com/adrg/xdg to v0.5.3 [[#182](https://github.com/woodpecker-ci/plugin-git/pull/182)]
- fix(deps): update module github.com/adrg/xdg to v0.5.2 [[#181](https://github.com/woodpecker-ci/plugin-git/pull/181)]
- fix(deps): update module github.com/urfave/cli/v2 to v2.27.5 [[#180](https://github.com/woodpecker-ci/plugin-git/pull/180)]
- chore(deps): update woodpeckerci/plugin-docker-buildx docker tag to v5 [[#179](https://github.com/woodpecker-ci/plugin-git/pull/179)]
- chore(deps): update pre-commit hook pre-commit/pre-commit-hooks to v5 [[#177](https://github.com/woodpecker-ci/plugin-git/pull/177)]
- chore(deps): update pre-commit hook igorshubovych/markdownlint-cli to v0.42.0 [[#176](https://github.com/woodpecker-ci/plugin-git/pull/176)]
- chore(deps): update woodpeckerci/plugin-ready-release-go docker tag to v2 [[#174](https://github.com/woodpecker-ci/plugin-git/pull/174)]

### Misc

- Add docs about object-format option [[#185](https://github.com/woodpecker-ci/plugin-git/pull/185)]
- [pre-commit.ci] pre-commit autoupdate [[#178](https://github.com/woodpecker-ci/plugin-git/pull/178)]

## [2.6.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.6.0) - 2024-09-20

### ❤️ Thanks to all contributors! ❤️

@6543

### ✨ Features

- Support sha256 git repos [[#173](https://github.com/woodpecker-ci/plugin-git/pull/173)]

### Misc

- chore(deps): update pre-commit hook golangci/golangci-lint to v1.61.0 [[#171](https://github.com/woodpecker-ci/plugin-git/pull/171)]
- [pre-commit.ci] pre-commit autoupdate [[#172](https://github.com/woodpecker-ci/plugin-git/pull/172)]
- chore(deps): update golang docker tag to v1.23 [[#169](https://github.com/woodpecker-ci/plugin-git/pull/169)]
- chore(deps): update pre-commit hook golangci/golangci-lint to v1.60.1 [[#170](https://github.com/woodpecker-ci/plugin-git/pull/170)]
- fix(deps): update module github.com/urfave/cli/v2 to v2.27.4 [[#166](https://github.com/woodpecker-ci/plugin-git/pull/166)]
- [pre-commit.ci] pre-commit autoupdate [[#164](https://github.com/woodpecker-ci/plugin-git/pull/164)]
- chore(deps): update woodpeckerci/plugin-release docker tag to v0.2.1 [[#165](https://github.com/woodpecker-ci/plugin-git/pull/165)]
- fix(deps): update module github.com/urfave/cli/v2 to v2.27.3 [[#162](https://github.com/woodpecker-ci/plugin-git/pull/162)]

## [2.5.2](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.5.2) - 2024-07-26

### ❤️ Thanks to all contributors! ❤️

@j04n-f

### 🐛 Bug Fixes

- Fetch using short commit SHA [[#160](https://github.com/woodpecker-ci/plugin-git/pull/160)]

## [2.5.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.5.1) - 2024-07-13

### ❤️ Thanks to all contributors! ❤️

@christoph-heiss, @qwerty287

### Misc

- fix(deps): update module github.com/adrg/xdg to v0.5.0 [[#157](https://github.com/woodpecker-ci/plugin-git/pull/157)]
- Explain setting `depth` to `0` effect [[#156](https://github.com/woodpecker-ci/plugin-git/pull/156)]
- docs: fix typo in plugin feature description [[#154](https://github.com/woodpecker-ci/plugin-git/pull/154)]
- Update pre-commit hook golangci/golangci-lint to v1.59.1 [[#153](https://github.com/woodpecker-ci/plugin-git/pull/153)]
- Use `release` plugin [[#152](https://github.com/woodpecker-ci/plugin-git/pull/152)]
- Update pre-commit non-major [[#150](https://github.com/woodpecker-ci/plugin-git/pull/150)]
- Update woodpeckerci/plugin-ready-release-go Docker tag to v1.1.2 [[#149](https://github.com/woodpecker-ci/plugin-git/pull/149)]
- Update pre-commit hook golangci/golangci-lint to v1.58.2 [[#148](https://github.com/woodpecker-ci/plugin-git/pull/148)]
- Update pre-commit non-major [[#144](https://github.com/woodpecker-ci/plugin-git/pull/144)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v4 [[#146](https://github.com/woodpecker-ci/plugin-git/pull/146)]
- Update module github.com/urfave/cli/v2 to v2.27.2 [[#143](https://github.com/woodpecker-ci/plugin-git/pull/143)]
- Update woodpeckerci/plugin-github-release Docker tag to v1.2.0 [[#142](https://github.com/woodpecker-ci/plugin-git/pull/142)]
- Update woodpeckerci/plugin-ready-release-go Docker tag to v1.1.1 [[#141](https://github.com/woodpecker-ci/plugin-git/pull/141)]
- Update pre-commit hook pre-commit/pre-commit-hooks to v4.6.0 [[#140](https://github.com/woodpecker-ci/plugin-git/pull/140)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v3.2.1 [[#139](https://github.com/woodpecker-ci/plugin-git/pull/139)]
- Update pre-commit hook golangci/golangci-lint to v1.57.2 [[#138](https://github.com/woodpecker-ci/plugin-git/pull/138)]
- Update pre-commit hook golangci/golangci-lint to v1.57.1 [[#137](https://github.com/woodpecker-ci/plugin-git/pull/137)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v3.2.0 [[#136](https://github.com/woodpecker-ci/plugin-git/pull/136)]
- Update woodpeckerci/plugin-github-release Docker tag to v1.1.2 [[#135](https://github.com/woodpecker-ci/plugin-git/pull/135)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v3.1.0 [[#132](https://github.com/woodpecker-ci/plugin-git/pull/132)]
- Update golang Docker tag to v1.22 [[#131](https://github.com/woodpecker-ci/plugin-git/pull/131)]
- [pre-commit.ci] pre-commit autoupdate [[#130](https://github.com/woodpecker-ci/plugin-git/pull/130)]
- Renovate: Use org config [[#129](https://github.com/woodpecker-ci/plugin-git/pull/129)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v3.0.1 [[#128](https://github.com/woodpecker-ci/plugin-git/pull/128)]

## [2.5.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.5.0) - 2024-01-27

### ❤️ Thanks to all contributors! ❤️

@6543, @mhmdanas, @qwerty287

### 📈 Enhancement

- Clone ref if `ref` setting is set [[#117](https://github.com/woodpecker-ci/plugin-git/pull/117)]
- make add ".exe" on windows builds [[#112](https://github.com/woodpecker-ci/plugin-git/pull/112)]

### 📚 Documentation

- Correct config options' names in `docs.md` [[#124](https://github.com/woodpecker-ci/plugin-git/pull/124)]
- Add logo [[#123](https://github.com/woodpecker-ci/plugin-git/pull/123)]
- Document SSH settings [[#116](https://github.com/woodpecker-ci/plugin-git/pull/116)]

### Misc

- Update woodpeckerci/plugin-ready-release-go Docker tag to v1.1.0 [[#127](https://github.com/woodpecker-ci/plugin-git/pull/127)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v3 [[#126](https://github.com/woodpecker-ci/plugin-git/pull/126)]
- Use cleartext user [[#125](https://github.com/woodpecker-ci/plugin-git/pull/125)]
- Fix `depends_on`, take 2 [[#120](https://github.com/woodpecker-ci/plugin-git/pull/120)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v2.3.0 [[#122](https://github.com/woodpecker-ci/plugin-git/pull/122)]
- [pre-commit.ci] pre-commit autoupdate [[#121](https://github.com/woodpecker-ci/plugin-git/pull/121)]
- Fix `depends_on` [[#119](https://github.com/woodpecker-ci/plugin-git/pull/119)]
- Use `depends_on` [[#118](https://github.com/woodpecker-ci/plugin-git/pull/118)]
- Update module github.com/urfave/cli/v2 to v2.27.1 [[#115](https://github.com/woodpecker-ci/plugin-git/pull/115)]
- Update module github.com/urfave/cli/v2 to v2.27.0 [[#114](https://github.com/woodpecker-ci/plugin-git/pull/114)]
- Update module github.com/urfave/cli/v2 to v2.26.0 [[#110](https://github.com/woodpecker-ci/plugin-git/pull/110)]
- Update woodpeckerci/plugin-ready-release-go Docker tag to v1.0.3 [[#109](https://github.com/woodpecker-ci/plugin-git/pull/109)]

## [2.4.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.4.0) - 2023-11-21

### ❤️ Thanks to all contributors! ❤️

@renovate[bot], @6543, @pat-s

### 📈 Enhancement

- Shallow clone submodules by default [[#106](https://github.com/woodpecker-ci/plugin-git/pull/106)]
- add precommit and linters [[#103](https://github.com/woodpecker-ci/plugin-git/pull/103)]

### Misc

- Update woodpeckerci/plugin-docker-buildx Docker tag to v2.2.1 [[#107](https://github.com/woodpecker-ci/plugin-git/pull/107)]

## [2.3.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.3.1) - 2023-11-11

### ❤️ Thanks to all contributors! ❤️

@renovate[bot]

### Misc

- Update woodpeckerci/plugin-ready-release-go Docker tag to v1 [[#104](https://github.com/woodpecker-ci/plugin-git/pull/104)]

## [2.3.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.3.0) - 2023-11-08

### ❤️ Thanks to all contributors! ❤️

@renovate[bot], @6543, @pat-s, @crapStone

### 📈 Enhancement

- move flags into own file [[#100](https://github.com/woodpecker-ci/plugin-git/pull/100)]

### 📚 Documentation

- Use correct ref spec [[#97](https://github.com/woodpecker-ci/plugin-git/pull/97)]

### Misc

- Update woodpeckerci/plugin-ready-release-go Docker tag to v0.7.0 [[#102](https://github.com/woodpecker-ci/plugin-git/pull/102)]
- make sure setting safe-directory does not fail [[#101](https://github.com/woodpecker-ci/plugin-git/pull/101)]
- Plugin github-release: inject the secret as an env var [[#96](https://github.com/woodpecker-ci/plugin-git/pull/96)]
- Update woodpeckerci/plugin-docker-buildx Docker tag to v2.2.0 [[#99](https://github.com/woodpecker-ci/plugin-git/pull/99)]

## [2.2.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.2.0) - 2023-10-05

### ❤️ Thanks to all contributors! ❤️

@renovate[bot], @pat-s, @qwerty287, @fracai, @RayaneB75

### ✨ Features

- Add option to use SSH for cloning repo [[#75](https://github.com/woodpecker-ci/plugin-git/pull/75)]

### 📈 Enhancement

- Use woodpecker plugin instead of drone one [[#91](https://github.com/woodpecker-ci/plugin-git/pull/91)]
- Add renovate config [[#89](https://github.com/woodpecker-ci/plugin-git/pull/89)]

### 🐛 Bug Fixes

- Fix renovate labels [[#92](https://github.com/woodpecker-ci/plugin-git/pull/92)]

### 📚 Documentation

- docs for remote, refs, sha, path [[#88](https://github.com/woodpecker-ci/plugin-git/pull/88)]

### Misc

- Update golang Docker tag to v1.21 [[#94](https://github.com/woodpecker-ci/plugin-git/pull/94)]

## [2.1.2](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.1.2) - 2023-09-05

### ❤️ Thanks to all contributors! ❤️

@qwerty287

### 🐛 Bug Fixes

- Fix SHA checkout on PRs [[#84](https://github.com/woodpecker-ci/plugin-git/pull/84)]

## [2.1.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.1.1) - 2023-08-13

### ❤️ Thanks to all contributors! ❤️

@qwerty287, @6543

### 🐛 Bug Fixes

- Always checkout by SHA [[#76](https://github.com/woodpecker-ci/plugin-git/pull/76)]

### Misc

- Cleanups and updates [[#78](https://github.com/woodpecker-ci/plugin-git/pull/78)]
- Publish to quay.io too [[#74](https://github.com/woodpecker-ci/plugin-git/pull/74)]

## [2.1.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/2.1.0) - 2023-07-23

### ❤️ Thanks to all contributors! ❤️

@anbraten, @pat-s, @qwerty287, @ambroisie, @6543

### 📈 Enhancement

- Add git `safe.directory` support [[#70](https://github.com/woodpecker-ci/plugin-git/pull/70)]
- Use new env vars [[#71](https://github.com/woodpecker-ci/plugin-git/pull/71)]
- Add os.Environ() for git commands environments [[#67](https://github.com/woodpecker-ci/plugin-git/pull/67)]

### 📚 Documentation

- Change plugin name to "Git Clone" [[#61](https://github.com/woodpecker-ci/plugin-git/pull/61)]

### Misc

- Add release helper [[#72](https://github.com/woodpecker-ci/plugin-git/pull/72)]

## [v2.0.3](https://github.com/woodpecker-ci/plugin-git/releases/tag/v2.0.3) - 2022-12-29

- BUGFIXES
  - Fix write .netrc location with home var (#57)

## [v2.0.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/v2.0.1) - 2022-12-21

- BUGFIXES
  - Fix dockerfile to build correct go binary (#54)
  - Do not set GIT_TERMINAL_PROMPT=0 for git (#52)

## [v2.0.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v2.0.0) - 2022-11-14

- FEATURES
  - Partial clone by default (#48)
- BUGFIXES
  - Make home var settable (#47)
- ENHANCEMENTS
  - Publish semver images (#50)

## [v1.6.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.6.1) - 2022-11-06

- BUGFIXES
  - Explicite set and check for home dir (#46)

## [v1.6.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.6.0) - 2022-10-13

- BUGFIXES
  - Handle git-lfs separately (#40)
- ENHANCEMENTS
  - if no branch info is set, fallback to default repo branch (#41)

## [v1.5.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.5.0) - 2022-10-06

- ENHANCEMENTS
  - Release binarys (#37)
  - Use ref to checkout if no commit sha is set (#36)
  - Fix tests (#35)
- MISC
  - Update urfave/cli to v2.17.1 (#38)
  - Use built-in log instead of logrus (#34)

## [v1.4.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.4.0) - 2022-08-30

- ENHANCEMENTS
  - Auto enable tags clone if it's ci event is 'tag' (#30)
  - Support more architectures (#29)

## [v1.3.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.3.0) - 2022-08-15

- FEATURES
  - Add option to Change branch name for checkout (#28)

## [v1.2.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.2.0) - 2022-05-25

- FEATURES
  - Add git-lfs (#21)
  - Custom ssl certs for git (#19)
- ENHANCEMENTS
  - Add an `lfs` setting which lets you disable Git LFS (#24)
- DOCUMENTATION
  - Add docs page (#23)

## [v1.1.2](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.1.2) - 2022-01-30

- BUGFIXES
  - Fix empty login/password in netrc (#20)

## [v1.1.1](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.1.1) - 2021-12-23

- BUGFIXES
  - Fix version info (#13)

## [v1.1.0](https://github.com/woodpecker-ci/plugin-git/releases/tag/v1.1.0) - 2021-12-18

- FEATURES
  - Add ppc64le support (#8)
- BUGFIXES
  - Regognize "CI\_*" EnvVars (#6)
- ENHANCEMENTS
  - Multiarch build (#8)
- MISC
  - Upgrade urfave/cli to v2 (#5)
