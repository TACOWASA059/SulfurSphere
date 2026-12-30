# Changelog

## 1.1.0

- Ported to Minecraft 26.4 (also runs on 26.4.1)
- Fixed a Sulfur Cube given a block without a model of its own (such as a chest, by command) looking empty: it now holds a missing-texture sphere
- Added rolling: a Sulfur Cube that carries a block now rolls like a ball in the direction it travels
  - A Sulfur Cube with nothing inside does not roll
  - The turn matches the distance moved, so the sphere does not slide across the ground
- Added the `roll` config option (`config/sulfursphere.json`, default `true`)
- Added the `/sulfursphere roll [true|false]` client command, which also saves the setting

## 1.0.1

- Fixed rendering of the Sulfur Cube and the block it carries
