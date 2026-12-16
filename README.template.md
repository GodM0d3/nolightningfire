# No Lightning Fire

## Optional features

Edit `[features]` in [stonecutter.properties.toml](stonecutter.properties.toml).
Mixins, Fabric API modules, access changes and the icon are off by default.
See [examples](examples/) for reference code excluded from builds.

## Minecraft versions

Add or remove targets in the same TOML file, then refresh Gradle.

- Copy a Minecraft section with its Java version and `mod.mc_releases`.
- Keep one loader table per supported combination, e.g. `[fabric."26.4"]`.
  Update compatibility ranges and dependencies. Loader pins are also runtime minimums.
- Keep `vcs = true` on exactly one target. Switch away from the active target
  in Stonecutter before removing it.

## Build and test

```powershell
.\gradlew.bat buildAndCollect
python .github/scripts/validate-jars.py
```

On Linux or macOS use `./gradlew`. The build synchronizes `build/libs/<mod.version>/`
and removes stale files there. Run **Actions → Runtime Tests** for server smoke tests.

## Release

Update `mod.version` and add a matching `## 1.0.0` section to [CHANGELOG.md](CHANGELOG.md).
Enable destinations under `[publishing.*]` and select them in **Actions → Release**.
Start with **Dry Run**. The default `missing` mode skips published files.
Publish from `main` after confirming the version. Configure approval in the
`release` environment if required.

GitHub uses the workflow token. For external platforms, store read credentials
as repository secrets and upload credentials in the `release` environment.

| Platform | Read | Upload |
| --- | --- | --- |
| Modrinth | `MODRINTH_READ_TOKEN` for private projects | `MODRINTH_TOKEN` |
| CurseForge | `CURSEFORGE_API_KEY` for checking existing files | `CURSEFORGE_TOKEN` |

To publish to CurseForge with only the upload token, enable both `publish_curseforge`
and `curseforge_upload_selected` in **Actions → Release**. Use `minecraft` and
`loader` to select the variants to upload. Start with `dry_run` to check the plan.
This option skips the CurseForge inventory and attempts to upload every selected
variant. After a partial upload, check CurseForge and select only the remaining
variants before running again.
| External Maven | `MAVEN_READ_USER`, `MAVEN_READ_PASSWORD` if private | `MAVEN_USERNAME`, `MAVEN_PASSWORD` |
