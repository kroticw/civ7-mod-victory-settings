# Advanced Options - Victory Conditions

A Civilization VII mod that adds toggles to the **Advanced Options** game-setup screen to
disable individual victory conditions (legacy paths) and an age-progression source.

## Features

- **Victory Options** section with four toggles — Military, Science, Economic, Culture.
  Turning one off disables that victory (legacy path) in **every** age (Antiquity,
  Exploration, Modern).
- **Age Progression** section with a Player Elimination toggle.

## How it works

The mod is fully data-driven on game version **1.4.0+**:

- Toggles are registered as setup parameters (`data/core/config/SetupParameters.xml`) and
  grouped via the `ParameterGroups` table, so the stock advanced-options panel renders them
  in their own sections — no UI script override is required.
- Disabling a victory sets `EnabledByDefault = 0` on the matching `LegacyPaths` row, which
  removes it from `VictoryManager.enabledLegacyPathDefinitions`. This is applied per age via
  `AgeInUse` criteria (`data/age-*/victory-*-disable.xml`).

## Localization

English, German (de_DE), Russian (ru_RU).

## Compatibility

Requires Civilization VII **1.4.0** or newer.

## License

MIT — see [LICENSE](LICENSE).
