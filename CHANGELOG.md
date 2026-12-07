# Changelog

## 🚀 Release `@addon-core/storage` v0.8.8 (2026-12-07)


### 📦 Dependencies

* update dependencies ([d8d6e44](https://github.com/addon-stack/storage/commit/d8d6e4468a39ff56d255e0d2806d51a824942998))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 1

## 🚀 Release `@addon-core/storage` v0.8.7 (2026-12-01)


### 📦 Dependencies

* update dependencies ([e47feaa](https://github.com/addon-stack/storage/commit/e47feaa1ad2d43016059994e451b18ef2b22681a))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 1

## 🚀 Release `@addon-core/storage` v0.8.6 (2026-11-16)


### 📦 Dependencies

* update dependencies ([cf7abd7](https://github.com/addon-stack/storage/commit/cf7abd799f4a30427719e78003d9687a53b5c5c5))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 1

## 🚀 Release `@addon-core/storage` v0.8.5 (2026-11-05)


### 📦 Dependencies

* update dependencies ([ea8805a](https://github.com/addon-stack/storage/commit/ea8805afb51d68046775d29cac14cc95ffaeae2d))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 1

## 🚀 Release `@addon-core/storage` v0.8.4 (2026-10-26)


### 📦 Dependencies

* update dependencies ([0220aec](https://github.com/addon-stack/storage/commit/0220aece888c0c8699f286891056b1d7a293bbad))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 1

## 🚀 Release `@addon-core/storage` v0.8.3 (2026-10-14)


### 📦 Dependencies

* update dependencies ([b5ed378](https://github.com/addon-stack/storage/commit/b5ed378e7d1e488c8f62b81ca3485c917602dcaf))




### 🤖 CI

* **release:** add deps type and skip ci version bumps ([9a9e9bb](https://github.com/addon-stack/storage/commit/9a9e9bb9e617132fc5242af55514f74739014e03))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 3

## 🚀 Release `@addon-core/storage` v0.8.2 (2026-10-13)


### 🐛 Bug Fixed

* **deps:** preserve release parser during lockfile updates ([8918a5b](https://github.com/addon-stack/storage/commit/8918a5be7c6ed4ad7d415aca7c081e03d84529c9))


* **deps:** update dependencies ([755ce00](https://github.com/addon-stack/storage/commit/755ce00fcdff5da95abd2fdfaa3a7b6314b8c2c5))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 2

## 🚀 Release `@addon-core/storage` v0.8.1 (2026-10-13)


### 🤖 CI

* **deps:** automate weekly dependency updates with Renovate ([32df2f8](https://github.com/addon-stack/storage/commit/32df2f8572dfc9f8c01138d47cdd09534f817ef1))


* update action runtimes and pin Ubuntu runners ([d34995f](https://github.com/addon-stack/storage/commit/d34995f8cb08908a657170ec40324af674d3b9a4))





### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 3

## 🚀 Release `@addon-core/storage` v0.8.0 (2026-09-23)

### 💥 Breaking Changes

* useStorage now accepts an options object and returns named
state and operations instead of a tuple. React 16/17 and TypeScript below 5.4
are no longer supported.


### ⚡️ Performance Improvements

* **observer:** avoid rereading storage after successful mutations ([1e76a12](https://github.com/addon-stack/storage/commit/1e76a12705ee38992bdec3d32e49bd684d1ca260))

  Use subscription events after successful writes and retain recovery reads for
  failed operations. Reconnect failed subscriptions before mutations and recover
  all retained keys without overwriting newer events or masking mutation errors.

  Cover delayed delivery, no-op writes, shared snapshots, and recovery failures;
  document when mutation promises can settle before the snapshot is updated.



### ✨ Features

* **providers:** add subscription errors and batch patch types ([f922b10](https://github.com/addon-stack/storage/commit/f922b105039c3856f9e866804edbd681914e2980))

  Report terminal decoding and formatting failures through per-subscription
  onError callbacks while preserving application callback error behavior.
  Forward failures through MonoStorage and test subscription disposal and errors.

  Add StorageBatchPatch so explicit undefined remains a supported deletion
  operation with exactOptionalPropertyTypes.

* **react:** support observable single and batch storage state ([4d2175e](https://github.com/addon-stack/storage/commit/4d2175e726d16c4b67f2b051748b022391c7f1b4))

  Replace the positional tuple hook with mutually exclusive key/keys options and
  an object result exposing readiness, existence, mutation state and async actions.

  Share reads and subscriptions through a framework-independent StorageObserver
  with a static instance registry, stable snapshots and recovery from failures.
  Export StorageStatus and document defaults, update semantics and error handling.

  Require React 18/19 and TypeScript 5.4+, update the browser dependency, and test
  published declarations across minimum/current TypeScript and React 18/19 in CI.



### 🐛 Bug Fixed

* **deps:** restore missing changelog parser in lockfile ([bbd8843](https://github.com/addon-stack/storage/commit/bbd8843b5a9e4bf2cf7832be063ff488f6a2f09c))


* **providers:** preserve storage read errors ([cc1b460](https://github.com/addon-stack/storage/commit/cc1b460c0e0dcb8799f7286ada41b7120c90ac73))




### 🧪 Tests

* migrate storage suites to browser testkit ([cb8e072](https://github.com/addon-stack/storage/commit/cb8e072d8978949f11a81dec352fa27e6c68aec5))

  Replace jest-webextension-mock with the browser 0.9 testkit and real WebCrypto.
  Organize runtime coverage into unit, provider integration, and React projects.
  Separate shared fixtures, type assertions, consumer checks, and tooling tests;
  configure source/test aliases and verify Chrome and Firefox provider profiles.



### 🧹 Chores

* remove mailmap ([22fc69f](https://github.com/addon-stack/storage/commit/22fc69f12c7826871cf179467364ce32cafbbdc3))


* **tooling:** replace Biome with ESLint and standardize formatting ([f5cf340](https://github.com/addon-stack/storage/commit/f5cf34034bdf24e2bd2887568029a53ede28acee))




### 🛠️ Refactoring

* use source aliases for internal imports ([66b881d](https://github.com/addon-stack/storage/commit/66b881d4136bf01b2b1bcd1ad1f1573003b8c43d))

  Replace parent-directory imports with ~/ paths across providers, helpers,
  locking, the observer, and the React adapter. Keep neighboring imports relative.




### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 10

## 🚀 Release `@addon-core/storage` v0.7.0 (2026-07-18)

### 💥 Breaking Changes

* LockManager is now exported as WebLockManager. Update package-root imports to
use WebLockManager; the old LockManager alias is not retained.

* set rejects undefined, and flat keys or namespaces containing ":" are rejected.
Unnamespaced SecureStorage keys now use secure::<key> instead of secure:<key>, so legacy
ciphertext requires explicit raw migration. Listener data or corruption errors now terminate the
affected registration and surface asynchronously.

* support aggregate batch update comparison


### ✨ Features

* add batch storage operations and subscriptions ([dff46a7](https://github.com/addon-stack/storage/commit/dff46a71fcbdf0951c20e9e32c9c04c134a07129))

  - add multi-key overloads for get, set, and update
  - add subscribe with FIFO event formatting and keep watch as a per-key projection
  - align Storage, SecureStorage, and MonoStorage locking, corruption, recovery, and no-op semantics
  - introduce strict physical-key decoding and explicit SecureStorage legacy migration
  - cover runtime, type-level, locking, codec, React, and batch-planner behavior

* **helpers:** add functional storage API ([5c2c43c](https://github.com/addon-stack/storage/commit/5c2c43c6e719c9e3ef6ebec8790a64c05eba051c))

  - add one-shot get/set and provider factories for all storage areas
  - support secure and mono providers through typed overloads
  - document provider reuse and cover runtime and type contracts

* support aggregate batch update comparison ([18d9e78](https://github.com/addon-stack/storage/commit/18d9e785e14d1e1fd9d0c659959c62c0c71b361a))


* **types:** support storage without explicit state ([70dce43](https://github.com/addon-stack/storage/commit/70dce436df13769c7c95432ce1898890d769de7f))

  - add default state generics across providers, factories, and related public types
  - preserve strict schema typing while documenting the loose playground mode
  - cover genericless and typed usage with compile-time assertions



### 📝 Documentation

* restructure README around functional API ([f7f841b](https://github.com/addon-stack/storage/commit/f7f841ba78f495aaa97071339834c096d5059f5c))

  - make functional helpers and storage-area selection the primary onboarding path
  - consolidate class, batch, locking, watch, secure, and MonoStorage documentation
  - clarify provider scope, recovery behavior, public errors, and runtime limits

* update package description ([053e844](https://github.com/addon-stack/storage/commit/053e844eb56504fd720c6bacce6450c584830356))

  Highlight the functional API, type safety, batch operations,
  encryption, and subscriptions in npm package metadata.



### 🧹 Chores

* **release:** align breaking-change bumps before 1.0 ([96c550c](https://github.com/addon-stack/storage/commit/96c550cdcdecc87e9ab5a5f119a10022a5c7636d))

  - treat breaking commits as minor releases on 0.x and major releases on 1.x
  - recognize bang syntax, parser flags, notes, and breaking footers consistently
  - preserve the minor release policy for revert commits
  - add focused release-policy tests and contributor documentation



### 🛠️ Refactoring

* **locking:** rename LockManager to WebLockManager ([daecdaa](https://github.com/addon-stack/storage/commit/daecdaa5255a8904fe3ca34661f38c0c14f856ab))

  - move the Web Locks implementation and tests into src/locking
  - add a locking barrel and re-export built-in lockers from the package root
  - keep WebLockManager as the default locker for storage providers
  - document the built-in implementation and verify its public type export




### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 9

## 🚀 Release `@addon-core/storage` v0.6.0 (2026-05-04)


### ✨ Features

* add custom equality comparison for `update` method ([89874b9](https://github.com/addon-stack/storage/commit/89874b9654bc69803b39f7b34b6b4aeb78088dad))

  - Introduce `compare` option for `update()` to skip writes based on custom equality logic.
  - Extend `StorageUpdateOptions` with `compare` field for precise control over update logic.
  - Ensure no-op writes do not trigger unnecessary updates or storage writes.
  - Add comprehensive test coverage for `compare` usage.
  - Update documentation with examples to demonstrate custom `compare` usage.



### 📝 Documentation

* improve atomic updates section in README ([f457ced](https://github.com/addon-stack/storage/commit/f457ced9e0f06258bb221bb612a85a26bd1edf24))

  - Expand explanation of atomic updates for browser extensions.
  - Provide examples for extension state shared across multiple contexts.
  - Clarify use cases such as counters, retries, toggles, and queue metadata.




### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 3

## 🚀 Release `@addon-core/storage` v0.5.0 (2026-04-09)


### ✨ Features

* add LockManager to serialize concurrent operations ([8b9d49c](https://github.com/addon-stack/storage/commit/8b9d49c9b34b12ec9881ff35cb3150020b399cf9))

  - Introduce `LockManager` for atomic storage updates, leveraging the Web Locks API.
  - Enhance storage operations with lock options for `update`, `remove`, and `clear`.
  - Expand test coverage to include concurrency handling and custom locks implementation.

* enhance package metadata and dependencies ([87a6a31](https://github.com/addon-stack/storage/commit/87a6a316ba50ec28ce83f6647d89bf306c9e3f4c))




### 🐛 Bug Fixed

* handle non-string values in SecureStorage changes gracefully ([65f3e9e](https://github.com/addon-stack/storage/commit/65f3e9e8531ca2faa3ac2a9556d9b1a4ebcc8f57))


* **release:** specify npm registry in release-it config ([b540405](https://github.com/addon-stack/storage/commit/b54040536c7e13597e708d7dd1c42988d5320a94))




### 📝 Documentation

* add CI badge to README ([79fd044](https://github.com/addon-stack/storage/commit/79fd044801bd5d8c3a55d644ec2fecd1c2e5d6af))


* improve and expand documentation for storage features ([bb0af71](https://github.com/addon-stack/storage/commit/bb0af717f596abf41af4d72d896302bc2e26d75f))

  - Provide clearer descriptions of storage APIs, features, and use cases.
  - Enhance examples for SecureStorage, MonoStorage, atomic updates, and React bindings.
  - Include notes on Web Locks API reliance, namespaces, and storage areas.
  - Update examples with modern TypeScript syntax and best practices.



### 🤖 CI

* **husky:** update pre-commit hook to handle partially staged files ([6c14915](https://github.com/addon-stack/storage/commit/6c14915479614103d9883dc5464e1b51360af50e))


* **release:** update release workflow, Node version, and npm config ([f62686e](https://github.com/addon-stack/storage/commit/f62686eb9bb00101a01f2549af4647f92bbb5da5))




### 🧹 Chores

* **deps:** update dependencies and lockfile to latest versions ([82b41d1](https://github.com/addon-stack/storage/commit/82b41d1909e05f42dfb185cf4c2e9d6e4a0de9c3))


* update formatting, mailmap, and test label icon ([4ee7b34](https://github.com/addon-stack/storage/commit/4ee7b34e470a92b49f3cd0b01a9bf87e84799adf))

  - Adjusted `.release-it.cjs` to include an icon for the "test" label.
  - Updated `jest.config.ts` to enforce consistent spacing within objects.
  - Added `.mailmap` file to consolidate and standardize author email aliases.



### 🛠️ Refactoring

* **release:** simplify and clean up release-it configuration ([ff864e1](https://github.com/addon-stack/storage/commit/ff864e17c58e456abd9ffb9f82f248847faeac72))


* simplify and standardize async storage operations ([ae61d0c](https://github.com/addon-stack/storage/commit/ae61d0cdf2d8966f64100bb1fea7e1ec0f9864f3))

  - Replace custom promises with `callWithPromise` for consistency and readability.
  - Remove unnecessary `throwRuntimeError` calls and redundant error handling.
  - Streamline `onChanged` listener management using `handleListener` helper.




### 🙌 Contributors

- [Anjey Tsibylskij](https://github.com/atldays) (@atldays) — commits: 13
- [Addon Stack](https://github.com/addon-stack) (@addon-stack) — commits: 1

## 🚀 Release `@addon-core/storage` v0.4.0 (2025-10-07)


### ✨ Features

* enhance watch callbacks with key differentiation ([97e4557](https://github.com/addon-stack/storage/commit/97e45572da416e9d04619db1b5715a2ecf2595d8))

  - Updated `watch` to include key-specific callbacks and pass key names to global callbacks.
  - Refactored `StorageWatchOptions` into separate callback types for consistency.
  - Adjusted tests to validate key-specific callback behavior and new parameters.
  - Improved error handling in `AbstractStorage` for unhandled key changes.



### 📝 Documentation

* update README and CONTRIBUTING guidelines for clarity ([aa79667](https://github.com/addon-stack/storage/commit/aa79667541fb440e1f1ebf45a24c06e650001e77))

  - Expanded peer dependency details in README (including @types/react-dom).
  - Updated descriptions for `watch()` callbacks and `getAll()` behavior.
  - Clarified SecureStorage key formatting for namespaced storage.
  - Improved MonoStorage `watch()` explanation with deep comparison info.
  - Revised CONTRIBUTING.md to align with a Simplified GitFlow model.
  - Removed references to `release/*` and `hotfix/*` branches in release process.



### 🤖 CI

* replace release workflows with unified release pipeline ([a39f5d4](https://github.com/addon-stack/storage/commit/a39f5d4a4d13254e94724608161d2b8edcb8f927))

  - Consolidated `release-prepare.yml` and `release-publish.yml` into a single `release.yml`.
  - Streamlined CI with dynamic matrix computation for better flexibility and coverage.
  - Updated `.release-it.cjs` with enhanced contributor logic and changelog formatting.
  - Introduced `.gitattributes` to enforce consistent line endings across the repo.
  - Improved biome configuration to exclude coverage and dist directories.



### 🧹 Chores

* update dependencies and replace @adnbn/browser with @addon-core/browser ([fa3bbaa](https://github.com/addon-stack/storage/commit/fa3bbaad4f913d3b42365239694023442831ac38))

  - Updated `@addon-core/browser` to v0.2.1, replacing `@adnbn/browser`.
  - Bumped multiple Jest-related dependencies to v30.2.0 for consistency.
  - Included new transitive dependency `signal-exit` v4.1.0.



### 🛠️ Refactoring

* replace shallowEqual with `dequal` for deep equality checks ([d2a5e43](https://github.com/addon-stack/storage/commit/d2a5e43fcfa8100d6dee954293c4f2ec596f9846))

  - Removed custom `shallowEqual` method in favor of using `dequal` for better accuracy.
  - Updated `MonoStorage` logic to apply deep equality checks with imported `dequal`.
  - Adjusted `.gitignore` with additional entries for environment and build artifacts.
  - Updated `package-lock.json` with `dequal` dependency and removed unused modules.




### 🙌 Contributors

- [Addon Stack](https://github.com/addon-stack) (@addon-stack) — 5 commits
- [Addon Stack](addonbonedev@gmail.com) — 2 commits

## 🚀 Release `@addon-core/storage` v0.3.6 (2025-09-26)

### 🛠️ Refactoring

* update release-it config to hide unused sections ([1ce0a4d](https://github.com/addon-stack/storage/commit/1ce0a4d19dbba5c7a04806f6d683506970f44ceb))

  - Updated configuration to hide `docs`, `build`, and `chore` sections in changelogs.
  - Removed `chore` and `build` from patch types for version bump logic.
  - Added `releaseName` field in GitHub releases for better naming consistency.

* update release-it configuration for better npm publish ([ae54a77](https://github.com/addon-stack/storage/commit/ae54a77e7a603c8b842d2b2771bd847532e508f9))

## 🚀 Release `@addon-core/storage` v0.3.5 (2025-09-26)

### 🐛 Bug Fixed

* **release-it:** remove redundant `releaseName` field from config ([92bfca4](https://github.com/addon-stack/storage/commit/92bfca48d19c2dcbaa9b08c022f1e8b5d34b0a16))

  - Deleted the `releaseName` field under the GitHub section as it is not used.
  - Simplifies the configuration for release management.


### 🛠️ Refactoring

* update release-it config to hide unused sections ([1ce0a4d](https://github.com/addon-stack/storage/commit/1ce0a4d19dbba5c7a04806f6d683506970f44ceb))

  - Updated configuration to hide `docs`, `build`, and `chore` sections in changelogs.
  - Removed `chore` and `build` from patch types for version bump logic.
  - Added `releaseName` field in GitHub releases for better naming consistency.

* update release-it configuration for better npm publish ([ae54a77](https://github.com/addon-stack/storage/commit/ae54a77e7a603c8b842d2b2771bd847532e508f9))

## 🚀 Release `@addon-core/storage` v0.3.4 (2025-09-25)

### 🐛 Bug Fixed

* **ci:** migrate from semantic-release to release-it ([157a07b](https://github.com/addon-stack/storage/commit/157a07ba454bd29d0cd5f2460774aa2209f229e9))

  - Removed all semantic-release-related configurations and workflows.
  - Added release-it configurations for preview and publish workflows.
  - Updated package dependencies to replace semantic-release with release-it.

* **release-it:** add shorthash fallback and adjust release name format ([af14a46](https://github.com/addon-stack/storage/commit/af14a46768cdf91c6938e141448250fa8db99bc7))


* **release-it:** remove redundant `releaseName` field from config ([92bfca4](https://github.com/addon-stack/storage/commit/92bfca48d19c2dcbaa9b08c022f1e8b5d34b0a16))

  - Deleted the `releaseName` field under the GitHub section as it is not used.
  - Simplifies the configuration for release management.

* **release-it:** update templates for consistent formatting and naming ([a8d5293](https://github.com/addon-stack/storage/commit/a8d52937443d61a92669d6908344a7f6996a50f2))


* **release-it:** use `Map.get` for type lookup in commit transformation ([6b697be](https://github.com/addon-stack/storage/commit/6b697bea35dc4ef1ee22e0150da009eda4300ccf))



### 🤖 CI

* add CI job and update npm install commands ([009ec1f](https://github.com/addon-stack/storage/commit/009ec1ff2dd3e9d23e6c6019b01934b07f98622b))

  - Introduced a reusable `ci` job in `release-publish.yml` and `release-prepare.yml` workflows.
  - Updated `npm ci` to `npm install` for dependency installation in both workflows.

* update workflows for release management and clean up dependencies ([85da77d](https://github.com/addon-stack/storage/commit/85da77d8ed7259920651f1d9099245a95edbb727))

  - Added `name` and `needs: ci` fields in `release-publish.yml` and `release-prepare.yml`.
  - Removed redundant `npm run build` step from `release-publish.yml`.
  - Cleaned up unused dependencies from `package-lock.json` for better maintenance.

* update workflows for release preparation and publishing ([af18584](https://github.com/addon-stack/storage/commit/af1858453d8459f8ffd7245d7468a20b95a7adfe))

  - Added Git user configuration step in `release-publish.yml` for commits made by workflows.
  - Enabled `hotfix/**` branch triggering in `release-prepare.yml` for flexible hotfix management.


### 🧹 Chores

* **release-it:** add repoUrl for commit links in changelogs ([5835e68](https://github.com/addon-stack/storage/commit/5835e6857f46fa2f055b97682f135e4f85c1f6ea))


* **release-it:** enhance configuration for structured release notes ([405a947](https://github.com/addon-stack/storage/commit/405a9473ce543c5f7af15d26438eefba7aae132c))

  - Added `context` to include package name in changelog and header templates.
  - Updated `headerPartial` and introduced `mainTemplate` for improved formatting.
  - Refined `commitPartial` to ensure proper handling of commit details.
  - Simplified npm and GitHub release configurations for consistency.

* **release-it:** refactor types configuration and enhance commit processing ([d11d849](https://github.com/addon-stack/storage/commit/d11d849daaca350d667b7f8a91f1eec44a2fa368))

  - Refactored type definitions into a shared `types` array with additional metadata.
  - Introduced `typesMap` for better type lookup and handling during commit transformation.
  - Updated `context` to reuse parsed package information from `package.json`.
  - Enhanced `transform` to filter out hidden commit types and reformat body content.
  - Adjusted sorting and templates for structured and consistent release notes generation.

* **release-it:** refine configuration for enhanced changelogs and bump logic ([034ea8a](https://github.com/addon-stack/storage/commit/034ea8ab24d008241e4908b2e914ccb7ab72b8b9))

  - Made "chore" commits visible in changelogs, aligning with structured release notes.
  - Enhanced `recommendedBumpOpts` to classify commit types and prioritize breaking changes.
  - Improved `writerOpts` templates for consistent formatting with fallback handling.
  - Adjusted `file` rules in `biome.json` for expanded file type handling in source and tests.


## 0.2.0

### Minor Changes

- [`906ed65`](https://github.com/addon-stack/storage/commit/906ed6515c090427e81d86dd8c3e0d10d313fb8d) Thanks [@addon-stack](https://github.com/addon-stack)! - added storage providers and utilities:

  - `Storage`, `SecureStorage`, `MonoStorage`
  - React hook `useStorage` for convenient use of storage in components
  - Factories `Storage.Local/Sync/Session`, namespace support, and `watch` for change subscriptions

  #### Infrastructure and tooling

  - migrate: switched to `Biome` for linting and code formatting
  - chore: updated `npm` scripts and configs for consistency and stability
  - chore: refined `lint-staged`, simplified pre-commit scripts
  - chore: mass auto-formatting and import ordering

  #### CI/CD and releases

  - chore: simplified release preparation — commit changes directly to the release branch
  - CI: current CI (type checks, tests, build, `npm pack --dry-run`) updated to match new scripts/linter

  #### Reference commits

  - feat: introduce Storage, SecureStorage, MonoStorage and useStorage hook — `4459fd5`
  - migrate to Biome — `2b4d1a3`
  - update scripts/configs — `8daee6b`
  - lint-staged/pre-commit tweaks — `4ed5053`, `5ad57ac`
  - simplify release workflow — `0365825`

## 0.1.6

### Patch Changes

- [`0365825`](https://github.com/addon-stack/storage/commit/0365825edde15539e507b0fc5c115d19afe9380e) Thanks [@addon-stack](https://github.com/addon-stack)! - simplify release workflow by committing changes directly to release branch

## 0.1.5

### Patch Changes

- [`cbbb134`](https://github.com/addon-stack/storage/commit/cbbb134d46b5de858459c6e2cf78bb7215b0d509) Thanks [@addon-stack](https://github.com/addon-stack)! - add Contributor Covenant Code of Conduct

## 0.1.4

### Patch Changes

- [`c997bd4`](https://github.com/addon-stack/storage/commit/c997bd48e3f5d01933c15a3c58c1835f430d277d) Thanks [@addon-stack](https://github.com/addon-stack)! - ### Improve release workflows for branch-based releases
  - Updated `release-publish.yml` to use `npm publish` with provenance and public access.
  - Enhanced token configurations for compatibility.
  - Modified `release-prepare.yml` to handle branch-based release preparation.
  - Added automatic branch creation and targeted PR updates for release branches.

## 0.1.3

### Patch Changes

- [`4018660`](https://github.com/addon-stack/storage/commit/40186609bdbe9933908060167b5f437b702ab8f9) Thanks [@addon-stack](https://github.com/addon-stack)! - Add MIT license to package and project files
  - Added `MIT` license to `package.json`.
  - Created `LICENSE.md` containing copyright and license details.

## 0.1.2

### Patch Changes

- [`40c75eb`](https://github.com/addon-stack/storage/commit/40c75ebeaa8960e5d7f483a84ddae24b7a347f03) Thanks [@addon-stack](https://github.com/addon-stack)! - ### Configure workflows for release preparation and publishing
  - Added `release-prepare.yml` to automate versioning and changelog generation with Changesets.
  - Renamed and updated `release.yml` to `release-publish.yml` for npm publishing.
  - Enhanced `ci.yml` workflow with support for workflow calls.
  - Updated Changesets configuration and added `release` script in `package.json`.

## 0.1.1

### Patch Changes

- [`120ca74`](https://github.com/addon-stack/storage/commit/120ca74dd515728179869a895d2b4e05686d6417) Thanks [@addon-stack](https://github.com/addon-stack)! - #### 0.1.1 — Patch (upcoming)

  - Added: CI workflow for automated releases via Changesets and npm publication.
  - Added: `commitlint` for commit message validation.
  - Style: Unified code formatting (double quotes, indentation).
  - Chore: Cleaned up unused dependencies and added `overrides` for `glob`.

  #### 0.1.0 — Initial Release

  - Introduced package `@addon-core/storage` with CJS/ESM/types exports.
  - Build: Configured bundling with `@rslib/core` (`build`, `dev`).
  - Tooling: Set up TypeScript, `Biome`, `ESLint`, `Prettier`, `Jest`, `husky`, and `lint-staged`.
  - Scripts: `typecheck`, `test`, `test:run`, `test:related`.
  - CI: Added `ci.yml` to run `biome check`, `typecheck`, tests, build, and `npm pack --dry-run`; includes Node 18/20/22 matrix for `main` and PRs to `main`.
  - Releases: Added `release.yml` using `changesets/action@v1` for creating release PRs or publishing to npm (`npm publish --provenance --access public`).
  - Changesets: Added
