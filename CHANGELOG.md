# Changelog

## [7.0.1](https://github.com/konfidence-project/.github/compare/v7.0.0...v7.0.1) (2026-12-23)


### Bug Fixes

* retry failed Helm chart pushes ([#135](https://github.com/konfidence-project/.github/issues/135)) ([5570adf](https://github.com/konfidence-project/.github/commit/5570adfe0ceb64b895b7c4e66c9249e5517bdc3c))

## [7.0.0](https://github.com/konfidence-project/.github/compare/v6.1.0...v7.0.0) (2026-12-07)


### ⚠ BREAKING CHANGES

* **ci:** use the dedicated approval bot for Dependabot
* **ci:** harden shared Actions trust boundaries and release permissions ([#119](https://github.com/konfidence-project/.github/issues/119))
* rename kubebuilder workflows to controller workflows

### Features

* add ci-gate job for required status checks at PRs ([9860a12](https://github.com/konfidence-project/.github/commit/9860a1254fad0f0c7c53057f6745fa3b47980481))
* add k8s controller manifests as release assets ([811dfb0](https://github.com/konfidence-project/.github/commit/811dfb08849dcf1510346cecf53c8a704fcdc5fd))
* add kind integration tests workflow with installed crds ([e6a9eb6](https://github.com/konfidence-project/.github/commit/e6a9eb6dae7e705882090fe4fcd4182a8cf4f82d))
* add optional controller test job in controller ci ([6b11a61](https://github.com/konfidence-project/.github/commit/6b11a61bf4645e099e9e85d5219c3bd3f766a90b))
* add PR title check ([6be681b](https://github.com/konfidence-project/.github/commit/6be681b557543c2e81d8cd0c16acbd21c95b5ac7))
* add release-please and pre-release workflow ([2c93e98](https://github.com/konfidence-project/.github/commit/2c93e985467fbd8e2351eb2df948e0b336be74f4))
* add test lifecycle input to enable CRD generation before test execution ([45de625](https://github.com/konfidence-project/.github/commit/45de6256377ebc2b987154b7d745e902d74fc01b))
* **ci:** use the dedicated approval bot for Dependabot ([448f6e7](https://github.com/konfidence-project/.github/commit/448f6e76c9636679a27906d16198a53d3344946b))
* create a kind cluster before trying to use it ([80d8a70](https://github.com/konfidence-project/.github/commit/80d8a70a42208abdb610eadb8745bc462e712b82))
* enable match manager for Hermit ([de7e0ee](https://github.com/konfidence-project/.github/commit/de7e0ee2e9a7d47f956a3aba20c7b4210b30b74f))
* enable self hosted renovate ([352c848](https://github.com/konfidence-project/.github/commit/352c84867c5ebd4a6a2fa907b2271f7276bf567c))
* introduce hermit ([820c16b](https://github.com/konfidence-project/.github/commit/820c16b3e7b35a914cbea45599ac888a5e14b1be))
* remove creation of semantic release config if not exists ([434c7c5](https://github.com/konfidence-project/.github/commit/434c7c5f1931f9954c4ca142ecffd684f0fc8201))
* remove dependabot automerge workflow ([#131](https://github.com/konfidence-project/.github/issues/131)) ([1a30f5b](https://github.com/konfidence-project/.github/commit/1a30f5b2ffec560a5c3afa7b10e3c66923af57c4))
* remove kind test setup ([d4f48af](https://github.com/konfidence-project/.github/commit/d4f48afefb6fc6ddaead4d4ec4a008237de627fc))
* rename kubebuilder workflows to controller workflows ([89e509e](https://github.com/konfidence-project/.github/commit/89e509ef37483bf5ca8c57e3899e4a2699e45521))
* replace docker-bake with goreleaser-based release pipeline ([#58](https://github.com/konfidence-project/.github/issues/58)) ([1ca034b](https://github.com/konfidence-project/.github/commit/1ca034b4b022d5ade3787cd0d8c065e35305f428))
* reusable ci gate ([b81a8ae](https://github.com/konfidence-project/.github/commit/b81a8ae8f0a9f36a0cbc2cea1199b6e6b37f43f3))
* reusable workflow that runs a REUSE compliance check ([2aad53f](https://github.com/konfidence-project/.github/commit/2aad53f6ea1e857af9869cc43f07df7d04a7e107))
* revert to absolute repo path, try to pass secrets instead ([28920a9](https://github.com/konfidence-project/.github/commit/28920a93ed41f18e3527943fc6b05e4ee12e3b8d))
* support dev Helm chart publishing ([#115](https://github.com/konfidence-project/.github/issues/115)) ([f3995c1](https://github.com/konfidence-project/.github/commit/f3995c16ab5f84dcb0aaf033c5363117de6ced82))
* update docs ([c778b0c](https://github.com/konfidence-project/.github/commit/c778b0c1834aca6ebcdac578d73ac0c1afc8443f))
* use linter binary provided my hermit + enable linter cache ([da3bccd](https://github.com/konfidence-project/.github/commit/da3bccd25d3e6715ec7b901d7e076c7e50ef7d3f))
* use new major workflow version, implement conventional commits config for semantic release ([e4fc69e](https://github.com/konfidence-project/.github/commit/e4fc69e81d8df2a0a31e3115b7ed3b5e2f7b64a0))
* **workflows:** add reusable secret scanning review workflow ([4856161](https://github.com/konfidence-project/.github/commit/485616198b848a910a704bd3fca2cea3122504cd))
* **workflows:** expose release-please outputs for chained pipelines ([6bca569](https://github.com/konfidence-project/.github/commit/6bca56933602af2723d5876772b2e79c8c00f26d))


### Bug Fixes

* add all other permissions of release pipeline, as they share the same job dependencies ([f3dcf9b](https://github.com/konfidence-project/.github/commit/f3dcf9b7f8d182d91a54de34f21377925a6e5529))
* add codegen inputs to make them configurable ([0387777](https://github.com/konfidence-project/.github/commit/0387777d1fea3b4fcdfc225df2be80fa01e530ed))
* add github token to kind integration workflow ([c74c6d7](https://github.com/konfidence-project/.github/commit/c74c6d7df7beef074c5ab927a59f94b744a5a300))
* add goprivate to setup go job ([c7e173e](https://github.com/konfidence-project/.github/commit/c7e173eb3c33be952cba8003589f831cdb0f36b5))
* add issue templates and config ([4089cbc](https://github.com/konfidence-project/.github/commit/4089cbc1df074a7f5e6a87ade0f4eb6d9edebce7))
* add permission for semantic release and use larger runner for kind test ([ab36791](https://github.com/konfidence-project/.github/commit/ab36791926358c520b3dc44ae4b9fa6edfb5e0a4))
* add repo access action, as semantic release job needs the github token ([66a14f0](https://github.com/konfidence-project/.github/commit/66a14f05ffd0c631b4b3dc4b07ee22c870ef37bc))
* allow package write permission for nested release job ([51ae18e](https://github.com/konfidence-project/.github/commit/51ae18e68dddeb5cf47a74135c1b08493d2e50f3))
* change permission for build job ([873226e](https://github.com/konfidence-project/.github/commit/873226ee694bb1da329b46443d5c55ed0dcf2462))
* **ci:** harden shared Actions trust boundaries and release permissions ([#119](https://github.com/konfidence-project/.github/issues/119)) ([aba3305](https://github.com/konfidence-project/.github/commit/aba3305badd9b56c398e06a7ab4e01447b87d0a6))
* **ci:** only cache envtest binaries instead of whole bin folder for controller tests ([844ac71](https://github.com/konfidence-project/.github/commit/844ac71d90153cdefe33c249d23f1e7812648262))
* **ci:** use squash for signed dependency auto-merges ([#122](https://github.com/konfidence-project/.github/issues/122)) ([88fd7b8](https://github.com/konfidence-project/.github/commit/88fd7b892ffb5733cc9751f3fc7d6d0ccdbbb23a))
* dependabot automerge for merge queue, get result of merge-async ([04b2f6f](https://github.com/konfidence-project/.github/commit/04b2f6ff1c3bc9ff9de367513853c7fdbd43f3c0))
* fix skip-build feature, release-job has to run ([f360c65](https://github.com/konfidence-project/.github/commit/f360c652da901c158c1487e25eb798671df276f0))
* heredoc syntax for releaserc config ([0457e0e](https://github.com/konfidence-project/.github/commit/0457e0ee903b34016ea03edd205f0f743ddd9684))
* implement code review changes ([b0cb0ec](https://github.com/konfidence-project/.github/commit/b0cb0ec53b57cf624e34fde3677eff3869499ad5))
* make README image assets publicly accessible ([f4b872e](https://github.com/konfidence-project/.github/commit/f4b872e95608bfb132b01a061d548e7ce3092e2d))
* pass toJson(needs) via env var to prevent bash syntax errors ([bee0b09](https://github.com/konfidence-project/.github/commit/bee0b099ffb949747934db20159da45d568cbcf4))
* remove changelog skip ([96cae70](https://github.com/konfidence-project/.github/commit/96cae70db417ab696d9678a747cd850cf9a68a24))
* remove whitespace in folder name ([af98562](https://github.com/konfidence-project/.github/commit/af98562170b4484c436cef69c82301e94eee69cc))
* replace temporary ref to feature branch with temp. ref to main as we do not have major versions yet ([3bdfeac](https://github.com/konfidence-project/.github/commit/3bdfeac5c354cbab7f6b02347912f2e9535eca7f))
* skip goreleaser changelog, bump action version ([490ec64](https://github.com/konfidence-project/.github/commit/490ec641e0b4d31b1e4526f8d9560d06bb31d5d0))
* try fixing semantic release by adding missing dependency as extra plugin ([a3814bf](https://github.com/konfidence-project/.github/commit/a3814bfcffcd8089a28c8c7ddf570b448b6c4bd3))
* update .releaserc.json ([beea6e3](https://github.com/konfidence-project/.github/commit/beea6e35da6f511492b225a380efc84a83bda29e))
* use correct input name `client-id` in publish-helm-charts workflow ([49c1893](https://github.com/konfidence-project/.github/commit/49c189365caa5eea5026406126abb8f5064c5c70))
* use correct token ([855925a](https://github.com/konfidence-project/.github/commit/855925ab9c3b20a08feaac21b6d8482e808feb50))
* **workflows:** pin app-auth in the release pipeline to an immutable ref ([4dad383](https://github.com/konfidence-project/.github/commit/4dad383587465a08fc6b78e9d05719ae3856bb19))

## [6.1.0](https://github.com/konfidence-project/.github/compare/v6.0.0...v6.1.0) (2026-12-07)


### Features

* remove dependabot automerge workflow ([#131](https://github.com/konfidence-project/.github/issues/131)) ([1a30f5b](https://github.com/konfidence-project/.github/commit/1a30f5b2ffec560a5c3afa7b10e3c66923af57c4))


### Bug Fixes

* dependabot automerge for merge queue, get result of merge-async ([04b2f6f](https://github.com/konfidence-project/.github/commit/04b2f6ff1c3bc9ff9de367513853c7fdbd43f3c0))

## [6.0.0](https://github.com/konfidence-project/.github/compare/v5.0.1...v6.0.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* **ci:** use the dedicated approval bot for Dependabot

### Features

* **ci:** use the dedicated approval bot for Dependabot ([448f6e7](https://github.com/konfidence-project/.github/commit/448f6e76c9636679a27906d16198a53d3344946b))

## [5.0.1](https://github.com/konfidence-project/.github/compare/v5.0.0...v5.0.1) (2026-11-30)


### Bug Fixes

* **ci:** use squash for signed dependency auto-merges ([#122](https://github.com/konfidence-project/.github/issues/122)) ([88fd7b8](https://github.com/konfidence-project/.github/commit/88fd7b892ffb5733cc9751f3fc7d6d0ccdbbb23a))

## [5.0.0](https://github.com/konfidence-project/.github/compare/v4.8.0...v5.0.0) (2026-11-27)


### ⚠ BREAKING CHANGES

* **ci:** harden shared Actions trust boundaries and release permissions ([#119](https://github.com/konfidence-project/.github/issues/119))

### Bug Fixes

* **ci:** harden shared Actions trust boundaries and release permissions ([#119](https://github.com/konfidence-project/.github/issues/119)) ([aba3305](https://github.com/konfidence-project/.github/commit/aba3305badd9b56c398e06a7ab4e01447b87d0a6))

## [4.8.0](https://github.com/konfidence-project/.github/compare/v4.7.1...v4.8.0) (2026-11-11)


### Features

* support dev Helm chart publishing ([#115](https://github.com/konfidence-project/.github/issues/115)) ([f3995c1](https://github.com/konfidence-project/.github/commit/f3995c16ab5f84dcb0aaf033c5363117de6ced82))

## [4.7.1](https://github.com/konfidence-project/.github/compare/v4.7.0...v4.7.1) (2026-08-27)


### Bug Fixes

* **ci:** only cache envtest binaries instead of whole bin folder for controller tests ([844ac71](https://github.com/konfidence-project/.github/commit/844ac71d90153cdefe33c249d23f1e7812648262))

## [4.7.0](https://github.com/konfidence-project/.github/compare/v4.6.0...v4.7.0) (2026-08-20)


### Features

* add PR title check ([6be681b](https://github.com/konfidence-project/.github/commit/6be681b557543c2e81d8cd0c16acbd21c95b5ac7))

## [4.6.0](https://github.com/konfidence-project/.github/compare/v4.5.1...v4.6.0) (2026-08-18)


### Features

* **workflows:** add reusable secret scanning review workflow ([4856161](https://github.com/konfidence-project/.github/commit/485616198b848a910a704bd3fca2cea3122504cd))

## [4.5.1](https://github.com/konfidence-project/.github/compare/v4.5.0...v4.5.1) (2026-08-18)


### Bug Fixes

* **workflows:** pin app-auth in the release pipeline to an immutable ref ([4dad383](https://github.com/konfidence-project/.github/commit/4dad383587465a08fc6b78e9d05719ae3856bb19))
