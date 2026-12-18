# Changelog

## [4.0.0](https://github.com/twada/espurify/compare/v3.3.0...v4.0.0) (2026-12-18)


### ⚠ BREAKING CHANGES

* We stopped providing prebuilt bundle for browsers. Please build your own by your bundler. We also dropped bower support. Please use npm instead.

### Features

* change default `ecmaVersion` to ES2025 ([eef4b21](https://github.com/twada/espurify/commit/eef4b2132663035d6c2250285813d4a06d2e1e80))
* change default ecmaVersion to ES2025 ([133e8de](https://github.com/twada/espurify/commit/133e8dee508535d11464327a1b5448d7cfd47e13))
* ecmaVersion option to make cloned ast conform to estree spec ([199a3dd](https://github.com/twada/espurify/commit/199a3dd27458cde6370c0bf618860908f3afbb1c))
* **espurify:** `clone` method does not needed any more since `customize` function comes in ([d5e39e4](https://github.com/twada/espurify/commit/d5e39e4c2b90d83706736424de081a33e9dcae06))
* **espurify:** consolidate ponyfills into core-js ([2419585](https://github.com/twada/espurify/commit/241958538a0dd952e8955e3d10829e731227789f))
* **espurify:** define `customize` method to make special function to make clone much more faster ([3f14979](https://github.com/twada/espurify/commit/3f14979aa7aa1b3c2171f12c8278ccde9d88e42b))
* **espurify:** define clone method to make `espurify` function backward-compatible ([1b24888](https://github.com/twada/espurify/commit/1b24888dc7b7814e2e410285c3baec9a0cde8f42))
* **espurify:** expose `cloneWithWhitelist` to deal with non-standard AST trees ([2d5b83f](https://github.com/twada/espurify/commit/2d5b83f4c42f53d0d9f397e0f23359b5bed7c213))
* **espurify:** formalize `delegate` in YieldExpression ([8ef733e](https://github.com/twada/espurify/commit/8ef733edf15b49958265c1a866dd57802eda07c2))
* **espurify:** prepend `type` to whitelist if it does not exist ([af94131](https://github.com/twada/espurify/commit/af9413158f12af40cdbadf155c83ec681b3f60cb))
* **espurify:** support ES2017 types and properties ([c66d13e](https://github.com/twada/espurify/commit/c66d13e0ca7cfdf471314dad637218cc6d7a04a1))
* **espurify:** support ES2018 (for-await-of) ([01bb275](https://github.com/twada/espurify/commit/01bb275c8d3348d5474c12bab2f5ee431667c92f))
* **espurify:** switch to The ESTree Spec to support ES6 ([b9ca486](https://github.com/twada/espurify/commit/b9ca486ed94f149e1f957ff7890899f171add03b))
* introduce `espurify.purifyAst` as an alias of default function ([fa303be](https://github.com/twada/espurify/commit/fa303beae41d534e562706457775e60aad16c272))
* introduce `espurify.purifyAst` as an alias of default function ([ae8aa82](https://github.com/twada/espurify/commit/ae8aa825fdef82a1d4602c2137e16db5ea8913ce))
* provide ecmaVersion option to make cloned AST conform to each annual estree spec ([5cae321](https://github.com/twada/espurify/commit/5cae321b3d0e3f6e760029841442c9e000bb8ffb))
* set default ecmaVersion to 2022 ([0beb16d](https://github.com/twada/espurify/commit/0beb16dcb9bd04b7073f7a2550e31c4f084f67f0))
* support BigInt literals ([610b2d7](https://github.com/twada/espurify/commit/610b2d74af57b57ebb8573d91b11e65b232a71c5))
* support ChainExpression ([5a3f31c](https://github.com/twada/espurify/commit/5a3f31c9cb816c10659b2de862d63621c5e4f0e5))
* support ES2022 ([f80cfb6](https://github.com/twada/espurify/commit/f80cfb6f2cc0a44ea4d971312bb52ce449b4c070))
* support ES2023 and ES2024 ([a03f0b2](https://github.com/twada/espurify/commit/a03f0b2e93c3623010c05e609d7d002e4e877a93))
* support ES2025 ([9e28acb](https://github.com/twada/espurify/commit/9e28acb393ae0e80900b7a373011b6b244e670a7))
* support ES2026 and ES2027 ([#44](https://github.com/twada/espurify/issues/44)) ([334fb86](https://github.com/twada/espurify/commit/334fb8605a4dd847a520636c9fb82660859116b9))
* support exported property of ExportAllDeclaration ([849ab3d](https://github.com/twada/espurify/commit/849ab3d4098bbcc22a4d194b2bfe2ba75babf380))
* support ImportExpression ([ca34a9b](https://github.com/twada/espurify/commit/ca34a9b56b77bd257c66250811437161e3e5ae35))


### Bug Fixes

* avoid concatenating `undefined` array ([15d661f](https://github.com/twada/espurify/commit/15d661fe6a4e71067db2ad06426a450d06e72185))
* **espurify:** avoid cloning private (maybe recursive) props ([501b12b](https://github.com/twada/espurify/commit/501b12bf86816ded4f5183a075a9d08da0ef22bf))
* **espurify:** fix property order of ConditionalExpression ([01c13ad](https://github.com/twada/espurify/commit/01c13adac4ab304c9e5a50bc9bd16f60ad2e872b))
* skip circular references to avoid infinite loop ([adc34d7](https://github.com/twada/espurify/commit/adc34d7abf35cbc275bbe1240d42ae925588f62e)), closes [#9](https://github.com/twada/espurify/issues/9)


### Performance Improvements

* **espurify:** avoid unnecessary array concatenation ([7ddcc84](https://github.com/twada/espurify/commit/7ddcc8430cefd7235923cb03377edd153ee498b4))
* **espurify:** inline cloneProperty function ([f2c240d](https://github.com/twada/espurify/commit/f2c240de92d1bd5d4235c91772ad6bd51d10afb8))
* **espurify:** optimize cloneArray ([2f5bcc5](https://github.com/twada/espurify/commit/2f5bcc58627c89a42d1d20de6838372aa18f0f80))
* **espurify:** reduce number of isArray call ([8b6dbeb](https://github.com/twada/espurify/commit/8b6dbebf4af43a23abf148ac0d13748de276faab))
* **espurify:** reduce number of whitelist lookup ([9c12dc8](https://github.com/twada/espurify/commit/9c12dc8112ebffbc189e61d9d7320a739c310d87))
* **espurify:** skip hasOwnProperty checking on plain object ([4814a49](https://github.com/twada/espurify/commit/4814a491bcbfb61fc52d0ff40144e12e61d410d4))
* **espurify:** tiny optimization using object-assign ponyfill ([a426386](https://github.com/twada/espurify/commit/a4263865809d9a9342590638ebbffa3d33b1d7e2))
* use lastIndexOf since Node gets appended to seen array ([b2ba93f](https://github.com/twada/espurify/commit/b2ba93facde455a1d6d87f9ccb4415c5465d1d0a))
* use Map to manage seen node ([0fe0a9b](https://github.com/twada/espurify/commit/0fe0a9bf0fbc148dda8927c5156a23a8b0299fba))


### Miscellaneous Chores

* drop support for prebuilt bundle and bower ([266670e](https://github.com/twada/espurify/commit/266670edb6249ec2316265bd1845515c1de5f344))

## [3.3.0](https://github.com/estools/espurify/compare/v3.2.0...v3.3.0) (2026-12-18)


### Features

* support ES2026 and ES2027 ([#44](https://github.com/estools/espurify/issues/44)) ([334fb86](https://github.com/estools/espurify/commit/334fb8605a4dd847a520636c9fb82660859116b9))

## [3.2.0](https://github.com/estools/espurify/releases/tag/v3.2.0) (2024-12-23)


#### Features

* [Support ES2025 grammar](https://github.com/estools/espurify/pull/31)
* [Change default `ecmaVersion` to `2025`](https://github.com/estools/espurify/pull/32)


## [3.1.0](https://github.com/estools/espurify/releases/tag/v3.1.0) (2024-07-04)


#### Features

* Support ES2023 and ES2024 ([a03f0b2e](https://github.com/estools/espurify/commit/a03f0b2e93c3623010c05e609d7d002e4e877a93))


## [3.0.0](https://github.com/estools/espurify/releases/tag/v3.0.0) (2022-07-17)


#### Features

* [Provide ecmaVersion option to make cloned AST conform to each annual estree spec](https://github.com/estools/espurify/pull/26)
  * set default ecmaVersion to 2022

* [Introduce `espurify.purifyAst` as an alias of default function](https://github.com/estools/espurify/pull/28/files)

* [Rename all WhiteList to AllowList in favor of more inclusive language](https://github.com/estools/espurify/pull/27)

* [Support ES2022 grammar](https://github.com/estools/espurify/commit/f80cfb6f2cc0a44ea4d971312bb52ce449b4c070)
  * support PropertyDefinition
  * support PrivateIdentifier
  * support StaticBlock

* [Support ES2020 grammar](https://github.com/estools/espurify/pull/21)
  * support ChainExpression
  * support ImportExpression
  * support exported property of ExportAllDeclaration
  * support BigInt literals


#### Breaking Changes

This release will not affect most users immediately. There are three notable changes.

1. `espurify` function is still exported as default but deprecated in favor of named exports aiming ESM era, and will be removed in future major releases. Please use `espurify.purifyAst` instead.

2. `espurify.cloneWithWhitelist` is still exported but deprecated in favor of more inclusive language and will be removed in future major releases. Please use `espurify.cloneWithAllowlist` instead.

3. Some new properties will appear in purified AST and may affect deep-equality of the tree, since default ecmaVersion is changed from 2018 to 2022 which add some properties to existing Nodes.

```diff
-  CallExpression: ['type', 'callee', 'arguments'],
+  CallExpression: ['type', 'callee', 'arguments', 'optional'],
-  ExportAllDeclaration: ['type', 'source'],
+  ExportAllDeclaration: ['type', 'source', 'exported'],
-  Literal: ['type', 'value', 'regex'],
+  Literal: ['type', 'value', 'regex', 'bigint'],
```

To make espurify's behavior same as v2, please use `espurify.customize` function with `ecmaVersion: 2018` option.
```
const purify = espurify.customize({ ecmaVersion: 2018 });
const clonedAst = purify(originalAst);
```


### [2.1.1](https://github.com/estools/espurify/releases/tag/v2.1.1) (2021-03-29)


#### Bug Fixes

* Revert relase [2.1.0](https://github.com/estools/espurify/releases/tag/v2.1.0) since it affects to AST matching logic and breaks [some usecases](https://github.com/unassert-js/unassert/issues/18).


## [2.1.0](https://github.com/estools/espurify/releases/tag/v2.1.0) (2021-03-26)


#### Features

* [Support ES2020 grammar](https://github.com/estools/espurify/pull/21)
  * support ChainExpression
  * support ImportExpression
  * support exported property of ExportAllDeclaration
  * support BigInt literals


### [2.0.1](https://github.com/estools/espurify/releases/tag/v2.0.1) (2019-02-15)


#### Bug Fixes

* [Fix cloning when the same object instance is referenced from multiple nodes (and introduce structural cloning)](https://github.com/estools/espurify/pull/13) by [@papandreou](https://github.com/papandreou)


## [2.0.0](https://github.com/estools/espurify/releases/tag/v2.0.0) (2018-11-23)


#### Breaking Changes

* [Remove core-js dependency](https://github.com/estools/espurify/pull/12) by [@goto-bus-stop](https://github.com/goto-bus-stop)

We drop support of ancient (= before ES6) environments. Please use polyfills by your own.

* [Drop support for prebuilt bundle and bower](https://github.com/estools/espurify/commit/266670edb6249ec2316265bd1845515c1de5f344)

We stopped providing prebuilt bundle for browsers. Please build your own by your bundler. We also dropped bower support. Please use npm instead.


### [1.8.1](https://github.com/estools/espurify/releases/tag/v1.8.1) (2018-07-10)


#### Bug Fixes

* [Deal with circular references in AST](https://github.com/estools/espurify/pull/11)


## [1.8.0](https://github.com/estools/espurify/releases/tag/v1.8.0) (2018-05-10)


#### Features

* [Support ES2018 (i.e. async iteration statement: `for-await-of`)](https://github.com/estools/espurify/pull/10)


## [1.7.0](https://github.com/estools/espurify/releases/tag/v1.7.0) (2017-02-24)


#### Features

* [Support ES2017 types and properties](https://github.com/estools/espurify/pull/8)


### [1.6.1](https://github.com/estools/espurify/releases/tag/v1.6.1) (2017-02-13)


#### Bug Fixes

* fix property order of ConditionalExpression ([01c13ada](https://github.com/estools/espurify/commit/01c13adac4ab304c9e5a50bc9bd16f60ad2e872b))


## [1.6.0](https://github.com/estools/espurify/releases/tag/v1.6.0) (2016-05-25)


#### Features

* [Consolidate ponyfills into core-js](https://github.com/estools/espurify/pull/6)


### [1.5.1](https://github.com/estools/espurify/releases/tag/v1.5.1) (2016-03-28)


### Performance Improvements

* [Improve AST clone performance](https://github.com/estools/espurify/pull/5)


## [1.5.0](https://github.com/estools/espurify/releases/tag/v1.5.0) (2015-12-21)


#### Features

* prepend `type` to whitelist if it does not exist ([af941315](https://github.com/estools/espurify/commit/af9413158f12af40cdbadf155c83ec681b3f60cb))


## [1.4.0](https://github.com/estools/espurify/releases/tag/v1.4.0) (2015-12-18)


#### Features

* [expose `cloneWithWhitelist` to deal with non-standard AST trees](https://github.com/estools/espurify/pull/4)


## [1.3.0](https://github.com/estools/espurify/releases/tag/v1.3.0) (2015-06-05)


#### Features

* add `delegate` to YieldExpression ([8ef733ed](https://github.com/estools/espurify/commit/8ef733edf15b49958265c1a866dd57802eda07c2))


## [1.2.0](https://github.com/estools/espurify/releases/tag/v1.2.0) (2015-04-17)


#### Features

* [performance optimization](https://github.com/estools/espurify/pull/1)


## [1.1.0](https://github.com/estools/espurify/releases/tag/v1.1.0) (2015-04-12)


#### Features

* switch to The ESTree Spec to support ES6 ([b9ca486e](https://github.com/estools/espurify/commit/b9ca486ed94f149e1f957ff7890899f171add03b))


#### Bug Fixes

* avoid cloning private (maybe recursive) props ([501b12bf](https://github.com/estools/espurify/commit/501b12bf86816ded4f5183a075a9d08da0ef22bf))


### [1.0.1](https://github.com/estools/espurify/releases/tag/v1.0.1) (2015-03-06)


* replace Array#indexOf with [indexof module](https://www.npmjs.com/package/indexof) to deal with older browsers ([4ba0bd51](https://github.com/estools/espurify/commit/4ba0bd5155ad657e4beb3338dfcd79e443e40d10))
* ship browser build with npm module too ([47e0cc85](https://github.com/estools/espurify/commit/47e0cc85a5d5b92b281ed80216d6908bed591515))


### Moved repository to estools (2014-11-24)


Moved repository from twada/espurify to estools/espurify.


### [1.0.0](https://github.com/estools/espurify/releases/tag/v1.0.0) (2014-11-01)


The first stable release.


### [0.1.3](https://github.com/estools/espurify/releases/tag/v0.1.3) (2014-08-01)


### [0.1.2](https://github.com/estools/espurify/releases/tag/v0.1.2) (2014-07-22)


### [0.1.1](https://github.com/estools/espurify/releases/tag/v0.1.1) (2014-07-22)


### [0.1.0](https://github.com/estools/espurify/releases/tag/v0.1.0) (2014-07-22)


The first release.
