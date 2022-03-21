## Project Plan
![](https://i.imgur.com/bLNV1cM.jpg)
* Changes from previous snapshot:
  * Extended time needed for buffers
  * Removed time for miscellaneous rendering methods (outside the scope of allotted time remaining) to create time for a more fulfilling testbed/demonstration
  * Moved texture mapping to frontend work, as it categorically fits better

### Completed Activities
* Considerable amount of backend work
  * Finished all aspects of window creation (save for resizing, which has to be manually set prior to building)
  * Linking physical device to Vulkan instance
* Pipeline construction and shader implementation
  * Test shaders are in place for now, will be replaced with testbed tutorial shaders for future SPD presentation
  * Shader modules are created seemingly without any hitches
  * Rasterizer settings are in place, and have built-in capabilities to be easily changed by users

### Behind Schedule
* Buffers/Pipeline Setup
  * I see buffers extending slightly past my initial expectations, so I gave myself more time to work on them. However, I don't think this will lead to any issues down the road, as other features should be easier to implement due to an extended pipeline foundation

### TODO Before Next Snapshot
* Finish backend work and move to frontend visuals
* Have the ability to move around game world and inspect different visuals
* Begin work on texture mapping