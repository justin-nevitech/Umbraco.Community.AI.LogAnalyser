# AI Log Analyser

[![Downloads](https://img.shields.io/nuget/dt/Umbraco.Community.AI.LogAnalyser?color=cc9900)](https://www.nuget.org/packages/Umbraco.Community.AI.LogAnalyser/)
[![NuGet](https://img.shields.io/nuget/vpre/Umbraco.Community.AI.LogAnalyser?color=0273B3)](https://www.nuget.org/packages/Umbraco.Community.AI.LogAnalyser)
[![GitHub license](https://img.shields.io/github/license/justin-nevitech/Umbraco.Community.AI.LogAnalyser?color=8AB803)](../LICENSE)

An Umbraco package that adds AI-powered log analysis to the backoffice log viewer. Each log entry gets an "Analyse with AI" button that sends the log message, level, timestamp, exception and properties to a configured AI provider and returns a concise, actionable summary directly in the backoffice.

Supports any AI provider available through the [Umbraco.AI](https://www.nuget.org/packages/Umbraco.AI) abstraction layer, including OpenAI, Anthropic, Google, Amazon Bedrock and Microsoft AI Foundry.

![AI Log Analysis modal showing a summary, cause and recommended action for an error log entry](https://raw.githubusercontent.com/justin-nevitech/Umbraco.Community.AI.LogAnalyser/main/docs/screenshot.png)

## Compatibility

The package builds from a single codebase against Umbraco 17, 18 and 19. Packaging is **version-aligned**: the package major matches your Umbraco major.

| Umbraco | Package version | Status |
|---------|-----------------|--------|
| 17.x    | `17.x`          | ✅ Supported (requires Umbraco 17.4.0+) |
| 18.x    | `18.x`          | ✅ Supported |
| 19.x    | `19.x`          | ✅ Supported (.NET 11) |

Umbraco 18 dropped Swashbuckle, so the OpenAPI integration is migrated to the `Microsoft.AspNetCore.OpenApi` stack from that major onwards; everything else is shared code. Umbraco 19 runs on .NET 11, and the `19.x` package targets `net11.0` to match. See [docs/BUILDING.md](../docs/BUILDING.md) for the technical details.

> **Pin the major when installing.** Every major publishes under the same package ID, and NuGet resolves the *latest* version rather than the one matching your Umbraco major — so a bare `dotnet add package` on an Umbraco 17 or 18 site will pull the newest major's package and fail with a `NU1107` version conflict. Specify the major you need (see [Installation](#installation)).

## Features

- Adds an **AI** column to the log viewer search results
- One-click analysis of any log entry with context-aware prompts
- Returns a structured analysis with a plain-language summary, likely cause and suggested next steps
- Includes **surrounding log entries** (before and after) so the AI can understand the sequence of events
- Detects **error frequency** — tells the AI how many times the same error appeared in the last hour
- Includes **system diagnostics** (Umbraco version, .NET version, OS, database provider, hosting model, ModelsBuilder mode, and a focused list of relevant installed packages) for richer, environment-aware analysis
- Logs **performance diagnostics** (context gathering time, AI response time, total request time) to the Umbraco log
- Deduplicates repeated log entries in the context window to keep prompts concise
- Truncates oversized exception and property fields to prevent excessive AI prompt sizes
- Works with any AI provider configured via Umbraco.AI
- Renders AI responses as formatted markdown with syntax highlighting, links and code blocks
- Fully configurable context window and frequency scan settings via `appsettings.json`

## Installation

Add the package to an existing Umbraco website (v17.4+ — see [Compatibility](#compatibility)) from NuGet, pinning the major that matches your Umbraco version:

```
# Umbraco 17
dotnet add package Umbraco.Community.AI.LogAnalyser --version "17.*"

# Umbraco 18
dotnet add package Umbraco.Community.AI.LogAnalyser --version "18.*"

# Umbraco 19
dotnet add package Umbraco.Community.AI.LogAnalyser --version "19.*"
```

The `"17.*"` / `"18.*"` / `"19.*"` floating version keeps you on the line built for your Umbraco major while still picking up its latest patch. Omitting `--version` resolves to the highest version published overall, which will be the wrong major for sites on an older Umbraco major.

You will also need at least one Umbraco.AI provider package installed and configured, for example:

```
dotnet add package Umbraco.AI.OpenAI
```

Configure your chosen AI provider in `appsettings.json` as per the [Umbraco.AI documentation](https://docs.umbraco.com/umbraco-cms/reference/artificial-intelligence).

## Usage

1. Navigate to **Settings > Log Viewer** in the Umbraco backoffice
2. Switch to the **Search** tab
3. Click the AI icon on any log entry
4. View the AI-generated analysis in the modal dialog
5. Click **Re-analyse** to get a fresh analysis if needed

## Configuration

The package works out of the box with sensible defaults. You can optionally customise the log context behaviour in `appsettings.json`:

```json
{
  "AILogAnalyser": {
    "LogContext": {
      "MaxSurroundingEntries": 10,
      "SurroundingWindowMinutes": 5,
      "FrequencyMaxScan": 500,
      "FrequencyWindowMinutes": 60
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `MaxSurroundingEntries` | `10` | Maximum number of log entries to fetch before and after the selected entry |
| `SurroundingWindowMinutes` | `5` | Time window (in minutes) to search for surrounding entries |
| `FrequencyMaxScan` | `500` | Maximum number of log entries to scan when calculating error frequency |
| `FrequencyWindowMinutes` | `60` | Time window (in minutes) to look back when counting how often the same message appeared |

All settings are optional. If the `AILogAnalyser:LogContext` section is omitted entirely, the defaults above are used.

## What context is sent to the AI?

When you click the AI button, the following information is sent to your configured AI provider:

| Data | Source |
|------|--------|
| Log level, timestamp, rendered message | The selected log entry |
| Message template | Serilog structured logging template (e.g. `"Failed to resolve content by route '{Route}'"`) |
| Exception & stack trace | If present on the log entry (truncated to 8 KB) |
| Structured properties | Key-value pairs from the Serilog log event (truncated to 2 KB) |
| Surrounding log entries | Configurable entries before and after (default: 10, within a 5-minute window), deduplicated |
| Error frequency | How many times the exact same message appeared in the last hour (configurable) |
| Umbraco version | e.g. `17.4.0` |
| .NET runtime version | e.g. `.NET 10.0.0` |
| Operating system | e.g. `Windows 11`, `Linux 6.x` |
| Environment name | `Development`, `Staging`, `Production` |
| Runtime mode | Umbraco runtime level |
| Database provider | SQL Server, SQLite, or as configured |
| ModelsBuilder mode | e.g. `InMemoryAuto`, `SourceCodeManual` |
| Hosting model | Azure App Service, Docker/Container, IIS, IIS Express, or Kestrel |
| Application start time | When the process was started |
| Installed packages | A focused list of relevant package versions — Umbraco-related packages, your own application assembly, and key infrastructure (search, database, email, imaging, etc.). Not the full assembly list, and same-version sub-assemblies are collapsed, to keep prompts small |

No content data, user data, or credentials are sent. All requests go directly from your server to your configured AI provider.

The prompt is kept token-efficient: static instructions and system context form a stable "system message" prefix (which providers with prompt caching can reuse across requests for lower cost and faster responses), while only the variable log data goes in the user message.

## Performance Diagnostics

The package logs timing information to the Umbraco log at `Information` level so you can monitor performance:

- **Context gathering**: Time taken to fetch surrounding logs and error frequency, plus entry counts
- **AI response**: Time for the AI provider to respond, total request duration, and prompt length
- **AI failures**: Logged at `Error` level with elapsed time

These entries are searchable in the log viewer under the `AI.LogAnalyser.Controllers.AILogAnalyserApiController` source.

## Architecture

```
Browser (Backoffice)                     Server
+---------------------------+            +-----------------------------------+
| LogViewerEnhancer         |            | AILogAnalyserApiController        |
|  - Polls log viewer DOM   |   POST     |  - Validates & truncates request  |
|  - Injects AI buttons     | ---------> |  - Fetches surrounding logs       |
|  - Opens modal dialog     |            |  - Counts error frequency         |
|                           |            |  - Builds structured prompt       |
| LogAiSummaryDialog        |   JSON     |  - Calls IAIChatService           |
|  - Renders markdown       | <--------- |  - Returns markdown response      |
|  - Shows level badge      |            |  - Logs performance diagnostics   |
|  - Re-analyse button      |            |                                   |
+---------------------------+            | SystemDiagnosticsProvider         |
                                         |  - Environment info (cached)      |
                                         |                                   |
                                         | LogContextProvider                |
                                         |  - Surrounding entries            |
                                         |  - Error frequency counting       |
                                         |  - Deduplication                  |
                                         |  - Configurable via appsettings   |
                                         +-----------------------------------+
```

## Troubleshooting

**"AI provider unavailable" error**
- Ensure you have an AI provider package installed (e.g. `Umbraco.AI.OpenAI`)
- Check your `appsettings.json` has valid AI provider configuration
- Verify your API key is correct and has available quota

**AI button doesn't appear**
- Make sure you're on the **Search** tab of the log viewer (not the Overview tab)
- Check the browser console for any JavaScript errors
- The package requires Umbraco v17.4 or later

**Analysis is slow**
- Response time depends on your AI provider and model choice
- Larger log entries with long stack traces take longer to analyse
- Reduce `MaxSurroundingEntries` or `SurroundingWindowMinutes` to send less context
- Check the performance diagnostics in the log viewer for timing breakdowns

## Author

Created and maintained by [Justin Neville](https://www.nevitech.co.uk) at
[Nevitech IT Solutions Ltd](https://www.nevitech.co.uk).

## Contributing

Contributions to this package are most welcome! Please read the [Contributing Guidelines](CONTRIBUTING.md).

## Acknowledgments

- Scaffolded with the [Umbraco Opinionated Package Starter Template](https://github.com/jcdcdev/Umbraco.Community.Templates)
- Built with [Umbraco.AI](https://www.nuget.org/packages/Umbraco.AI) for AI provider abstraction
- Uses [Lit](https://lit.dev/) for the frontend web components
- [Predict icons created by kerismaker - Flaticon](https://www.flaticon.com/free-icons/predict "predict icons")
