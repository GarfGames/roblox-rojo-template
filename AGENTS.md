# Building a game

Start with the game brief. A fresh checkout intentionally has no runtime code. In an existing game, inspect the current entry points and preserve working behavior.

## Build the first playable loop

- Identify what the player sees at spawn, the first action they can take, the feedback it produces, and what makes them want to do it again. Build that sequence end to end before adding secondary systems.
- Make the objective and next action clear in the world. Give the signature interaction immediate visual or audio feedback. Include a way to recover, retry, or keep playing.
- Check the experience from the player's camera. Prioritize readable silhouettes, consistent scale, and a clear focal point. Keep HUD elements out of the way of touch controls and support keyboard, touch, and gamepad where applicable.

## Choose the simplest structure that fits

- Follow the mappings in `default.project.json`. Rojo maps `*.server.luau` to Scripts, `*.client.luau` to LocalScripts, and plain `*.luau` to ModuleScripts. Nothing automatically requires a module.
- Choose entry points and modules around actual game behavior. Add a framework, loader, or dependency only when it solves a concrete problem in this game.
- Ensure a fresh build has somewhere safe to spawn and everything needed to play. Studio-only edits can disappear from a Rojo build. Include required world geometry in the project or create it at runtime.
- Let clients send intent and show immediate feedback. Keep consequential state on the server. Check remote inputs, permissions, distance, and timing as relevant before changing state or awarding rewards.
- Handle late joins, respawns, departures, and round resets. Clean up connections, tasks, and temporary instances when their owner goes away.

## Verify the result

- Run the [local checks](README.md#local-checks). Fix build and lint errors before handoff.
- For procedural models, read the [building guide](Documentation/Procedural_Model_Building_Guide.md) and follow [ModelSnap setup](tool/modelsnap/INTEGRATE.md). Render and inspect the result from useful angles. Consult the [IK guide](Documentation/IKControls_Implementation_Guide.md) when working on rigs.
- When Studio is available, play from a fresh spawn through a full loop and a second attempt. Check a phone-sized viewport. For multiplayer, test two clients, a late join, and a disconnect.
- Report what you actually ran, what remains untested, and how to try the game. Keep publishing separate from verification. A push to `release` deploys live.
