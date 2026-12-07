# AssetAndy build plan

AssetAndy is a media library for content creation that you can take across devices. You collect assets (from a URL,
a URI, an API, a screen capture or a file) and file each one by type. They go into an `AssetAndy` folder on every
storage you connect: this device, OneDrive, Google Drive and Azure Blob Storage. You can copy everything to every
storage, remove a file from just one of them, disconnect one, or rebase them all onto one storage. StreamStudio,
Soundboard and ReelForge read the same library, and over time it replaces their separate asset collections.

This file is the plan of record. Its readers are the coding models that build AssetAndy one milestone at a time
(Claude Sonnet starts; later models continue) and the owner who reviews their work. **Read the whole of sections 0–4
before starting any milestone.**

---

## 0. How to use this plan (for every model)

1. Find the first milestone in the **Status** table (section 9) that isn't `done` and whose dependencies are `done`. Do
   only that milestone in a session, unless it is marked `small` and the next one is too.
2. Each milestone lists **Build**, **Tests** and **Done when**. A milestone is not done until every item under
   **Done when** is true and the commands in section 8 pass.
3. When you finish, in the same pull request:
   - set the milestone to `done` in section 9 and add the PR number;
   - add an entry to the **Decision log** (section 10) for every choice the plan left open or that you changed;
   - if you found the plan wrong, fix the plan here rather than working around it silently.
4. Never change files in StreamStudio, Soundboard or ReelForge from this repository. Porting means **copying** code
   in with attribution (section 2.4). Changes those apps need are listed in milestone M16, and each is made in that
   app's own repository.
5. Keep commits small. Every public type in `AssetAndy.Core` needs tests. Build the UI against `AssetAndy.Core` and
   keep its logic out of `.razor` files.
6. If a step needs a credential, an app registration or a real device, don't fake success. Build it so it can be
   checked against fakes, write down exactly what is still unchecked under the milestone's **Not checked** note, and
   leave the item for the owner.

---

## 1. What we are building

| Surface | Technology | Where it starts from |
| --- | --- | --- |
| Desktop app (Windows) | .NET MAUI Blazor Hybrid, `net10.0-windows10.0.19041.0` | StreamStudio **StorageBuddy.App** |
| Phone app (Android) | Same MAUI project, `net10.0-android`, plus native Android pieces (share target, overlay bubble) | StorageBuddy.App `Platforms/Android` |
| Shared logic | `AssetAndy.Core`, plain `net10.0` (no MAUI, no Windows), so it builds and tests on Linux | StorageBuddy.Core |
| Browser extensions (Chrome, Edge, Brave) | One Manifest V3 extension, plain JavaScript modules, no bundler | new |
| Bridge from browser to desktop app (later) | `AssetAndy.Bridge`, a `net10.0` console app used as a native messaging host | new |
| Library reader for other apps | Versioned `library.json` format, plus `AssetAndy.Core` for C# apps and a small TypeScript reader for web apps | new |

**Look and feel.** AssetAndy's screens use ReelForge's theme: the dark `#0b0b0f` stage, one bright accent (pink
`#ff3d6e` by default), a light theme beside the dark one, and the same **Appearance** options (Theme System/Light/Dark,
Style Standard/Pure/Warm/Slate/High contrast, 15 accents or a custom one, and Corners Sharp/Standard/Round through
`--rs`). The home screen is a set of tiles, one for each micro-app, laid out like ReelForge's home and Clip studio.
Layout and behaviour come from StorageBuddy and Soundboard: a side rail on desktop, a bottom nav on phones, a
transfer tray, inline confirm panels instead of modal dialogs, and plain, second-person wording.

**Out of scope for v1:** iOS and macOS, Linux desktop, store listings, automatic updates, editing media,
de-duplicating similar (rather than identical) files, and any AssetAndy-run server.

---

## 2. StorageBuddy is the base

StorageBuddy lives in `GhuumiRuma/StreamStudio` (branch `main`), in:

- `src/StreamStudio.StorageBuddy.Core/`: `BlobPath.cs`, `IStorageBrowser.cs`, `StorageModels.cs`,
  `StorageConnection.cs`, `AzureBlobStorageBrowser.cs`, `Properties/AssemblyInfo.cs`
- `src/StreamStudio.StorageBuddy.App/`: the MAUI Blazor Hybrid app (Windows and Android)
- `tests/StreamStudio.StorageBuddy.Tests/`: xUnit v3 tests, including a fake `BlobContainerClient`
- Central packages: `Directory.Packages.props` (group `StorageBuddy`), `global.json` (SDK `10.0.100`, test runner
  `Microsoft.Testing.Platform`), and `NuGet.Config` (nuget.org only, with source mapping)

To read it, download the archive: `https://codeload.github.com/GhuumiRuma/StreamStudio/tar.gz/refs/heads/main`.

### 2.1 What StorageBuddy gives us, and what we keep

| StorageBuddy | Keep as is | Change for AssetAndy |
| --- | --- | --- |
| `IStorageBrowser` (List, Exists, Upload, Download, CreateFolder, Rename, Delete, all with progress and cancellation) | The shape and the conventions: `string? prefix` paths, `IProgress<StorageTransferProgress>`, `CancellationToken` last | Add `GetAsync(path)` (one entry with its metadata), and `StorageEntry.ContentHash` (MD5 or SHA-256 when the provider has one) and `StorageEntry.ProviderId` (Drive needs file IDs). Rename it to `IStorageProvider`. |
| `BlobPath` (normalize, combine, parent, leaf, parents, name validation, folder marker) | All of it; it is the defence against path traversal | Rename it to `LibraryPath`, with the marker `.assetandy-folder`. Every provider (not only Azure) must send each path through it. |
| `StorageModels`: `StorageEntry`, `StorageTransferProgress`, `StorageProblem`, `StorageBuddyException` | `StorageProblem` (Invalid, Conflict, NotFound, AccessDenied, Unavailable) and its messages | Rename the exception to `AssetAndyException`. Add `StorageProblem.QuotaExceeded` and `StorageProblem.SignInRequired`. |
| `AzureBlobStorageBrowser` | Everything: retry options, If-None-Match uploads, copies guarded by ETag, rollback of a folder rename, cleanup of an aborted copy, and the error mapping | Root everything under `AssetAndy/` inside the container, and allow a SAS-URL constructor (ReelForge uses SAS, and the browser extension needs it). |
| `StorageConnection` (tenant, client, service address, container, with validation) | The validation rules and messages | Turn it into `AzureBlobConnection`, one kind of `StorageLocation` (section 3.2). |
| `StorageBuddySession` (one session object, a `RunAsync` gate, `Problem`/`Notice`, transfers list, `Changed` event) | The pattern exactly: one operation at a time per mount, a cancellable `Stop()`, and the last 30 transfers | Split it into `LibrarySession` (the library and collecting) and `MountSession` (one for each connected storage), both raising `Changed`. |
| `MsalStorageSignIn` (MSAL public client, token cache in `SecureStorage`, `TokenCredential`, Android redirect `storagebuddy://auth`) | Everything | Make it one MSAL sign-in per connection with scopes chosen by provider: `https://storage.azure.com/.default` for Azure; `Files.ReadWrite` and `offline_access` for OneDrive, with authority `common` so personal Microsoft accounts work. The redirect becomes `assetandy://auth`. |
| `StorageConnectionStore` (JSON in `SecureStorage`) | The approach and error handling | Store a **list** of locations under the key `assetandy.locations.v1`. |
| `MauiFileTransferService` (FilePicker, and FileSaver through a temp file) | Everything | Add `PickForCollectAsync`, which hands files to the collector instead of a mount. |
| UI: `MainLayout` (desktop rail, mobile nav, transfer tray), `Home` (breadcrumb, search, file table, inline editor, selection bar, keyboard: Enter, F2, Delete, Ctrl+U), `Transfers`, `Settings`, `ConnectionEditor`, `AppIcon` (inline SVG), `SessionComponent` | The structure, the keyboard model, the inline confirm panels, the transfer tray and the wording style | Restyle to ReelForge tokens (section 6). Add more icons to `AppIcon`. `Home` becomes the tile launcher; the file table moves to **Storage → Browse**. |
| `wwwroot/app.css` (1536 lines, teal "filing cabinet" look) | The layout rules (rail, nav, table, tray, safe areas) | Replace its colours with ReelForge tokens and write radii as `calc(Npx * var(--rs))`. |
| Platforms: Android `MainActivity` (MSAL continuation), `BrowserTabActivity`, manifest; Windows `App.xaml`, `app.manifest`, `Package.appxmanifest` | Everything | Change names and IDs to `com.ghuumiruma.assetandy`. Add Android share target, overlay and protocol intent filters (M12), and on Windows the `assetandy:` protocol (M13). |
| Tests: `BlobPathTests`, `StorageConnectionTests`, `AzureBlobStorageBrowserTests` (`TestContainer` fake) | Port them all | Rename them, and keep the fake container for Azure tests. |

### 2.2 StorageBuddy rules AssetAndy keeps

- **No account keys.** Azure uses Microsoft sign-in (`TokenCredential`) or a limited container SAS URL. A SAS is kept
  only for the session unless you choose to save it on the device (ReelForge's rule).
- **Secrets live only in `SecureStorage`** (on Windows it's DPAPI, on Android the Keystore). Never log them, never put
  them in `library.json`, and never put them in a backup.
- **Nothing is overwritten silently.** Uploads use create-only conditions (If-None-Match `*` on Azure,
  `@microsoft.graph.conflictBehavior=fail` on OneDrive, and a name check before create on Drive). A clash becomes
  `StorageProblem.Conflict`, and the sync engine handles it (section 4.5).
- **One operation at a time per mount**, which can always be stopped, with progress shown in the transfer tray.
- **Wording:** plain, second person; say what happened and what to do next. For example: "AssetAndy can't reach
  Google Drive. Check your connection and try again."

### 2.3 What other apps contribute

| From | What | Used in |
| --- | --- | --- |
| ReelForge `src/styles.css` `:root` and `[data-theme='light']` | Colour tokens (`--stage`, `--panel`, `--raised`, `--raised-2`, `--line`, `--text`, `--dim`, `--accent`, `--accent-fill`, `--accent-press`, `--on-accent`, `--danger`, `--rs`, safe-area variables) | `wwwroot/css/tokens.css` |
| ReelForge `src/state/appearance.ts` | `STYLES` (5 styles × dark/light), `ACCENTS` (15), `CORNERS` (0.25 / 1 / 1.5), accent adjustment so text keeps 4.5:1 | `AssetAndy.App/Appearance/` (ported to C#; it writes a `<style id="aa-look">`) |
| ReelForge `PRODUCT.md`, "Appearance safety" | Text 4.5:1 or better under every option, errors stay red whatever the accent, every new colour gets a token for each theme and style | Rules for M9 and M10 |
| ReelForge home and Clip studio | A grid of large tiles with an icon, a bold title and a one-line description | Home tile launcher (M10) |
| ReelForge `StorageAccountSheet` and `CloudExplorer` | SAS URL validation (`sp` must include `l` to list), and a browse-then-download flow | Azure SAS option (M1), browser extension (M14) |
| Soundboard `src/storage/import.ts` and StreamStudio `MediaLibrary.cs` | Telling file types apart by content, a size limit, friendly import errors | `AssetClassifier` (M3) |
| Soundboard `DESIGN.md` | 44 px touch targets, phone layout below about 720 px, reduced motion, undo bar for 10 seconds | M9 and M10 |
| StreamStudio `CloudLibrary.Contracts` (`CloudFileFormats`, `CloudLibraryRules`) | Name length 200, `NameFor` (fix the extension and cut long names safely), SHA-256 checks | `AssetName` (M3), `library.json` (M4) |

### 2.4 Licence and attribution

StreamStudio is **GPL-3.0**, and ReelForge has its own **ReelForge License 1.0**. Copying StorageBuddy code makes
AssetAndy a derived work. **Before M1, the owner must choose one** (recorded in the Decision log):

- (a) License AssetAndy under GPL-3.0 (simplest), or
- (b) As the sole copyright holder, relicense the ported files for AssetAndy, and say so in `THIRD_PARTY_NOTICES.md`.

Every ported file starts with
`// Ported from GhuumiRuma/StreamStudio src/StreamStudio.StorageBuddy.Core/<File>.cs (commit <sha>).`

---

## 3. Architecture

### 3.1 Repository layout (target)

```
AssetAndy.slnx
global.json                      # copy of StreamStudio's: sdk 10.0.100, rollForward latestFeature, MTP runner
Directory.Build.props            # Nullable, ImplicitUsings, LangVersion latest, NuGetAudit (NO global TargetFramework)
Directory.Packages.props         # central versions; start from StreamStudio's "StorageBuddy", "Tests", Azure groups
NuGet.Config                     # nuget.org only, with source mapping (copy)
.editorconfig  .gitignore  LICENSE  THIRD_PARTY_NOTICES.md
src/
  AssetAndy.Core/                # net10.0 class library, no MAUI
    Storage/                     # LibraryPath, StorageModels, IStorageProvider, AssetAndyException
    Storage/Azure/               # AzureBlobStorageProvider, AzureBlobConnection
    Storage/OneDrive/            # OneDriveStorageProvider (Microsoft Graph REST)
    Storage/GoogleDrive/         # GoogleDriveStorageProvider (Drive v3 REST)
    Storage/Local/               # LocalFolderStorageProvider
    Library/                     # AssetKind, AssetClassifier, AssetName, LibraryLayout, LibraryManifest, LibraryMount
    Sync/                        # Inventory, SyncPlanner (pure), SyncPlan, SyncExecutor
    Collect/                     # ICollector, UrlCollector, UriCollector, ApiCollector, CollectGuard, CollectedAsset
    Auth/                        # ITokenSource (abstraction; MSAL and Google live in the app)
  AssetAndy.App/                 # MAUI Blazor Hybrid: net10.0-android; net10.0-windows10.0.19041.0
    Services/  Components/  Appearance/  Platforms/Android/  Platforms/Windows/  wwwroot/  Resources/
  AssetAndy.Bridge/              # (M15) net10.0 console, native messaging host
tests/
  AssetAndy.Core.Tests/          # xunit.v3; runs on Linux
extension/                       # MV3 extension (Chrome, Edge, Brave)
  manifest.json  background.js  popup.html  popup.js  options.html  options.js  lib/*.mjs  test/*.test.mjs
packages/library-js/             # (M16) TypeScript reader for library.json
docs/library-format.md           # the integration contract (M4)
.github/workflows/ci.yml
```

`Directory.Build.props` must **not** set a Windows `TargetFramework` the way StreamStudio's does. Core and its tests
must build on Linux, because the coding agents run there.

### 3.2 Storage locations

```csharp
public enum StorageKind { ThisDevice, LocalFolder, AzureBlob, OneDrive, GoogleDrive }

public abstract record StorageLocation
{
    public required string Id { get; init; }            // stable GUID "N"
    public required string DisplayName { get; init; }   // "OneDrive (me@outlook.com)"
    public abstract StorageKind Kind { get; }
    public bool IsHome { get; init; }                   // exactly one: where the app reads from first
}
public sealed record ThisDeviceLocation : StorageLocation { }                         // FileSystem.AppDataDirectory/AssetAndy
public sealed record LocalFolderLocation : StorageLocation { public required string FolderPath { get; init; } } // any folder; also a OneDrive/Google Drive desktop-synced folder
public sealed record AzureBlobLocation : StorageLocation { public AzureBlobConnection? SignIn { get; init; } public bool UsesSas { get; init; } } // SAS itself is in SecureStorage
public sealed record OneDriveLocation : StorageLocation { public required string ClientId { get; init; } public string Authority { get; init; } = "common"; }
public sealed record GoogleDriveLocation : StorageLocation { public required string ClientId { get; init; } public bool FullDriveAccess { get; init; } }
```

These are saved as a polymorphic JSON list (`[JsonPolymorphic]` with the discriminator `kind`) in `SecureStorage`
under `assetandy.locations.v1`.

**"Mount"** means: open a provider for a location, make sure `AssetAndy/` and its category folders exist
(section 3.3), read or create `AssetAndy/.assetandy/library.json`, and keep the `MountSession` ready. The **home**
mount is the one the app reads from first and caches. "This device" is home until you make another location home.

### 3.3 Inside every AssetAndy folder

```
AssetAndy/
  Images/        # static images: png, jpg/jpeg, webp (not animated), bmp, heic, svg
  GIFs/          # animated: gif, animated webp, apng
  Videos/        # mp4, mov, webm, mkv, m4v
  Audio/         # mp3, wav, ogg, m4a, flac, aac    (needed by Soundboard and StreamStudio)
  Text/          # txt, md, json, csv, srt, vtt, html snippets, and saved URLs (.url.txt)
  Misc/          # everything else
  .assetandy/
    library.json # the manifest (section 4.1)
```

Folder names are fixed English names; the app shows them translated if it is ever localised. A provider shows only
what is inside `AssetAndy/`; it never lists or touches anything outside that folder.

### 3.4 How each provider works

| Provider | Sign-in | Root | Notes |
| --- | --- | --- | --- |
| **This device** | none | `FileSystem.AppDataDirectory/AssetAndy` | Implemented by `LocalFolderStorageProvider`. |
| **Local folder** | none (Windows folder picker; Android uses the Storage Access Framework tree URI through a small `ContentResolver` adapter in the app) | `<chosen>/AssetAndy` | On Windows, pointing this at `OneDrive\` or `Google Drive\My Drive\` gives you desktop sync with no API at all. Core implements it with `System.IO`; the Android SAF adapter implements the same interface in the app project. |
| **Azure Blob** | MSAL `https://storage.azure.com/.default` (from StorageBuddy) **or** a container SAS URL | `AssetAndy/` prefix in the container | Ported `AzureBlobStorageBrowser`. The SAS URL needs `r,a,c,w,l,d` for full use; read-only SAS (`r,l`) can be mounted as **read-only**. |
| **OneDrive** | MSAL, `Files.ReadWrite offline_access`, authority `common` | `/me/drive/root:/AssetAndy:` | Microsoft Graph v1.0 REST through `HttpClient`; no Graph SDK needed. Upload under 4 MB: `PUT …:/content`; larger files: `createUploadSession` in 8 MiB chunks (multiples of 320 KiB). Conflicts: `@microsoft.graph.conflictBehavior=fail`. Hash: `file.hashes.quickXorHash` (implement QuickXorHash in Core, with tests), or SHA-256 from our manifest. Throttling: follow `Retry-After` on 429/503. |
| **Google Drive** | OAuth 2.0 with PKCE. Windows: system browser plus a loopback redirect on `http://127.0.0.1:<random port>`. Android: see risk R2. Scope `drive.file` by default; `drive` only when you turn on full access. | A folder named `AssetAndy` in My Drive root (found by `appProperties.assetandy='root'`, otherwise created) | Drive v3 REST through `HttpClient`. Drive works by IDs, so the provider resolves paths to IDs and caches them per session. Upload: resumable (`uploadType=resumable`) in 8 MiB chunks. Hash: `md5Checksum` / `sha256Checksum`. Note: with `drive.file`, files you put into the folder **through the Drive website** are invisible to AssetAndy; the Storage screen says so and offers full access. |

Every provider:

- gets an `HttpClient` (or Azure client) that can be injected, so tests use a fake `HttpMessageHandler`;
- maps HTTP 401/403 → `AccessDenied` (or `SignInRequired` when the token has expired), 404 → `NotFound`,
  409/412 → `Conflict`, 507 or `storageQuotaExceeded` → `QuotaExceeded`, and anything else → `Unavailable`;
- passes every path through `LibraryPath` before building a URL, and escapes path segments in URLs
  (`Uri.EscapeDataString` per segment);
- only sends tokens or data to a server-provided URL (upload session, download redirect, next page) when it is `https`
  and its host is on that provider's allow-list. OneDrive starts with `graph.microsoft.com`, `api.onedrive.com`,
  `*.1drv.com` and `*.sharepoint.com`; Drive with `www.googleapis.com`. M6 and M7 check these lists against real
  responses and record them in the Decision log. Pre-authenticated URLs (`uploadUrl`, `downloadUrl`) are called
  **without** the `Authorization` header.

### 3.5 How the app is organised

```
AssetAndy.App
  Services/
    LocationStore            # list of StorageLocation in SecureStorage (from StorageConnectionStore)
    MicrosoftSignIn          # MSAL per location (from MsalStorageSignIn), implements ITokenSource + TokenCredential
    GoogleSignIn             # OAuth PKCE, refresh token in SecureStorage, implements ITokenSource
    ProviderFactory          # StorageLocation -> IStorageProvider
    MountSession (one per location)  # from StorageBuddySession: RunAsync gate, Items, Prefix, Transfers, Problem/Notice
    LibrarySession           # home mount, the catalog (merged manifest), collecting, replicate/rebase/remove commands
    FileTransferService      # from MauiFileTransferService
    QuickCollectRouter       # handles share intents, assetandy:// links, overlay actions, and extension bridge messages
    AppearanceService        # theme, style, accent, corners -> <style id="aa-look">
```

---

## 4. The library and sync model

### 4.1 `library.json` (the integration contract, written to `docs/library-format.md` in M4)

```json
{
  "format": "assetandy-library",
  "version": 1,
  "libraryId": "3f0c…",                 // same on every mount of one library
  "updatedAt": "2026-12-07T03:00:00Z",
  "assets": [
    {
      "id": "01JF…",                     // ULID, made when the asset is collected
      "path": "Images/Sunset banner.png",// relative to AssetAndy/
      "kind": "image",                   // image | gif | video | audio | text | misc
      "contentType": "image/png",
      "size": 123456,
      "sha256": "…64 hex…",
      "addedAt": "…", "modifiedAt": "…",
      "source": { "type": "url", "value": "https://…" },   // url | uri | api | file | screen | clipboard | share | extension
      "tags": [], "title": null
    }
  ],
  "tombstones": [ { "id": "01JF…", "path": "Images/old.png", "sha256": "…", "deletedAt": "…" } ],
  "excluded":   [ { "id": "01JG…", "excludedAt": "…" } ]    // removed from THIS mount only
}
```

Rules:

- Readers must ignore fields they don't know. Writers keep the fields they don't know when they rewrite the file.
- Write the file safely: write `library.json.tmp`, then replace `library.json`, using the provider's conditional write
  (Azure ETag, Graph `eTag`/`If-Match`, Drive `If-Match` on the revision). If the write fails with `Conflict`, read
  the file again, merge, and retry (at most 3 times).
- Asset files stay the source of truth. If `library.json` is lost, `Rescan` builds it again from the files
  (classifying each file, computing its SHA-256, and giving it a new id).

### 4.2 Merging manifests

`LibraryCatalog.Merge(IEnumerable<LibraryManifest>)` is pure and has tests:

- assets are matched by `id`; when two copies disagree, the one with the newer `modifiedAt` wins;
- a tombstone wins over a live asset with the same `id` only if `deletedAt >= modifiedAt` (so an old snapshot can't
  bring back something you deleted, which is ReelForge's rule);
- `excluded` is **per mount** and is never merged into the other mounts.

### 4.3 What you can do (exact meaning)

| Action | What happens | Asks first? |
| --- | --- | --- |
| **Collect** | The asset is classified, named (`AssetName`), and written to the **home** mount. If **Copy new assets everywhere** is on (default: off), it is also queued to every other mount. | No |
| **Copy to all** (replicate) | For each mount, every live asset in the merged catalog that the mount lacks, and hasn't excluded, is copied there from any mount that has it (home first). Nothing is deleted. | Shows a summary (count and size per mount) and asks once |
| **Remove from *mount X*** | Deletes the file on X only and adds its `id` to X's `excluded` list, so **Copy to all** won't put it back. | Yes, inline confirm |
| **Delete everywhere** | Deletes the file on every connected mount and adds a tombstone to every manifest. Mounts that aren't connected pick up the tombstone the next time they connect. | Yes, inline confirm, and it names the mounts |
| **Include again** | Takes the `id` off X's `excluded` list and copies the file back. | No |
| **Rebase onto *mount X*** | X becomes the source of truth: every other mount gets X's live set (missing files copied, files X doesn't have **deleted**, X's tombstones and exclusions taken on). Before anything changes it shows a **preview** (`SyncPlan`) listing what each mount will gain and lose. | Yes, a preview you must accept; deletions are listed by name |
| **Make home** | X becomes the place the app reads from first. Nothing is copied. | No |
| **Disconnect** | Signs out and forgets the location and its secrets on this device. **Files stay where they are.** (This is StorageBuddy's "Remove from this device".) | Yes, inline confirm |
| **Rescan** | Builds the mount's manifest again from its files (section 4.1). | No |

### 4.4 `SyncPlanner` (pure, the most tested code in the repo)

```csharp
public sealed record MountInventory(string MountId, bool ReadOnly, LibraryManifest Manifest,
                                    IReadOnlyDictionary<string, StorageEntry> FilesByPath);
public abstract record SyncStep(string MountId);
public sealed record CopyStep(string FromMountId, string MountId, LibraryAsset Asset) : SyncStep(MountId);
public sealed record DeleteStep(string MountId, LibraryAsset Asset, string Reason) : SyncStep(MountId);
public sealed record RenameForConflictStep(string MountId, LibraryAsset Asset, string NewPath) : SyncStep(MountId);
public sealed record WriteManifestStep(string MountId, LibraryManifest Manifest) : SyncStep(MountId);
public sealed record SyncPlan(IReadOnlyList<SyncStep> Steps) { /* totals per mount, by kind, bytes */ }

public static class SyncPlanner
{
    public static SyncPlan CopyToAll(IReadOnlyList<MountInventory> mounts, string homeMountId);
    public static SyncPlan RemoveFrom(IReadOnlyList<MountInventory> mounts, string mountId, string assetId);
    public static SyncPlan DeleteEverywhere(IReadOnlyList<MountInventory> mounts, string assetId, DateTimeOffset now);
    public static SyncPlan RebaseOnto(IReadOnlyList<MountInventory> mounts, string sourceMountId);
}
```

`SyncExecutor` runs a plan step by step through `IStorageProvider`. It streams each copy through a temp file
(StorageBuddy's `SaveDownloadAsync` pattern) and checks the SHA-256 after the download and before the upload. It
reports progress as transfers, stops cleanly when cancelled, and writes the manifests **last**, so a sync that stops
halfway is simply finished by the next run.

### 4.5 Conflicts and edge cases (each one needs a test)

- **Same path, different content** on two mounts: keep both. The newer one keeps the name; the other becomes
  `Name (2).ext` (then `(3)`, …) through `RenameForConflictStep`.
- **Same content, different paths** (same SHA-256): treat them as one asset and keep the home mount's path.
- **Files added outside the app** (no manifest entry): on mount or Rescan they are adopted as new assets (new id,
  classified, hashed).
- **Read-only mount** (SAS without write permission): it is never a copy target, and it can't be the target of a
  rebase. It can be a rebase source.
- **Mount unavailable** during an action: its steps are skipped and listed as "Not reached", and the rest go ahead.
- **Quota exceeded:** stop copying to that mount, keep going to the others, and tell you which mount is full.
- **Very large libraries:** inventories are listed per category folder, with paging; the planner handles at least
  20,000 assets (StreamStudio's `MaxAssets`) in under one second, checked by a test.

---

## 5. Collecting (the micro-apps)

Every collector returns `CollectedAsset { Stream Content; long? Length; string SuggestedName; string? ContentType;
AssetSource Source }`. `LibrarySession.AddAsync` then:

1. **Sniffs** the first 64 bytes, and `AssetClassifier` picks the kind using, in order, magic bytes, then the stated
   content type, then the extension. Animation is detected for GIF (more than one frame), WebP (`ANIM` chunk) and
   APNG (`acTL`).
2. **Names** it with `AssetName.For(suggested, contentType)`: the extension is fixed to match the content, the name is
   cut to 200 characters without splitting a surrogate pair, characters not allowed on Windows, Android, OneDrive or
   Drive (`\ / : * ? " < > |` and control characters) are replaced with `-`, reserved Windows names (`CON`, `NUL`, …)
   get `_` added, and an empty name becomes `asset`.
3. Writes it to `AssetAndy/<Category>/<name>` on the home mount, picking `Name (2).ext` if the name is taken. It
   computes the SHA-256 while writing, adds the manifest entry, and saves the manifest.

| Micro-app (tile) | Input | Collector | Rules |
| --- | --- | --- | --- |
| **Files** | File picker (several files); Android share target; drag and drop onto the window on Windows | `FileCollector` | Default size limit 2 GB per file (a setting). |
| **URL** | A link you paste or type; the clipboard is offered if it holds a URL | `UrlCollector` | `https` (and `http` only after you turn it on). Follows at most 5 redirects, checking each one. The name comes from `Content-Disposition`, then the URL's path, then the host. A web page (`text/html`) is offered either as **Save link** (a `.url.txt` text asset holding the URL and title) or **Find media on this page** (reads `og:image`, `og:video`, `<img>`, `<video>`, `<source>`, and lets you tick the ones to collect). |
| **URI** | `data:` URIs, Android `content://` (from share or overlay), `file://` on desktop | `UriCollector` | `data:` is decoded as base64 or percent-encoded, with a 50 MB limit. `content://` is opened only through `ContentResolver` in the app. `file://` only after you pick it. |
| **API** | Method (GET or POST), URL, headers (each one can be marked **secret**; secret values go into `SecureStorage`), optional body, and an optional **JSON path** to the media URLs (`$.data[*].url` style; a small built-in subset: `.` `[n]` `[*]`) | `ApiCollector` | If the response is media, it's collected as is. If it's JSON and there's no path, the response is saved as a `.json` text asset. With a path, each URL it finds goes through `UrlCollector`. Requests can be saved as named **recipes** (tiles of their own). |
| **Screen** | Windows: **Snip** (launches `ms-screenclip:`, and when the snip lands on the clipboard it's collected through WinRT `Clipboard.GetContent()`). Android: overlay **Screen**, a one-time `MediaProjection` capture. | `ScreenCollector` (platform) | Always needs a tap from you; nothing is captured in the background. |
| **Clipboard** | An image, a URL or text on the clipboard | routes to the matching collector | |
| **Library** | Browse by category tabs (All, Images, GIFs, Videos, Audio, Text, Misc), search, thumbnail grid or list, preview, and per asset: open, share, copy link (if the provider gives one), see which mounts have it, remove from a mount, delete everywhere | — | Thumbnails are cached locally; images and GIFs are drawn by the WebView and videos show their first frame where the platform can make one. |
| **Storage** | Connected locations with their status; Connect (choose a provider); per location: Make home, Copy to all, Rebase onto, Browse (StorageBuddy's file table, limited to `AssetAndy/`), Rescan, Disconnect | — | |
| **Transfers** | StorageBuddy's transfers page | — | |
| **Settings** | Appearance (ReelForge), collecting defaults (size limit, allow http, copy new assets everywhere), About | — | |

**Collecting safely (`CollectGuard`, in Core, with tests):**

- Allow only `http`/`https` for remote fetches. Refuse `localhost`, loopback, link-local (`169.254/16`, `fe80::/10`),
  private ranges (`10/8`, `172.16/12`, `192.168/16`, `fc00::/7`) and `0.0.0.0` **after DNS resolution and again on
  every redirect** when the request comes from a link, the browser extension or the overlay. A URL you type yourself
  can reach private addresses only once you turn on the Settings switch **Allow local network addresses**.
- Every fetch has a timeout (30 seconds to connect, then a stall timeout) and a size limit (it stops once the limit is
  passed, even if `Content-Length` was missing or wrong).
- A server's name for the file is never used as a path. It always goes through `AssetName` and then `LibraryPath`.
- No cookies or browser credentials are sent from the app. API secrets are sent only to the host they were saved for.

---

## 6. UI

- **Shell (from StorageBuddy `MainLayout`):** on desktop, a left rail with the brand, then Home, Library, Storage,
  Transfers and Settings, and the home mount's status at the bottom. On phones, a bottom nav with the same five. The
  transfer tray floats above the content. Safe-area insets apply.
- **Home:** the AssetAndy mark, a one-line status ("412 assets · home: OneDrive · 3 connected"), then the **tile
  grid** (`minmax(160px, 1fr)`, 16 px gap, tiles at least 128 px tall, corners `calc(18px * var(--rs))`): Files, URL,
  URI, API, Screen, Clipboard, Library, Storage, and one tile per saved API recipe. Each tile has an icon from
  `AppIcon`, a bold title and one plain line ("Save a file from this device").
- **Tokens:** `wwwroot/css/tokens.css` copies ReelForge's dark and light palettes exactly. `--accent-fill` sits behind
  white text, and `--danger` stays red whatever the accent.
- **Appearance:** a port of ReelForge's `appearance.ts` to C# (`Appearance/Look.cs`, `Appearance/Styles.cs`,
  `Appearance/AccentAdjust.cs`), with unit tests that every style × theme × preset accent reaches 4.5:1 for text, dim
  text and accent text. They live in `AssetAndy.Core` under `Appearance/` so they run on Linux. `index.html` applies
  the saved look before the first paint (ReelForge's inline-script approach).
- **Accessibility:** 44 px touch targets, a visible focus ring, reduced motion, keyboard use as in StorageBuddy
  (Enter, F2, Delete, Ctrl+U for collecting files, Ctrl+L for URL), and labels a screen reader can say.

---

## 7. Platforms

### 7.1 Android (M12)

- **Share target:** `ACTION_SEND` / `ACTION_SEND_MULTIPLE` for `*/*` and `text/plain`, through a `ShareActivity`
  (`Exported = true`, `NoHistory`). Files go to `UriCollector` (`content://`) and text containing a URL goes to
  `UrlCollector`. This is the main way in for "I downloaded a file in Chrome on my phone": Chrome → Downloads →
  Share → AssetAndy.
- **Quick-collect bubble (overlay):** an `OverlayService`, a foreground service using
  `TYPE_APPLICATION_OVERLAY` after you grant `SYSTEM_ALERT_WINDOW` through
  `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`. It is a round AssetAndy icon you can drag and that snaps to the edge.
  A tap **expands it into a short list**: **URL** (collects the URL on the clipboard, or opens a small paste box),
  **Screen** (one-time `MediaProjection` capture; on Android 14+ the foreground service type `mediaProjection`, with
  consent asked each time), **File** (`ACTION_OPEN_DOCUMENT` through a see-through `QuickPickActivity`, opening in
  Downloads), and **Open AssetAndy**. A second tap, or a tap outside, collapses it. A notification action stops the
  bubble. Turn it on or off in Settings → **Quick-collect bubble**.
- **Deep link:** `assetandy://collect?url=…` (and `assetandy://auth` for MSAL) through intent filters, handled by
  `QuickCollectRouter`, which applies the remote-fetch rules in section 5 because the link came from outside the app.
- **Background:** a large copy keeps going in a `dataSync` foreground service with progress in a notification.

### 7.2 Windows (M13)

- **Protocol:** register `assetandy:` in `HKCU\Software\Classes\assetandy` on first run (the app isn't packaged,
  `WindowsPackageType=None`, as in StorageBuddy). A single instance passes later links to the running window.
- **Snip:** as in section 5. Drag and drop files onto the window.
- **Optional tray icon** with Quick collect (URL from the clipboard, Snip, Files). This is a stretch goal and can be
  skipped.

### 7.3 Browser extensions (M14 and M15)

One MV3 package works in Chrome, Edge and Brave (they share the Chromium extension API). Permissions:
`contextMenus`, `downloads`, `activeTab`, `storage`, `scripting` (only for **Find media on this page**), and
`nativeMessaging` (from M15). No `<all_urls>` host permission; `activeTab` covers it.

- **Popup (quick collect):** tiles for **This page's URL**, **Screenshot of this tab** (`chrome.tabs.captureVisibleTab`),
  **Find media on this page**, and **Upload a file**.
- **Right-click menus:** "Collect image to AssetAndy", "Collect video", "Collect link", "Collect selection as text".
- **Where things go:**
  - M14 (no desktop app needed): `chrome.downloads.download({ filename: 'AssetAndy/<Category>/<name>',
    conflictAction: 'uniquify' })`. The desktop app mounts `Downloads` as a **Local folder** location, or you set
    **Inbox folder** in Settings and the app imports new files from it. Optional: a container **SAS URL** in the
    extension's options lets it upload straight to Azure (the same `PUT` with `x-ms-blob-type: BlockBlob` and
    `If-None-Match: *` that ReelForge uses).
  - M15: a **native messaging host** `com.ghuumiruma.assetandy` (`AssetAndy.Bridge`) that the desktop app registers
    for Chrome, Edge and Brave (`HKCU\Software\Google\Chrome\NativeMessagingHosts\…`,
    `…\Microsoft\Edge\NativeMessagingHosts\…`, `…\BraveSoftware\Brave-Browser\NativeMessagingHosts\…`).
    `allowed_origins` names only the published extension IDs. The bridge passes `{type:"collect", url|dataUrl, name,
    pageUrl}` to the running app (through a named pipe). Chromium caps host → extension messages at 1 MB and extension
    → host messages at 64 MiB, so replies stay small and screenshots are sent in chunks of 8 MiB or less.
- `lib/classify.mjs` and `lib/name.mjs` match `AssetClassifier` and `AssetName` on the shared cases. Tests use
  `node --test` (`extension/test/*.test.mjs`), as StreamStudio does for its page scripts.

---

## 8. Build, test and CI

Commands the coding models run on Linux:

```bash
dotnet build tests/AssetAndy.Core.Tests -c Release
dotnet test  --project tests/AssetAndy.Core.Tests -c Release     # global.json selects Microsoft.Testing.Platform
node --test extension/test                                       # from M14
# Android app build (optional on Linux; needs the workload, takes a while):
dotnet workload install maui-android && dotnet build src/AssetAndy.App -f net10.0-android -c Release
```

CI (`.github/workflows/ci.yml`), copied from StreamStudio's with the parts AssetAndy doesn't need removed:

- `ubuntu-latest`: restore, build and test Core; `node --test extension/test`.
- `windows-latest`: `dotnet workload restore src/AssetAndy.App/AssetAndy.App.csproj`, then
  `dotnet build AssetAndy.slnx -c Release` (both Android and Windows targets).
- Pin actions by SHA, as StreamStudio does, and run CodeQL (C# and JavaScript) as StreamStudio's `codeql.yml` does.
- On CI, NuGet audit warnings of high or critical severity fail the build (`NU1903`, `NU1904`).

Tests for Core never touch the network. Providers are tested with a fake `HttpMessageHandler` that records requests
and replays canned Graph and Drive responses. Azure is tested with StorageBuddy's `TestContainer` fake. One shared
**provider contract test** (an abstract xUnit class) runs against `InMemoryStorageProvider`,
`LocalFolderStorageProvider` (temp directory), and the faked Azure, OneDrive and Drive providers. It covers
list/create/upload/download/rename/delete, conflicts, and path validation.

---

## 9. Milestones and status

Each milestone is sized for **one agent session**. "Dependencies" must be `done` first. Start Claude Sonnet at
**M0**. M0–M8 are Core-only and can be fully checked on Linux, which suits any model. M9 onwards needs MAUI, and some
items need a real device (marked under **Not checked**).

| # | Milestone | Depends on | Size | Status | PR |
| --- | --- | --- | --- | --- | --- |
| M0 | Repo skeleton | — | small | todo | |
| M1 | Port StorageBuddy Core (paths, models, Azure provider, tests) | M0 | medium | todo | |
| M2 | Local folder and in-memory providers, plus the provider contract tests | M1 | small | todo | |
| M3 | Asset kinds, classifier, names | M0 | small | todo | |
| M4 | Library layout, manifest, mount, `docs/library-format.md` | M2, M3 | medium | todo | |
| M5 | Sync planner and executor | M4 | large | todo | |
| M6 | OneDrive provider (Graph REST, QuickXorHash) | M2 | medium | todo | |
| M7 | Google Drive provider (Drive v3 REST) | M2 | medium | todo | |
| M8 | Collectors (URL, URI, API) and `CollectGuard` | M4 | medium | todo | |
| M9 | MAUI app port of StorageBuddy.App, ReelForge tokens, Appearance | M1 | large | todo | |
| M10 | Home tiles, Library page, collector pages | M8, M9 | large | todo | |
| M11 | Storage page: connect (MSAL, Google, SAS, folder), mounts, sync actions | M5, M6, M7, M10 | large | todo | |
| M12 | Android: share target, overlay bubble, MediaProjection, deep link | M11 | large | todo | |
| M13 | Windows: protocol, Snip, drag and drop | M11 | medium | todo | |
| M14 | Browser extension (MV3), downloads and SAS paths | M3 | medium | todo | |
| M15 | Native messaging bridge | M13, M14 | medium | todo | |
| M16 | Integration: TypeScript reader, adoption notes for StreamStudio, Soundboard and ReelForge | M4 | medium | todo | |

### M0 Repo skeleton

- **Build:** the files in section 3.1's top level, copied and trimmed from StreamStudio (`global.json`,
  `NuGet.Config`, `Directory.Packages.props` with only the packages AssetAndy uses: `Azure.Storage.Blobs`,
  `Microsoft.Identity.Client`, `Microsoft.Maui.Controls`, `Microsoft.AspNetCore.Components.WebView.Maui`,
  `Microsoft.Extensions.Logging.Debug`, `CommunityToolkit.Maui`, `xunit.v3`). An empty `AssetAndy.Core`, an
  `AssetAndy.Core.Tests` with one smoke test, `AssetAndy.slnx` (the App comes in M9), `.gitignore` (bin, obj,
  `*.user`, `.vs`, `node_modules`), CI (the Linux job only for now), `LICENSE` according to section 2.4, and a
  README section "Building".
- **Tests:** the smoke test.
- **Done when:** the commands in section 8 pass on Linux, CI is green, and the licence decision is in the log.

### M1 Port StorageBuddy Core

- **Build:** `Storage/LibraryPath.cs` (from `BlobPath`, marker `.assetandy-folder`), `Storage/StorageModels.cs`
  (with `ContentHash`, `ProviderId`, and the new problems), `Storage/IStorageProvider.cs` (with `GetAsync`),
  `Storage/Azure/AzureBlobConnection.cs` (from `StorageConnection`), `Storage/Azure/AzureBlobStorageProvider.cs` (from
  `AzureBlobStorageBrowser`, with a root prefix `AssetAndy/` added to every operation, and a SAS constructor that
  checks `https`, a container path, and `sv`/`sp`/`sig`), and `Properties/AssemblyInfo.cs` (InternalsVisibleTo the
  tests). Put the attribution header on every file.
- **Tests:** port `BlobPathTests`, `StorageConnectionTests` and `AzureBlobStorageBrowserTests` (with `TestContainer`)
  and rename them. Add: the root prefix can't be escaped (a `..` segment and an absolute path are both refused); SAS
  validation (missing `sig`, `http`, account-level SAS rejected); read-only SAS detection from `sp`.
- **Done when:** every ported test passes with the same assertions as StorageBuddy's (apart from names).

### M2 Local folder and in-memory providers, contract tests

- **Build:** `LocalFolderStorageProvider` (`System.IO`, the root fixed at construction; every resolved full path must
  start with the root plus a separator, after `Path.GetFullPath`; symbolic links and junctions inside the root are not
  followed out of it). `InMemoryStorageProvider` (for tests and the planner). `ProviderContractTests` (abstract).
- **Done when:** the contract tests pass for in-memory, local and faked Azure.

### M3 Asset kinds, classifier, names

- **Build:** `AssetKind` (Image, Gif, Video, Audio, Text, Misc), with the category folder names from section 3.3.
  `AssetClassifier.Classify(ReadOnlySpan<byte> head, string? contentType, string? fileName)` recognises PNG, JPEG,
  GIF87a/89a (animated or not), WebP (animated or not), APNG, BMP, HEIC/AVIF (`ftyp`), SVG (text that starts with
  `<svg` or `<?xml` followed by `<svg`), MP4/MOV/M4V (`ftyp` brands), WebM/MKV (EBML), MP3 (ID3 or a frame sync),
  WAV (RIFF WAVE), OGG, FLAC, M4A (`ftypM4A`), and text (UTF-8 that decodes, with no NUL bytes, from a known text
  extension or `text/*`). `AssetName.For(...)` as in section 5.
- **Tests:** a byte fixture for each format (build the headers in code; don't commit binary files), and naming edge
  cases (surrogate pairs at the cut point, reserved names, an empty name, a name that is only an extension).

### M4 Library layout, manifest, mount, format document

- **Build:** `LibraryLayout` (paths for each kind), `LibraryManifest` and `LibraryAsset` (System.Text.Json source
  generation; unknown fields kept through `[JsonExtensionData]`), `LibraryCatalog.Merge` (section 4.2),
  `LibraryMount.OpenAsync(IStorageProvider)` (makes sure the folders and manifest exist, adopts files added outside
  the app, and does safe conditional writes with retry), `LibraryMount.AddAsync(CollectedAsset)` (section 5 steps
  1–3), and `docs/library-format.md`.
- **Tests:** round trip with unknown fields, the merge rules, adoption of unknown files, clash naming `(2)`, a
  conflict retry on the manifest write, and Rescan.

### M5 Sync planner and executor

- **Build:** section 4.4 exactly, and every case in section 4.5.
- **Tests:** a table-driven test per action × the edge cases in section 4.5; resuming after a cancelled run; a hash
  mismatch stops that copy; 20,000 assets planned in under one second.

### M6 OneDrive provider

- **Build:** `OneDriveStorageProvider(HttpClient, ITokenSource)` as in section 3.4, with `QuickXorHash` and paging
  (`@odata.nextLink`, which must stay on `graph.microsoft.com`).
- **Tests:** a fake handler for list, create folder (conflict), small and chunked upload (including an upload-session
  URL on a foreign host, which must be refused), download through the `@microsoft.graph.downloadUrl` redirect,
  rename (`PATCH name`), delete, 429 with `Retry-After`, and QuickXorHash against known vectors.
- **Not checked:** a real personal account and a work or school account (the owner checks these in M11).

### M7 Google Drive provider

- **Build:** `GoogleDriveStorageProvider(HttpClient, ITokenSource)` as in section 3.4: resolving paths to IDs with a
  per-session cache, finding the root by `appProperties`, `q` queries with names escaped (backslash and `'`),
  resumable upload, `files.update` to rename, `files.delete` (or trash; see risk R4), and `md5Checksum`.
- **Tests:** a fake handler for the same set as M6, plus name escaping in queries and two folders with the same name
  (Drive allows it; pick the oldest and log it).
- **Not checked:** a real Google account and consent screen (the owner checks this in M11).

### M8 Collectors and CollectGuard

- **Build:** section 5's `UrlCollector` (with **Find media on this page** as a separate pure HTML scanner over
  `og:image`, `og:video`, `img[src|srcset]`, `video[src]` and `source[src]`, resolved against the page URL),
  `UriCollector` (`data:` only in Core), `ApiCollector` with the JSON-path subset and recipes, and `CollectGuard`.
  Name resolution can be injected so tests can resolve to private IPs.
- **Tests:** every refused address range (including DNS rebinding: a public answer on the first lookup and a private
  answer on the redirect), the size limit with a missing or wrong `Content-Length`, the redirect limit, name sources,
  data-URI decoding, and the JSON path.

### M9 MAUI app port

- **Build:** `src/AssetAndy.App` copied from `StreamStudio.StorageBuddy.App`, renamed (`ApplicationTitle`
  AssetAndy, `ApplicationId` `com.ghuumiruma.assetandy`, icon and splash redrawn in the AssetAndy mark on `#0b0b0f`
  with the pink accent, Android `colors.xml` to match). `MauiProgram` registers the services in section 3.5 (stubs
  where later milestones fill them in). `wwwroot/css/tokens.css` and the Appearance port (with its tests in Core),
  and the Settings → Appearance page with a live preview and **Reset to default**. The shell from section 6, with the
  pages Home, Library, Storage, Transfers, Settings and NotFound, all empty at first.
- **Done when:** the Windows and Android targets build in CI, and Appearance tests pass on Linux.
- **Not checked:** running on a real device (the owner checks).

### M10 Home tiles, Library, collector pages

- **Build:** section 5's tiles and pages wired to `LibrarySession` against the **This device** mount, with the
  Library page (category tabs, grid, preview, per-asset actions limited to this device until M11).
- **Tests:** logic stays in Core; add bUnit only if it is really needed (decide and log it).

### M11 Storage page and sign-in

- **Build:** `MicrosoftSignIn` (from `MsalStorageSignIn`; Azure and OneDrive), `GoogleSignIn` (PKCE; loopback on
  Windows; Android per R2), Azure SAS entry, Local folder picker (Windows folder picker; Android SAF tree with
  persisted permission), and the section 4.3 actions with inline confirms and the rebase **preview**. Connecting a
  location mounts it and offers **Copy to all**.
- **Owner setup to document in `docs/setup-storage.md`:** an Entra app registration (public client; redirects
  `http://localhost` and `assetandy://auth` on Android with its signature hash; API permissions `Files.ReadWrite`,
  `offline_access`, Azure Storage `user_impersonation`; accounts in any organisation and personal Microsoft
  accounts), the container role **Storage Blob Data Contributor**, and a Google Cloud OAuth client (Desktop app type
  for Windows; Android type with the package name and SHA-1) with the Drive API turned on, and test users added while
  the consent screen is in testing.
- **Not checked:** each provider signed in for real, on Windows and on Android.

### M12–M16

As described in sections 7.1, 7.2, 7.3 and 4.1, and M16 below. Each needs the same **Build / Tests / Done when / Not
checked** breakdown written into this file by the model that starts it, before it writes any code.

### M16 Integration with StreamStudio, Soundboard and ReelForge

- `packages/library-js`: a TypeScript reader (`readLibrary(source)`, where the source is a local folder handle
  (`FileSystemDirectoryHandle`), an Azure SAS container URL, or a `fetch`-able base URL). It returns typed assets with
  a filter by kind. It has no dependencies, is tested with `vitest`, and is published from this repository (owner's
  choice between GitHub Packages and npm).
- Adoption notes in `docs/integrations.md`, one section per app, listing what each app replaces:
  - **StreamStudio** (C#): reference `AssetAndy.Core` (as a project reference through a git submodule, or a NuGet
    package). Its media pickers for the soundboard, alerts and stickers read from `Audio/`, `GIFs/` and `Images/`.
    Long term, CloudLibrary's asset store points at the AssetAndy container.
  - **Soundboard** (TS): an **Add from AssetAndy** button lists `Audio/` through `library-js`.
  - **ReelForge** (TS): its Cloud files screen gets an **AssetAndy** source that reads `Videos/`, `Images/`, `GIFs/`
    and `Audio/` through `library-js`. Its Azure SAS connection can be the same container.
- Those changes are made **in each app's own repository**, never from here (section 0, rule 4).

---

## 10. Decision log

| Date | Milestone | Decision | Why |
| --- | --- | --- | --- |
| 2026-12-07 | Plan | Build on StorageBuddy (.NET MAUI Blazor Hybrid + `net10.0` Core) instead of a web/PWA stack | The owner asked for it. It already runs on Windows and Android, signs in with Microsoft, and has a carefully built Azure provider. |
| 2026-12-07 | Plan | Each provider uses a fixed root folder `AssetAndy/` with fixed category folders, and a `library.json` manifest in each | One identical folder layout on every storage, readable by other apps without AssetAndy installed. |
| 2026-12-07 | Plan | OneDrive uses `Files.ReadWrite` at `/AssetAndy` rather than the `Apps/AssetAndy` app folder | The owner wants a visible `AssetAndy` folder. Changing to `Files.ReadWrite.AppFolder` later is a one-line change of the root. |
| 2026-12-07 | Plan | Google Drive defaults to `drive.file` | It needs no Google verification, and AssetAndy only needs the files it created. Full access is opt-in. |
| 2026-12-07 | Plan | The browser extension writes to Downloads first (M14), and the native bridge comes second (M15) | It works without the desktop app and with no secrets in the extension. |
| 2026-12-07 | Plan | Licence: **owner to decide** (section 2.4) | GPL-3.0 code is being ported. |

---

## 11. Risks and open questions (owner)

- **R1, licence:** section 2.4. This blocks M1.
- **R2, Google sign-in on Android:** Google limits custom URI scheme redirects for Android OAuth clients. Option A:
  turn on "custom URI scheme" for the Android client in Cloud Console and use MAUI `WebAuthenticator` with
  `com.ghuumiruma.assetandy:/oauth2redirect`. Option B: bind Google Identity Services' `AuthorizationClient`
  (Play services) for the Drive scope. M11 starts with a short spike of option A and falls back to B; log the result.
- **R3, `drive.file` visibility:** files you put in the Drive folder through the website aren't seen. This is
  covered in the UI with an opt-in to full access, which needs Google verification if the app is ever published.
- **R4, deleting on Drive and OneDrive:** should **Remove** and **Delete everywhere** move files to the provider's
  recycle bin or delete them for good? The plan says **recycle bin**: Drive `trashed=true`, and Graph `DELETE` already
  goes to the OneDrive recycle bin. Azure deletes for good unless soft delete is on in the account.
- **R5, iOS:** not planned. MAUI could add it later, but the overlay bubble has no iOS equivalent.
- **R6, extension store IDs:** M15's `allowed_origins` needs the published Chrome Web Store and Edge Add-ons IDs, or a
  `key` in `manifest.json` that fixes the ID while it is being built locally.
