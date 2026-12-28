# [3.1.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/3.0.0...3.1.0) (2026-12-28)


### Features

* tell a request too large for a model from its other failures ([b1c0db7](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/b1c0db7b672e3e4fe3363d14b15d75e38151ab51))

# [3.0.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.4.0...3.0.0) (2026-11-30)


* feat!: provide the inference api from the gateway ([b92fec0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/b92fec0f431a67090bb64d7d57e22ce8222e0548)), closes [gravitee-io/gravitee-api-management#23413](https://github.com/gravitee-io/gravitee-api-management/issues/23413)


### BREAKING CHANGES

* gravitee-inference-api is now a provided dependency. A
plugin that uses it directly, such as an AiTextModelResource
implementation, must declare it, and needs a gateway that ships it in
its lib.

# [2.4.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.3.1...2.4.0) (2026-11-26)


### Features

* add the token classification model resource api ([14a38b7](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/14a38b7500f1adf05cab5a44af98a9d5c68e6838))

## [2.3.1](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.3.0...2.3.1) (2026-11-18)


### Bug Fixes

* remove the reason of a decision answer ([d9c382d](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/d9c382d4596d2436648469f5dbce10a8a626fb13))

# [2.3.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.2.4...2.3.0) (2026-11-18)


### Features

* add the decision model resource api ([e6ce391](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/e6ce39114a09cfeaaa2cb4497b72fc60499e5d72))

## [2.2.4](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.2.3...2.2.4) (2026-11-05)


### Bug Fixes

* wait up to 5 minutes for the model to load ([7fe31ba](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/7fe31baca864c6023b0f06ae0e6ff606abf650a0))

## [2.2.3](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.2.2...2.2.3) (2026-02-10)


### Bug Fixes

* apply coding rule log-or-rethrow ([e57d127](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/e57d127d145d40e81c99a5a6e0a6082255c46168))

## [2.2.2](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.2.1...2.2.2) (2026-01-27)


### Bug Fixes

* fix error message and apply best pratice on exception/log ([1fa38c2](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/1fa38c2e157ccb4bb7f4525367a7d8efb8f71e0e))

## [2.2.1](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.2.0...2.2.1) (2026-01-07)


### Bug Fixes

* use blockingGet to block the resource initialization ([fcf515b](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/fcf515b23109dcf2491a58aee4ff26c55a2a701f))

# [2.2.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.1.0...2.2.0) (2025-08-27)


### Features

* release for the new gravitee-inference-api.version v1.5.0 ([#13](https://github.com/gravitee-io/gravitee-resource-ai-model-api/issues/13)) ([9ba4e25](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/9ba4e25ff49118a09c72445c7ef77724eed64f95))

# [2.1.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.0.1...2.1.0) (2025-06-24)


### Features

* remove model file notion within the resource ([babebbd](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/babebbd259cb8eb896c55b68d47da4380638b341))

## [2.0.1](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/2.0.0...2.0.1) (2025-06-10)


### Bug Fixes

* better modelAddress handling ([d131884](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/d131884a6e6de065ac428a0b898ef5a16f0dbc97))

# [2.0.0](https://github.com/gravitee-io/gravitee-resource-ai-model-api/compare/1.0.0...2.0.0) (2025-06-10)


### Code Refactoring

* model loading and inference abstraction ([987793d](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/987793dfb2ec9842b4bbfb86058632ea6f7391c3))


### BREAKING CHANGES

* we bring new interfaces for the AI resource to consume

# 1.0.0 (2025-05-28)


### Features

* implement ai model api ([40c16c2](https://github.com/gravitee-io/gravitee-resource-ai-model-api/commit/40c16c24e64eb5fae80022b04761355cdad9f1ea))
