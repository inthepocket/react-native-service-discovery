# Changelog

## [0.3.2](https://github.com/inthepocket/react-native-service-discovery/compare/v0.3.1...v0.3.2) (2026-12-21)


### Bug Fixes

* **deps:** bump cross-spawn to 7.1.2 ([cb664e6](https://github.com/inthepocket/react-native-service-discovery/commit/cb664e6d3d171d77c1fd376ae67084f33e8b4086))
* **deps:** bump terser, node-forge and addressable ([5e848e4](https://github.com/inthepocket/react-native-service-discovery/commit/5e848e4cc6b1179aac698330347f6cb7a085fe22))
* **ios:** run mDNSResponder calls off the main thread ([#41](https://github.com/inthepocket/react-native-service-discovery/issues/41)) ([5b537da](https://github.com/inthepocket/react-native-service-discovery/commit/5b537da4b0a709ee73d7903e0deab85582621c60))

## [0.3.1](https://github.com/inthepocket/react-native-service-discovery/compare/v0.3.0...v0.3.1) (2026-12-03)


### Bug Fixes

* **ci:** always run pod install in the iOS build ([#31](https://github.com/inthepocket/react-native-service-discovery/issues/31)) ([98fcaca](https://github.com/inthepocket/react-native-service-discovery/commit/98fcaca7aec6d5e4ac8ab495a241a5fbe2e04171))
* **deps:** patch tar vulnerabilities ([33c9a63](https://github.com/inthepocket/react-native-service-discovery/commit/33c9a63857c7f51b037e429a5d7b086cba2c8b2d))

# [0.3.0](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.14...v0.3.0) (2026-10-15)


### Bug Fixes

* **android:** make service state thread-safe and release it on destroy ([#25](https://github.com/inthepocket/react-native-service-discovery/issues/25)) ([a832ae8](https://github.com/inthepocket/react-native-service-discovery/commit/a832ae89629a03c59c130d6159f805480725702d))
* **android:** reject startSearch when discovery fails to start ([#26](https://github.com/inthepocket/react-native-service-discovery/issues/26)) ([fc90e83](https://github.com/inthepocket/react-native-service-discovery/commit/fc90e830f096c64fe42c187c23ac012abd961e1a))
* **android:** report the service hostname instead of the IP ([#24](https://github.com/inthepocket/react-native-service-discovery/issues/24)) ([9d44f08](https://github.com/inthepocket/react-native-service-discovery/commit/9d44f088df10833296816096ab818edff4d36b7c))
* **android:** scope services and stopSearch to their service type ([#19](https://github.com/inthepocket/react-native-service-discovery/issues/19)) ([61c02ea](https://github.com/inthepocket/react-native-service-discovery/commit/61c02ea0781130fcb34de58ec5382e220a1946ee))
* **ios:** clear service delegates on stop and dealloc ([#17](https://github.com/inthepocket/react-native-service-discovery/issues/17)) ([4debf48](https://github.com/inthepocket/react-native-service-discovery/commit/4debf4823fde3037eef9db57c0797615ee26176d))
* **ios:** ignore startSearch for a type that is already being searched ([#14](https://github.com/inthepocket/react-native-service-discovery/issues/14)) ([3d38c16](https://github.com/inthepocket/react-native-service-discovery/commit/3d38c16019b622bc92d52cb531c106e5b50537c8))
* **ios:** reject startSearch when the browser fails to start ([#15](https://github.com/inthepocket/react-native-service-discovery/issues/15)) ([1bea420](https://github.com/inthepocket/react-native-service-discovery/commit/1bea42073c63321df5cafdbeba84507201ae5fe6))
* **ios:** stop resolving once a service is resolved or fails to resolve ([#16](https://github.com/inthepocket/react-native-service-discovery/issues/16)) ([a3a371a](https://github.com/inthepocket/react-native-service-discovery/commit/a3a371a7a625d268327bcdb0862156b5ef6e5854))


### Features

* **example:** broadcast mDNS services from the example app ([#23](https://github.com/inthepocket/react-native-service-discovery/issues/23)) ([480cfaf](https://github.com/inthepocket/react-native-service-discovery/commit/480cfaf6b44ae42cf2d22b0ee2ac9dd00a4fb38d))

## [0.2.14](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.13...v0.2.14) (2026-10-14)


### Bug Fixes

* **deps:** patch newly-surfaced high and critical vulnerabilities ([#11](https://github.com/inthepocket/react-native-service-discovery/issues/11)) ([1048de8](https://github.com/inthepocket/react-native-service-discovery/commit/1048de88177fa741b40335905581b6c843db6502))
* **example:** raise gradle heap to 4096m ([#12](https://github.com/inthepocket/react-native-service-discovery/issues/12)) ([7868b0c](https://github.com/inthepocket/react-native-service-discovery/commit/7868b0c2a79e02600e8cb1c589a452bed26ddd17))
* **example:** raise gradle heap to 4096m ([#13](https://github.com/inthepocket/react-native-service-discovery/issues/13)) ([b025eff](https://github.com/inthepocket/react-native-service-discovery/commit/b025efffb5a7c61601e001bf8a04ec71a820328c))

## [0.2.13](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.12...v0.2.13) (2026-10-14)


### Bug Fixes

* **deps:** patch high and critical vulnerabilities ([#10](https://github.com/inthepocket/react-native-service-discovery/issues/10)) ([3c4cdd3](https://github.com/inthepocket/react-native-service-discovery/commit/3c4cdd35d258b593d9c60db32c24e4158889dcbf))

## [0.2.12](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.11...v0.2.12) (2026-09-15)


### Bug Fixes

* **deps:** patch high-severity vulnerabilities ([5755458](https://github.com/inthepocket/react-native-service-discovery/commit/575545813d61912d32b4e12d4f2d46f252aafcb7)), closes [hi#severity](https://github.com/hi/issues/severity)

## [0.2.11](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.10...v0.2.11) (2026-07-27)


### Bug Fixes

* **deps:** cap babel plugin-transform-modules-systemjs resolution below 8.0.0 ([d72293f](https://github.com/inthepocket/react-native-service-discovery/commit/d72293fa030e75c360fa06fe3921ea41bb357b2e))
* **deps:** patch newly-surfaced high-severity vulnerabilities ([51c8f71](https://github.com/inthepocket/react-native-service-discovery/commit/51c8f710121bc3ed748fbbaa6c3ac7d910909652)), closes [hi#severity](https://github.com/hi/issues/severity)

## [0.2.10](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.9...v0.2.10) (2026-07-27)


### Bug Fixes

* **deps:** patch high-severity vulnerabilities ([11372c2](https://github.com/inthepocket/react-native-service-discovery/commit/11372c2a76dd3825498d6d9889172e0f1274be71)), closes [hi#severity](https://github.com/hi/issues/severity)

## [0.2.9](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.8...v0.2.9) (2026-05-11)


### Bug Fixes

* **ci:** bump Node.js version to 22 for builder-bob v0.41 compatibility ([023af74](https://github.com/inthepocket/react-native-service-discovery/commit/023af74aafd784ac758c3841f1a4d04e48d1ae52))
* **deps:** patch high-severity vulnerabilities ([19ae2d5](https://github.com/inthepocket/react-native-service-discovery/commit/19ae2d590037a037d0eaa98d0d0626278482f6c3)), closes [hi#severity](https://github.com/hi/issues/severity)

## [0.2.8](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.6...v0.2.8) (2026-04-16)


### Bug Fixes

* **deps:** patch high-severity vulnerabilities across npm and Ruby dependencies ([4968c04](https://github.com/inthepocket/react-native-service-discovery/commit/4968c045a10c71e5ab36f70443076b859aad4d10)), closes [hi#severity](https://github.com/hi/issues/severity)
* **docs:** correct malformed v0.2.6 changelog header ([3da9e8e](https://github.com/inthepocket/react-native-service-discovery/commit/3da9e8e55b945ff983f54f6e32d49598deb07d94))

## [0.2.6](https://github.com/inthepocket/react-native-service-discovery/compare/v0.2.5...v0.2.6) (2026-04-14)


### Bug Fixes

* **deps:** patch critical vulnerabilities in handlebars and basic-ftp ([f8bbc05](https://github.com/inthepocket/react-native-service-discovery/commit/f8bbc05c1da27cc2e8fd1e3eb199bc0b2e3f0f9c))
* **deps:** upgrade commitlint to v20 to resolve version conflict ([4fcfec4](https://github.com/inthepocket/react-native-service-discovery/commit/4fcfec459d1c1c631c6649d393d11d079005e849))

## <small>0.2.5 (2026-01-23)</small>

* fix(android): add resolve queue to handle NsdManager single-resolve limitation ([9af304d](https://github.com/inthepocket/react-native-service-discovery/commit/9af304d))
* fix(ci): resolve iOS build failures from stale codegen cache ([645b9e5](https://github.com/inthepocket/react-native-service-discovery/commit/645b9e5))
* feat: use bundler in ios setup ([47e19e7](https://github.com/inthepocket/react-native-service-discovery/commit/47e19e7))
* feat(deps): run the example build on macos-15 and update ruby to 3.3 ([608557d](https://github.com/inthepocket/react-native-service-discovery/commit/608557d))

## <small>0.2.4 (2025-12-05)</small>

* chore: perform audit fixes through yarn resolutions ([d52cb4c](https://github.com/inthepocket/react-native-service-discovery/commit/d52cb4c))

## <small>0.2.3 (2025-12-05)</small>

* chore: run audit fix ([9c63769](https://github.com/inthepocket/react-native-service-discovery/commit/9c63769))

## <small>0.2.2 (2025-09-10)</small>

* security: fix CVE-2025-54798 by updating tmp package to ^0.2.4 ([b6cfe93](https://github.com/inthepocket/react-native-service-discovery/commit/b6cfe93))
* chore: change access to public ([3ecc0b9](https://github.com/inthepocket/react-native-service-discovery/commit/3ecc0b9))
* chore: pass with no tests ([bc82107](https://github.com/inthepocket/react-native-service-discovery/commit/bc82107))
* chore: release 0.2.0 ([e10b425](https://github.com/inthepocket/react-native-service-discovery/commit/e10b425))
* chore: release 0.2.1 ([0b3a1ab](https://github.com/inthepocket/react-native-service-discovery/commit/0b3a1ab))
* chore: update changelog config with preset again ([afa9465](https://github.com/inthepocket/react-native-service-discovery/commit/afa9465))
* chore: update release-it changelog config ([4bf1edd](https://github.com/inthepocket/react-native-service-discovery/commit/4bf1edd))
* chore: update release-it to fix some vulnerabilities ([eb3a12a](https://github.com/inthepocket/react-native-service-discovery/commit/eb3a12a))
* chore: upgrade commitlint ([c034ec7](https://github.com/inthepocket/react-native-service-discovery/commit/c034ec7))
* fix: add proper info.plist entries in example app ([7c8af62](https://github.com/inthepocket/react-native-service-discovery/commit/7c8af62))
* docs: add docs ([1403b68](https://github.com/inthepocket/react-native-service-discovery/commit/1403b68))

## <small>0.2.1 (2025-08-04)</small>

* chore: change access to public ([3ecc0b9](https://github.com/inthepocket/react-native-service-discovery/commit/3ecc0b9))
* chore: pass with no tests ([bc82107](https://github.com/inthepocket/react-native-service-discovery/commit/bc82107))
* chore: release 0.2.0 ([e10b425](https://github.com/inthepocket/react-native-service-discovery/commit/e10b425))
* chore: update changelog config with preset again ([afa9465](https://github.com/inthepocket/react-native-service-discovery/commit/afa9465))
* chore: update release-it changelog config ([4bf1edd](https://github.com/inthepocket/react-native-service-discovery/commit/4bf1edd))
* chore: update release-it to fix some vulnerabilities ([eb3a12a](https://github.com/inthepocket/react-native-service-discovery/commit/eb3a12a))
* chore: upgrade commitlint ([c034ec7](https://github.com/inthepocket/react-native-service-discovery/commit/c034ec7))
* fix: add proper info.plist entries in example app ([7c8af62](https://github.com/inthepocket/react-native-service-discovery/commit/7c8af62))
* docs: add docs ([1403b68](https://github.com/inthepocket/react-native-service-discovery/commit/1403b68))
