# Roblox Rojo template

Start a Roblox game with seven empty [Rojo](https://rojo.space/) source folders, a pinned toolchain, procedural model previews, and a release workflow. You choose the first script and how the game starts.

## Start a game

1. Create a repository from this template. Run `aftman install` from the repo root to install Rojo, StyLua, and Selene.
2. Run `rojo serve` and connect the Rojo plugin in Roblox Studio.
3. Add the scripts the game needs. For example, `src/ServerScriptService/Main.server.luau` runs on the server and `src/StarterPlayerScripts/Main.client.luau` runs for each player. These names are optional.

For an agent-assisted build, give the agent the game brief and point it to [AGENTS.md](AGENTS.md).

### Source layout

[default.project.json](default.project.json) defines the sync paths. Each directory under `src/` initially contains only a Git placeholder.

| Folder under `src/` | Typical use |
| --- | --- |
| `ServerScriptService` | Server scripts and private game logic |
| `ServerStorage` | Server-only assets and templates |
| `ReplicatedStorage` | Modules, remotes, and assets visible to both sides |
| `StarterPlayerScripts` | Client input, camera, and presentation |
| `StarterCharacterScripts` | Client behavior recreated on each character spawn |
| `StarterGui` | Player interface |
| `ReplicatedFirst` | Early client loading |

## Local checks

Run from the repository root. These commands work before the first game script exists and require no Roblox credentials.

```bash
rojo sourcemap default.project.json --include-non-scripts --output sourcemap.json
tool/publish.sh --build-only
```

The sourcemap includes empty services. The build checks formatting and runs Selene when game scripts exist, then writes `build/place.rbxl` by default. Use `stylua src/` to format game code. A fresh template produces a small, empty place. Open the built place in Studio to check that the game works without local Studio edits.

When changing the tooling, also run `stylua --check .`, `selene .`, and `python3 -m compileall -q tool/modelsnap`.

## Procedural models

Read the [model building guide](Documentation/Procedural_Model_Building_Guide.md) before building parts-based models. [ModelSnap](tool/modelsnap/INTEGRATE.md) uses the Luau CLI and Python 3 to preview those models outside Studio. After configuring the per-game adapter and exporter, replace `NAME` with a registered target.

```bash
mkdir -p output
luau tool/export_model_snapshot.luau -a --target NAME > output/model.json
python3 tool/modelsnap/render_core.py --snapshot output/model.json --out output/front.png --yaw 180
```

Use `--yaw 0` for the back or `--yaw 0 --pitch 88` for a plan view. See the [IK guide](Documentation/IKControls_Implementation_Guide.md) for rigging.

## Publishing

Follow the [GarfGames publishing guide](Documentation/GitHub_Roblox_Publish.md) to set the target IDs in `tool/publish.env` and configure the `ROBLOX_API_KEY` secret. Keep the key out of Git. Pushing to `release` publishes live. Both live and saved uploads reject places of 10,000 bytes or less.

## Previous starter

The [original loader and entry points](https://github.com/GarfGames/roblox-rojo-template/tree/e7f5c277e15075faf437015e11aa348307787a81/src) and [optional libraries](https://github.com/GarfGames/roblox-rojo-template/tree/e7f5c277e15075faf437015e11aa348307787a81/OptionalLibraries) remain available at the last revision that bundled them.
