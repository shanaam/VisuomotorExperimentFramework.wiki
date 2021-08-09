Documentation WIP

- needs:

- description of how it works

### List of JSON parameters
| Key | Value | Description |
|-----|-------|-------------|
|exp_record_score| Boolean| Whether the "score" of the task is logged to result|
|per_block_type| "instruction" or "aligned" or "rotated"| instruction: |
|per_block_rotation| Float|
|per_block_targetListToUse| List of floats| Angle in degrees of target (90 is forward)|
|per_block_show_path| Boolean| Whether to show the path the pinball took after the ball stops|
|per_block_tilt_after_fire| Boolean| Whether tilt is shown before or after firing|
|per_block_list_camera_tilt| List of floats| Tilt angle in degrees of camera, back wall, bonus text|
|per_block_list_surface_tilt| List of floats| Tilt angle in degrees of physics surface|
|per_block_obstacle| Boolean| Whether an obstacle is placed halfway between the ball and the target. If user hits the obstacle, the trial ends.|
|per_block_instruction| | | Instruction text|
|per_block_surface_materials| |
|per_block_track_score| Boolean| Whether this is a practice round|
|per_block_timerTime| Float| Time in seconds user has to fire pinball in order to receive points|

### Tracked Parameters
-Pinball position

### Logged Parameters
-Direction Indicator Position

-Last Position In Target

-Home Position

-Target Position

-Distance between pinball and target

-Indicator Angle

-Spring Pull Distance

-per_block_show_path

-per_block_tilt_after_fire
