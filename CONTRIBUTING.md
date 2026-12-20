# Contributing

Issues and pull requests are welcome. For anything bigger than a fix, please open an issue first to agree on the approach.

## Build and test

You need the .NET SDK version in `global.json`.

```bash
dotnet build src/CCSWE.Avalonia.Hosting.slnx -c Release
dotnet test src/CCSWE.Avalonia.Hosting.slnx
dotnet pack src/CCSWE.Avalonia.Hosting.slnx -c Release -o artifacts
```

`dotnet run --project src/CCSWE.Avalonia.Hosting.Sample` runs the sample app. CI runs the same build, tests and pack, then checks the packages with `dotnet-validate`.

## Conventions

- [docs/dotnet-conventions.md](docs/dotnet-conventions.md): C# style and test layout.
- [CLAUDE.md](CLAUDE.md): this library's design rules. They apply to everyone, not only to AI tools.

## Pull requests

- One change per pull request, with a title and description that say what changes.
- Add or update tests for changed behavior.
- Merging a change to the library publishes a new version to NuGet.org, so keep the public API compatible. Breaking changes wait for the next Avalonia major version.
- Leave `version.json` and the Avalonia version ranges (`VersionOverride`) alone: they set the package version and the oldest Avalonia an app can use.
- On a first pull request, CI starts once the maintainer approves the run.
