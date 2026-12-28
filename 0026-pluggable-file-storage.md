# 26. Pluggable file storage

Date: 2026-11-24

## Status

In discussion

Replaces [PR #46](https://github.com/PrestaShop/ADR/pull/46) by @adrianllopis (2026-10-21), superseded by this version and closed by its author, itself built on the proof of concept of @matthieu-rolland ([discussion #41141](https://github.com/PrestaShop/PrestaShop/discussions/41141), [PrestaShop#41140](https://github.com/PrestaShop/PrestaShop/pull/41140)). This version is reworked after the acceptance of [0027 - Module storage folders](0027-module-storage-folders.md).

0027 defines *where* each kind of file lives and who owns it; this ADR defines *through which abstraction* the core and modules read and write those files, so that the location is no longer necessarily a local disk. It also settles the open question left by 0027 on the module storages.

## Context

PrestaShop accesses files through native PHP calls spread over the code base, resolved against global path constants (`_PS_IMG_DIR_`, `_PS_UPLOAD_DIR_`, `_PS_DOWNLOAD_DIR_`, ...). On `develop` (November 2026), `classes/`, `controllers/` and `src/` hold roughly 800 such calls, including 384 `file_exists`, 108 `unlink`, 79 `file_get_contents`, 69 `scandir`, 51 `copy`, 42 `file_put_contents`, 25 `mkdir` and 19 `move_uploaded_file`.

Consequences of the current situation:

- **A shop cannot store its files anywhere but the local disk.** Running several application instances requires a shared file system (NFS, `s3fs`, ...) at the infrastructure level, with the performance and consistency problems that come with it.
- **There is no single place to plug anything else**: no caching of existence checks, no CDN, no instrumentation, no read-only mode.
- **Code that touches files is hard to test**: direct calls to `file_put_contents` cannot be mocked, so tests either hit the disk or the code stays untested.
- **0027 depends on it.** It gives modules a private and a public storage through `ModuleStorageProviderInterface`, implemented on the local disk until the storages of this ADR exist.

### What object storage brings

Flysystem has official adapters for the main object storages [5]:

| Adapter | Package | Backends |
|---|---|---|
| AWS S3 / AsyncAws S3 | `league/flysystem-aws-s3-v3`, `league/flysystem-async-aws-s3` | Amazon S3, and every provider speaking the S3 API through the custom endpoint of the client: Cloudflare R2, OVHcloud, Scaleway, DigitalOcean Spaces, Backblaze B2, MinIO on premises, ... |
| Google Cloud Storage | `league/flysystem-google-cloud-storage` | Google Cloud Storage |
| Azure Blob Storage | `league/flysystem-azure-blob-storage` | Azure Blob Storage |

All four support public URLs and temporary (signed) URLs, which `publicUrl()` and the open question on `downloads` rely on [6]. The SFTP and WebDAV adapters also exist, for a shop sharing its files with another server rather than an object storage. For a shop, object storage brings:

- **Horizontal scaling without a shared file system.** Every application instance reads and writes the same bucket, so instances can be added or replaced (autoscaling, Kubernetes, blue-green deployments) without NFS or `s3fs`, and a node holds nothing that would be lost with it.
- **Durability the local disk does not offer.** Amazon S3 Standard and Cloudflare R2 are both designed for 99.999999999% (eleven nines) annual durability, by storing each object across several devices and, for S3, at least three availability zones [1][2]. This protects against hardware failure, not against a deletion or an overwrite, which the bucket applies just as reliably: backups are still needed (see the consequences).
- **Storage that grows with the catalog.** A bucket is billed per GB stored, with no volume to resize when the product images grow; the application servers keep a small disk holding the code only.
- **Media served off the application servers.** Images and public module files can be served by the bucket or by a CDN in front of it, which takes this traffic off PHP and the web server of the shop.
- **Faster moves to another host.** Moving a shop with a large catalog means copying every image to the new server today, the longest part of the move, which stretches the downtime. With its files in a bucket, the new server is pointed at the same bucket and only the code and the database move. This holds for a shop running a single server too, and applies to each storage once it can be moved (section 8), so to the images once the amendment on product images lands.
- **Lower traffic costs, depending on the provider.** At list prices (December 2026, US regions), S3 Standard costs $0.023 per GB-month and $0.09 per GB sent to the internet beyond 100 GB per month [3]; R2 costs $0.015 per GB-month and does not bill egress at all [4]. For 50 GB of images serving 1 TB per month straight from the bucket, that is about $82 per month on S3 and under $1 on R2, before request fees and without a CDN.

These figures are the providers' design targets and public prices, not guarantees: the contractual availability of both is 99.9% [1][2], and prices change.

[1]: https://aws.amazon.com/s3/storage-classes/
[2]: https://developers.cloudflare.com/r2/reference/durability/
[3]: https://aws.amazon.com/s3/pricing/
[4]: https://developers.cloudflare.com/r2/pricing/
[5]: https://flysystem.thephpleague.com/docs/
[6]: https://flysystem.thephpleague.com/docs/usage/temporary-urls/

### Background

The idea was raised in discussion #41141 and prototyped in PrestaShop#41140. [PrestaShop#43255](https://github.com/PrestaShop/PrestaShop/pull/43255) implements the previous version of this proposal (`league/flysystem-bundle`, a `default` storage, the storages declared a second time for the front office), which this version rejects: its author reworks it to follow this ADR (section 8). When 0027 was accepted, the Committers Monthly of November 2026 agreed that its module storages are to be backed by the named storages of this ADR.

## Decision

### 1. The core exposes its own storage contract

Two small interfaces in `PrestaShop\PrestaShop\Core\Storage`:

```php
interface StorageInterface
{
    public function fileExists(string $path): bool;
    public function directoryExists(string $path): bool;
    public function read(string $path): string;
    public function readStream(string $path);           // resource
    public function write(string $path, string $contents): void;
    public function writeStream(string $path, $contents): void;
    public function delete(string $path): void;
    public function createDirectory(string $path): void;
    public function deleteDirectory(string $path): void;
    public function copy(string $source, string $destination): void;
    public function move(string $source, string $destination): void;
    public function listFiles(string $path, bool $recursive = false): iterable;
    public function fileSize(string $path): int;
    public function mimeType(string $path): string;
    public function lastModified(string $path): int;
}

interface PublicStorageInterface extends StorageInterface
{
    public function publicUrl(string $path, ?int $shopId = null): string;
}
```

Rules:

- **Paths are relative to the storage root** and always use `/`, whatever the backend is. A path leaving the root (`../`) is refused.
- **No type of the underlying library appears in the signatures**, and the library's exceptions are wrapped in exceptions of `Core\Storage\Exception`. The implementation can therefore be replaced without a BC break for the callers. Integrators are the exception: the backend is configured with Flysystem services (section 7), so replacing the library would break their `storage.yml`, not the code calling the storages.
- **Streams are part of the contract**, so that large files (virtual products, exports) are never fully loaded in memory.
- **A storage is public or private by its type.** Only the public storages implement `PublicStorageInterface`; a file in a private storage is served by a controller checking permissions (0027, section 2), so a call to `publicUrl()` on it is a type error, not a runtime failure.
- **The interfaces are used by modules, not implemented by them.** A shop or a module reaching another backend provides a Flysystem adapter (section 5), never its own `StorageInterface`. Implementing them outside the core is not supported, so the core may add a method to them in a minor version; the interfaces say so in their docblock. Without this rule, the contract could never grow without breaking the promise of 0017.

Behavior, identical on every backend:

| Situation | Behavior |
|---|---|
| `read()`, `readStream()`, `fileSize()`, `mimeType()`, `lastModified()`, `copy()` or `move()` on a missing file | `StorageFileNotFoundException` |
| `write()` or `writeStream()` on an existing file | The file is replaced; missing parent directories are created |
| `copy()` or `move()` to an existing destination | The destination is replaced |
| `copy()` or `move()` | The destination is written again, with the metadata of its own path (`Content-Type`, `Content-Disposition`); the metadata of the source is never carried over, as a native object copy would |
| `delete()` on a missing file, `deleteDirectory()` on a missing directory | Nothing: deleting is idempotent |
| `deleteDirectory()` on the root of the storage (`''`, `/`, `./`) | `StorageOperationException`: a storage is never emptied in one call |
| `createDirectory()` on a backend without real directories (object storage) | No visible effect: the adapter may write a directory marker, which `listFiles()` never returns, and `directoryExists()` is true as soon as the directory holds a file |
| `mimeType()` | Derived from the extension, from the same table on every backend, never detected from the content |
| `listFiles()` | The paths of the files only, relative to the storage root, in no guaranteed order, read lazily so that a bucket holding many objects is never listed in memory at once |
| `listFiles()` reaching a symbolic link | `StorageOperationException`: a link is never skipped silently, so a copy cannot leave files out without saying so |
| Any other failure (permissions, network, quota) | `StorageOperationException` |

Both exceptions extend `StorageException`, so a caller can catch every storage failure at once.

**The table is enforced by a contract test suite**, one test per row, run against the local and in-memory adapters and, in the CI, against an S3-compatible server in a service container (`adobe/s3mock`), skipped when it is not available. Adapters differ precisely on these edge cases (directories, MIME types, errors), and Flysystem raises the same `UnableToReadFile` for a missing file and for a permission or network failure, so the wrapper has to tell them apart. The suite lands with the abstraction, and catches a regression brought by a Flysystem update too.

**`publicUrl()` returns the URL the file is served at:**

- On the local disk, the core builds it from a shop, with its domain, its physical URI and the media servers (`PS_MEDIA_SERVER_*`), as the image URLs are built today; never from a URL fixed in the configuration, so multistore keeps working.
- The shop is the one passed as `$shopId`. Without it, the shop of `ShopContext` (ADR 0024), or the default shop when there is no single shop in context (CLI, back office in "all shops" context). Code generating URLs for a given shop, such as a multistore feed, passes the shop instead of changing the context, as 0024 prefers parameters to global state.
- On another backend, it is the public URL of the bucket or of the CDN in front of it, from the adapter's configuration.

**Public storages only accept static types.** On the local disk, `files/.htaccess` and `img/.htaccess` (0027) refuse everything but a list of static types and add `X-Content-Type-Options: nosniff` and `Content-Security-Policy: sandbox`. `files/.htaccess` lands with the abstraction, since `modules_public` points to `files/modules/` from the start. A file served from a bucket or a CDN never reaches the web server, so these rules have to move to write time:

- `write()`, `writeStream()`, `copy()` and `move()` of a public storage check the extension against the allow list of 0027, and throw `StorageOperationException` otherwise. Every write goes through PrestaShop, so this holds on every backend, the local disk included.
- The `Content-Type` of the file is set from that list, not detected.
- An object storage keeps `Content-Type` and `Content-Disposition` per object, but not `nosniff` or a CSP: the CDN in front of the bucket has to add them, which `storage.yml.dist` and the documentation say. An SVG written to a remote storage gets `Content-Disposition: attachment`: it is still displayed in an `<img>` tag, but opening it directly downloads it instead of running its scripts.

**Private storages stay private.** On the local disk, `upload/`, `download/` and `var/modules/` are denied by the web server, and their files leave through a controller checking permissions (a paid order for a virtual product, for instance). On a bucket, only the bucket configuration protects them, and one public bucket with a prefix per storage would let anyone download a virtual product or a customer upload. Hence:

- A storage that does not implement `PublicStorageInterface` must be on a backend that is not publicly readable, in practice a private bucket separate from the one of `images` and `modules_public`.
- The storages do not force a visibility on write. On the local disk it would change the permissions of every file written, failing on a file owned by another user (an FTP upload); on S3 it would send an ACL with every write, refused by buckets with ACLs disabled (`BucketOwnerEnforced`, the AWS default for new buckets). What a bucket serves is decided by the bucket and by the filesystem configuration: the S3 adapter writes private objects by default, and `storage.yml.dist` shows how to configure a bucket without ACLs, with a visibility converter shipped by the module of the adapter. Object ACLs are not a protection anyway, as a public bucket policy overrides them, hence the rule above.

### 2. Storages are named, one per location

Rather than a single storage for the whole project, the core declares one storage per location:

| Name | Root on the local disk | Interface | Used by |
|---|---|---|---|
| `images` | `img/` (`_PS_IMG_DIR_`) | `PublicStorageInterface` | Core: images uploaded or generated for entities |
| `uploads` | `upload/` (`_PS_UPLOAD_DIR_`) | `StorageInterface` | Core: product customizations |
| `downloads` | `download/` (`_PS_DOWNLOAD_DIR_`) | `StorageInterface` | Core: virtual products, attachments |
| `modules_private` | `var/modules/` | `StorageInterface` | Modules, through `ModuleStorageProviderInterface` |
| `modules_public` | `files/modules/` | `PublicStorageInterface` | Modules, through `ModuleStorageProviderInterface` |

A shop can then move its product images to object storage while keeping everything else local, which is the realistic migration path.

**`images` only covers the data of `img/`**, the folders written at runtime: entity images and their thumbnails (`p/`, `c/`, `m/`, `su/`, `st/`, `e/`, `co/`, `l/`, `s/`, `os/`, `pr/`, `genders/`), the images inserted in CMS pages (`cms/`) and the shop logos. A few default files shipped with the release live in that data part (`logo.png`, `l/none.jpg`, `s/2.jpg`, `pr/default.jpg`, `genders/Unknown.jpg`, ...): a new backend is seeded with them by the copy command of section 7. `img/` also holds two things the storage does not:

- **Assets shipped with the release** (`img/admin/`, `img/jquery-ui/`, `img/flags/`, `img/t/`, `loader.gif`, ...). They are referenced by direct URL, ship with the code like `modules/` and `themes/`, and stay on the local disk of each node.
- **Temporary files** (`img/tmp/`), which are a cache: the code using them keeps a local path, and they move to `var/cache/` when their area is migrated.

What has no storage, on purpose:

- **Code and what the web server or the autoloader read directly**: `modules/`, `themes/`, `translations/`, `vendor/`. They ship with a release and stay on the local disk of each node.
- **Cache and logs**: `var/cache/` and `var/logs/` are local to each node by design, and Smarty, Twig, GD or Imagick need a real directory. 0027 keeps a path for the module cache, and logs go through Monolog.
- **The project root.** A `default` storage rooted at the project (previous version of this proposal) would let any code write anywhere, including the read-only locations above, and cannot be moved to another backend as a whole.

### 3. Storages are injected by name, and resolved by a registry when the name is dynamic

Each storage is a service, `prestashop.storage.<name>`: they are several instances of the same class, so they cannot be named after their FQCN as ADR 0019 recommends. To keep autowiring, the core registers a **named autowiring alias** for each core storage, on the interface of the table above, so a service gets one by the name and the type of its argument:

```php
public function __construct(
    private readonly PublicStorageInterface $imagesStorage,
    private readonly StorageInterface $downloadsStorage,
) {
}
```

Code choosing the storage at runtime (a command taking the storage name as an option, a migration tool) uses a registry instead:

```php
interface StorageRegistryInterface
{
    public function get(string $name): StorageInterface;
    public function has(string $name): bool;
    public function getNames(): array;
}
```

The core names are constants of `Core\Storage\StorageName` (`StorageName::IMAGES`, ...).

Storages are collected through the `prestashop.storage` tag (attribute `storage_name`), so the registry does not have to know the list in advance. A module may register a storage of its own, for example to reach a bucket shared with another application; its name should be prefixed with the technical name of the module (`<module>_<name>`). The compiler pass refuses a tag reusing the name of a core storage, so that a module cannot replace one by accident.

### 4. The module storages of 0027 are views on `modules_private` and `modules_public`

This answers the open question of 0027:

- `ModuleStorageProviderInterface` returns the interfaces of this ADR, not a dedicated one: the private storage of a module is `modules_private` scoped to `<module>/`, its public storage is `modules_public` scoped to `<module>/`, a `PublicStorageInterface`. A module cannot reach another module's folder from its own storages.
- The method names of this ADR apply (`fileExists()`, `listFiles()`), replacing the provisional names of 0027 (`exists()`, `listContents()`). Nothing has shipped with those names.
- The private storage adds the `localPath()` escape hatch defined in 0027, through a `ModulePrivateStorageInterface` extending `StorageInterface`. It is the only method that does not carry over to another backend. On a remote storage, the copy in the module cache is fetched again when `lastModified()` of the source is newer than the copy, so that every node picks up a certificate or a key the module replaced.
- Modules do not write to the core storages (`images`, `uploads`, `downloads`), as 0027 already reserves those directories to the core.

### 5. The implementation uses League Flysystem

`league/flysystem` is added as a core dependency, with its local adapter (`league/flysystem-local`). Flysystem is the de facto standard file storage abstraction in PHP, actively maintained, MIT licensed, with first-party adapters for S3-compatible storage, Azure, GCS, SFTP, FTP, WebDAV, in-memory and read-only.

- Only the **local adapter** is a core dependency. **The other adapters are shipped by the modules that need them**, in their own versioned `vendor/`: a module providing S3 storage requires `league/flysystem-async-aws-s3` itself. The core does not carry the dependencies of backends most shops never use, and an adapter shipped by a module survives core upgrades, which replace the core `vendor/` and would remove an adapter added to it by hand.
- The core loads the Composer autoloader of every installed module, active or not (`AppKernel`, `Adapter\ContainerBuilder`), in both containers, so `storage.yml` can reference an adapter class shipped by a module, and disabling the module does not break the container. Uninstalling it would: a module providing an adapter refuses to be uninstalled while a storage uses it.
- A module's `vendor/autoload.php` is registered ahead of the core one by default, so its copies of the packages the core already ships (`league/flysystem`, Symfony components) would take precedence. A module providing an adapter sets `"prepend-autoloader": false` and declares those packages under `replace` in its `composer.json`, with the version constraint of the core, so that its `vendor/` only holds the adapter and its client.
- Code tied to an adapter, such as a visibility converter for S3 buckets without ACLs, belongs to the module shipping that adapter, not to the core.
- `league/flysystem-memory` is a dev dependency, so file-handling code becomes unit-testable without touching the disk.
- The core depends on Flysystem only in `PrestaShopBundle\Storage`; `Core\Storage` stays library-agnostic.
- **The storages are defined once, as plain services**, in a file loaded by the Symfony containers and by the legacy front-office container alike. `ContainerFinder` returns the legacy container in the front office, so a storage defined in one container only would break there. The Flysystem bundle is not used: its `flysystem.storages` configuration is read by the bundle, which the legacy front-office container does not load, so every storage would have to be declared twice.

### 6. Defaults preserve current behavior

Each storage uses the local adapter, rooted at the directory it uses today, resolved from the existing constants through container parameters (`prestashop.img_dir`, `prestashop.upload_dir`, `prestashop.download_dir`), so shops that override those constants keep working. Files keep the permissions PHP's native functions give them today (umask) and directories are created 0755: the storages never change the permissions of an existing file.

Introducing the layer therefore keeps the files where they are; the differences on failure are handled area by area (section 8). The `_PS_*_DIR_` constants are not deprecated when the layer lands, only when their storage can be moved (section 8).

### 7. A shop configures its backend in one project file

The backend of a storage is an infrastructure decision, so it does not depend on a module staying installed and active, and it is written once for every container:

- Each storage wraps a Flysystem filesystem service, `prestashop.filesystem.<name>`. The core defines them on the local disk.
- **The core loads an optional project file, `app/config/storage.yml`**, after its own definitions, in the Symfony containers and in the legacy front-office container alike. This is a change in `AppKernel` and in `Adapter\ContainerBuilder::loadServicesFromConfig()`, which only loads `config/services/front/services_<env>.yml` today. The file holds plain service definitions redefining the `prestashop.filesystem.<name>` it wants to move, which both containers understand, so the override is written once.
- The file is git-ignored and shipped as `storage.yml.dist`, with commented examples using two buckets, a public one for `images` and `modules_public` and a private one for the other storages, with a comment saying why, following the `parameters.yml.dist` pattern. The upgrade tool must keep it, as it keeps `parameters.php`.
- **Credentials come from environment variables**, read with `%env()%` in that file, never from the repository or the database.
- **The containers are compiled and cached**: a change in `storage.yml` takes effect after a cache clear, as any change in the service configuration.
- **Files are moved with a command**, `prestashop:storage:copy <storage> <target filesystem service>`, which copies a storage to the new backend before `storage.yml` points to it. It is how an existing shop moves its images to a bucket, and how a new backend gets the default files shipped in the data part of `img/`. The command never deletes the source files, and refuses a target the storage already uses. A live shop keeps writing during the copy, so the documented procedure has two passes, both before the switch:
  1. a first copy, with the shop open;
  2. maintenance mode, then a second pass, `--only-missing`, copying only the files missing or changed (size and last modification) since the first one;
  3. `storage.yml` switched, cache cleared on every node;
  4. maintenance mode off.
- **Reverting `storage.yml` is not a rollback on its own**: the files written to the bucket after the switch would be lost. The documented rollback copies the storage back to a local filesystem with the same command and the same two passes, then reverts `storage.yml`.

A module provides the adapter, not the configuration. It can still redefine a filesystem service, as with any service, but it is not the documented way: disabling the module would silently move the shop back to the local disk.

### 8. Consumers are migrated incrementally

The abstraction lands first, with no consumer, so that it can be reviewed on its own. Then, one pull request per area, in this order:

1. `ModuleStorageProviderInterface` of 0027, on `modules_private` and `modules_public`.
2. Entity image uploaders (category, manufacturer, supplier, employee, profile).
3. Attachments, virtual product downloads and product customization uploads.

The work is carried on `develop` (9.3.x): the abstraction, with its contract test suite, by @adrianllopis in PrestaShop#43255, and areas 1 to 3 by Mintfull Agency, one pull request per area. Each migration PR carries its own tests.

On the local disk, the storage behaves like the native calls when the operation succeeds. On failure it throws where they returned `false`, creates missing parent directories, ignores the deletion of a missing file and refuses `../`, and existing code decides things from those `false` (`ProductDownload::deleteFile()` keeps the database row when the file cannot be deleted) or silences them with `@` (`Attachment`). Each migration PR therefore reviews every call site checking a `false` or using `@`, decides whether it catches `StorageException` to keep the current behavior, and lists the behavior changes in its description. There is no feature flag on these areas: keeping both code paths would double the maintenance and the tests for changes that are reviewed one by one.

**Product images and URL generation are not decided by this ADR.** They are the reason for the whole effort, and the place where the abstraction is most at risk:

- thumbnail generation with GD or Imagick needs a real local file (read from the storage into a temporary file, process, write back, clean up);
- the front office checks the existence of each image (see the open questions), and these checks have to be measured, on the local disk too, before they go through the storage;
- the friendly image URLs only work on the local disk (see the consequences);
- `publicUrl()` replaces the places where the shop's base URL and a path are concatenated today.

They will be settled by an amendment of this ADR once areas 1 to 3 have shown the contract on real code, as ADR 0023 was amended after its first implementations. The amendment also decides whether they go behind a feature flag, since they change behavior.

**When a storage can be moved.** A storage is declared movable to another backend once every core consumer of its directory goes through it. From that point:

- a PHPStan rule of the core forbids the matching `_PS_*_DIR_` constant in the migrated code, so that native calls do not come back;
- the constant is deprecated in the next minor version, which tells modules to switch to the storage, and removed in a major version following 0017;
- the documentation lists the storage as movable.

`modules_private` and `modules_public` are movable as soon as area 1 lands, since 0027 already forbids modules to reach these directories without the core. `downloads` and `uploads` follow area 3; `images` waits for the amendment.

**Legacy code reaches the storages through the container it already uses.** Code in `classes/` has no dependency injection, and already resolves services through `PrestaShop\PrestaShop\Adapter\ContainerFinder` in many places (`Cart`, `Carrier`, `CartRule`, `ObjectModel`, ...). It does the same for the storages; no static accessor is added, as it would be a second global entry point to the container.

## Options considered and rejected

- **`publicUrl()` on `StorageInterface`, throwing on a private storage** (previous version of this proposal). The mistake would only show at runtime, while a separate interface makes it a type error, as `localPath()` already does for the module private storage.
- **Writing directly against Flysystem's `FilesystemOperator`**, with no interface of our own. It saves a wrapper, but every caller would depend on the library's types and exceptions, and replacing it, or moving to its next major, would be a BC break for modules.
- **Letting modules implement `StorageInterface`.** Any method added later would break them, while a Flysystem adapter already covers every backend.
- **A single storage for the whole project**, or a `default` storage rooted at the project root (proof of concept and previous version of this proposal). A shop could not move its images without moving everything, and code could keep writing anywhere, including the read-only `modules/` of 0027.
- **A storage per image type** (`img/p/`, `img/c/`, ...). It would keep the shipped assets out of the way, but a shop moving its images to a bucket moves all of them, and nine storages would carry one decision.
- **Injecting the registry everywhere** (`get('images')`), as in the previous version of this proposal. It hides the dependency behind a string and goes against autowiring (ADR 0019); the registry stays for dynamic names only.
- **A dedicated interface for the module storages** (provisional in 0027). It would duplicate `StorageInterface` with other method names, and modules would get two vocabularies for the same operations.
- **Selecting the driver from the back office.** It would store credentials in the database, which ends up in dumps and backups, and the container is compiled before the database is available in several flows (installation, CLI, legacy front office).
- **Configuring the backend from a module only** (previous version of this proposal). An infrastructure decision would depend on a module being installed and active, and would be written twice, once per container.
- **`league/flysystem-bundle` and its `flysystem.storages` configuration** (previous version of this proposal). The legacy front-office container does not load bundles, so every storage, and every override, had to be declared twice.
- **Shipping the object storage adapters in the core**, even the S3 one alone. It protects them from core upgrades, but the core would carry dependencies most shops never use and choose adapters on behalf of every backend; a module shipping its adapter in its own `vendor/` gets the same protection (section 5).
- **A static accessor for legacy code** (`Storage::get('images')`). It adds a global entry point, while `ContainerFinder` already does the job.
- **A feature flag on every migrated area** (previous version of this proposal). On the local disk most areas do not change behavior, and both code paths would have to be maintained and tested.

## Consequences

- A new core dependency (`league/flysystem` and its local adapter), pinned to a version supporting the minimum PHP version of the branch.
- **Moving a storage off the local disk requires a module shipping the adapter.** Such a module must not be uninstalled while a storage uses it.
- PrestaShop becomes able to run several instances against shared object storage, with no file system mounted between them, for the directories that have a storage.
- The module storages of 0027 can move to another backend with no change in the modules, except where they use `localPath()`.
- Code handling files becomes unit-testable with the in-memory adapter.
- A shop can serve the public files of its modules from a bucket or a CDN through `publicUrl()`, and its images once the amendment on product images lands.
- **Friendly image URLs do not follow the images to another backend.** Product and category images are served through rewrite rules generated by `Tools::generateHtaccess()` towards `img/p/` and `img/c/`, which only work on the local disk. With `images` on a bucket, `Link` would return `publicUrl()` instead, unless the CDN in front of the bucket rewrites the same URLs. This is left to the amendment on product images and URLs.
- A new optional project file, `app/config/storage.yml`, has to be documented, kept out of the repository and preserved by the upgrade tool. It is written with Flysystem services, so a future change of library would be a breaking change for the shops using it.
- Modules and custom code that keep using `_PS_*_DIR_` and native calls will not see files stored in another backend. Until the core consumers are migrated and the practice is documented, mixed setups are possible; this is the main risk of the whole effort.
- **Files in a remote storage leave the host backups**, and the backup of the upgrade tool: a restored backup points to files it does not contain. Backing up a remote storage becomes the operator's job; `storage.yml.dist` recommends bucket versioning or replication.
- **A cloned environment must point to another bucket.** Cloning a shop to staging copies `storage.yml`, and the staging shop would then write and delete in the production bucket. The documentation says so.
- Object storage has no atomic rename, no real directories and a per-call latency. Code written against the storage must stop assuming otherwise, which is precisely what the migration PRs have to review area by area.

## Open questions

1. **Existence checks in the front office.** It calls `file_exists()` per image, which becomes a network round trip per call against object storage. Caching the result or assuming existence is a behavior change, to be settled by the amendment on product images.
2. **Temporary or signed URLs for `downloads`.** Streaming a large virtual product through PHP from a bucket is costly; a signed URL served by the bucket would avoid it. Flysystem already provides `temporaryUrl()` on its object storage adapters, and the interface may grow in a minor version (section 1), so this can be added when a backend needs it.
