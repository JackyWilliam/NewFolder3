# NewFolder3 (Early Adaptation)

Unofficial fork of [transparent-duck/NewFolder3](https://github.com/transparent-duck/NewFolder3),
kept only until the original author publishes an update for game version 2026.11.25 (patch 7.58).
Switch back to the official release once it is available.

## What is different from upstream 0.7.55.24

- Two native signatures in the bundled `FFXIVClientStructs.Expansion` copy no longer resolve on
  the 2026.11.25 client (`InputData.IsCrossHotbarSlotDown`, `AtkUnitManager.AddAddonToHudInitAddonIds`).
  Startup requires every address to resolve, so the plugin failed to load. Both now use the
  signatures from [AtmoOmen/FFXIVClientStructs.Expansion](https://github.com/AtmoOmen/FFXIVClientStructs.Expansion).
- The pinned OmenTools `CharacterStatusManager` is disabled. The plugin never used it, and its
  hook signature was changed upstream for the same client.
- Version is `0.7.55.2401`; the display name carries the `(Early Adaptation)` suffix.

This is a build of the public source only. The official package's online detailed-map catalog,
evidence upload and telemetry come from a private build profile and are not included.

Compiled against Dalamud CN 15.0.4.2 (FFXIVClientStructs 7.58). Not yet verified in game.

The same package is meant for both the CN and the global client. Checked statically:
every reference in the package resolves against Dalamud 15.0.4.2 of both regions, and on
the previous client build (2026.11.03) of both regions the two updated signatures resolve
to the same functions as the ones they replace.

## Install

Remove the official NewFolder3 first (both use the same internal name), then install
`NewFolder3 (Early Adaptation)` from this custom repository:

```text
https://raw.githubusercontent.com/JackyWilliam/DalamudActCompatRepo/main/pluginmaster.json
```

## License

GPL-3.0, same as upstream. See [LICENSE](LICENSE).

---

Original README:

100% AI slop powered by Deepseek.
