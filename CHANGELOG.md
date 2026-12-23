# Changelog

## [1.0.1](https://github.com/fulldecent/zellij-plugin-snapshot/compare/v1.0.0...v1.0.1) (2026-12-23)


### Bug Fixes

* classify skipped commits by subject and ignore superseded pending releases ([ade7793](https://github.com/fulldecent/zellij-plugin-snapshot/commit/ade779379d4e66b242b7b403b5b0a9c55d88f334))
* match mixed-case feat, fix, and perf subjects ([8801415](https://github.com/fulldecent/zellij-plugin-snapshot/commit/8801415b41cc5d2a94e0cb76ca726fbe5626ccb6))
* refresh the skipped-release baseline and keep tags on main ([cf9c416](https://github.com/fulldecent/zellij-plugin-snapshot/commit/cf9c416187204a564934567d3228a0bd1446c59e))
* skip the release scan when HEAD is already published ([2cadbf8](https://github.com/fulldecent/zellij-plugin-snapshot/commit/2cadbf8d50c2ba81a525b2cac1fd45b3ccc8b589))
* treat a draft release as still unpublished ([b2d9889](https://github.com/fulldecent/zellij-plugin-snapshot/commit/b2d9889540b20b8f446a6708be231063cc2054c7))
* use a published release or the bootstrap tag as the scan baseline ([b0e1245](https://github.com/fulldecent/zellij-plugin-snapshot/commit/b0e124501c8850d04db79fbbf3304f3822e8fc7e))
* use an unreleased version tag as the bootstrap scan baseline ([c5a1bf1](https://github.com/fulldecent/zellij-plugin-snapshot/commit/c5a1bf135f104406be6d546c8a2482b83c4019f4))

## [1.0.0](https://github.com/fulldecent/zellij-plugin-snapshot/compare/v0.3.0...v1.0.0) (2026-12-02)


### Features

* attest the download URL and the latest manifest ([68b4933](https://github.com/fulldecent/zellij-plugin-snapshot/commit/68b49333bd58031c6b093db3597c41946ab3dbf7))


### Bug Fixes

* do not attest a fresh build over an existing release ([a5f9b79](https://github.com/fulldecent/zellij-plugin-snapshot/commit/a5f9b7911906a903501443052675c48e8fdf3c43))
* guard draft recovery against the wrong release ([67f7f4d](https://github.com/fulldecent/zellij-plugin-snapshot/commit/67f7f4d823d79d35e027c9c6335cec29086d57d1))
* make the latest reference a valid resource descriptor ([95de14d](https://github.com/fulldecent/zellij-plugin-snapshot/commit/95de14dc0b12a110c3af9ce01a1fca9c95d695bf))
* page through stored bundles and keep a valid draft ([e9d30a9](https://github.com/fulldecent/zellij-plugin-snapshot/commit/e9d30a9d149cd9da79cfad7776575251d2186704))
* publish a recovered draft on the verified commit ([e78d418](https://github.com/fulldecent/zellij-plugin-snapshot/commit/e78d418fdabd96a930b137891053e2ac7f06ebfd))
* publish a verified draft and delete a broken one ([02f6e8f](https://github.com/fulldecent/zellij-plugin-snapshot/commit/02f6e8f82bbfa855bdf309e1f3bc7151a196b136))
* publish before storing and skip a missing reference check ([033a0cd](https://github.com/fulldecent/zellij-plugin-snapshot/commit/033a0cddd7387095ffe3683c56a466a25ea8a486))
* publish crate 0.3.0 after the GitHub release ([92d4735](https://github.com/fulldecent/zellij-plugin-snapshot/commit/92d4735c37f5dbf18f015eb3f9f07e7f586865a9))
* recover a draft before its tag exists ([7eba2ce](https://github.com/fulldecent/zellij-plugin-snapshot/commit/7eba2ce8a97f4ef1e327dc69b34d546b2c5b8b00))
* require the stored attestation to match the local bundle ([2640a9c](https://github.com/fulldecent/zellij-plugin-snapshot/commit/2640a9c3105fd2b78da4393891967f6b174666d5))
* resume attestation upload from the published sidecar ([589b08f](https://github.com/fulldecent/zellij-plugin-snapshot/commit/589b08f9db2234a7df65f0eb8c55bc52563c79c0))


### Miscellaneous Chores

* set the next release to 1.0.0 ([c48098c](https://github.com/fulldecent/zellij-plugin-snapshot/commit/c48098cb139edf7ff09690d353cbaa2b2ab00a64))

## [0.3.0](https://github.com/fulldecent/zellij-plugin-snapshot/compare/v0.2.3...v0.3.0) (2026-11-19)


### Features

* render a drive script more than once ([8b4f332](https://github.com/fulldecent/zellij-plugin-snapshot/commit/8b4f3326b2743b2bf6b9aa1513acc21564c88609))


### Bug Fixes

* install the toolchain before selecting cargo ([99e53aa](https://github.com/fulldecent/zellij-plugin-snapshot/commit/99e53aa3b978af565bf0415c9764bd7bd14e6021))
* reject colons in output stems ([5773649](https://github.com/fulldecent/zellij-plugin-snapshot/commit/5773649e5c19cf604c29652fc8c3aa861f75b27c))
* reject output stems that differ only by case ([6b08b66](https://github.com/fulldecent/zellij-plugin-snapshot/commit/6b08b661dd74593c0053116d5d3952d6ee6c570d))

## [0.2.3](https://github.com/fulldecent/zellij-plugin-snapshot/compare/0.2.2...v0.2.3) (2026-10-08)


### Bug Fixes

* cutover to rustup toolchain ([cb22abd](https://github.com/fulldecent/zellij-plugin-snapshot/commit/cb22abd5b542bbeb173e8e169a3fa1e4ac33d3e2))
* refresh Cargo.lock for --locked CI ([cd5efd9](https://github.com/fulldecent/zellij-plugin-snapshot/commit/cd5efd9fb2b94c32e9be5f3999b7fb6c8674d799))

## 0.2.3 (2026-10-02)

### Features

* capture Zellij plugin `render()` as ANSI and SVG
