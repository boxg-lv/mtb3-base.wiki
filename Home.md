## Setup

Before you can start making your own tournaments, you need to setup your environment.
1. Install "sampctl"
* In case you are using [Windows](https://github.com/Southclaws/sampctl/wiki/Windows)
* In case you are using [Linux](https://github.com/Southclaws/sampctl/wiki/Linux)

2. Install git
* Check this [Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

3. Open your Terminal/Konsole/CMD/PowerShell and clone the project:
```
git clone https://github.com/boxg-lv/mtb3-base.git
cd mtb3-base
```

4. Make sure you can build the code before making changes:
```
sampctl ensure
sampctl build
```

5. Run the server to make sure all plugins are loaded
```
sampctl run
```

6. If you see the following message near the end of the console output, then you can start make your own tournament!
```
----------
MTB Race 3 loaded
----------
```

## Instructions

MTB Race 3 tournament base can be used in these very simple steps (but can be later made much more advance):
1. Change the name of the tournament by changing the following parameter:
```
#define TOURNAMENT_NAME
```

2. Adjust the "wait time weapons", but you can also leave them to defaults:
```
#define WAITING_WEAPON1 WEAPON_CHAINSAW
#define WAITING_AMMO1 1
#define WAITING_WEAPON2 WEAPON_GRENADE
#define WAITING_AMMO2 2
#define WAITING_WEAPON3 WEAPON_SHOTGSPA
#define WAITING_AMMO3 10
```
> Note: These are the weapons that are given to players when they spawn and the tournament is not started yet. They are removed as soon as the tournament is started.

3. Adjust the "tournament weapon", if needed:
```
#define TOURNAMENT_WEAPON WEAPON_TEC9
#define TOURNAMENT_AMMO 10
```
> Note: This is the weapons that is given to the player when tournament is started. You can set the ammo to 0 to not give any weapon to the player when tournament is started.

4. Adjust world time and gravity, if needed:
```
#define TOURNAMENT_TIME 12
#define TOURNAMENT_GRAVITY 0.008
```

5. Adjust the default vehicle for players:
```
#define DEFAULT_VEHICLE_MODEL INVALID_VEHICLE_MODEL
```
> Note: You can use `INVALID_VEHICLE_MODEL` to not allow players to use /car on first spawn or you can use a vehicle model id number to give a specific vehicle, for example, 411 to give Infernus. This option does NOT make players spawn in vehicles, feature that spawns the player in a car on tournament start is not supported.

6. Setup a spawn point in the `SetupTournamentSpawn` function, add `SetSpawnPoint` inside the function to create a new spawn point:
```
SetSpawnPoint(2492.0215,-1668.3228,13.3438,88.9091, 32.0);
```
> Note: Spawns are randomized within the radius.

7. Add a checkpoint to the `SetupTournamentPoints` function, use `AddRacePoint`, `AddCheckPoint`, `AddPickupPoint` in any order to create progression the way you like:
```
AddRacePoint(CP_GROUND, 1.0, 2.0, 3.0, 4.0);
AddCheckPoint(1.0, 2.0, 3.0, 4.0, NO_INTERIOR, VEHICLE_REQUIRED);
AddPickupPoint(1580, 1.0, 2.0, 3.0, SHOW_DIRECTION);
```
> Note: There are multiple parameters that can be used on these functions. Make sure to check the documentation for them.

8. Add vehicles in the `SetupTournamentVehicles` function by using `AddTournamentVehicle`:
```
AddTournamentVehicle(451,1.0, 2.0, 3.0, 4.0,-1,-1, 2);
```
> Note: In this tournament base you need to find a vehicle first before you can use it. Each vehicle can be made to be unlocked at a certain score.

9. Adjust these two variables to match your actual tournament point count and vehicle count:
```
#define MAX_TPOINTS 10
#define MAX_TVEHICLES 10
```
> Note: You can later start the gamemode and you will be warned if one of these values are not properly set. You can use the error messages to later determine the correct values.

10. Compile the gamemode and have fun!

### ColAndreas

MTB Race 3 uses ColAndreas to generate bomb and mine fields. To successfully run the tournament base you will need to generate a new databse using [ColAndreasWizard.exe](https://github.com/Pottus/ColAndreas/releases/download/1.5.0/ColAndreasWizard.exe) and place the resulting file in scriptfiles/colandreas/ColAndreas.cadb!

In case you don't want to use bomb or mine fields, you can remove these lines:
```
    if(!CA_Init()) {
        Logger_Fatal("Could not load ColAndreas map, ensure you have generated ColAndreas.cadb using the Wizard!");
        SendRconCommand("exit");
        return false;
    }
```
