# About
This library has custom-made functions that are not used/shown in the main Library (WzLib).
most of these functions work as sanity checks or are used to prevent errors from happening internally.
Developers aren't meant to have access to these functions, meant only for internal use.

# Functions

### EnabledNil(Enabled:boolean)
returns `boolean`
> This function is used to prevent nil being classified as false, treating it as a true boolean

### UIFolder(LookingFor:string)
returns `Instance`
> This function looks for the WzUIFolder in ReplicatedStorage for custom edits. If it can't be located in ReplicatedStorage, then it defaults to WzLib.

### WzUI(plr:Player)
returns `ScreenGui`
> This function looks for a ScreenGui named "WzUI" where all the library objects are housed. If no results, it creates a new ScreenGui instance.

### Getplr(plr:Player, FuncName:string)
returns `Player`
> Used to prevent errors incase developers forget to include players in local functions. `FuncName` is used to identify which function errored.