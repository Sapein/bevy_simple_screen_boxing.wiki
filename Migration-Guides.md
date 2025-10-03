A page to collect all Version Migration Guides

# 0.1.1 -> 0.2.0
## `CameraBox` Enum
#### Replace `allow_imperfect_aspect_ratios` in `CameraBox::ResolutionIntegerScale`
Rename all instances of `allow_imperfect_aspect_ratios` to `allow_imperfect_downscaled_boxing`, this rename was done to make what exactly the option does to be a bit clearer.

#### Add `strict_pillarbox` when constructing `CameraBox::PillarBox`  
The `strict_pillarbox` option has been added, which acts the same as `strict_letterbox`. If you want to keep the behavior used prior set `strict_pillarbox` to true.


## Change Detection
#### Camera Change Detection Removed  
Camera Change Detection has been removed, if you wish to re-add it you just need to make a system to detect camera changes, emit the `AdjustBoxing` event, and ensure that the system is in the `CameraBoxSet` system set, which runs in the `First` schedule.

## Bevy 0.17
The Crate has been updated to the latest release of Bevy, Bevy 0.17! Please update the version of bevy you use in your `Cargo.toml` file to use this update.

# 0.1.0 -> 0.1.1
There are no changes needed to migrate to this version.