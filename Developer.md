Want to make addons that play with Bio-Annihilation II? Here are some internals of BA2 that could help:

## Variables
### Shared:
`BA2_MODVERSION`: A string containing the current version and edition (Workshop/Git) of Bio-Annihilation II being run.

`DMG_BIOVIRUS`: Currently unused.

### Server:
`ent.BA2Infection`: Accesses an entity `ent`'s current infection quantity.

## Functions
In order to use the below functions, you **MUST** add this line to the top of your code:

`include("ba2/methods.lua")`

### Server:
`BA2_AddInfection(Entity ent,int amnt)`: Adds `amnt` infection to `ent`. `amnt` must be positive.

`BA2_InfectionManager()`: Returns the Infection Manager entity, and creates one if it doesn't exist. DamageInfo with the Infection Manager as the INFLICTOR will raise zombies if it kills.

`BA2_RaiseZombie(Entity ent)`: Raises a zombie out of `ent`. `ent` can be anything with a model, but it is recommended to use an NPC, player, or ragdoll.