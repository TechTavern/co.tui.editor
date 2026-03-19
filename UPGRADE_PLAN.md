# TOAST UI Editor Fork Upgrade Plan

Date: March 18, 2026

## Goal

Modernize this fork so it can pass a contemporary security audit and be reused in new projects, while keeping the editor core, plugins, and framework wrappers buildable and publishable.

This plan explicitly includes a migration of `@toast-ui/vue-editor` from Vue 2 to Vue 3.

## Executive Summary

This repo is upgradeable, but it is not a low-effort dependency refresh.

The main work items are:

- Replace the aging repo tooling around npm workspaces, Lerna, Snowpack, Webpack dev server, Jest, TypeScript, and ESLint.
- Upgrade runtime packages with known advisories, especially `dompurify` and `prismjs`.
- Update the wrapper packages to current framework majors.
- Migrate the Vue wrapper from Vue 2 to Vue 3 and remove the unsupported Vue 2 build chain.
- Re-run and repair the existing test, type-check, build, and publish flows.

## Recommended Scope Boundary

This plan assumes the repo moves to a modern support matrix:

- Node.js 20 LTS or 22 LTS
- npm 10+
- TypeScript 5.9.x
- Webpack 5 current
- Rollup 4 current
- Jest 30.x
- React 19.x for the React wrapper
- Vue 3.5.x for the Vue wrapper

This plan also assumes:

- IE 11 support is dropped
- Vue 2 support is dropped from the mainline package
- Legacy browser-only dev flows based on Snowpack and old webpack-dev-server are removed

Trying to preserve Vue 2 and IE-era support while also passing a modern audit will increase cost materially and dilute the value of the upgrade.

## Current Repo Constraints

- Root tooling is anchored on older majors in [package.json](/home/streamweaver/codingprojects/co.tui.editor/package.json#L4).
- Package orchestration still depends on `lerna run` through [scripts/pkg-script.js](/home/streamweaver/codingprojects/co.tui.editor/scripts/pkg-script.js#L66).
- The editor package still uses `snowpack dev` and legacy webpack dev-server configuration in [apps/editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/editor/package.json#L63) and [apps/editor/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/apps/editor/webpack.config.js#L71).
- The React wrapper is pinned to React 17 in [apps/react-editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/react-editor/package.json#L29).
- The Vue wrapper is pinned to Vue 2, `vue-loader@15`, `vue-template-compiler`, and a Vue 2 Snowpack plugin in [apps/vue-editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/package.json#L27).
- The Vue wrapper implementation and typing model are Vue 2-specific in [apps/vue-editor/src/Editor.vue](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/Editor.vue#L4) and [apps/vue-editor/index.d.ts](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/index.d.ts#L1).
- Jest config is based on `ts-jest@26` plus `jest-esm-transformer` in [jest.base.config.js](/home/streamweaver/codingprojects/co.tui.editor/jest.base.config.js#L6).
- GitHub Actions still run on Node 15 in [test.yml](/home/streamweaver/codingprojects/co.tui.editor/.github/workflows/test.yml#L10) and the other workflow files.

## Audit Context

Lockfile-only `npm audit` on March 18, 2026 returned:

- 163 vulnerabilities total
- 15 critical
- 70 high
- 63 moderate
- 15 low

The highest-value direct fixes are concentrated in:

- `dompurify`
- `webpack`
- `webpack-dev-server`
- `lerna`
- `node-fetch`
- `prismjs`
- `rollup`
- `jest`
- `ts-jest`
- Vue 2 build-chain packages

Many findings are dev-tooling findings, but if your audit scans the full repository or CI image, they still need to be remediated.

## Phase Plan

## Phase 0: Lock Scope and Support Matrix

Objective: decide the constraints before any package updates land.

Deliverables:

- Adopt Node 20 or Node 22 as the repo baseline.
- Drop Vue 2 support in the mainline wrapper.
- Drop IE 11 support and remove legacy browser dev flow requirements.
- Decide whether the Vue wrapper stays in the same package name or is versioned as a breaking major under the same package.
- Decide whether all plugins remain in scope for the first modernization release.

Required sign-off items:

- Vue 3 only, no Vue 2 dual support
- No IE 11 support
- Major-version package releases are allowed

## Phase 1: Establish a Clean Baseline

Objective: get the current branch reproducible before changing majors.

Tasks:

- Install the current dependency tree and capture baseline results for:
  - `npm run lint:all`
  - `npm run test:all`
  - `npm run test:types:all`
  - `npm run build:all`
- Record which packages already fail before upgrades.
- Add a short baseline report to the repo or issue tracker.

Acceptance criteria:

- We know what is broken before the first upgrade commit.
- We have a clear starting point for regression checking.

## Phase 2: Remove Legacy Repo Orchestration

Objective: simplify the monorepo before deeper upgrades.

Tasks:

- Remove `lerna` usage from [scripts/pkg-script.js](/home/streamweaver/codingprojects/co.tui.editor/scripts/pkg-script.js#L66).
- Replace `lerna run --scope` with native npm workspaces commands.
- Add explicit root scripts for each workspace or for grouped build/test flows.
- Update any publish workflow that still assumes legacy Lerna behavior.

Expected impact:

- Low code risk
- High audit value because `lerna@3` pulls in a large vulnerable dependency tree

Acceptance criteria:

- No local or CI script depends on `lerna`.
- Root scripts still support package-scoped build/test/typecheck execution.

## Phase 3: Modernize Core Tooling

Objective: move the repo onto a supportable toolchain.

Target packages as of March 18, 2026:

- `typescript` -> 5.9.3
- `webpack` -> 5.105.4
- `webpack-dev-server` -> 5.2.3
- `rollup` -> 4.59.0
- `jest` -> 30.3.0
- `ts-jest` -> 29.4.6
- `eslint` -> current supported major

Tasks:

- Upgrade TypeScript and fix compiler breakage across all packages.
- Upgrade Webpack-related plugins/loaders to versions compatible with current Webpack 5.
- Replace deprecated webpack dev-server options such as those in [apps/editor/webpack.config.js](/home/streamweaver/codingprojects/co.tui.editor/apps/editor/webpack.config.js#L80) and the plugin webpack configs.
- Upgrade Rollup and replace plugins that no longer fit current Rollup APIs.
- Upgrade Jest and replace `jest-esm-transformer` if it blocks Jest 30.
- Revisit the Jest setup for JSDOM packages and snapshot behavior.
- Upgrade ESLint and align parser/plugin versions.

Expected impact:

- Medium to high code churn
- Mostly build and test config changes, not product behavior changes

Acceptance criteria:

- `lint`, `test`, `test:types`, and `build` work on the new Node baseline.
- CI workflows are updated to the same supported Node version.

## Phase 4: Remove Snowpack

Objective: remove abandoned or low-value dev tooling.

Tasks:

- Remove `snowpack` from root and package scripts.
- Remove all `snowpack.config.js` files unless a package still needs a compatible development-only replacement.
- Replace demo/dev flows with one of:
  - webpack-dev-server only
  - Vite for demo-only development
  - static example pages with bundled outputs
- Update docs and README instructions accordingly.

Recommendation:

- Use Webpack only if the goal is minimal disruption.
- Use Vite only for demos/examples, not for published bundles, unless the bundling strategy is intentionally being redesigned.

Acceptance criteria:

- No package uses `snowpack dev`.
- Local demo instructions still exist and work.

## Phase 5: Upgrade Runtime Dependencies in Core Packages

Objective: address the dependencies most likely to matter in shipped artifacts.

Core editor tasks:

- Upgrade `dompurify` in [apps/editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/editor/package.json#L84) and validate sanitization behavior.
- Review whether `@types/dompurify` is still needed once TypeScript is upgraded.
- Recheck all ProseMirror packages together and upgrade them as a set, not one-by-one.
- Re-run markdown/WYSIWYG conversion tests and event tests.

Plugin/runtime tasks:

- Upgrade `prismjs` in the code syntax plugin.
- Revalidate `@toast-ui/chart` compatibility in the chart plugin.
- Revalidate `tui-color-picker` compatibility in the color syntax plugin.
- Revalidate `plantuml-encoder` behavior in the UML plugin.

Acceptance criteria:

- Runtime dependency advisories are removed or explicitly justified.
- Public editor behavior remains stable under the existing tests plus added regression coverage.

## Phase 6: React Wrapper Upgrade

Objective: update the React wrapper to a current supported peer range.

Tasks:

- Change the React peer dependency from React 17 to React 19-compatible ranges in [apps/react-editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/react-editor/package.json#L29).
- Update wrapper build/test dependencies accordingly.
- Validate the class-based wrapper still behaves correctly under modern React.
- Add tests around mount, unmount, event binding, prop-driven `setHeight`, and preview-style updates.

Recommendation:

- Keep the wrapper imperative and minimal for the first pass.
- Do not refactor to hooks unless there is a concrete bug or maintainability problem.

Acceptance criteria:

- Wrapper builds and type-checks against React 19.
- Existing public API remains the same unless a documented breaking change is required.

## Phase 7: Vue 3 Migration

Objective: replace the Vue 2 wrapper with a Vue 3 wrapper on a supported toolchain.

This is the largest single functional migration in the plan.

### Package and Build Changes

Tasks:

- Change the Vue peer dependency from Vue 2 to Vue 3 in [apps/vue-editor/package.json](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/package.json#L27).
- Replace `vue-template-compiler` with `@vue/compiler-sfc`.
- Replace `vue-loader@15` with Vue 3-compatible `vue-loader`.
- Remove `@morgul/snowpack-plugin-vue2`.
- Update Rollup Vue integration to a Vue 3-compatible path.
- Rebuild the wrapper packaging so ESM and CommonJS outputs still publish cleanly.

### Component Migration

Tasks:

- Rewrite [apps/vue-editor/src/Editor.vue](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/Editor.vue#L4) for Vue 3 lifecycle and event patterns.
- Rewrite [apps/vue-editor/src/Viewer.vue](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/Viewer.vue#L4) the same way.
- Replace the Vue 2 mixin in [apps/vue-editor/src/mixin/option.js](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/src/mixin/option.js#L1) with either:
  - a Composition API composable, or
  - a Vue 3 `defineComponent` helper layer
- Replace `destroyed()` with `beforeUnmount` or `unmounted`.
- Verify event forwarding through `emit` still matches the current wrapper contract.

### Typing Migration

Tasks:

- Replace Vue 2 class-based typings in [apps/vue-editor/index.d.ts](/home/streamweaver/codingprojects/co.tui.editor/apps/vue-editor/index.d.ts#L1) with Vue 3 component typings.
- Decide whether to expose:
  - typed component instances with `invoke()` and `getRootElement()`, or
  - a more explicit ref-based API
- Keep the public wrapper API as close as possible to the existing package to reduce consumer churn.

### Consumer Compatibility Strategy

Decision required:

- Option A: release Vue 3 support as the next major of `@toast-ui/vue-editor`
- Option B: create a separate package for Vue 3 and freeze the Vue 2 wrapper on a legacy branch

Recommendation:

- Use Option A unless you have a significant installed base that still requires Vue 2.

Acceptance criteria:

- Wrapper builds on Vue 3.5.x
- Wrapper examples run
- Public editor events are emitted correctly
- The package can be consumed from a fresh Vue 3 app

## Phase 8: CI and Release Pipeline Modernization

Objective: make the repo auditable end-to-end, not just locally buildable.

Tasks:

- Update all GitHub Actions to current `actions/checkout` and `actions/setup-node`.
- Move all workflows from Node 15 to the chosen modern baseline.
- Update publish flows for npm workspace behavior after Lerna removal.
- Recheck docs publishing, wrapper publishing, and CDN publishing paths.
- Decide whether release-only utilities such as `@toast-ui/release-notes` should be removed, replaced, or isolated from audited environments.

Acceptance criteria:

- Pull-request CI runs on supported Node versions.
- Release jobs can still publish the editor and wrappers.

## Phase 9: Documentation and Consumer Upgrade Notes

Objective: make the modernization usable by downstream teams.

Tasks:

- Update all READMEs and install snippets.
- Document the dropped support matrix:
  - Vue 2 removed
  - IE 11 removed
  - Node 15 removed
- Add a migration note for Vue wrapper consumers moving to Vue 3.
- Add a migration note for React consumers if peer ranges change.

Acceptance criteria:

- A new consumer can install the packages using current Node and framework versions without reading the source.

## Suggested Delivery Order

Recommended order if minimizing risk:

1. Phase 0 sign-off
2. Phase 1 baseline
3. Phase 2 remove Lerna
4. Phase 3 core tooling update
5. Phase 4 remove Snowpack
6. Phase 5 runtime dependency upgrades
7. Phase 6 React wrapper upgrade
8. Phase 7 Vue 3 migration
9. Phase 8 CI/release updates
10. Phase 9 docs

Reasoning:

- Repo orchestration and tooling changes affect every package, so they should land before wrapper-specific work.
- Vue 3 migration should happen after the build stack is supportable, not while the repo is still on Vue 2-era tooling.

## Time Estimate

Assuming one engineer familiar with TypeScript and build tooling:

- Baseline, orchestration, and toolchain modernization: 4 to 7 working days
- Runtime and plugin remediation: 3 to 5 working days
- React wrapper refresh: 1 to 2 working days
- Vue 3 migration: 4 to 8 working days
- CI, docs, and release cleanup: 2 to 4 working days

Total expected range:

- 14 to 26 working days

Best case:

- About 2.5 weeks if plugin breakage is light and the Vue wrapper stays simple

Likely case:

- About 3 to 4 weeks

Worst case:

- 5+ weeks if ProseMirror, plugin packaging, or publish workflows need deeper rework

## Risk Register

Highest risks:

- Vue 3 wrapper packaging may require more churn than the wrapper runtime code itself.
- Jest 30 and TypeScript 5.9 can expose previously hidden typing issues in tests.
- Rollup/Webpack plugin compatibility may force substitutions rather than in-place upgrades.
- Some plugins may rely on behavior from older dependencies that now differs subtly.
- Publish and docs workflows may be more fragile than the package builds.

Mitigations:

- Upgrade one layer at a time and keep the repo releasable after each phase.
- Add wrapper smoke tests before changing package peers.
- Validate build outputs from a fresh consumer app for editor, React, and Vue packages.
- Keep Vue migration isolated in its own branch or phase if the rest of the repo must ship earlier.

## Recommended First Milestone

Milestone 1 should not include Vue 3 yet. It should establish a safe foundation:

- Remove Lerna
- Remove Snowpack
- Upgrade Node/TypeScript/Webpack/Rollup/Jest/ESLint
- Fix the core editor and plugin builds/tests
- Update CI

Milestone 2 should focus on framework wrappers:

- React 19 support
- Vue 3 wrapper
- Wrapper docs and release notes

This split lowers risk and gives you a defensible checkpoint for internal audit review.

## Definition of Done

The modernization is complete when:

- `npm ci` works on the chosen modern Node version
- all workspaces can build
- all workspaces can type-check
- the main automated tests pass
- direct runtime advisories are remediated or accepted explicitly
- CI runs on supported Actions and Node versions
- `@toast-ui/react-editor` supports modern React
- `@toast-ui/vue-editor` supports Vue 3
- repo documentation reflects the new compatibility contract
