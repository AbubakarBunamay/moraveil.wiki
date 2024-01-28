The Entities use the NavMesh to move around, they are set up by adding a NavMesh Agent where they can be set up separately on their speed and unique attributes. 
 
![image](https://github.com/AbubakarBunamay/moraveil/assets/18227875/c669bca4-b669-4ddd-978c-69878a097144)

# Entity Configurations:
Remember if you change in prefab it will change for all entities but change in the scene would change only that entity.

## Entity State:
This dropdown menu allows you to manually set the initial state of the entity. 
The options are:

_Patrolling_: The default state where the entity moves between waypoints.

_Chasing_: The state activated when the player is within the trigger distance.

_Cooldown_: The state after chasing, where the entity enters a cooldown period.

## Entity Distancetrigger:
This field represents the trigger distance for activating the chase state when the player is nearby. Adjust this value to control when the entity switches to the chasing state.

## Waypoints:
This array holds references to the waypoints that define the patrol path of the entity. Assign empty GameObjects representing waypoints to create a patrol route.

## Cooldown Duration:
This field specifies the duration of the cooldown state after chasing. During cooldown, the entity won't chase the player. Adjust this value based on the desired behavior

## Entity Stress Increase Rate:
Sets the rate at which the entity's stress increases while chasing the player. Higher values result in faster stress buildup.

## Entity Stress Decrease Rate:
Determines the rate at which the entity's stress decreases when not chasing the player. Higher values result in faster stress reduction.

# Setting Up Waypoints for Entity Patrolling
In the project, setting up waypoints is necessary to enable entities to patrol between different locations. Below steps to define waypoints for your entity:

**Create Empty GameObjects for Waypoints:**

In the Unity Editor, select the "GameObject" menu.
Choose "Create Empty" to create an empty GameObject.

**Position Waypoints in the Scene:**
Move the empty GameObjects to represent the locations you want the entity to patrol.
These waypoints should form a path or a circuit for the entity to follow.

**Assign Waypoints to the Entity Script:**
Attach the "Entity" script to the GameObject that represents your entity.
In the Inspector, you'll find a public array named "Waypoints" in the "Entity" script.
Assign the created empty GameObjects to this array. This can be done by dragging and dropping the GameObjects into the array slots.

**Verify Waypoint Setup:**
Ensure that the number of waypoints assigned in the array matches the number of empty GameObjects created.
Confirm that each waypoint is appropriately positioned to guide the entity's patrol path.