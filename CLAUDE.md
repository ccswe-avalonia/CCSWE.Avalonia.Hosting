# CLAUDE.md

Guidance for working in this repository. Before changing code, read [CONTRIBUTING.md](CONTRIBUTING.md) (build, pack, pull requests) and [docs/dotnet-conventions.md](docs/dotnet-conventions.md) (C# and tests). Usage: [README.md](README.md).

## Architecture — two packages on one namespace

- **`CCSWE.Avalonia.Hosting`** (common): the lifetime-agnostic contract `IServiceProviderAccessor` — the seam an
  Avalonia `Application` implements to receive the built `IServiceProvider`. No package dependencies.
- **`CCSWE.Avalonia.Hosting.Desktop`**: `DesktopApplication` (the `CreateBuilder<TApp>` factory + `Run()`),
  `DesktopApplicationBuilder` (wraps `HostApplicationBuilder`), `DesktopApplicationOptions`. Depends on
  `Avalonia.Desktop` + `Microsoft.Extensions.Hosting`. **`<RootNamespace>` is `CCSWE.Avalonia.Hosting`** — the
  `.Desktop` suffix is package/assembly identity only, mirroring `Avalonia.Desktop` (types in `Avalonia`) and
  `Microsoft.Extensions.Hosting.Abstractions` (types in `Microsoft.Extensions.Hosting`). Consumers use one `using`.

The classic-desktop lifetime (`StartWithClassicDesktopLifetime`) is cross-platform desktop — **Windows, Linux,
and macOS from a single build**; no per-OS targeting. Single-view (iOS/WASM) and activity (Android) lifecycles
differ fundamentally (the OS owns the loop), so they are **not** generalized into the common package — a future
`.SingleView`/`.Android` package would build on the same `IServiceProviderAccessor` contract.

## Lifecycle design (don't regress)

`DesktopApplication.Run()`, in this order (each step is load-bearing):
resolve `IHostApplicationLifetime` and register `ApplicationStopping` → `HostStopBridge.RequestStop` → `host.Start()`
(non-blocking; an `OperationCanceledException` while stopping, or a stop during startup, skips the UI and returns 0) →
configured `AppBuilder` `.AfterSetup(inject provider; Attach the bridge to Dispatcher.UIThread, Post at Send)` →
`StartWithClassicDesktopLifetime(args, lifetime builder)` (blocks) → `Detach` the bridge → `StopHost`: `host.StopAsync()`
then always `Dispose()`. The bridge turns any host stop (Ctrl+C/SIGTERM via ConsoleLifetime, `StopApplication()`, a
faulted `BackgroundService`) into a forced `Shutdown()` of the UI. It only posts, never invokes (`StopApplication` holds
a lock while its callbacks run), and `Dispatcher.UIThread` is first touched in `AfterSetup`, on the UI thread. If startup or the UI loop threw, a stop failure is logged and the original exception propagates;
after a normal exit a stop failure (a hosted service failing to stop or, from Microsoft.Extensions.Hosting 11, a faulted
`BackgroundService`) propagates from `Run()`. The `AfterSetup` callback runs after the app is constructed + `Initialize()` but before
`OnFrameworkInitializationCompleted`, so the provider is set in time. `Run()` is one-shot (Interlocked guard);
advanced lifetime coordination uses `app.Host`. The previewer entry point is `DesktopApplication.ConfigureAppBuilder<TApp>()`
(no host). Dev-tools (`WithDeveloperTools()`) stay in the **consuming app's** `#if DEBUG ConfigureAppBuilder(...)` —
the library must not reference `AvaloniaUI.DiagnosticsSupport`.

## Dependencies and publishing

- Hosting.Desktop references only `Avalonia.Desktop`; Avalonia comes through it, so the platform packages can't resolve to a different version. The build fails if a direct reference is added. No project references `Avalonia` directly and `Directory.Packages.props` has no `Avalonia` version: when it had one, Dependabot added the direct reference to Hosting.Desktop with every Avalonia update.
- `Microsoft.Extensions.*` stays on the target framework's .NET major (10): Hosting.Desktop's packed version is every consumer's minimum, so majors move with the target framework and Dependabot ignores them.
- Versions come from Nerdbank.GitVersioning (`version.json`). The major tracks the Avalonia major; minor and patch are the library's own.
- A push to `master` publishes both packages to NuGet.org when it changes `src` (test projects excluded), a `Directory.*.props`, `version.json` or `global.json`. The workflow is `.github/workflows/dotnet-build-library.yml`.

## Tests

Tests stay off the UI thread: `Run()` only with a throwing `AppBuilder` factory, which never reaches the desktop lifetime. Cover options, builder and host wiring. `HostStopBridge` holds the host-stop to UI-shutdown logic and is tested without a UI.
