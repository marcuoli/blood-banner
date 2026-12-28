# blood-banner

Render localized CLI banners, format build details and mask common sensitive
flags. The library is pure Blood. The caller owns the output stream.

```blood
let .Some(t) = banner.catalog("en") else { return }
let c = banner.Config { name: "demo", version: "0.0.0+unknown",
    author: "Team", command: "demo", no_color: true,
    details: .Some(banner.Build { compiler: "0.0.25" }) }
let .Some(text) = banner.render(c,t,["--help"],[]) else { return }
std.sys.Stdio.write_out(text)?
```

Built-in catalogs support en, es and pt-BR. Provide the actual application
license notice and set no_color if NO_COLOR is present. Keep machine output
separate. Call completion() only after a successful human-readable run.

Redaction is a safeguard for known patterns. Do not put secrets into command
lines. Pass custom sensitive option names explicitly. Unrecognized positional
values can appear verbatim. Some URL forms are masked in full.

## Build and test

Tested with [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25).
Blood is pre-alpha. Review UPGRADE.md and api-diff.txt for each new compiler
and verify checksums before installing it. Keep the previous compiler until
the new one passes checks, VM tests and native tests.

    blood check
    blood lint
    blood test --engine vm
    blood test

To consume it locally, include this directory and your application in the
same workspace.blood. For siblings add this entry to the application's deps.

```blood
Dep { name: "banner", source: .Path { path: "../blood-banner" } }
```

See [SECURITY.md](SECURITY.md) for private reporting and [LICENSE](LICENSE)
for the Universal Permissive License 1.0.
