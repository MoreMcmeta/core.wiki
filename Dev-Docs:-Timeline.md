MoreMcmeta responds to a series of events in Minecraft that are not immediately obvious from the source code. This timeline explains how MoreMcmeta responds to those events at a high level.

* Mod startup on begins on the Forge or Fabric client.
* The necessary objects are created and will be reused until the client is closed. These include a loader and a queue for pre-built textures.
* Minecraft's default resource manager is initialized. A reload listener that triggers the asynchronous loading of pre-built animated textures is registered.
    * On Forge, the mod construction event happens immediately after the manager is initialized.
    * On Fabric, mod startup happens before the manager is initialized, so MoreMcmeta uses a mixin to create a custom event.
* A client tick listener that will update built animated textures is registered.
* MoreMcmeta wraps Minecraft's default resource manager with a special custom one before any vanilla listeners have been added.
* Minecraft adds vanilla resource reload listeners to the custom resource manager. The manager delegates those listeners to the vanilla manager, except it tells those listeners to use the custom manager to gather resources during reloading.
* Resource reloading on startup begins. Animated textures are loaded in parallel and queued in a pre-built state. Empty textures are loaded into the texture manager for the locations of animated textures.
    * Loading empty textures into the texture manager prevents preloaded textures (like title screen textures) from adding themselves back after resource reloading completes. It also disables preloading for animated textures in case MoreMcmeta's listener finishes before preloading completes.
* Most vanilla listeners finish reloading. The texture manager resets itself, triggering preloaded textures to register themselves again asynchronously. The preloaded textures in animated texture locations that were removed will not reset.
* Texture stitching finishes.
* The custom resource manager fires a callback to indicate that all reload listeners have completed. It tells the pre-built texture queue to finish the building process. The queue searches the texture atlases to determine if an animated texture is a sprite and adds special upload code if so. The built texture is then added to the texture manager and begins ticking.
* Animated textures begin responding to binding, tick, and other events and execute the listeners added before they were built. 
* Preloaded textures finish resetting themselves.
* The player loads a world. Daytime-synced textures fast-forward their animation to the correct point.
* If the player changes their resource packs to cause a reload, the old animated textures are cleared and stop updating. The loading process begins again.