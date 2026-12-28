# 29. Module dependencies shared with the core

Date: 2026-12-28

## Status

Proposed

Supersedes decision 3 of [0002 - Mixed use of composer and zip modules](https://github.com/PrestaShop/ADR/blob/master/0002-mixed-use-of-composer-and-zip-modules.md) ("Native modules must prepend their autoloader").

Related to [0026 - Pluggable file storage](https://github.com/PrestaShop/ADR/pull/50), whose storage backends are provided by modules shipping their Flysystem adapter in their own `vendor/`.

## Context

A module ships its Composer dependencies in its own `vendor/`. The core includes the `vendor/autoload.php` of every installed module, active or not, when it builds its containers (`AppKernel::enableComposerAutoloaderOnModules()`, `Adapter\ContainerBuilder::loadModulesAutoloader()`). Every module autoloader then lives in the same PHP process as the core one, and PHP loads a class only once: the first autoloader that knows a class decides which copy of it every caller gets.

By default, Composer registers an autoloader before the ones already registered (`prepend-autoloader: true`). A module built with the defaults and shipping a library the core also ships, such as a Symfony component, Doctrine or Guzzle, replaces the classes of the core with its own copy:

- [PrestaShop#18770](https://github.com/PrestaShop/PrestaShop/issues/18770): a module requiring `endroid/qr-code` brought a newer `symfony/http-foundation`, and the back office failed. Later, a module requiring `doctrine/dbal` brought `symfony/console`, and the back office failed on `Symfony\Contracts\EventDispatcher\Event`.
- [Discussion #36613](https://github.com/PrestaShop/PrestaShop/discussions/36613): two modules requiring different versions of the same package. The answer was php-scoper or php-prefixer, with no official recommendation.

What the project says today is contradictory, and nothing enforces it:

- The [developer documentation](https://devdocs.prestashop-project.org/9/modules/concepts/composer/) requires `prepend-autoloader: false` in every module, and the native modules follow it (`gsitemap`, `ps_facetedsearch`, `autoupgrade`).
- ADR 0002 says the opposite for native modules installed with Composer.
- The core installs a module whatever its `vendor/` holds, and says nothing.

`prepend-autoloader: false` only fixes the order. A module requiring a version of a package other than the one of the core still gets the core copy, silently, and works or fails at runtime depending on the methods it calls. The failure shows up far from its cause, in the back office or in another module, often only after a core upgrade has changed the version of the core.

ADR 0026 makes this more common. A shop moves a storage to S3 with a module shipping `league/flysystem-async-aws-s3`, whose dependencies overlap with the core: `league/flysystem`, `symfony/http-client`, `psr/*`.

## Decision

### 1. A module's `vendor/` never provides a class of the core's

- A module sets `prepend-autoloader: false`. Decision 3 of ADR 0002 is superseded.
- A module does not ship, in its own namespace, a package the core already ships. For every such package, it either:
  - relies on the copy of the core, requiring a version constraint that the core of every PrestaShop version it supports satisfies, and keeping the package out of its `vendor/` (`replace` in its `composer.json`, for instance), or
  - scopes it under a namespace of its own (php-scoper, php-prefixer), so that both copies can coexist.
- What counts is the **namespace**, not the package name: a scoped copy is no longer a conflict, and a fork under another name still is.

### 2. The core checks it when a module is installed or upgraded

`ModuleManager::install()` and `ModuleManager::upgrade()` read, before running the module:

- the namespaces that the module's autoloader declares (`vendor/composer/autoload_psr4.php`, `autoload_psr0.php`, `autoload_classmap.php`), and the namespaces of the core's `vendor/`;
- whether the module's autoloader is prepended (`vendor/composer/autoload_real.php`);
- the versions of the shared packages (`vendor/composer/installed.json` of both).

They report:

| Finding | Result |
|---|---|
| Prepended autoloader | Warning |
| A namespace of the core's `vendor/` declared by the module, same version | Warning: the copy is useless, and fragile at the next core upgrade |
| A namespace of the core's `vendor/` declared by the module, another version | Warning naming the package and both versions |
| A namespace of the core itself (`PrestaShop\PrestaShop\`, `PrestaShopBundle\`) declared by the module | Error, the installation is refused |

Warnings are shown in the result of the installation, in the back office and in `prestashop:module install|upgrade`, and logged. They never block in the current major version, following [0017](https://github.com/PrestaShop/ADR/blob/master/0017-backward-compatibility-promise.md): many modules in use today ship a copy of a Symfony component. The next major version turns the two version-related findings into errors.

The check only reads files that Composer generates, and never executes code of the module. It needs no change in modules that already follow the documentation.

### 3. The documentation states one rule

The devdocs page on Composer gains the rule of section 1, the two ways to follow it, and the warnings of section 2. The [module good practices](https://devdocs.prestashop-project.org/9/modules/creation/good-practices/) link to it.

## Rejected options

- **Blocking from the current version on.** It would refuse modules that work today, and break shops on a module upgrade.
- **Isolating module code at runtime.** PHP has a single class table per process. Without scoping, two versions of a class cannot coexist.
- **Scoping the core's own `vendor/`.** Every module and every override using a Symfony or Doctrine class would break.
- **Checking at every request.** The result only changes when a module or the core is installed or upgraded, so the check belongs there.
- **Checking only on the Addons marketplace.** It does not cover modules installed from a zip or developed in-house, which is where most conflicts are reported.

## Consequences

- A module conflicting with the core is reported when it is installed, instead of failing later in the back office.
- Module developers get a single rule, and the documentation and ADR 0002 no longer contradict each other.
- The core reads a few more files on installation and upgrade.
- A core upgrade changes the version of the shared packages. The upgrade tool can run the same check on the installed modules against the new `vendor/` (open question).

## Open questions

- Should the upgrade tool (`autoupgrade`) run the check before upgrading the core, and list the modules that would conflict with the new version?
- Should the Addons validator run the same check, so that a module is rejected before it reaches shops?
- Should a module be allowed to declare a known and accepted overlap, to silence a warning?
