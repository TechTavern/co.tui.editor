# TOAST UI Editor Fork Upgrade Checklist

Reference plan: [UPGRADE_PLAN.md](/home/streamweaver/codingprojects/co.tui.editor/UPGRADE_PLAN.md)

## Usage

- Mark completed items in sequence.
- Do not start a later phase until the current phase gate is satisfied.
- If a phase uncovers new breakage, add it under that phase before moving on.

## Phase 0: Scope Lock

### Decisions

- [ ] Confirm Node.js baseline: `20.x` or `22.x`
- [ ] Confirm npm baseline: `10+`
- [ ] Confirm Vue 2 support is dropped
- [ ] Confirm Vue 3 is the only supported Vue target
- [ ] Confirm IE 11 support is dropped
- [ ] Confirm major-version package releases are acceptable
- [ ] Confirm all plugins stay in scope for the first modernization release
- [ ] Decide Vue wrapper release strategy:
  - [ ] Same package, next major of `@toast-ui/vue-editor`
  - [ ] Separate Vue 3 package, Vue 2 frozen on legacy branch

### Phase Gate

- [ ] Scope and support matrix approved

## Phase 1: Baseline Current Repo

### Environment

- [ ] Install current dependencies with the existing lockfile
- [ ] Record current Node and npm versions used for the baseline run

### Baseline Commands

- [ ] Run `npm run lint:all`
- [ ] Run `npm run test:all`
- [ ] Run `npm run test:types:all`
- [ ] Run `npm run build:all`

### Baseline Report

- [ ] Record which packages fail before any upgrade work
- [ ] Record whether failures are deterministic or environment-specific
- [ ] Save baseline notes in the repo or issue tracker

### Phase Gate

- [ ] Baseline report captured

## Phase 2: Remove Lerna

### Root Scripts

- [ ] Replace `lerna run --stream` scripts in [package.json](/home/streamweaver/codingprojects/co.tui.editor/package.json)
- [ ] Remove `lerna` dependency from [package.json](/home/streamweaver/codingprojects/co.tui.editor/package.json)
- [ ] Update workspace-aware root scripts for:
  - [ ] lint
  - [ ] test
  - [ ] typecheck
  - [ ] build

### Package Script Router

- [ ] Replace `lerna` invocation in [scripts/pkg-script.js](/home/streamweaver/codingprojects/co.tui.editor/scripts/pkg-script.js)
- [ ] Preserve package-scoped execution for:
  - [ ] editor
  - [ ] react
  - [ ] vue
  - [ ] toastmark
  - [ ] chart
  - [ ] color
  - [ ] code
  - [ ] table
  - [ ] uml

### Verification

- [ ] Run package-scoped lint command
- [ ] Run package-scoped test command
- [ ] Run package-scoped build command

### Phase Gate

- [ ] No local script depends on `lerna`

## Phase 3: Toolchain Modernization

### Node and CI Baseline

- [ ] Add explicit Node version metadata to the repo
- [ ] Update all GitHub Actions to supported action versions
- [ ] Move GitHub Actions from Node 15 to the selected baseline

### TypeScript

- [ ] Upgrade `typescript`
- [ ] Upgrade related type packages as needed
- [ ] Fix new compiler errors across all workspaces
- [ ] Re-run `test:types`

### Webpack

- [ ] Upgrade `webpack`
- [ ] Upgrade `webpack-cli`
- [ ] Upgrade `webpack-dev-server`
- [ ] Upgrade Webpack plugins/loaders to compatible versions
- [ ] Replace deprecated `devServer` options in:
  - [ ] [apps/editor/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/apps/editor/webpack.config.js)
  - [ ] [libs/toastmark/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/libs/toastmark/webpack.config.js)
  - [ ] [plugins/chart/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/plugins/chart/webpack.config.js)
  - [ ] [plugins/code-syntax-highlight/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/plugins/code-syntax-highlight/webpack.config.js)
  - [ ] [plugins/color-syntax/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/plugins/color-syntax/webpack.config.js)
  - [ ] [plugins/table-merged-cell/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/plugins/table-merged-cell/webpack.config.js)
  - [ ] [plugins/uml/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/plugins/uml/webpack.config.js)

### Rollup

- [ ] Upgrade `rollup`
- [ ] Upgrade `@rollup/*` plugins
- [ ] Replace incompatible Rollup plugins if required
- [ ] Verify ESM outputs still publish correctly

### Jest

- [ ] Upgrade `jest`
- [ ] Upgrade `ts-jest`
- [ ] Replace `jest-esm-transformer` if it blocks Jest 30
- [ ] Review `jest.base.config.js`
- [ ] Add `jest-environment-jsdom` explicitly if required by the new Jest setup
- [ ] Fix failing tests and snapshots

### ESLint and Formatting

- [ ] Upgrade `eslint`
- [ ] Upgrade `@typescript-eslint/*`
- [ ] Upgrade React/Vue ESLint plugins as needed
- [ ] Resolve new lint violations

### Verification

- [ ] Run `npm run lint:all`
- [ ] Run `npm run test:all`
- [ ] Run `npm run test:types:all`
- [ ] Run `npm run build:all`

### Phase Gate

- [ ] Repo builds, tests, and type-checks on the new baseline

## Phase 4: Remove Snowpack

### Script Cleanup

- [ ] Remove `snowpack` from root devDependencies
- [ ] Remove `snowpack dev` scripts from:
  - [ ] [apps/editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/editor/package.json)
  - [ ] [apps/react-editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/react-editor/package.json)
  - [ ] [apps/vue-editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/package.json)
  - [ ] [libs/toastmark/package.json](/home/streamweaver/codingprojects/co.tui.editor/libs/toastmark/package.json)
  - [ ] [plugins/chart/package.json](/home/streamweaver/codingprojects/co.tui.editor/plugins/chart/package.json)
  - [ ] [plugins/code-syntax-highlight/package.json](/home/streamweaver/codingprojects/co.tui.editor/plugins/code-syntax-highlight/package.json)
  - [ ] [plugins/color-syntax/package.json](/home/streamweaver/codingprojects/co.tui.editor/plugins/color-syntax/package.json)
  - [ ] [plugins/table-merged-cell/package.json](/home/streamweaver/codingprojects/co.tui.editor/plugins/table-merged-cell/package.json)
  - [ ] [plugins/uml/package.json](/home/streamweaver/codingprojects/co.tui.editor/plugins/uml/package.json)

### Config Cleanup

- [ ] Remove obsolete `snowpack.config.js` files
- [ ] Replace local demo workflow with:
  - [ ] Webpack dev server only
  - [ ] or Vite for demo-only development

### Docs

- [ ] Update README/dev instructions that mention Snowpack

### Phase Gate

- [ ] No package uses Snowpack

## Phase 5: Core Runtime and Plugin Dependency Upgrades

### Editor Core

- [ ] Upgrade `dompurify`
- [ ] Review whether `@types/dompurify` can be removed
- [ ] Re-evaluate all ProseMirror packages as a set
- [ ] Upgrade ProseMirror packages if compatible
- [ ] Re-run editor unit and integration tests
- [ ] Add regression coverage for sanitizer behavior if missing

### Toastmark

- [ ] Upgrade toastmark-local dependencies
- [ ] Verify parser builds and tests pass

### Plugins

- [ ] Upgrade `prismjs` in code syntax plugin
- [ ] Validate chart plugin against current `@toast-ui/chart`
- [ ] Validate color syntax plugin against current `tui-color-picker`
- [ ] Validate UML plugin against current `plantuml-encoder`
- [ ] Rebuild every plugin package
- [ ] Re-run plugin tests

### Audit Check

- [ ] Re-run `npm audit`
- [ ] Record remaining direct runtime advisories
- [ ] Record accepted exceptions, if any

### Phase Gate

- [ ] Direct runtime dependency risk is reduced to acceptable audit level

## Phase 6: React Wrapper Upgrade

### Package Updates

- [ ] Update React peer dependency to a React 19-compatible range
- [ ] Update React devDependencies
- [ ] Re-run wrapper typecheck and build

### Wrapper Validation

- [ ] Validate mount behavior
- [ ] Validate unmount behavior
- [ ] Validate event binding and rebinding
- [ ] Validate `setHeight`
- [ ] Validate `changePreviewStyle`
- [ ] Validate `getInstance()`
- [ ] Validate `getRootElement()`

### Docs

- [ ] Update React wrapper README and examples

### Phase Gate

- [ ] React wrapper works against current supported React

## Phase 7: Vue 3 Migration

### Package Updates

- [ ] Change Vue peer dependency to Vue 3
- [ ] Upgrade `vue-loader`
- [ ] Replace `vue-template-compiler` with `@vue/compiler-sfc`
- [ ] Remove `@morgul/snowpack-plugin-vue2`
- [ ] Update Rollup integration for Vue 3

### Component Rewrite

- [ ] Rewrite [apps/vue-editor/src/Editor.vue](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/Editor.vue)
- [ ] Rewrite [apps/vue-editor/src/Viewer.vue](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/Viewer.vue)
- [ ] Replace [apps/vue-editor/src/mixin/option.js](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/mixin/option.js) with Vue 3-compatible logic
- [ ] Replace Vue 2 lifecycle hooks with Vue 3 lifecycle hooks
- [ ] Confirm event forwarding still matches wrapper expectations

### Typings

- [ ] Rewrite [apps/vue-editor/index.d.ts](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/index.d.ts) for Vue 3 component typings
- [ ] Preserve `invoke()` semantics or document the new API
- [ ] Preserve `getRootElement()` semantics or document the new API

### Consumer Validation

- [ ] Build wrapper package
- [ ] Verify wrapper in a fresh Vue 3 app
- [ ] Validate editor events
- [ ] Validate viewer behavior
- [ ] Validate wrapper refs / exposed instance access

### Docs

- [ ] Update Vue wrapper README
- [ ] Add Vue 2 -> Vue 3 migration notes
- [ ] Update example app to Vue 3

### Release Decision

- [ ] Confirm final package naming/versioning approach

### Phase Gate

- [ ] Vue wrapper works against current supported Vue 3

## Phase 8: CI and Release Pipeline

### CI

- [ ] Update PR workflows for lint, tests, and type-checks
- [ ] Ensure CI uses `npm ci` consistently where appropriate
- [ ] Remove obsolete workflow logic tied to legacy Node versions

### Publish Flows

- [ ] Verify editor publish workflow
- [ ] Verify React wrapper publish workflow
- [ ] Verify Vue wrapper publish workflow
- [ ] Verify CDN publish workflow
- [ ] Verify docs publish workflow

### Release Utilities

- [ ] Review `@toast-ui/release-notes`
- [ ] Replace, isolate, or remove unsupported release-only tooling

### Phase Gate

- [ ] CI and release workflows work on supported tooling

## Phase 9: Documentation and Final Audit Pass

### Documentation

- [ ] Update root README install and dev instructions
- [ ] Update compatibility statements
- [ ] Document dropped support:
  - [ ] Vue 2
  - [ ] IE 11
  - [ ] old Node versions
- [ ] Add upgrade notes for downstream consumers

### Final Verification

- [ ] Run full lint
- [ ] Run full tests
- [ ] Run full type-check
- [ ] Run full build
- [ ] Run final `npm audit`
- [ ] Capture final audit summary

### Release Readiness

- [ ] Confirm package versions
- [ ] Confirm changelog or release notes approach
- [ ] Confirm publish dry run or release candidate plan

### Phase Gate

- [ ] Repo is ready for audit review and release

## Milestone Split

### Milestone 1: Foundation

- [ ] Phase 0 complete
- [ ] Phase 1 complete
- [ ] Phase 2 complete
- [ ] Phase 3 complete
- [ ] Phase 4 complete
- [ ] Phase 5 complete

### Milestone 2: Wrappers

- [ ] Phase 6 complete
- [ ] Phase 7 complete

### Milestone 3: Release Readiness

- [ ] Phase 8 complete
- [ ] Phase 9 complete

## Open Questions

- [ ] Do we need to preserve published CommonJS output shape exactly?
- [ ] Do we need to preserve all current plugin packages in the first release?
- [ ] Is consumer-facing API parity mandatory for the Vue wrapper?
- [ ] Is a temporary legacy branch needed for Vue 2 consumers?
- [ ] Does the audit scope include devDependencies and CI images, or only shipped artifacts?
