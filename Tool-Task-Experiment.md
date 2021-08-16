### Description of how it works
Three different methods of launching a ball, each with a different tool representation.
Impact: The user hits a ball or puck.
Slingshot: The user pulls the ball back, launching it (very similar to pinball)
Curling: The user pulls the ball towards their intended direction.

Setup:

* `GameObject.Find`'s all necessary gameobjects in task prefab. 
* Sets the position of the target according to the JSON. 
* Enables the correct tool according to the JSON. 
* Sets the tilt if `per_block_tilt_after_fire` is false.
* Sets `trackScore` based on the JSON.
* Sets timer time based on JSON.
* Sets the surface materials based on JSON, using `SetSurfaceMaterial` in `BaseTask`.

Impact: 
* Sets whether the user is launching a ball or puck, based on JSON.

Step 0:

. . .
* 

### List of JSON parameters
| Key | Value | Description |
|-----|-------|-------------|
|. . .| . . .| . . .|

### Tracked Parameters

### Logged Parameters

### Public Functions