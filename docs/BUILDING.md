# Building & multi-major (Umbraco 17 / 18 / 19) support

This package supports Umbraco **17**, **18** and **19** from a single set of sources. There is
**one package project per Umbraco major**, and each compiles the same source files against that
major's Umbraco package ranges. Umbraco 17 and 18 both run on `net10.0`, so the target framework
alone cannot tell them apart. Umbraco 19 runs on `net11.0`, so its wrapper overrides the shared
`net10.0` default.

## Layout

| Project | Umbraco | Umbraco.AI | TFM | Symbol | Produces |
| ------- | ------- | ---------- | --- | ------ | -------- |
| `src/Umbraco.Community.AI.LogAnalyser.v17` | `[17.4.0, 18.0.0)` | `[17.1.0, 18.0.0)` | `net10.0` | — | package `17.x` |
| `src/Umbraco.Community.AI.LogAnalyser.v18` | `[18.0.0, 19.0.0)` | `[18.0.0, 19.0.0)` | `net10.0` | `UMBRACO_18_OR_GREATER` | package `18.x` |
| `src/Umbraco.Community.AI.LogAnalyser.v19` | `[19.0.0, 20.0.0)` | `[19.0.0, 20.0.0)` | `net11.0` | `UMBRACO_18_OR_GREATER` | package `19.x` |

**`src/Umbraco.Community.AI.LogAnalyser` is not a project — it is the shared source folder.**
It holds all the C# sources, the TypeScript client and the built backoffice assets
(`wwwroot/App_Plugins`), but no `.csproj`.

The wrapper projects above own no sources. Each imports `LogAnalyser.Shared.props` and
`SharedBackofficeAssets.targets` from that folder. Those files declare the shared compile items,
backoffice assets and package metadata using `$(MSBuildThisFileDirectory)`-anchored paths. Add
new files to the shared folder and every variant picks them up automatically. All variants
produce the same assembly name and the same `PackageId`. The *only* differences are the package
ranges, the target framework and the `UMBRACO_18_OR_GREATER` symbol shown above.

The symbol follows .NET's `NET8_0_OR_GREATER` convention. It means "Umbraco 18 or later", so a
future major only needs to define it as well. It does not need a new `#if`.

The Umbraco 17 floor is `17.4.0` because that is what the lowest version-aligned `Umbraco.AI`
17.x release requires.

Building the `.v19` project, its tests or `TestSite.v19` needs the **.NET 11 SDK**. The `.v17`
and `.v18` projects still build with the .NET 10 SDK, and the .NET 11 SDK can build all of them.

Build/pack each variant:

```bash
# Umbraco 17
dotnet build src/Umbraco.Community.AI.LogAnalyser.v17/Umbraco.Community.AI.LogAnalyser.v17.csproj -c Release
dotnet pack  src/Umbraco.Community.AI.LogAnalyser.v17/Umbraco.Community.AI.LogAnalyser.v17.csproj -c Release /p:Version=17.0.0

# Umbraco 18
dotnet build src/Umbraco.Community.AI.LogAnalyser.v18/Umbraco.Community.AI.LogAnalyser.v18.csproj -c Release
dotnet pack  src/Umbraco.Community.AI.LogAnalyser.v18/Umbraco.Community.AI.LogAnalyser.v18.csproj -c Release /p:Version=18.0.0

# Umbraco 19 (.NET 11 SDK)
dotnet build src/Umbraco.Community.AI.LogAnalyser.v19/Umbraco.Community.AI.LogAnalyser.v19.csproj -c Release
dotnet pack  src/Umbraco.Community.AI.LogAnalyser.v19/Umbraco.Community.AI.LogAnalyser.v19.csproj -c Release /p:Version=19.0.0
```

The version ranges and TFM flow into the packed `.nuspec`. A `17.x` release therefore depends on
Umbraco `[17.4.0, 18.0.0)` (`net10.0`), an `18.x` release on `[18.0.0, 19.0.0)` (`net10.0`), and
a `19.x` release on `[19.0.0, 20.0.0)` (`net11.0`).

## Why one project per major instead of one project with a build switch

Umbraco 18 removed Swashbuckle (it ships only `Swashbuckle.AspNetCore.SwaggerUI`, not
`SwaggerGen`), so the OpenAPI registration must be **compiled** differently per major. See
`#if UMBRACO_18_OR_GREATER` in `Composers/AILogAnalyserApiComposer.cs`. A single project could
only express that with an MSBuild property such as `-p:UmbracoMajor=18`, and that fails for the
development workflow: **NuGet restore evaluates each project once with its default
properties**, ignoring `AdditionalProperties` metadata on a `ProjectReference`. One solution
could therefore never restore the shared project at several majors at once, and the per-major
test sites could not coexist in the solution (`NU1107`).

One project file per major gives each major its own restore. The whole solution, with every
package variant and every test site, builds together, and all the sites can run side by side.

Umbraco 18 and 19 share the same code path. They still need separate projects because their
dependency ranges differ, and so do their TFMs (`net10.0` vs `net11.0`).

> Packages that have **no** version-specific code can avoid this entirely by declaring a single
> wide range such as `[17.0.0, 19.0.0)`, so one assembly serves both majors. That is not an
> option here because of the OpenAPI difference above.

## Packaging model: version-aligned, one PackageId

There is **one** PackageId (`Umbraco.Community.AI.LogAnalyser`). The package major tracks the
Umbraco major:

- Install on Umbraco 17 → `17.x` of this package.
- Install on Umbraco 18 → `18.x` of this package.
- Install on Umbraco 19 → `19.x` of this package.

`Umbraco.AI` follows the same convention. Its old `1.x` line was superseded by version-aligned
`17.x` / `18.x` / `19.x` releases.

The release workflow (`.github/workflows/release.yml`) picks the project to pack from the leading
major of the pushed tag: tagging `17.2.3` packs the `.v17` project, `18.0.0` packs `.v18`, and
`19.0.0` packs `.v19`. A tag whose major is not 17, 18 or 19 fails the build rather than
publishing the wrong variant. The workflow installs both the .NET 10 and .NET 11 SDKs.

## What differs between the variants

Only the OpenAPI/Swagger registration. Umbraco 18 dropped Swashbuckle in favour of
`Microsoft.AspNetCore.OpenApi`, removing the types the v17 composer used
(`SwaggerGenOptions.SwaggerDoc`, `OpenApiInfo`, `BackOfficeSecurityRequirementsOperationFilterBase`,
`IOperationIdHandler`/`OperationIdHandler`). The difference is isolated behind
`#if UMBRACO_18_OR_GREATER` in `Composers/AILogAnalyserApiComposer.cs`:

- **v17**: registers a Swagger doc, applies `BackOfficeSecurityRequirementsOperationFilterBase`,
  and emits clean operation IDs via an `IOperationIdHandler`.
- **v18 and v19**: `builder.AddBackOfficeOpenApiDocument(name, doc => doc.WithTitle(...)
  .WithBackOfficeAuthentication().ConfigureOpenApiOptions(o => o.AddOperationTransformer(...)))`.
  Umbraco 19 keeps this API unchanged.

Everything else is shared and uses APIs that are unchanged across the three majors: the
controllers, `ILogViewerService`, `IUmbracoVersion`, `IRuntimeState`,
`[BackOfficeRoute]`/`[MapToApi]`/`[Authorize]`, the services and the models. The TypeScript client
is also shared. Every `@umbraco-cms/backoffice` module it imports is still exported by the 19.x
backoffice. The one runtime difference is authentication. Umbraco 19 authenticates the backoffice with a
cookie and removed `UMB_AUTH_CONTEXT.getLatestToken()`. The dialog therefore always sends `credentials`
from `getOpenApiConfiguration()`, and adds a `Bearer` header only when `getLatestToken` exists (17/18).
Keep that feature check if you touch the fetch call. Do not call `getOpenApiConfiguration().token()`,
which is deprecated on 19.

### OpenAPI document location differs

The generated document moved between majors:

| Umbraco | OpenAPI document URL                          |
| ------- | --------------------------------------------- |
| 17      | `/umbraco/swagger/ailoganalyser/swagger.json` |
| 18, 19  | `/umbraco/openapi/ailoganalyser.json`         |

Only the document *URL* differs. The document contents are identical on every major:
- the same title;
- the same path, `/umbraco/ailoganalyser/api/v1/analyse`;
- the same `Analyse` operation id;
- the same `Backoffice-User` security scheme.

Every major normalises the API version to `v1` in the document, even though the controller
declares `[ApiVersion("1.0")]`. The route constraint accepts **both** `v1` and `v1.0` at runtime,
so the client's hard-coded `/umbraco/ailoganalyser/api/v1.0/analyse` works everywhere. Keep this
in mind if you regenerate the client from any of the documents.

## Tests

The test suite mirrors the package layout. `src/Umbraco.Community.AI.LogAnalyser.Tests` is a
**shared source folder, not a project**. One wrapper project per major compiles the same test
files against that major's package variant:

| Project | Compiles against | TFM | Symbol |
| ------- | ---------------- | --- | ------ |
| `src/Umbraco.Community.AI.LogAnalyser.Tests.v17` | `Umbraco.Community.AI.LogAnalyser.v17` | `net10.0` | — |
| `src/Umbraco.Community.AI.LogAnalyser.Tests.v18` | `Umbraco.Community.AI.LogAnalyser.v18` | `net10.0` | `UMBRACO_18_OR_GREATER` |
| `src/Umbraco.Community.AI.LogAnalyser.Tests.v19` | `Umbraco.Community.AI.LogAnalyser.v19` | `net11.0` | `UMBRACO_18_OR_GREATER` |

Every test therefore runs on **every** major, so both sides of the `#if UMBRACO_18_OR_GREATER`
branch in the composer are actually executed rather than merely compiled. A few assertions only
apply to one side, and they are guarded with the same `#if`:
- the Swashbuckle-only `IOperationIdHandler` registration (17 only);
- the named `Microsoft.AspNetCore.OpenApi` document, and the absence of the Swashbuckle handler
  (18 and later).

That is why the v18 and v19 runs report one more test than the v17 run.

The suite builds clean. The only warnings left in a `--no-incremental` build are NuGet
vulnerability advisories (`NU1902`/`NU1903`) for packages that arrive transitively through
Umbraco's own dependency tree. On 19 that is `Microsoft.Bcl.Cryptography` 10.0.2, pulled in via
OpenIddict.

`Microsoft.Extensions.AI` (used by the tests to build chat responses) has to match the major that
the wrapper's `Umbraco.AI` depends on:
- `Umbraco.AI` 17/18 use 10.x;
- `Umbraco.AI` 19 needs `[11.1.0, 12)`.

`LogAnalyser.Tests.Shared.props` therefore takes the version from the
`$(MicrosoftExtensionsAIVersion)` property, which defaults to `10.*`; `.v19` sets it to `11.*`.
Pinning 10.x on 19 fails restore with `NU1605` (package downgrade).

```bash
dotnet test src/Umbraco.Community.AI.LogAnalyser.sln        # every major
dotnet test src/Umbraco.Community.AI.LogAnalyser.Tests.v17  # Umbraco 17 only
dotnet test src/Umbraco.Community.AI.LogAnalyser.Tests.v18  # Umbraco 18 only
dotnet test src/Umbraco.Community.AI.LogAnalyser.Tests.v19  # Umbraco 19 only (.NET 11 SDK)
```

Add new tests to the shared folder; every wrapper picks them up automatically. Pure helpers on
the services (assembly filtering, family collapsing, connection-string inference) are `internal`
rather than public API. The `InternalsVisibleTo` items in `LogAnalyser.Shared.props` grant them
to every test assembly.

The release workflow runs the suite for the major being published before it packs, so a failing
test blocks the push to NuGet.

## Test sites

All test sites are in the solution and can run at the same time:

| Site | Umbraco | TFM | URL | References |
| ---- | ------- | --- | --- | ---------- |
| `TestSite.v17` | 17 | `net10.0` | `https://localhost:44300` | `Umbraco.Community.AI.LogAnalyser.v17` |
| `TestSite.v18` | 18 | `net10.0` | `https://localhost:44301` | `Umbraco.Community.AI.LogAnalyser.v18` |
| `TestSite.v19` | 19 | `net11.0` | `https://localhost:44302` | `Umbraco.Community.AI.LogAnalyser.v19` |

```bash
dotnet run --project src/Umbraco.Community.AI.LogAnalyser.TestSite.v17
dotnet run --project src/Umbraco.Community.AI.LogAnalyser.TestSite.v18
dotnet run --project src/Umbraco.Community.AI.LogAnalyser.TestSite.v19
```

All of them use the same unattended-install credentials (admin@example.com / 1234567890) and a
local SQLite database. They listen on different ports, so they can all run at once.
`TestSite.v19` shares `TestSite.v18`'s `UserSecretsId`, so AI provider keys stored in user
secrets apply to both.

`TestSite.v19` uses the `Clean` starter kit's latest 19 prerelease (`19.0.0-rc04`), because there
is no stable 19.x release yet. Clean only installs its own views. The Umbraco project-template
views (`Views/_ViewImports.cshtml`, `Views/Partials/blockgrid/*` and
`Views/Partials/singleblock/default.cshtml`) come from `dotnet new umbraco`, and they are committed
alongside Clean's. Without `_ViewImports.cshtml` (`@using Umbraco.Extensions`), every Clean page
fails Razor compilation (`CS1061: 'IHtmlHelper<dynamic>' does not contain a definition for
'GetBlockListHtml'`). The v19 copies were taken from the `Umbraco.Templates` 19.0.0 package, and
they are identical to v18's.

uSync 19 changed the default of `uSync:Settings:MoveToSection` to `true`. That moves uSync out of
Settings into its own top-level **"Synchronisation"** section, and the uSync tree is then hidden
from Settings. `TestSite.v19`'s `appsettings.json` sets it back to `false`, so uSync sits under
Settings as on the 17/18 sites (a restart is needed after changing it).
