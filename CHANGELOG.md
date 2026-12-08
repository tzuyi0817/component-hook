# Changelog

## [1.10.0](https://github.com/tzuyi0817/component-hook/compare/v1.9.0...v1.10.0) (2026-12-08)

### Breaking Changes

- **eslint-plugin:** require `oxfmt` >= 0.81.0 ([c621639](https://github.com/tzuyi0817/component-hook/commit/c6216396b1238242267d293dc8eb41014a20886f))
- **oxlint-config:** require `oxlint` >= 1.96.0 ([0a955f2](https://github.com/tzuyi0817/component-hook/commit/0a955f206525002eb0e94dc38eff4a9c60f48a45))

### Features

- **eslint-plugin:** upgrade `eslint-plugin-oxfmt` to v0.35 ([c621639](https://github.com/tzuyi0817/component-hook/commit/c6216396b1238242267d293dc8eb41014a20886f))
- **create-app:** migrate the `react` template to `react-router` v8, which replaces `react-router-dom` ([ab0b2a3](https://github.com/tzuyi0817/component-hook/commit/ab0b2a3ffa67b8978975e62bc31f0a1e85347703))

## [1.9.0](https://github.com/tzuyi0817/component-hook/compare/v1.8.1...v1.9.0) (2026-11-16)

### Breaking Changes

- require Node.js `^22.23.5 || ^24.22.3 || >=26.13.1` ([001b8c4](https://github.com/tzuyi0817/component-hook/commit/001b8c4de38bfe8eba702655a5a54447894fcc09))

### Features

- **pdf-canvas:** add `exportOverlay` to export the added objects as a transparent PNG without the PDF background, with its position on the page ([5f02116](https://github.com/tzuyi0817/component-hook/commit/5f021162ee392ae4a3bde581ae03d53ce523c8db))

### Bug Fixes

- **pdf-canvas:** pass the `crossOrigin` option of `addImage` to the image loader ([5f02116](https://github.com/tzuyi0817/component-hook/commit/5f021162ee392ae4a3bde581ae03d53ce523c8db))
- **create-app:** bump template Node.js to 24.22.3 ([4d7a90d](https://github.com/tzuyi0817/component-hook/commit/4d7a90df36618cc7660f2c728ef3031ee15b6cfe))

## [1.8.1](https://github.com/tzuyi0817/component-hook/compare/v1.8.0...v1.8.1) (2026-11-09)

### Documentation

- **eslint-plugin:** document `package.json` sorting for every formatter, including removing `prettier-plugin-packagejson` for Prettier users ([3628508](https://github.com/tzuyi0817/component-hook/commit/36285088da31b643102a6739afb373b06eab8f2c))

## [1.8.0](https://github.com/tzuyi0817/component-hook/compare/v1.7.0...v1.8.0) (2026-11-09)

### Breaking Changes

- **eslint-plugin:** sort top-level `package.json` keys with `jsonc/sort-keys` and turn off oxfmt's `sortPackageJson`; set `"sortPackageJson": false` in your oxfmt config as well, or remove `prettier-plugin-packagejson` if you use Prettier ([d603622](https://github.com/tzuyi0817/component-hook/commit/d603622e087009e8a7df0488384bdc1ab171899b))
- **eslint-plugin:** require `oxfmt` >= 0.77.0 ([c29b668](https://github.com/tzuyi0817/component-hook/commit/c29b6686f5075a1a25727411fde22e9487c8ddb9))
- **oxlint-config:** require `oxlint` >= 1.92.0 ([d2aa381](https://github.com/tzuyi0817/component-hook/commit/d2aa3818e6ffb51b45b8f2f92a9a7d3c1e874d10))

### Features

- **eslint-plugin:** sort `devEngines`, `workspaces` catalogs and git hooks in `package.json`, and settings in `pnpm-workspace.yaml` ([d603622](https://github.com/tzuyi0817/component-hook/commit/d603622e087009e8a7df0488384bdc1ab171899b))
- **eslint-plugin:** upgrade `eslint-plugin-unicorn` to v79 ([a2eee79](https://github.com/tzuyi0817/component-hook/commit/a2eee7954e4ff1710f9a9aee129ec13cc697804f))
- **eslint-plugin:** upgrade `eslint-plugin-oxfmt` to v0.32 ([cd29474](https://github.com/tzuyi0817/component-hook/commit/cd294743272d8ce030ef3b824f526518e56a365a))
- **create-app:** turn off oxfmt's `sortPackageJson` in templates so `package.json` keeps the order ESLint sorts ([d603622](https://github.com/tzuyi0817/component-hook/commit/d603622e087009e8a7df0488384bdc1ab171899b))

### Bug Fixes

- **create-app:** format the `react` template `index.html` like `oxfmt` does ([c58e686](https://github.com/tzuyi0817/component-hook/commit/c58e686f93f962dc0853386a09aca9d857cbb748))

## [1.7.0](https://github.com/tzuyi0817/component-hook/compare/v1.6.0...v1.7.0) (2026-10-23)

### Breaking Changes

- require Node.js `^22.23.4 || ^24.22.1 || >=26.12.1` ([e068c1a](https://github.com/tzuyi0817/component-hook/commit/e068c1a6bd28285f0fb9d9122a9595c18933d17d))

### Features

- **eslint-plugin:** upgrade `eslint-plugin-jsdoc` to v65 ([5804709](https://github.com/tzuyi0817/component-hook/commit/58047096b2ba29108607a443b63180172cf0203b))
- **create-app:** add `--write` to `sync-template` ([971b369](https://github.com/tzuyi0817/component-hook/commit/971b369a586ffa1b50603cdfa2b8d9f138582eb7))
- **create-app:** add `sync-template` check script ([b567be0](https://github.com/tzuyi0817/component-hook/commit/b567be060e0d2d16ce4127ec244ca4cd7dd2ca52))
- **create-app:** upgrade `msw` to v3 in `react` template ([72f898a](https://github.com/tzuyi0817/component-hook/commit/72f898a4e1f1d4e186b18d2b0dd14c3c6828a3b7))
- **create-app:** update `vue` template ([83b8630](https://github.com/tzuyi0817/component-hook/commit/83b86306a57df421e2c9ca633fe2c4d1b8fa2ecf))
- **create-app:** switch templates from `prettier` to `oxfmt` ([7634a68](https://github.com/tzuyi0817/component-hook/commit/7634a68a01b514752bc2a306c5b5c1797dac3e91))

### Bug Fixes

- **create-app:** lowercase the doctype in the `vue` template like `oxfmt` does ([682f15e](https://github.com/tzuyi0817/component-hook/commit/682f15e372d5909f038d45b4e33d72ea0a42afe6))
- **create-app:** bump template Node.js to 24.22.1 ([601e6c7](https://github.com/tzuyi0817/component-hook/commit/601e6c73e658ae242f8f4f1e6c0ab3893a69a640))
- **create-app:** point `oxfmt` tailwind sorting at the template stylesheet ([1221dee](https://github.com/tzuyi0817/component-hook/commit/1221deee1a749cc40f4d04bbc75e0441a1ad2669))
- **create-app:** normalize whitespace in `react` template build-time assertion ([3c6e82b](https://github.com/tzuyi0817/component-hook/commit/3c6e82b84531735593f409d585f4ebdd7463e62e))
- **create-app:** migrate template build config to `vite` 8 ([579cfe7](https://github.com/tzuyi0817/component-hook/commit/579cfe7a0f911d7a0fad96e0bc51b80e5bc7fadf))

## [1.6.0](https://github.com/tzuyi0817/component-hook/compare/v1.5.1...v1.6.0) (2026-10-06)

### Features

- **oxlint-config:** add oxlint config derived from `@component-hook/eslint-plugin` presets ([37adc6a](https://github.com/tzuyi0817/component-hook/commit/37adc6ae305529ee098649187eb9f4e7186fa562))
- **eslint-plugin:** add `oxfmt` config ([bc5d157](https://github.com/tzuyi0817/component-hook/commit/bc5d1577923b29e2b6620e4a8b19ad0058f06ebf))
- **eslint-plugin:** sort `noUncheckedSideEffectImports` in tsconfig and `devEngines` in package.json ([73ce3ba](https://github.com/tzuyi0817/component-hook/commit/73ce3bacd7c1073056458f534cf8b5ff3078a622))
- **create-app:** upgrade `pinia` to v4 in `vue` template ([a51bf32](https://github.com/tzuyi0817/component-hook/commit/a51bf3251f1ae52505afb260cfef4cc79f6640a4))

### Bug Fixes

- **eslint-plugin:** publish esm only, cjs bundle could not load esm-only plugins ([956f5e8](https://github.com/tzuyi0817/component-hook/commit/956f5e89201fa71a839f159651ba39850c9eee6f))
- **eslint-plugin:** use registered plugin prefixes in dts rules ([3b2b57e](https://github.com/tzuyi0817/component-hook/commit/3b2b57ebbbea234c8a2d85bea3295678777adb1c))
- **eslint-plugin:** relax declaration file rules after import config ([560682f](https://github.com/tzuyi0817/component-hook/commit/560682f16aca7be1510fce8856e332ca6ce26862))
- **docs:** brief white screen that appears when switching themes ([44d41b8](https://github.com/tzuyi0817/component-hook/commit/44d41b8f086703697809258ac50c091d0cc1bf31))

## [1.5.1](https://github.com/tzuyi0817/component-hook/compare/v1.5.0...v1.5.1) (2026-08-10)

### Features

- **eslint-plugin:** upgrade `eslint-plugin-unicorn` to v73 ([f8e7c56](https://github.com/tzuyi0817/component-hook/commit/f8e7c560ffcb2e31524e62b1e274cb1c1bd427b2))
- **eslint-plugin:** upgrade `eslint-plugin-jsdoc` to v64 ([ca53cf5](https://github.com/tzuyi0817/component-hook/commit/ca53cf53a76b72c9f312cef673a36df7e75051b8))

### Bug Fixes

- **picker, pdf-canvas:** packaging results in unnecessary types ([6e362bb](https://github.com/tzuyi0817/component-hook/commit/6e362bb151383fcd2b554236848c4ddedc01b36a))
- **picker, pdf-canvas:** externalize `react` subpath imports in the react build ([4e73885](https://github.com/tzuyi0817/component-hook/commit/4e73885d741814d1f5c15ba6a589e6456173637d))
- **eslint-plugin:** disable `unicorn/no-top-level-side-effects` in markdown ([5a851bc](https://github.com/tzuyi0817/component-hook/commit/5a851bce278a1ef5110661c7a252f546960df7b8))
- **eslint-plugin:** disable unnecessary unicorn rules ([524e6b6](https://github.com/tzuyi0817/component-hook/commit/524e6b6f12511ac21598afe4b35a72fd53b91f71))

## [1.5.0](https://github.com/tzuyi0817/component-hook/compare/v1.4.4...v1.5.0) (2026-07-10)

### Breaking Changes

- require Node.js `^22.23.1 || ^24.18.0 || >=26.3.0` ([af251a4](https://github.com/tzuyi0817/component-hook/commit/af251a4e745870099410bfea3560a124feb61e96))

### Features

- **eslint-plugin:** react components turns off the `unicorn/no-anonymous-default-export` rule ([d4c98f7](https://github.com/tzuyi0817/component-hook/commit/d4c98f7f4c5efba4b98a8df584c48ffd761d4fce))
- **eslint-plugin:** upgrade `eslint-plugin-unicorn` to v69 ([191da5d](https://github.com/tzuyi0817/component-hook/commit/191da5ddeb23c08413984f2d8489bbd4a23b9834))
- **eslint-plugin:** upgrade `eslint-plugin-jsdoc` to v63 ([556531c](https://github.com/tzuyi0817/component-hook/commit/556531c2b215da78b9f0acd2970eba0dab722155))
- **eslint-plugin:** upgrade `@eslint/markdown` to v8 ([794c5e2](https://github.com/tzuyi0817/component-hook/commit/794c5e263b74215594cfd5947b05448fbcfd8b14))
- **eslint-plugin:** upgrade `eslint-plugin-sonarjs` to v4 ([000edcd](https://github.com/tzuyi0817/component-hook/commit/000edcd3aa220a0f4f5fdf9c339bde9776b71ecb))
- **eslint-plugin:** upgrade `eslint-plugin-security` to v4 ([67716d4](https://github.com/tzuyi0817/component-hook/commit/67716d442912eeea8128eae15aa67490583c10ed))
- **eslint-plugin:** upgrade `eslint-plugin-jsonc` to v3 ([43ca86d](https://github.com/tzuyi0817/component-hook/commit/43ca86d6303905b2462b3d53f15a76b429403a5d))
- **eslint-plugin:** upgrade `jsonc-eslint-parser` to v3 ([aeb0bdc](https://github.com/tzuyi0817/component-hook/commit/aeb0bdcf1655c8cebec77ed10200583a2a5bc21f))
- **create-app:** update `react` template ([0f41578](https://github.com/tzuyi0817/component-hook/commit/0f41578d9c9dce38fddae28c2e7b7e27bd8673c4))
- **create-app:** update `vue` template ([7864cda](https://github.com/tzuyi0817/component-hook/commit/7864cda2d25c1a7209ec41a266a2f00874e7dc40))
- **create-app:** upgrade `i18next` to v26 in `react` template ([4035292](https://github.com/tzuyi0817/component-hook/commit/4035292fa59ed51cb2f831fcb29185df81189a1a))
- **create-app:** upgrade `react-i18next` to v17 in `react` template ([72aa5e6](https://github.com/tzuyi0817/component-hook/commit/72aa5e695807e0b9ed8509f5695c7432a966a9f5))

## [1.4.4](https://github.com/tzuyi0817/component-hook/compare/v1.4.3...v1.4.4) (2026-02-24)

### Bug Fixes

- **pdf-canvas:** add an error to open encrypted pdf ([575cfe3](https://github.com/tzuyi0817/component-hook/commit/575cfe3502f2d38e3f1f4c4c7d47aa6ab2946826))

## [1.4.3](https://github.com/tzuyi0817/component-hook/compare/v1.4.2...v1.4.3) (2026-02-13)

### Features

- **eslint-plugin:** adjust ts rules ([3189623](https://github.com/tzuyi0817/component-hook/commit/31896232b6c062586a11e4ab46afaf072f7ea878))
- **eslint-plugin:** add restricted syntax ([6ebf527](https://github.com/tzuyi0817/component-hook/commit/6ebf52785532c095c46f1931d20f62d81b4659c0))

### Bug Fixes

- **eslint-plugin:** jsonc exports sort order move `import` condition before `require` ([55a97f1](https://github.com/tzuyi0817/component-hook/commit/55a97f187fb6eea105e963d635cdfeaaf369aff6))

## [1.4.2](https://github.com/tzuyi0817/component-hook/compare/v1.4.1...v1.4.2) (2026-01-14)

### Features

- **create-app:** update share template ([427c0d1](https://github.com/tzuyi0817/component-hook/commit/427c0d1e6c1455f187570baf1fe16b37d73545d3))
- **eslint-plugin:** upgrade `eslint-plugin-jsdoc` to v62 ([15136c3](https://github.com/tzuyi0817/component-hook/commit/15136c3c05a4621e85045224fb0db92802434947))

## [1.4.1](https://github.com/tzuyi0817/component-hook/compare/v1.4.0...v1.4.1) (2026-01-12)

### Features

- **create-app:** add choose CI/CD prompt ([1dd895b](https://github.com/tzuyi0817/component-hook/commit/1dd895b2c66c118e073feadc860fa78159f1429f))

### Bug Fixes

- **create-app:** path argument received undefined ([d9016ae](https://github.com/tzuyi0817/component-hook/commit/d9016ae3094cbaf51925f5a8f305e1b20a2eb4f5))

## [1.4.0](https://github.com/tzuyi0817/component-hook/compare/v1.3.2...v1.4.0) (2026-01-09)

### Features

- **eslint-plugin:** adjust import config rules ([e027136](https://github.com/tzuyi0817/component-hook/commit/e027136ba1faaf925917cb0bd809619b666e2857))
- **eslint-plugin:** yaml config ([bdb1d95](https://github.com/tzuyi0817/component-hook/commit/bdb1d95164f4d4fb38f6e3f9669b7de8e1fe71ad))
- **eslint-plugin:** jsonc config ([6b30cf1](https://github.com/tzuyi0817/component-hook/commit/6b30cf117ba18814dff106956020cede380c01c2))

### Bug Fixes

- **create-app:** errors that occurred when Git was not configured ([5393a1e](https://github.com/tzuyi0817/component-hook/commit/5393a1e8cbf78046465092a70a3ec2fd71319b4b))

## [1.3.2](https://github.com/tzuyi0817/component-hook/compare/v1.3.1...v1.3.2) (2025-12-22)

### Bug Fixes

- **pdf-canvas:** file is converted to an arrayBuffer on web worker ([3509874](https://github.com/tzuyi0817/component-hook/commit/3509874b9bd99b8b0792ab92a3cd65860489d0d8))

## [1.3.1](https://github.com/tzuyi0817/component-hook/compare/v1.3.0...v1.3.1) (2025-12-15)

### Features

- **pdf-canvas:** remove canvas data format saving ([c728ad8](https://github.com/tzuyi0817/component-hook/commit/c728ad8786f8935495b5556f66ecf51e0bdfea60))

## [1.3.0](https://github.com/tzuyi0817/component-hook/compare/v1.2.2...v1.3.0) (2025-11-27)

### Features

- **pdf-canvas:** `loadFile` format of the returned data has been changed to File ([c2be4ef](https://github.com/tzuyi0817/component-hook/commit/c2be4ef5692c1ebe6150cc4c051fc302731dc4ab))

## [1.2.2](https://github.com/tzuyi0817/component-hook/compare/v1.2.1...v1.2.2) (2025-11-21)

### Features

- **pdf-canvas:** added expose `setActiveFabric` ([f4e2e77](https://github.com/tzuyi0817/component-hook/commit/f4e2e7752ab3c03ef4ed56887ba2941d5c79114b))
- **pdf-canvas:** improve performance using pdfjs in web worker ([3f558d8](https://github.com/tzuyi0817/component-hook/commit/3f558d854b937ac1b6e503447e12d64e88ca32a7))
- **create-app:** update `vue` template ([2802a41](https://github.com/tzuyi0817/component-hook/commit/2802a4188466a62485551654b513c14eecde2adf))
- **create-app:** update `react` template ([f22fe5c](https://github.com/tzuyi0817/component-hook/commit/f22fe5c358de4297cae5e0eaca0e7d98e45e8954))

### Bug Fixes

- **pdf-canvas:** use `loadFile` function to render image ([5a5d619](https://github.com/tzuyi0817/component-hook/commit/5a5d619f08495100ed3c83b10abd77291019398b))

## [1.2.1](https://github.com/tzuyi0817/component-hook/compare/v1.2.0...v1.2.1) (2025-11-13)

### Bug Fixes

- **picker:** offset Y is set using a CSS variable to avoid unnecessary duplicate rendering ([b775b33](https://github.com/tzuyi0817/component-hook/commit/b775b33049cbf72846c8ee786596ac25ec2d7179))

## [1.2.0](https://github.com/tzuyi0817/component-hook/compare/v1.1.5...v1.2.0) (2025-11-12)

### Features

- **picker:** remove the picker popup for greater flexibility in component usage

### Bug Fixes

- **eslint-plugin:** disable some unicorn rules and allow `return` in vue computed ([232b3d8](https://github.com/tzuyi0817/component-hook/commit/232b3d889aca3d41074bc1cceb40071f48da0ea8))

## [1.1.5](https://github.com/tzuyi0817/component-hook/compare/v1.1.4...v1.1.5) (2025-08-28)

### Features

- **picker:** bump dependency `react` and `react-dom` to v19.1.1 ([1736a89](https://github.com/tzuyi0817/component-hook/commit/1736a89ac3dd064d40208d98c197f788fbfc07b4))
- **pdf-canvas:** bump dependency `react` and `react-dom` to v19.1.1 ([1736a89](https://github.com/tzuyi0817/component-hook/commit/1736a89ac3dd064d40208d98c197f788fbfc07b4))

## [1.1.4](https://github.com/tzuyi0817/component-hook/compare/v1.1.3...v1.1.4) (2025-08-27)

### Features

- **eslint-plugin:** enable javascript and typescript more rules ([b5620ef](https://github.com/tzuyi0817/component-hook/commit/b5620ef008c44d36a830036e0df31a07c4d94d89))
- **eslint-plugin:** upgrade `eslint-plugin-unicorn` to v60 ([3d84322](https://github.com/tzuyi0817/component-hook/commit/3d8432276246c80d5fb988665ccaee3e7168489a))
- **eslint-plugin:** enable `unicorn/no-useless-error-capture-stack-trace` and `unicorn/prefer-class-fields` rules

## [1.1.3](https://github.com/tzuyi0817/component-hook/compare/v1.1.2...v1.1.3) (2025-07-17)

### Features

- **eslint-plugin:** disabled `vue/no-ref-as-operand` ([1841ef1](https://github.com/tzuyi0817/component-hook/commit/1841ef191d5134f38f632e9594e5a70912819de6))
- **eslint-plugin:** replace `eslint-plugin-markdown` with `@eslint/markdown` ([da5f554](https://github.com/tzuyi0817/component-hook/commit/da5f554aa68b6ac408dd49e73a002d6224256374))
- **create-app:** add `react` template ([64f8784](https://github.com/tzuyi0817/component-hook/commit/64f8784fed17e96b5ea3609233757dbcaf8885da))

## [1.1.2](https://github.com/tzuyi0817/component-hook/compare/v1.1.1...v1.1.2) (2025-07-01)

### Features

- **create-app:** adjust `template-vue` folder structure
- **eslint-plugin:** add `eslint-plugin-jsdoc` config ([7000f0c](https://github.com/tzuyi0817/component-hook/commit/7000f0c42f1a0003427dc8e592330aadc1c16d6b))

## [1.1.1](https://github.com/tzuyi0817/component-hook/compare/v1.1.0...v1.1.1) (2025-05-15)

### Features

- **create-app:** adjust `template-vue` folder structure ([9e47e44](https://github.com/tzuyi0817/component-hook/commit/9e47e44837a7d4235855e90e5895d5ffdf564ef3))
- **eslint-plugin:** upgrade `eslint-plugin-unicorn` to v59 ([8e18470](https://github.com/tzuyi0817/component-hook/commit/8e184700ab91b03db80d983c84bcdc055481a326))

### Bug Fixes

- **eslint-plugin:** `allow-default-export` files ([70d8a54](https://github.com/tzuyi0817/component-hook/commit/70d8a543ca380bae97fbe502409f7680f824d85f))

## [1.1.0](https://github.com/tzuyi0817/component-hook/compare/v1.0.4...v1.1.0) (2025-04-17)

### Breaking Changes

- **pdf-canvas:** adjusted the usage of `loadFile`, please visit: [Official Docs](https://tzuyi0817.github.io/component-hook/#/component/vue-pdf-canvas)

### Features

- **pdf-canvas:** added `emits` to components and adjusted the drop placement to be more accurate ([c9dfaa9](https://github.com/tzuyi0817/component-hook/commit/c9dfaa9e02c3709c6cd1577233c117d11ae1a120))
- **pdf-canvas:** added the `expose` of `copy` and `delete` fabric ([9fcf71a](https://github.com/tzuyi0817/component-hook/commit/9fcf71a586ade3fb63844f90c83572c874840350))
- **eslint-plugin:** adjust `sort-import` rule ([d29c7e4](https://github.com/tzuyi0817/component-hook/commit/d29c7e48cac948de294a5960a60fe45427647424))

## [1.0.4](https://github.com/tzuyi0817/component-hook/compare/v1.0.3...v1.0.4) (2025-04-05)

### Bug Fixes

- **picker:** adjust header layout ([0ebc1de](https://github.com/tzuyi0817/component-hook/commit/0ebc1de29fdcd3886e58b57a998d203b2f2622de))
- **pdf-canvas:** drop `dataTransfer` get error data ([0ebc1de](https://github.com/tzuyi0817/component-hook/commit/0ebc1de29fdcd3886e58b57a998d203b2f2622de))

## [1.0.3](https://github.com/tzuyi0817/component-hook/compare/v1.0.2...v1.0.3) (2025-03-24)

### Bug Fixes

- **eslint-plugin:** cannot find module `eslint-config-prettier` ([942de76](https://github.com/tzuyi0817/component-hook/commit/942de76a9db9fc8184d1f0168e78498d00d920d9))

## [1.0.2](https://github.com/tzuyi0817/component-hook/compare/v1.0.1...v1.0.2) (2025-03-17)

### Features

- **picker:** automatic derivation `values` ​​type ([790cd83](https://github.com/tzuyi0817/component-hook/commit/790cd83e72e615edaef522bbafca1e09090a7029))
- **eslint-plugin:** add `eslint-plugin-de-morgan` ([40905b1](https://github.com/tzuyi0817/component-hook/commit/40905b1ff5e09e813ce8bec6ad244bbe72100f48))
- **eslint-plugin:** upgrade `eslint-plugin-unicorn` to v57 ([a1ca65a](https://github.com/tzuyi0817/component-hook/commit/a1ca65adbee754994ae86b3afb0a400ce9bee94d))
- **eslint-plugin:** enable `unicorn/consistent-date-clone` and `unicorn/no-instanceof-builtins` ([f93439e](https://github.com/tzuyi0817/component-hook/commit/f93439edea30a96acda38afb5ea1b78285682dee))
- **eslint-plugin:** upgrade `eslint-plugin-vue` to v10 ([7f1dff0](https://github.com/tzuyi0817/component-hook/commit/7f1dff0cdf9fef85dd6942937700e5a7b9d2a027))

## [1.0.1](https://github.com/tzuyi0817/component-hook/compare/v1.0.0...v1.0.1) (2025-02-07)

### Bug Fixes

- **picker:** pass in empty `columns` to prevent foolproofing ([3e5f077](https://github.com/tzuyi0817/component-hook/commit/3e5f0776e342b38c141967a8be6a8f5b74e143f0))

## [1.0.0](https://github.com/tzuyi0817/component-hook/compare/v0.2.5...v1.0.0) (2025-02-06)

### Breaking Changes

- **picker:** adjusted the usage of components, please visit: [Official Docs](https://tzuyi0817.github.io/component-hook/#/component/vue-picker)

### Features

- **picker:** add `date-picker` and `time-picker` component

## [0.2.5](https://github.com/tzuyi0817/component-hook/compare/v0.2.4...v0.2.5) (2025-01-15)

### Features

- **create-app:** add `create-app` cli

## [0.2.4](https://github.com/tzuyi0817/component-hook/compare/v0.2.3...v0.2.4) (2024-12-20)

### Features

- **docs:** optimize syntax highlighting display

### Bug Fixes

- **picker:** customize class names to avoid being overwritten ([afc752d](https://github.com/tzuyi0817/component-hook/commit/afc752d72f10916364d56130b6d4d816dc33acd4))
- **eslint-plugin:** allow default export for farm.ts ([d74d943](https://github.com/tzuyi0817/component-hook/commit/d74d943153fb473fc298b57b9458288b648f85e2))

## [0.2.3](https://github.com/tzuyi0817/component-hook/compare/v0.2.2...v0.2.3) (2024-12-06)

### Bug Fixes

- **pdf-canvas:** because the cdn `pdf.worker` of `pdfjs-dist` does not support the latest version, it falls back to v4.8.69 ([3558f07](https://github.com/tzuyi0817/component-hook/commit/3558f071702ab47e1507885af5ae6b085f0c2228))

## [0.2.2](https://github.com/tzuyi0817/component-hook/compare/v0.2.1...v0.2.2) (2024-12-05)

### Features

- **eslint-plugin:** upgrade `eslint-plugin-testing-library` to v7 ([a3dac01](https://github.com/tzuyi0817/component-hook/commit/a3dac01d9647e93ddd093f4517d0c45da25f355f))
- **eslint-plugin:** upgrade `eslint-plugin-sonarjs` to v3 ([d6c8cb2](https://github.com/tzuyi0817/component-hook/commit/d6c8cb2a33f19eec2b4d66a70508c21b16f2f739))

## [0.2.1](https://github.com/tzuyi0817/component-hook/compare/v0.2.0...v0.2.1) (2024-11-20)

### Features

- **docs:** add react demo demonstration

## [0.2.0](https://github.com/tzuyi0817/component-hook/compare/v0.1.6...v0.2.0) (2024-11-15)

### Features

- **eslint-plugin:** upgrade `eslint-plugin-playwright` to v2 ([aabd4e3](https://github.com/tzuyi0817/component-hook/commit/aabd4e3fff5a63f8fdea669530c7076c1d3a877d))
- **picker:** add `React` picker component
- **pdf-canvas:** add `React` pdf-canvas component

## [0.1.6](https://github.com/tzuyi0817/component-hook/compare/v0.1.5...v0.1.6) (2024-10-25)

### Features

- **eslint-plugin:** add `eslint-plugin-unicorn` ([d9b4d78](https://github.com/tzuyi0817/component-hook/commit/d9b4d78d65e0a1db8d84fffbab7897fe7ad164d0))
- **eslint-plugin:** upgrade `eslint-plugin-react-hooks` to v5 ([65c68b8](https://github.com/tzuyi0817/component-hook/commit/65c68b88f060fd12eb03bd8dc9d4e4515f034957))

## [0.1.5](https://github.com/tzuyi0817/component-hook/compare/v0.1.4...v0.1.5) (2024-10-04)

### Features

- **eslint-plugin:** add `eslint-plugin-eslint-comments` ([1568493](https://github.com/tzuyi0817/component-hook/commit/15684937ac1a85034bafb026b78d373d1f69b7d9))

## [0.1.4](https://github.com/tzuyi0817/component-hook/compare/v0.1.3...v0.1.4) (2024-09-16)

### Features

- **eslint-plugin:** ignores config add `**/playwright-report` ([3c68e07](https://github.com/tzuyi0817/component-hook/commit/3c68e07cf319017cd4ba3a39e683d216ac4e23a3))
- **eslint-plugin:** upgrade sonarjs config to v2 ([1c3fe33](https://github.com/tzuyi0817/component-hook/commit/1c3fe331d5d1ca45100f8c77e784320ca44ebf87))

## [0.1.3](https://github.com/tzuyi0817/component-hook/compare/v0.1.2...v0.1.3) (2024-08-29)

### Bug Fixes

- **eslint-plugin:** extract prettier config to solve the problem of reference order ([3b13997](https://github.com/tzuyi0817/component-hook/commit/3b1399720add01929db516cd7138741c655ea0b0))
- **pdf-canvas:** revise css units calculation method ([bfa7ac6](https://github.com/tzuyi0817/component-hook/commit/bfa7ac6ffbed6c413095e95c3802fee6272756ec))

## [0.1.2](https://github.com/tzuyi0817/component-hook/compare/v0.1.1...v0.1.2) (2024-08-16)

### Features

- **eslint-plugin:** a opinionated ESLint config preset for `JavaScript`, `TypeScript`,`Vue`, and `Prettier`
- **docs:** add eslint-plugin demo demonstration

## [0.1.1](https://github.com/tzuyi0817/component-hook/compare/v0.1.0...v0.1.1) (2024-07-05)

### Features

- **pdf-canvas:** rendering PDF documents onto a canvas with `Vue 3` component
- **docs:** add picker and pdf-canvas demo demonstration

## [0.1.0](https://github.com/tzuyi0817/component-hook/compare/6b1558a9b0de1202d3c306ebd808836e65f65f06...v0.1.0) (2024-06-21)

### Features

- **picker:** picker component with `Vue 3`

### Bug Fixes

- **picker:** after bundle css was missing ([#1](https://github.com/tzuyi0817/component-hook/issues/1)) ([25b1f05](https://github.com/tzuyi0817/component-hook/commit/25b1f05078cd04476252ddd011ea483774dc0fc4))
