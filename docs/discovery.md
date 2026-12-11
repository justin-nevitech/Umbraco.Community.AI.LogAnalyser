# Development Discovery Log

Findings, issues encountered, and lessons learned during development of the AI.LogAnalyser test project and tooling.

## Umbraco v17 API Differences

### Attempt<T> Has Two Type Parameters

**Issue**: Umbraco v17's `ILogViewerService.GetPagedLogsAsync` returns `Attempt<PagedModel<ILogEntry>, LogViewerOperationStatus>` — a two-type-parameter struct — not the single-parameter `Attempt<T?>` from older Umbraco versions.

**Symptoms**: NSubstitute `.Returns()` calls failed with type conversion errors because `Attempt<PagedModel<ILogEntry>?>` doesn't implicitly convert to `Attempt<PagedModel<ILogEntry>, LogViewerOperationStatus>`.

**Fix**: Use the factory methods that produce the correct generic type:
```csharp
// Success
Attempt.SucceedWithStatus(LogViewerOperationStatus.Success, pagedModel);

// Failure
Attempt.FailWithStatus(LogViewerOperationStatus.CancelledByLogsSizeValidation, new PagedModel<ILogEntry>(0, []));
```

### LogViewerOperationStatus Enum Values

**Issue**: The enum values aren't documented. Had to build a throwaway console app to enumerate them.

**Values discovered**:
```
Success = 0
NotFoundLogSearch = 1
DuplicateLogSearch = 2
CancelledByLogsSizeValidation = 3
```

The initially guessed value `CancelledByNotification` does not exist on this enum — it exists on other Umbraco operation status enums but not this one.

### ILogEntry.Level Is Umbraco.Cms.Core.Logging.LogLevel, Not Serilog

**Issue**: Assumed `ILogEntry.Level` was `Serilog.Events.LogEventLevel` since Umbraco uses Serilog internally. It's actually `Umbraco.Cms.Core.Logging.LogLevel`, a separate enum.

**Values**:
```
Verbose = 0
Debug = 1
Information = 2
Warning = 3
Error = 4
Fatal = 5
```

**Lesson**: Umbraco wraps Serilog types with its own abstractions at the service layer. Don't assume the internal logging library types leak through to the service interfaces.

## Microsoft.Extensions.AI Version Conflict

**Issue**: Referencing `Microsoft.Extensions.AI` version `9.*` caused a `NU1605` package downgrade error because `Umbraco.AI 1.6.0` → `Umbraco.AI.Core 1.6.0` transitively requires `Microsoft.Extensions.AI >= 10.2.0`.

**Fix**: Pin the test project to `Microsoft.Extensions.AI` version `10.*` to match the transitive dependency chain.

**Lesson**: When targeting .NET 10 with Umbraco 17.x packages, the Microsoft.Extensions.AI dependency is v10+, not v9. Always check the transitive dependency chain when adding a direct reference to a package that's already pulled in transitively.

## ChatResponse.Text Returns Empty String, Not Null

**Issue**: The controller uses `response.Text ?? "No summary available."` as a null-coalescing fallback. Testing revealed that `ChatResponse.Text` returns `""` (empty string), never `null`, even when constructed with `new ChatMessage(ChatRole.Assistant, (string?)null)`.

**Root cause**: `Microsoft.Extensions.AI`'s `ChatResponse.Text` aggregates content items from the message. When no text content exists, it returns empty string rather than null.

**Impact**: The `?? "No summary available."` fallback in the controller never triggers. An empty AI response will produce an empty summary in the UI, not the "No summary available." placeholder.

**Recommendation**: If the fallback is important, change to `string.IsNullOrEmpty(response.Text) ? "No summary available." : response.Text`.

## FluentAssertions 8.x API Changes

**Issue**: `HaveCountLessOrEqualTo()` doesn't exist in FluentAssertions 8.x.

**Fix**: Use `HaveCountLessThanOrEqualTo()` instead. The method was renamed for consistency with other comparison methods in the 8.x release.

## IAIChatService Method Signature

**Issue**: The `Umbraco.AI.Core.Chat.IAIChatService` interface is not publicly documented. The `GetChatResponseAsync` method signature had to be inferred from the controller's call site:

```csharp
await _chatService.GetChatResponseAsync(messages, cancellationToken: ct);
```

The named `cancellationToken:` parameter indicates there are intermediate optional parameters (likely `ChatOptions? options = null`). NSubstitute mocking required matching on `Arg.Any<IList<ChatMessage>>()` and `cancellationToken: Arg.Any<CancellationToken>()` without specifying the middle parameters.

**Return type**: `Task<ChatResponse>` from `Microsoft.Extensions.AI` (not `ChatCompletion`, which was the pre-v10 name).

## Test Infrastructure Observations

### xUnit 2.9.3 Works on .NET 10

No issues with xUnit 2.x on `net10.0`. The `xunit` (2.9.3) and `xunit.runner.visualstudio` (2.8.2) packages resolved and ran fine. No need to upgrade to xUnit v3.

### NSubstitute Nullable Warnings with Attempt

When mocking `FailWithStatus` and passing `(PagedModel<ILogEntry>?)null` as the result, NSubstitute produces `CS8620` nullable warnings because the mock's return type inference doesn't perfectly align with the two-parameter `Attempt<T, TStatus>` struct's nullability annotations. These are warnings only — the mocks work correctly at runtime.

### Testing Private Static Methods Through the Public API

The controller's `Truncate`, `FormatSurroundingLogs`, and `FormatEntries` methods are `private static`. Rather than making them `internal` with `[InternalsVisibleTo]`, they were tested indirectly through the `Analyse` endpoint by asserting on the prompt content passed to the AI service mock. This keeps the production code's encapsulation intact while still achieving coverage.

## Test Project Package Versions

Final working versions for `net10.0`:

| Package | Version |
|---------|---------|
| Microsoft.NET.Test.Sdk | 18.9.0 |
| xunit | 2.* |
| xunit.runner.visualstudio | 4.0.0 |
| NSubstitute | 6.* |
| FluentAssertions | 8.* |
| Microsoft.Extensions.AI | 10.* (11.* on the v19 test wrapper) |

## Umbraco 18 Dual-Major Support

**Finding**: Supporting Umbraco 17 and 18 from one codebase needed a non-standard multi-targeting approach.

- **Both majors are `net10.0`**, so the usual TFM-based multi-targeting (`net6.0`/`net8.0`) does not apply. An `UmbracoMajor` MSBuild switch on a single project was tried first and abandoned: **NuGet restore evaluates each project once with its default properties**, ignoring `AdditionalProperties` on a `ProjectReference`, so one solution could never restore the project at both majors and the two test sites could not coexist (`NU1107`). The shipped design is instead **two wrapper projects** (`.v17` / `.v18`) that compile the same shared sources from `src/Umbraco.Community.AI.LogAnalyser` (not a project — just a source folder) via `LogAnalyser.Shared.props`; only the Umbraco/Umbraco.AI ranges and the `UMBRACO_18` symbol differ (since renamed `UMBRACO_18_OR_GREATER` — see Umbraco 19 below). See [BUILDING.md](BUILDING.md).
- **Umbraco 18 removed Swashbuckle** for OpenAPI in favour of `Microsoft.AspNetCore.OpenApi`. The types the v17 composer relied on (`SwaggerGenOptions.SwaggerDoc`, `OpenApiInfo`, `BackOfficeSecurityRequirementsOperationFilterBase`, `IOperationIdHandler`/`OperationIdHandler`) are gone. The v18 replacement is `builder.AddBackOfficeOpenApiDocument(name, doc => doc.WithTitle(...).WithBackOfficeAuthentication().ConfigureOpenApiOptions(o => o.AddOperationTransformer(...)))`. This is the only code behind `#if UMBRACO_18_OR_GREATER`. Exact namespaces were confirmed by reading the `18.0.0-rc1` assembly metadata: `AddBackOfficeOpenApiDocument`/`WithTitle`/`ConfigureOpenApiOptions` live in `Umbraco.Cms.Api.Common.OpenApi`, `WithBackOfficeAuthentication` in `Umbraco.Cms.Api.Management.OpenApi`.
- **`Umbraco.AI` once blocked Umbraco 18 — resolved.** Its old `1.x` line pinned `Umbraco.Cms.Core` to `[17.4.0, 17.999.999)`, so an Umbraco 18 consumer site (and `TestSite.v18`) failed to restore with a hard `NU1107` conflict. `Umbraco.AI` has since moved to the same version-aligned convention as this package (`17.x` / `18.x` lines superseding `1.x`), so the 18.x variant now depends on `Umbraco.AI [18.0.0, 19.0.0)` and both majors are publishable. The 17.x floor of `17.4.0` is inherited from the lowest version-aligned `Umbraco.AI` 17.x release.

## Umbraco 19 Support

**Finding**: Umbraco 19 slots into the per-major wrapper design without any source changes. The surprises are all in the build.

- **Umbraco 19 targets `net11.0`.** `Umbraco.Cms` 19.0.0 and `Umbraco.AI` 19.0.0 both ship `net11.0`-only packages, so the "every major is `net10.0`" assumption no longer holds. The `.v19` package wrapper, `Tests.v19` and `TestSite.v19` override the shared `net10.0` default with `net11.0`. Building them needs the .NET 11 SDK, and the release workflow now installs both the 10.0.x and 11.0.x SDKs. The packed `19.x` nupkg has a single `net11.0` dependency group.
- **The 18 OpenAPI code path works unchanged on 19.** `AddBackOfficeOpenApiDocument` / `WithBackOfficeAuthentication` / `ConfigureOpenApiOptions` still exist. The document is served at `/umbraco/openapi/ailoganalyser.json` with the same `Analyse` operation id and `Backoffice-User` scheme. The symbol was renamed from `UMBRACO_18` to **`UMBRACO_18_OR_GREATER`**, defined by `.v18` and `.v19`, following .NET's `NET8_0_OR_GREATER` convention so the `#if` reads correctly for later majors.
- **`Microsoft.Extensions.AI` major bump in the tests.** `Umbraco.AI.Core` 19 depends on `Microsoft.Extensions.AI [11.1.0, 12)`. The shared test props pinned `10.*`, which fails restore on 19 with `NU1605` (package downgrade). The version is now the `$(MicrosoftExtensionsAIVersion)` property, which defaults to `10.*` and is set to `11.*` by `Tests.v19`.
- **Frontend.** `@umbraco-cms/backoffice` 19.0.0 still exports every module the client imports (`auth`, `extension-api`, `modal`, `external/lit`, `external/marked`, `external/dompurify`), so the shared built JS still loads. **But Umbraco 19 moved backoffice auth to a server-owned cookie and removed `UMB_AUTH_CONTEXT.getLatestToken()`**, so the modal failed with `t.getLatestToken is not a function`. The dialog now sends `credentials` from `authContext.getOpenApiConfiguration()` (`'include'` on 18/19, which carries the auth cookie). It adds the `Bearer` header only when `getLatestToken` exists (17/18), so a single bundle still serves every major. It deliberately does not call `getOpenApiConfiguration().token()`: that still exists on 19, but it is deprecated (removal in 21), logs a deprecation warning and returns `undefined`.
- **Upstream advisory.** `NU1903` for `Microsoft.Bcl.Cryptography` 10.0.2 arrives transitively via `Umbraco.Cms.Api.Management` 19 → OpenIddict 7.7.2 → `Microsoft.IdentityModel.Tokens`. It was deliberately left alone; pinning it in the package would add a dependency to the nuspec.
- **Test site.** `Clean` has no stable 19 release; `TestSite.v19` uses `19.0.0-rc04`, which works on Umbraco 19.0.0. Every Clean page first failed Razor compilation with `CS1061: 'IHtmlHelper<dynamic>' does not contain a definition for 'GetBlockListHtml'`. At first this looked like a removed API, but `GetBlockListHtml` still exists in 19. The real cause was that the site lacked the Umbraco project-template views, and `Views/_ViewImports.cshtml` (`@using Umbraco.Extensions`) in particular. Those come from `dotnet new umbraco`, not from Clean, and had not been copied over when the site was created. They are now copied from `Umbraco.Templates` 19.0.0, identical to v18's. Separately, on the very first boot uSync's `uSync_FirstBoot` plan failed at `Section-Migration` with SQLite "database is locked" (first-run contention). The site still started.

## Prompt Token Optimisation

**Finding**: The system-context assembly inventory was by far the largest, lowest-value part of every prompt.

- On a real site, `AppDomain.CurrentDomain.GetAssemblies()` through the old framework-denylist still yielded **~183 entries** (cloud SDKs, Lucene internals, serialisation libs, etc.) — roughly 1,500–2,200 tokens per request of transitive dependencies that are version-locked to the CMS and carry no independent diagnostic value.
- Switched to an **allowlist**: anything containing "umbraco", the application's own assembly, and a curated `RelevantAssemblyPrefixes` set of commonly-implicated infrastructure (search/db/email/imaging/etc.). Then **collapsed same-version sub-assemblies** by package family (first three name segments) into one line. Result: ~183 → ~40 lines.
- **`Properties` truncation** lowered from 8 KB to 2 KB (largest, lowest-signal field).
- **Restructured the messages for prompt caching**: all static content (instructions + diagnostics) is now a single `ChatRole.System` prefix; only the variable log data is in the user message; any tone addendum is appended last. This lets OpenAI/Anthropic prompt caching reuse the prefix across requests. Note: anything excluded from the assembly list still appears in the exception **stack trace** when it actually throws, so diagnostic coverage is preserved.

## Tooling: Stale `bin` After Renaming a Project

**Issue**: After renaming a test site project/assembly, Umbraco startup threw `FileNotFoundException: Could not load file or assembly '...TestSite'` from `FindAssembliesWithReferencesTo.ResolveAssemblies()`.

**Cause**: MSBuild does not remove differently-named outputs, so the old-named assembly lingered in `bin` alongside the new one. Umbraco's `TypeFinder` scans every assembly in `bin`, hit the orphan, and failed to load it (it is not listed in the new app's `.deps.json`).

**Fix**: Delete `bin`/`obj` once after any project/assembly rename and rebuild — `dotnet clean` and incremental builds do not purge old-named artifacts.

## Test Coverage Summary

153 tests on Umbraco 17 and 154 on Umbraco 18 and 19. One assertion is Swashbuckle-specific, and
two cover the 18+ OpenAPI document; all three are guarded by `#if`. The test sources live once in
a shared folder and are compiled by the `.v17` / `.v18` / `.v19` wrapper projects, mirroring the
package layout.

- **LogContextProviderTests** (31 tests): surrounding log retrieval, current entry exclusion, deduplication (consecutive same level+message, different messages, different levels, after entries), chronological ordering, empty/failed/null responses, max entries, field mapping, cancellation, frequency counting (exact match, case sensitivity, configuration).
- **AILogAnalyserApiControllerTests** (60 tests): validation, successful analysis, null response handling, optional fields, truncation, surrounding context formatting, frequency notes, timestamp handling, graceful degradation, system diagnostics, AI failure → 502, prompt structure (roles, headings, message count), and configurable per-request prompt options.
- **SystemDiagnosticsProviderTests** (53 tests): environment facts, ModelsBuilder mode presence/absence, `Lazy<string>` caching, connection-string redaction (the provider name is reported, the credentials never are), provider inference for SQLite/SQL Server/unknown, the relevant-package allowlist (kept vs. dropped families, entry-assembly matching), build-metadata stripping, and family collapsing (same-version sub-assemblies collapse, differing versions do not).
- **AILogAnalyserApiComposerTests** (9 tests on 17, 10 on 18/19): DI registrations and their lifetimes, settings binding and defaults, the inline-chat alias guard, and the OpenAPI registration — the last of which is the only `#if UMBRACO_18_OR_GREATER` branch, so running the suite from every wrapper exercises Swashbuckle on 17 and `Microsoft.AspNetCore.OpenApi` (named document registered, no Swashbuckle handler) on 18 and 19.
