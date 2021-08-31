Like most Java projects, MoreMcmeta organizes code into packages. This page explains the purpose of each package.

* `moremcmeta` - the top-level package for entrypoint code
* `moremcmeta.client.adapter` - adapters to make complex Minecraft code fit MoreMcmeta interfaces
* `moremcmeta.client.animation` - code that manages an animation or calculates something related to animation; mostly independent of other code
* `moremcmeta.client.event` - non-entrypoint event subscribers or custom events
* `moremcmeta.client.io` - reading files or information about a texture
* `moremcmeta.client.mixin` - mixin hooks; Fabric only
* `moremcmeta.client.resource` - resource reloading or retrieval from resource packs
* `moremcmeta.client.texture` - textures and their event-driven components
* `moremcmeta.math` - any math utilities (like the `Point` class)

Tests and mocks related to each unit go into the same package in the `test` directory.

Shared code should go in the `common` directory. Mod loader-specific code should go in the `forge` or `fabric` directories. Mod loader-specific packages should mimic how common packages are organized.