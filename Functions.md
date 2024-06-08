## SetSpawnPoint
```
SetSpawnPoint(Float:SpawnX, Float:SpawnY, Float:SpawnZ, Float:SpawnAngle, Float:SpawnArea);
```
Function to create a spawn point when tournament is first started. Function requires to specify a spawning "square" (X and Y axis) and randomizes the spawning position within the square to prevent players from getting stuck during spawn. Spawning is also randomized in the Z from 0 to 0.5 points to further reduce the chance of players getting stuck within each other.

```
SpawnX - center of spawning point X axis
SpawnY - center of spawning point Y axis
SpawnZ - the floor level of spawning point
SpawnArea - size of the square's each side
```

> Note: When player enters a checkpoint, the spawn point is changed to the entered checkpoint. You can override this on specific checkpoints. Spawns in the checkpoint are also randomized to the size of the checkpoint. Keep this in mind when spawning players on narrow areas as they could spawn off the ground.

## AddRacePoint
```
AddRacePoint(CP_TYPE, Float:RaceX, Float:RaceY, Float:RaceZ, Float:RaceSize, RaceInterior = NO_INTERIOR, bool:vehiclerequired = false, bool:spawninvehicle = false);
```
Creates a new race checkpoint that is added to the list of all tournament points.

```
CP_TYPE - Race checkpoint type, commonly use CP_GROUND or CP_AIR
RaceX - X coordinate of the checkpoint
RaceY - Y coordinate of the checkpoint
RaceZ - Z coordinate of the checkpoint
RaceSize - size of the checkpoint, also the size of the spawning area
RaceInterior - (default: NO_INTERIOR) the interior id in which the checkpoint is supposed to be set, only affects spawning and sets the interior id when player needs to spawned inside an interior
vehiclerequired - (default: false) whether require the player to enter the checkpoint with any vehicle or not
spawninvehicle - (default: false) whether spawn the player in a vehicle whenever player spawns, also restores the velocity and entering angle of the vehicle when the checkpoint was entered.
```

> Note: When spawning the player in vehicle, player is frozen for less than a second and then vehicle will have the previous velocity and angle. This feature can lead to player crashing immediately when spawned. Make sure you plan checkpoints in a way to prevent players crashing on spawn, especially when spawning in airplanes.

> Note: If the last checkpoint is also a race checkpoint, then the last race checkpoint will always going to a CP_FINISH.

> Note: The arrow of the race checkpoint (or air corona) will point toward the direction of the next point. If the next point is a pickup, this can unintentionally give out the location of a pickup. If the next tournament point is a pickup, it is recommended to use a regular checkpoint before parts of the tournament that require finding pickups.

## AddCheckpoint
```
AddCheckPoint(Float:RaceX, Float:RaceY, Float:RaceZ, Float:RaceSize, RaceInterior = NO_INTERIOR, bool:vehiclerequired = false)
```

Creates a new regular checkpoint that is added to the list of all tournament points.

```
RaceX - X coordinate of the checkpoint
RaceY - Y coordinate of the checkpoint
RaceZ - Z coordinate of the checkpoint
RaceSize - size of the checkpoint, also the size of the spawning area
RaceInterior - (default: NO_INTERIOR) the interior id in which the checkpoint is supposed to be set, only affects spawning and sets the interior id when player needs to spawned inside an interior
vehiclerequired - (default: false) whether require the player to enter the checkpoint with any vehicle or not
```

## AddPickupPoint
```
AddPickupPoint(PickupModel, Float:RaceX, Float:RaceY, Float:RaceZ, bool:direction = false);
```

Creates a new pickup that is added to the list of all tournament points.

```
PickupModel - model id of the object to be used as a pickup
RaceX - X coordinate of the checkpoint
RaceY - Y coordinate of the checkpoint
RaceZ - Z coordinate of the checkpoint
direction - (default: false) whether to show a signal bar and a beeping noise when player gets closer to the pickup
```

> Note: Players do not spawn on pickup locations. It is advised to create a regular checkpoint next to the stage of pickup hunt. By default players will spawn on the last checkpoint, not on the last picked up pickup.

> Note: Pickups are shown per-player. After picking up a pickup it will disappear and will not show up even after reconnecting. Pickup progress is saved as soon as player finds a pickup.

> Note: Pickups are spawned in batches after the last checkpoint is entered. Pickups are not going to be spawned if a certain score is not reached. For example, if a checkpoint is at score 5 and after score 5 there are multiple pickups, then the pickups are going to be created when player enters the 5th checkpoint.

## AddTournamentVehicle
```
AddTournamentVehicle(modelid, Float:spawnX, Float:spawnY, Float:spawnZ, Float:angle, colour1, colour2, pointid);
```

Creates a new vehicle spawn.

```
modelid - model id of the vehicle to be spawn
spawnX - X coordinate of the vehicle spawn
spawnY - Y coordinate of the vehicle spawn
spawnZ - Z coordinate of the vehicle spawn
angle - spawning angle of the vehicle
colour1 - color 1 of the spawned vehicle, use '-1' for random colour
colour2 - color 2 of the spawned vehicle, use '-1' for random colour
pointid - score at which the vehicle is going to be unlocked, use 'INVALID_POINT_ID' to be always unlocked
```

> Note: Vehicles are unlocked at 'stages', for example, if you set `pointid` to 2 and another vehicle has a `pointid` of 4, then the first vehicle is going to be unlocked when player enters the 2nd checkpoint/pickup and is going to be locked when player enters the 4th checkpoint/pickup, but the second vehicle is going to be unlocked when player enters the 4th checkpoint/pickup. It is highly recommended to place the vehicles next to checkpoints or pickups.

> Note: If you set `pointid` as `INVALID_POINT_ID`, then the vehicle is going to unlocked regardless of the player's score

> Note: The function should not be thought as "spawned vehicle", but rather as a "spawn point for vehicle". If a player enters a vehicle, then a new one is going to be spawned in the old vehicle's place after 10 seconds. This means you don't need to create vehicle spawns for all players, but you should consider creating checkpoints and pickups in such a manner that different players arrive at the vehicles at different times.

> Note: When player enters a vehicle, the vehicle is registered as the player's vehicle and will be summoned when /car is used. If the vehicle is destroyed (or drowned), then the vehicle is not respawned automatically, the player needs to use /car.

## OverrideSpawnForPointID
```
OverrideSpawnForPointID(pointid, overridetopointid);
```

Overrides the default spawning behaviour for a specific `pointid` and forces the player to be spawned at `overridetopointid` on player spawn.

```
pointid - the score of the player when to override default spawning behavior
overridetopointid - the point id to use as spawning point for the player
```

> Note: This function is most useful when used in the `AdditionalPointConfig` call.

> Note: Function has no effect on point ids that are pickups. Only has effect on regular and race checkpoints.

## OverrideNextCPForPointID
```
OverrideNextCPForPointID(pointid, Float:NextX, Float:NextY, Float:NextZ);
```

Override the angle of a race checkpoint regardless of the next checkpoint's location.

```
NextX - X coordiante of the location to point at
NextY - Y coordiante of the location to point at
NextZ - Z coordiante of the location to point at
```

> Note: This function is most useful when used in the `AdditionalPointConfig` call.

> Note: This function only has an effect on race checkpoints.

## BlockCarSpawnForPointID
```
BlockCarSpawnForPointID(pointid);
```

Prevent a player from spawning a vehicle at a specific score.

```
pointid - score at which player is not allowed to use /car
```

> Note: This function is most useful when used in the `AdditionalPointConfig` call.

> Note: Function only limits the use of /car, it does not remove player's vehicle when entering a checkpoint. Mostly useful to prevent players from accessing the next checkpoint of foot and then summon a vehicle.

## ShowPlayerTooltip
```
ShowPlayerTooltip(playerid, const text[]);
```

Displayer a single-player style tooltip window with a predefined text.

```
playerid - the player's id to whom show the tooltip
text[] - the text to be shown, variables such as ~k~~VEHICLE_FIREWEAPON_ALT~ can be used here
```

> Note: This function is most useful when used in `AdditionalTournamentCalls` call.

> Note: A default tooltip will be shown after 8 seconds when player finishes the tournament, informing the player about the spectating function

## ShowPlayerObjective
```
ShowPlayerObjective(playerid, const text[]);
```

Displayer a single-player style mission text in the bottom middle of the screen.

```
playerid - the player's id to whom show the tooltip
text[] - the text to be shown, variables such as ~g~ can be used here
```

> Note: This function is most useful when used in `AdditionalTournamentCalls` call.

> Note: A default objective is shown to the player when the race point type changes, for example, an objective is shown when player enters a checkpoint, but the next point is a pickup, informing the player that they need to find pickups.

## CreateMineField
```
CreateMineField(Float:MinX, Float:MinY, Float:MinZ, Float:MaxX, Float:MaxY, Float:MaxZ);
```

Creates a dynamically generated field of explosive barrels.

```
MinX - Lowest X value of the area
MinY - Lowest Y value of the area
MinZ - Lowest Z value at which barrels can be spawned
MaxX - Highest X value of the area
MaxY - Highest Y value of the area
MaxZ - Highest Z value under which the barrels can be spawned
```

> Note: Function is most useful when used in the `SetupTournamentExtras` call.

> Note: Barrels are going to be generated regardless of the player's score. There is a chance that a player can randomly discover these barrels. Make sure you plan the routes in a way that players don't accidentally drive through the barrels.

> Note: The spawning distance of barrels are small to prevent players from blowing up all the barrels and clearing the route.

> Note: Mine fields have the best effect when drunk level is set in the `AdditionalTournamentCalls`.

> Note: Function places barrels on the surface, the MinZ and MaxZ is used to find the surface coordinates even when there are other surfaces above the player.

## AddPOI
```
AddPOI(Float:pX, Float:pY, Float:pZ, const label[]);
```

Add a floating label on the map at the certain location. Usually used for Easter eggs.

```
pX - X coordinate of the POI
pY - Y coordinate of the POI
pZ - Z coordinate of the POI
label - text to show on the POI
```

> Note: These locations can be visited using /poi.