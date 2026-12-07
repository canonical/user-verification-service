# Changelog

## [1.0.1](https://github.com/canonical/user-verification-service/compare/v1.0.0...v1.0.1) (2026-12-07)


### Bug Fixes

* **deps:** update go deps ([c9c7258](https://github.com/canonical/user-verification-service/commit/c9c725825ab2203d7aed3480ccc7340deaac8b97))
* **deps:** update go deps ([9a687c8](https://github.com/canonical/user-verification-service/commit/9a687c81b9afc80c4786c86598bac2381380bbf3))
* **deps:** update go deps to v1.48.0 ([d1cce12](https://github.com/canonical/user-verification-service/commit/d1cce128429d88256d496cbcc238771a6f10293c))
* **deps:** update go deps to v1.48.0 ([#199](https://github.com/canonical/user-verification-service/issues/199)) ([d04d587](https://github.com/canonical/user-verification-service/commit/d04d5871b109de7b353e2d02d3949175b83f6353))
* **deps:** update module github.com/go-chi/chi/v5 to v5.4.0 [security] ([deff918](https://github.com/canonical/user-verification-service/commit/deff9180078e5feeb7ef0bb7cb27c8f723652657))
* **deps:** update module github.com/go-chi/chi/v5 to v5.5.0 ([e20784a](https://github.com/canonical/user-verification-service/commit/e20784a240a4669d0b8f01ed6e92d65e0d1b4ef8))
* **deps:** update module github.com/go-chi/chi/v5 to v5.5.0 ([#197](https://github.com/canonical/user-verification-service/issues/197)) ([41b2e18](https://github.com/canonical/user-verification-service/commit/41b2e183189e705cb0928a0bef0875421d12d275))

## [1.0.0](https://github.com/canonical/user-verification-service/compare/v0.4.1...v1.0.0) (2026-10-01)


### ⚠ BREAKING CHANGES

* return the user-facing error from the verify webhook ([#190](https://github.com/canonical/user-verification-service/issues/190))
* the /ui/registration_error endpoint and the ERROR_UI_URL and UI_BASE_URL settings are removed. Kratos must use the login UI's registration page as its registration UI.

### Features

* return the user-facing error from the verify webhook ([3895031](https://github.com/canonical/user-verification-service/commit/3895031b013c4707c1ea45f72a7d9f0f37cb11cb))
* return the user-facing error from the verify webhook ([#190](https://github.com/canonical/user-verification-service/issues/190)) ([3a75253](https://github.com/canonical/user-verification-service/commit/3a752533d6c833dde7439197b1ce2fec26783660))


### Bug Fixes

* add security logging ([04835d6](https://github.com/canonical/user-verification-service/commit/04835d697fed396b0fbc3e96d8761afe7a90eba8))
* **deps:** update go deps ([0963095](https://github.com/canonical/user-verification-service/commit/09630951db85ca636b4f999b541740eeab9c085d))
* **deps:** update go deps ([e76f0b6](https://github.com/canonical/user-verification-service/commit/e76f0b6c48db31c3131fb35c32ac12dc36e92817))
* **deps:** update go deps ([76db491](https://github.com/canonical/user-verification-service/commit/76db491e76759f7c6f7c8113d546bf48dc3197d9))
* **deps:** update go deps ([18ed86b](https://github.com/canonical/user-verification-service/commit/18ed86b9bdda17412fd65efe19762d5eb8103021))
* **deps:** update go deps ([59decf0](https://github.com/canonical/user-verification-service/commit/59decf0575d31b11488fe7107139cdc438712057))
* **deps:** update go deps ([15bb0de](https://github.com/canonical/user-verification-service/commit/15bb0de7ae89cad5b08c5eca95ac264fb7d7959f))
* **deps:** update go deps ([6e357ad](https://github.com/canonical/user-verification-service/commit/6e357adb1e977df0a398e1aa8e63da5301ef7c11))
* **deps:** update go deps ([1941a0a](https://github.com/canonical/user-verification-service/commit/1941a0a767f28bbdf7cd087047fad017e8ba297f))
* **deps:** update go deps ([b27bc7d](https://github.com/canonical/user-verification-service/commit/b27bc7d47c7730d1b51c3598cd7fa4e5a23fb572))
* **deps:** update go deps ([481a50e](https://github.com/canonical/user-verification-service/commit/481a50ec3c88388e8dd5c37fb30ce1710f014937))
* **deps:** update go deps (minor) ([70aa5fb](https://github.com/canonical/user-verification-service/commit/70aa5fba2457532affe173804c0be84f42f5af07))
* **deps:** update go deps (minor) ([8645234](https://github.com/canonical/user-verification-service/commit/8645234b31e661393a2021f7a10d51aaf26b0a1d))
* **deps:** update go deps (minor) ([6f36d54](https://github.com/canonical/user-verification-service/commit/6f36d54320cc49679450791ba2cf863b932ce9fa))
* **deps:** update go deps (minor) ([#178](https://github.com/canonical/user-verification-service/issues/178)) ([71a59de](https://github.com/canonical/user-verification-service/commit/71a59debb9cf10b7ff99418dbf7711b8e21c63a6))
* **deps:** update go deps (minor) ([#182](https://github.com/canonical/user-verification-service/issues/182)) ([817f617](https://github.com/canonical/user-verification-service/commit/817f617b344d5e02744e66a01f22c0de934f524c))
* **deps:** update go deps (minor) ([#184](https://github.com/canonical/user-verification-service/issues/184)) ([ae2f941](https://github.com/canonical/user-verification-service/commit/ae2f9417d29a749f4bd63bf572fd65f8e8d175c3))
* **deps:** update go deps (minor) ([#188](https://github.com/canonical/user-verification-service/issues/188)) ([aa91644](https://github.com/canonical/user-verification-service/commit/aa9164419cbef827b59737e3f23608336f03899f))
* **deps:** update go deps (patch) ([#82](https://github.com/canonical/user-verification-service/issues/82)) ([1fac5da](https://github.com/canonical/user-verification-service/commit/1fac5da6276dc9f404c519aee31d3ff4c7f236bb))
* **deps:** update go deps to v1.37.0 ([63d7c0f](https://github.com/canonical/user-verification-service/commit/63d7c0f997cc5d3f8633e1d30fde269b02697ede))
* **deps:** update go deps to v1.37.0 (minor) ([8c0a3f3](https://github.com/canonical/user-verification-service/commit/8c0a3f3a8be35bc9446ff6fdee071a9f164672e8))
* **deps:** update go deps to v1.44.0 ([d6f4cf1](https://github.com/canonical/user-verification-service/commit/d6f4cf1b980a81f193a8ef808bf6f401fbd82eca))
* **deps:** update go deps to v1.44.0 ([#177](https://github.com/canonical/user-verification-service/issues/177)) ([7c5b20b](https://github.com/canonical/user-verification-service/commit/7c5b20ba533d0412529456351e4413dff7e33d08))
* **deps:** update go deps to v1.46.0 ([ecbdb99](https://github.com/canonical/user-verification-service/commit/ecbdb99803d12b115cc461b74c2df6831fd0d9d2))
* **deps:** update go deps to v1.46.0 ([#187](https://github.com/canonical/user-verification-service/issues/187)) ([b32a42e](https://github.com/canonical/user-verification-service/commit/b32a42ebfec942f32bad94ba6a6880e4df9dfdab))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.2 [security] ([5e9936f](https://github.com/canonical/user-verification-service/commit/5e9936fcc63b4b5a2458ebf96d861460126ac865))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.2 [security] ([4516ecf](https://github.com/canonical/user-verification-service/commit/4516ecf3b98efce1b54267f6f650d7da3075dcd5))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.4 ([b92dff3](https://github.com/canonical/user-verification-service/commit/b92dff36292db17d0d5e602fc2561b6810237c55))
* **deps:** update module github.com/go-chi/chi/v5 to v5.2.4 ([#157](https://github.com/canonical/user-verification-service/issues/157)) ([c0984ef](https://github.com/canonical/user-verification-service/commit/c0984efd6209f8bf7409b4a932e84af3f7c00f3f))
* **deps:** update module github.com/go-chi/chi/v5 to v5.3.1 ([c9f1202](https://github.com/canonical/user-verification-service/commit/c9f1202f5875fb2b5c177f9302b43bd81eef396a))
* **deps:** update module github.com/go-chi/chi/v5 to v5.3.1 ([#180](https://github.com/canonical/user-verification-service/issues/180)) ([679c193](https://github.com/canonical/user-verification-service/commit/679c19366e8fd219b0f1a62468a24f5f79101985))
* **deps:** update module github.com/go-chi/chi/v5 to v5.3.2 ([342cc0e](https://github.com/canonical/user-verification-service/commit/342cc0e7b81fa0d198c49ced8725aac408ede2df))
* **deps:** update module github.com/go-chi/chi/v5 to v5.3.2 ([#186](https://github.com/canonical/user-verification-service/issues/186)) ([482667f](https://github.com/canonical/user-verification-service/commit/482667fd8d7356dbafe181aec3cfef9fbe28d18b))
* **deps:** update module github.com/go-chi/cors to v1.2.2 ([0092321](https://github.com/canonical/user-verification-service/commit/00923219f99f0c5eaa7e8b4b36b3141659178f6b))
* **deps:** update module github.com/go-chi/cors to v1.2.2 ([#154](https://github.com/canonical/user-verification-service/issues/154)) ([103b5a7](https://github.com/canonical/user-verification-service/commit/103b5a7e7daaae3681d80b158ebd3ec9066f2fb1))
* **deps:** update module github.com/prometheus/client_golang to v1.23.0 ([707c28f](https://github.com/canonical/user-verification-service/commit/707c28f7c893f36e85aa01b5fb25af18e45cf35a))
* **deps:** update module github.com/prometheus/client_golang to v1.23.0 ([ac26426](https://github.com/canonical/user-verification-service/commit/ac2642644c9fb32ae463c93579226cb6b4d4d250))
* **deps:** update module github.com/spf13/cobra to v1.10.1 ([50757cc](https://github.com/canonical/user-verification-service/commit/50757cc018c95e6d91b6e7117f04b5ed98f15e0d))
* **deps:** update module github.com/spf13/cobra to v1.10.1 ([c5b4058](https://github.com/canonical/user-verification-service/commit/c5b405810bbb543c5c1d00c8823ba5083c39b40e))
* **deps:** update module go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp to v1.43.0 [security] ([a597446](https://github.com/canonical/user-verification-service/commit/a5974467b19325edd4f2d79baaab401c112015ba))
* **deps:** update module go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp to v1.43.0 [security] ([#167](https://github.com/canonical/user-verification-service/issues/167)) ([2312b00](https://github.com/canonical/user-verification-service/commit/2312b00a851737fbf2aec509aee07ab6bf61ab08))
* **deps:** update module go.uber.org/mock to v0.6.0 ([ec0ea57](https://github.com/canonical/user-verification-service/commit/ec0ea57706b8429efe6789655b50648df0868fc0))
* **deps:** update module go.uber.org/mock to v0.6.0 ([2fe28fd](https://github.com/canonical/user-verification-service/commit/2fe28fda5ab1f95d743ad320ef4f638ae36f0510))
* **deps:** update module google.golang.org/grpc to v1.83.2 ([982717b](https://github.com/canonical/user-verification-service/commit/982717b55cb6ec4aad12b10a59bcff6ecce09707))
* improve startup logic ([a895b75](https://github.com/canonical/user-verification-service/commit/a895b7560621ac2874447168af47f4c7cd11bc24))

## [0.4.1](https://github.com/canonical/user-verification-service/compare/v0.4.0...v0.4.1) (2025-05-23)


### Bug Fixes

* add noop client ([89c5d03](https://github.com/canonical/user-verification-service/commit/89c5d036bcc0eb06cf1a74b70f5fb2507485f90c))

## [0.4.0](https://github.com/canonical/user-verification-service/compare/v0.3.1...v0.4.0) (2025-05-22)


### Features

* move from directory API to salesforce ([735b7b6](https://github.com/canonical/user-verification-service/commit/735b7b6727f2e6d71a8e8395840394cfe979c5f8))


### Bug Fixes

* copy payload on success ([cf07103](https://github.com/canonical/user-verification-service/commit/cf071035161a7750f9fb663c9fb60ee22e72e1a9))
* **deps:** update go deps to v1.36.0 ([36b861d](https://github.com/canonical/user-verification-service/commit/36b861df45eeba04d9a0e984b839c92f40e48175))
* **deps:** update go deps to v1.36.0 (minor) ([ff54135](https://github.com/canonical/user-verification-service/commit/ff54135e7cfebf2b6fc743dbf8a8e1e173ee94d2))

## [0.3.1](https://github.com/canonical/user-verification-service/compare/v0.3.0...v0.3.1) (2025-04-29)


### Bug Fixes

* fix routing ([eded5b7](https://github.com/canonical/user-verification-service/commit/eded5b72618cca176b4f77b3ea04b00e13057ce4))

## [0.3.0](https://github.com/canonical/user-verification-service/compare/v0.2.0...v0.3.0) (2025-04-29)


### Features

* add directory API client implementation ([87a8c40](https://github.com/canonical/user-verification-service/commit/87a8c40a8f313d9abf9cd5f09512d90971ff73ca))


### Bug Fixes

* add prom metric for directory API responses ([5eec20b](https://github.com/canonical/user-verification-service/commit/5eec20b265635088c95f149099498bbc5acbacc3))
* **deps:** update module go.uber.org/mock to v0.5.2 ([0d76353](https://github.com/canonical/user-verification-service/commit/0d76353d504e572aa8481108012d4e58b6c6d16e))
* **deps:** update module go.uber.org/mock to v0.5.2 ([09f7668](https://github.com/canonical/user-verification-service/commit/09f76687162cd03c9cc1eee1e36b0bf212ae769d))
* increase write timeout ([c2b6bfc](https://github.com/canonical/user-verification-service/commit/c2b6bfc8a44751cab2db0b18130517647ccaeb20))
* serve UI under subpath ([3f4c831](https://github.com/canonical/user-verification-service/commit/3f4c831ab155253e1b4370361983970b611d3962))
* update error message ([7194926](https://github.com/canonical/user-verification-service/commit/7194926d3c0266c686d6748399ca0af6d0f5860b))
* use itoa instead of format ([64282b5](https://github.com/canonical/user-verification-service/commit/64282b5189a6264e9e35b2253df43c57fc9f7047))

## [0.2.0](https://github.com/canonical/user-verification-service/compare/v0.1.0...v0.2.0) (2025-04-14)


### Features

* add initial go project structure ([763b4a0](https://github.com/canonical/user-verification-service/commit/763b4a04802e3608990147008fa373fbd151e7bb))
* add verify API ([e4fd29f](https://github.com/canonical/user-verification-service/commit/e4fd29fd2cff4479619b7b674b2ec46cf8a1ad98))


### Bug Fixes

* add dummy directory API client ([582fb0e](https://github.com/canonical/user-verification-service/commit/582fb0ef9828fe88221ddc3abd32dc8b3bbc3037))
* add registration error handler ([f17b483](https://github.com/canonical/user-verification-service/commit/f17b4831fc696d67b3c994dbe85fc2c7fec01bf6))
* add status API ([1b2d5a4](https://github.com/canonical/user-verification-service/commit/1b2d5a4d3f6ff06ffcb62588855404ce23e2808a))
* **deps:** update module github.com/prometheus/client_golang to v1.22.0 ([8678af6](https://github.com/canonical/user-verification-service/commit/8678af68f4c975dea4062bf941735dfe0052df2f))
* **deps:** update module github.com/prometheus/client_golang to v1.22.0 ([0112ec8](https://github.com/canonical/user-verification-service/commit/0112ec869871b0dc65e168b4c644c13aa9321709))
* **deps:** update module go.uber.org/mock to v0.5.1 ([ca97000](https://github.com/canonical/user-verification-service/commit/ca9700020fca3438862891049f773271b60706d3))
* **deps:** update module go.uber.org/mock to v0.5.1 ([4700107](https://github.com/canonical/user-verification-service/commit/4700107005f97a4d6409c938dc9f0930a8b1a339))
* fix typo ([a1630b7](https://github.com/canonical/user-verification-service/commit/a1630b755e35100341b6d47567370c3f45a05c95))
* log email for failed attempts ([e815ade](https://github.com/canonical/user-verification-service/commit/e815ade18d7049d28ab8b9f75bea97a49d84a889))
