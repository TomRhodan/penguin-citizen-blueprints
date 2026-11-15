# Penguin Citizen Blueprints

Mission → blueprint mapping for Star Citizen, extracted from the game's own
data files and consumed by [Penguin Citizen](https://github.com/TomRhodan/penguin-citizen).

The data tells the app which missions reward blueprints, so it can mark them in
the game's `global.ini`: a `[BP]` tag in the mission title and a block in the
description listing the possible blueprints, the reputation needed and the
cooldown.

## Layout

```
index.json                 what exists, per channel
LIVE/4.10.200.58746.json   the data for one game build
PTU/…                      same, for other channels
```

One file per **channel and game build**, not a single `blueprints.json`.
Localisation keys drift between patches, and PTU keys applied to a LIVE install
would mark the wrong missions. The app reads `build_manifest.id` from the
player's installation and asks for exactly that build; when only older data
exists it still uses it, but says so rather than pretending the markers are
complete.

## Why this repository exists

Penguin Citizen used to read this from `rjcncpt/StarCitizen-Deutsch-INI`. Those
files were deleted on 2026-09-29 and the feature moved into that project's own
Windows launcher. The app did not notice the resulting `404`, fed the error page
into its JSON parser and failed the entire translation install
([issue #9](https://github.com/TomRhodan/penguin-citizen/issues/9)).

Extracting the data ourselves removes that dependency: nobody else's hosting can
take the feature down again.

## Where the data comes from

Everything is read out of `Data.p4k`, from the player's own installation:

```
ContractGenerator → contracts[] → paramOverrides{Title, Description}
                                → contractResults[] → BlueprintRewards{chance, pool}
BlueprintPoolRecord → blueprintPool[] → BlueprintReward → CraftingBlueprintRecord
                                                        → entityClass → item name
MissionBrokerEntry  → title / description   (what mission boards hand out)
```

The generator is `bp-extract`, a dev tool in the main repository
(`src-tauri/src/bin/bp-extract.rs`), built behind the `bp-extract` feature so it
never enters the shipped app. It uses
[StarBreaker](https://github.com/diogotr7/StarBreaker) (MIT) to read the
DataCore.

## Format

Each build file, schema 1:

```jsonc
{
  "schema": 1,
  "channel": "LIVE",                // LIVE, PTU, EPTU, TECH-PREVIEW
  "game_build": "4.10.200.58746",   // the build this was extracted from
  "game_branch": "sc-alpha-4.10.0",
  "generated": "2026-11-15T11:24:56Z",
  "mission_count": 352,
  "missions": [
    {
      "title_key": "Covalex_HaulCargo_AToB_title",  // gets the [BP] marker
      "description_keys": [...],                     // get the blueprint block
      "guaranteed": true,                            // false → [BP?]
      "reputation_reward": 150,
      "faction_key": "Adagio_RepUI_DisplayName",
      "min_standing": { "name_key": "...", "reputation": 2200 },
      "max_standing": { "name_key": "...", "reputation": 95250 },
      "cooldown_minutes": 10080,
      "pools": [
        { "chance": 1.0,
          "blueprints": [ { "name_key": "item_Name_...", "record": "BP_CRAFT_..." } ] }
      ]
    }
  ]
}
```

Names are **keys, not text**. Ranks, factions and items are resolved against the
`global.ini` the player actually has, so one file serves every language the
community translates - and the app renders its own labels in German or English.

`description_keys` are resolved during extraction rather than in the app.
Which key a mission actually renders is not obvious: it may be the one the
contract declares, one a mission board supplies, a `…_desc_01/02/03` variant the
game picks at runtime, or a `~mission(Contractor|…)` redirect that expands into
an organisation's own text. Working that out needs the DataCore, so the answer
ships with the data.

## Updating

The data belongs to one game build. After a Star Citizen patch:

```bash
cd <penguin-citizen>/penguin-citizen-app
cargo run --bin bp-extract --features bp-extract -- \
    "<install path>" LIVE --publish ../../penguin-citizen-blueprints
```

That writes `<CHANNEL>/<build>.json` and regenerates `index.json` from whatever
is on disk, so a file added or removed by hand cannot drift away from the index.
The channel is the second argument - run it once per environment you want to
support.

Older builds are kept rather than replaced: a player who has not patched yet
still gets data that matches their installation.

### Automatically

A systemd user timer on the maintainer's machine does this unattended. It is
installed from the main repository:

```bash
cp penguin-citizen-app/scripts/systemd/penguin-blueprints.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now penguin-blueprints.timer
```

Every ten minutes it compares `build_manifest.id` against this repository's
`index.json`. Almost every run does nothing and costs about 40 ms. When a patch
has landed it waits until the install has settled and Star Citizen is not
running, extracts, commits and pushes, and raises a desktop notification that
stays until it is dismissed.

It will not publish output that does not look like a working extraction. The
extractor refuses when fewer than 100 missions come out, when most of them fail
the `global.ini` check, when no blueprint resolves at all, or when the mission
count moved more than 40% against the previous build - the last one being the
guard against a DataCore layout change that produces plausible-looking but
wrong data. A refusal exits non-zero, so the run shows up in
`systemctl --user --failed`, and nothing is written.

## Licence and the data itself

The repository is GPL-3.0-or-later, matching Penguin Citizen.

That covers this project's own work. The data is **derived from Cloud Imperium
Games' files** and is not ours to license: it sits where every Star Citizen
datamining project sits - tolerated, not expressly permitted. It contains no
game assets, only localisation keys and the relations between them. Star Citizen
is a trademark of Cloud Imperium Rights LLC; this is an unofficial fan project
with no affiliation.
