This section will provide a simple tutorial on making a simple reach task with the framework.

The task is described as follows:
1. The user will place their cursor at a starting location.
2. A target will appear some distance away from the starting location.
3. The user will attempt to reach for this target.
We will only give the user 1 second from when the user leaves the starting location.
4. Once 1 second has expired, we will freeze their cursor in place and show a path of their travel
5. If the user ends up reaching the target, the target will change from white to green. Red otherwise.

- We will add the ability of perturbations for an added challenge

By the end of this tutorial you will understand:
- How to write a JSON file that is compatible with the framework
- How to write a task object that will be instantiated when the trial begins
- How to handle the logic flow of a task
- How to end the trial and perform data collection


WIP