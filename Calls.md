## SetupTournamentSpawn

Call that is used to add a spawn point.
This call should contain just one line, for example:
```
stock SetupTournamentSpawn() {
    //CUSTOMIZABLE_START------------------------------------------------------------------------------------
    
    SetSpawnPoint(2492.0215,-1668.3228,13.3438,88.9091, 32.0);
    
    //CUSTOMIZABLE_END--------------------------------------------------------------------------------------
    return true;
}
```

> Note: Only one spawn point can be created, only the last `SetSpawnPoint` is going to be used. You should use the `SpawnArea` variable to make players spawn in a larger area.

## SetupTournamentPoints

Call that is used to create new tournament points. The order of how players will need to enter the checkpoints will depend on the order you will add the checkpoints to the call. Pickups are allowed to be picked up in a random manner in a single stage.

Example:
```
stock SetupTournamentPoints() {
    //CUSTOMIZABLE_START------------------------------------------------------------------------------------

    AddRacePoint(CP_GROUND, 2401.7209,-1658.7515,13.3828, 4.0);
    AddCheckPoint(2226.5701,-1848.9618,18.1333, 2.0, NO_INTERIOR, VEHICLE_REQUIRED);
    AddPickupPoint(1580, 2175.0388,-2247.6079,13.3044, SHOW_DIRECTION);
    AddPickupPoint(1580, 2216.7354,-2249.5940,21.5368);
    AddPickupPoint(1580, 2238.4348,-2278.4312,25.0817);
    AddCheckPoint(2192.7317,-2517.8579,24.1897, 2.0, NO_INTERIOR, VEHICLE_REQUIRED);

    //CUSTOMIZABLE_END--------------------------------------------------------------------------------------
    return true;
}
```

> Note: In the example above, players will need to first enter a race checkpoint, then a regular checkpoint, then 3 pickups are going to be spawned and can be picked up in any order, then a regular checkpoint and player has finished the tournament. You can create multiple stages of pickup hunts as long as there is at least one checkpoint between pickups.

## AdditionalPointConfig

Call to adjust individual checkpoints behavior.

Example:
```
stock AdditionalPointConfig() {
    //CUSTOMIZABLE_START------------------------------------------------------------------------------------

    OverrideSpawnForPointID(66, 65);
    OverrideSpawnForPointID(67, 65);

    BlockCarSpawnForPointID(66);

    OverrideNextCPForPointID(160, 2040.0, -2493.7485, 13.5469);

    //CUSTOMIZABLE_END--------------------------------------------------------------------------------------
    return true;
}
```

> Note: The example above will force the player to spawn at point's 65 location when player score is 66 and 67. This example will also prevent player from using /car when player's score is 66. Example also adjusts the angle of the 160th point.

## SetupTournamentVehicles

Call for adding vehicles to the tournament.


Example:
```
stock SetupTournamentVehicles() {
    //CUSTOMIZABLE_START------------------------------------------------------------------------------------
    
    AddTournamentVehicle(451,2231.1008,-1663.1567,14.8763,165.5408,-1,-1, 8); 
    AddTournamentVehicle(510,2229.0215,-1662.5955,14.8523,169.4023,-1,-1, 8); 

    AddTournamentVehicle(587,63.8582,-1528.4193,4.6548,82.4823,-1,-1, 37);
    AddTournamentVehicle(562,64.0011,-1523.3462,4.7340,84.8510,-1,-1, 37);
    AddTournamentVehicle(587,63.8582,-1528.4193,4.6548,82.4823,-1,-1, 37);

    //CUSTOMIZABLE_END--------------------------------------------------------------------------------------
    return true;
}
```

> Note: Example above will create 2 vehicle spawns and make them unlocked when player's score is above 8, but locked when player's score is above 37. This example will also unlock 3 vehicles when player's is above (or equal) to 37 and lock 2 vehicles that has `pointid` set to 8.

## AdditionalTournamentCalls

Call to add various additional features on specific race points. Called when player enters a checkpoint of pickup and on player spawn.

Example:
```
stock AdditionalTournamentCalls(playerid, playerscore, bool:justspawned) {
    //CUSTOMIZABLE_START------------------------------------------------------------------------------------
    //A giant function that is called whenever player progresses the tournament, useful to add messages or set vehicles
    switch(playerscore) {
        case 0: {
            PlayerPlaySound(playerid, 43200, 0.0, 0.0, 0.0);
        }
        case 2: {
            ShowPlayerTooltip(playerid, "Grab a vehicle. You can later summon your vehicle by holding ~k~~CONVERSATION_YES~ or using /car");
        }
        case 66..73: {
            ResetPlayerWeapons(playerid);
            SetPlayerDrunkLevel(playerid, 50000);
            SetPlayerWeather(playerid, 9);
        }
        case 105..126: {
            StartPlayerBombField(playerid);
        }
    }
    //CUSTOMIZABLE_END--------------------------------------------------------------------------------------
    return true;
}
```

> Note: If you want to create a bomb field, then you should also add `StartPlayerBombField` to those points under `AdditionalTournamentCalls`. If skip this step, some players might spawn in the bomb field without the bombs triggered.


## SetupTournamentExtras

Call for adding various extras to the tournament. Usually used for adding objects, POIs, mine field and bomb field.

```
stock SetupTournamentExtras() {
    //CUSTOMIZABLE_START------------------------------------------------------------------------------------
    
    CreateMineField(-2699.4299,1360.6454, 50, -2664.9915,2179.0540, 100);
    BombField = CreateDynamicRectangle(47.5647,2390.3992, 451.3729,2662.0381);

    CreateDynamicObject(19702, 2055.3703, -2632.8725, 48.6450, 0.0000, 0.0000, 0.0000, -1, -1, -1, 300.0);
    CreateDynamicObject(19702, 2055.0214, -2632.8410, 28.7138, 0.0000, 0.0000, 0.0000, -1, -1, -1, 300.0);

    AddPOI(2495.5291,-1689.9027,14.7656, "Home");

    //CUSTOMIZABLE_END--------------------------------------------------------------------------------------
    return true;
}
```

> Note: Bomb field is a dynamic area and is started as soon as player enters the area. Plan your tournament routes carefully so players don't accidentally enter it.