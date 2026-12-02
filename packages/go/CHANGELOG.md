# Changelog

## [0.2.0](https://github.com/mogenius/mo-sandbox-sdk/compare/packages/go/v0.1.1...packages/go/v0.2.0) (2026-12-02)


### Features

* add the Go SDK and return matplotlib figures from codeRun as charts ([115a3f6](https://github.com/mogenius/mo-sandbox-sdk/commit/115a3f646ce0303d84509b00e8fe48ea6832e2e8))
* auto-stop interval, refresh activity and persistent in both SDKs ([6720a92](https://github.com/mogenius/mo-sandbox-sdk/commit/6720a924ffac25ba0d41ad8fd24f091cd27edf67))
* configurable default warm pool (MOGENIUS_SANDBOX_PROFILE) ([718f02b](https://github.com/mogenius/mo-sandbox-sdk/commit/718f02b806271d00a72d42bcd9861c144086fff9))
* configurable default warm pool (MOGENIUS_SANDBOX_PROFILE) ([e857a5a](https://github.com/mogenius/mo-sandbox-sdk/commit/e857a5ab2840b1bc9b17ab786c63b36b5cac7f73))
* env for sessions (WithSessionEnv, createSession options), chat example ([d3e0914](https://github.com/mogenius/mo-sandbox-sdk/commit/d3e09140bbf799c10f6f19c7f837247c6eb77508))
* full parity of both SDKs, Go Ephemeral as *bool, Node 24+, docs and examples for every call ([7f3f184](https://github.com/mogenius/mo-sandbox-sdk/commit/7f3f184ec23ad6aa2c6e60dab493f829eb46c20d))
* list warm pools of a namespace or the whole cluster (WarmPools, warmPools) ([4bd4f32](https://github.com/mogenius/mo-sandbox-sdk/commit/4bd4f32aad309a2fb3103826a34d7c5014faff36))
* session commands report truncated output ([fd6462e](https://github.com/mogenius/mo-sandbox-sdk/commit/fd6462e49253c2a097b9e54f16515df3fcef12fb))
* tunnel to sandbox ports, exec and files on the pod routes, choose the container ([51d5571](https://github.com/mogenius/mo-sandbox-sdk/commit/51d557142556c99fd89e88c557e857c7c18b0ec9))
* uploads over SFTP through the stream gateway (transport option, client default, SFTP_UNAVAILABLE), and an UNAUTHORIZED stream close is a forbidden error ([57f0a32](https://github.com/mogenius/mo-sandbox-sdk/commit/57f0a32443d79f28422134684ab4ee52d664f17c))


### Bug Fixes

* **deps:** update module github.com/pkg/sftp to v1.13.13 ([b11ad51](https://github.com/mogenius/mo-sandbox-sdk/commit/b11ad5182aaa632e6d91c652a6780030c1642fdd))
* **deps:** update module golang.org/x/crypto to v0.58.0 ([e422c12](https://github.com/mogenius/mo-sandbox-sdk/commit/e422c125154de764ab72d9a55052d759d3e19665))
* **deps:** update module golang.org/x/crypto to v0.58.0 ([4394e9a](https://github.com/mogenius/mo-sandbox-sdk/commit/4394e9aa91e8e1864d554ce6e32b1a739d1231ac))
* **deps:** update module golang.org/x/crypto to v0.59.0 [security] ([93599ee](https://github.com/mogenius/mo-sandbox-sdk/commit/93599ee23d489fabadf1d0bc8f893937f963e179))
* **deps:** update module golang.org/x/crypto to v0.59.0 [security] ([2773634](https://github.com/mogenius/mo-sandbox-sdk/commit/2773634d87c6195934227119a165deec83d96a9b))
* update readme ([118fca8](https://github.com/mogenius/mo-sandbox-sdk/commit/118fca8a385547ff723866c45518c513ee4a835f))
