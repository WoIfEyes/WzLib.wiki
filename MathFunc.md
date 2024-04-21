# About
This library provides math functions that Roblox itself doesn't provide or simplifies large chuncks of code that involve numbers or division.

```lua
-- Require library
local WzLib = require(game:GetService("ReplicatedStorage"):WaitForChild("WzLib"))
```

# Functions
* [Flip(SuccessChance)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#flipsuccesschance)
* [TableMin(Numbers)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#tableminNumbers)
* [TableMax(Numbers)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#tablemaxNumbers)
* [Average(Numbers)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#averageNumbers)
* [ToPercent(Num)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#topercentNum)
* [SecToMinute(Num)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#sectominuteNum)
* [OppNum(Num)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#oppnumNum)
* [SplitDescendantsToGroups(Parent, DividedBy)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#splitdescendantstogroupsParent-DividedBy)
* [SplitChildrenToGroups(Parent, DividedBy)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#splitchildrentogroupsParent-DividedBy)
* [GetTableNum(Table)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#gettablenumTable)
* [CheckIfOdd(Num)](https://github.com/WoIfEyes/WzLib/wiki/MathFunc/#checkifoddNum)



###
### `Flip(SuccessChance)`
`Parameters:`
* SuccessChance: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [boolean](https://create.roblox.com/docs/luau/booleans)
```lua
WzLib.MathFunc.Flip(.5)
```
###
###



###
### `TableMin(Numbers)`
`Parameters:`
* Numbers: [{ }](https://create.roblox.com/docs/luau/tables#arrays)

`returns:`
* [number](https://create.roblox.com/docs/luau/numbers)
```lua
WzLib.MathFunc.TableMin({5, 6, 12, 60, 5, 2}) -- Returns 2
```
###
###



###
### `TableMax(Numbers)`
`Parameters:`
* Numbers: [{ }](https://create.roblox.com/docs/luau/tables#arrays)

`returns:`
* [number](https://create.roblox.com/docs/luau/numbers)
```lua
WzLib.MathFunc.TableMin({5, 6, 12, 60, 5, 2}) -- Returns 60
```
###
###



###
### `Average(Numbers)`
`Parameters:`
* Numbers: [{ }](https://create.roblox.com/docs/luau/tables#arrays)

`returns:`
* [number](https://create.roblox.com/docs/luau/numbers)
```lua
WzLib.MathFunc.Average({12, 6, 1, 4, 15, 10}) -- Returns 8
```
###
###



###
### `ToPercent(Num)`
`Parameters:`
* Num: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [string](https://create.roblox.com/docs/luau/strings)
```lua
WzLib.MathFunc.ToPercent(.65) -- Returns 65%
```
###
###



###
### `SecToMinute(Num)`
`Parameters:`
* Num: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [number](https://create.roblox.com/docs/luau/numbers)
```lua
WzLib.MathFunc.SecToMinute(120) -- Returns 2
```
###
###



###
### `OppNum(Num)`
`Parameters:`
* Num: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [number](https://create.roblox.com/docs/luau/numbers)
```lua
WzLib.MathFunc.OppNum(-146) -- Returns 146
```
###
###



###
### `SplitDescendantsToGroups(Parent, DividedBy)`
`Parameters:`
* Parent: [Instance](https://create.roblox.com/docs/reference/engine/classes/Instance)
* DividedBy: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [{ }](https://create.roblox.com/docs/luau/tables#arrays)
```lua
WzLib.MathFunc.SplitDescendantsToGroups(game.Workspace, 4) -- Returns an array with multiple arrays containing instances
```
###
###



###
### `SplitChildrenToGroups(Parent, DividedBy)`
`Parameters:`
* Parent: [Instance](https://create.roblox.com/docs/reference/engine/classes/Instance)
* DividedBy: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [{ }](https://create.roblox.com/docs/luau/tables#arrays)
```lua
WzLib.MathFunc.SplitChildrenToGroups(game.Workspace, 6) -- Returns an array with multiple arrays containing instances
```
###
###



###
### `GetTableNum(Table)`
This function is used to get the amount of items in a [dictionary](https://create.roblox.com/docs/luau/tables#dictionaries) since #YourTableValue or [table.getn()](https://create.roblox.com/docs/reference/engine/libraries/table#getn) return 0.

`Parameters:`
* Table: [{ }](https://create.roblox.com/docs/luau/tables#arrays)

`returns:`
* [number](https://create.roblox.com/docs/luau/numbers)
```lua
WzLib.MathFunc.GetTableNum({true, 12, 3, game.Workspace, "text"}) -- Returns 5
```
###
###



###
### `CheckIfOdd(Num)`
`Parameters:`
* Num: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [boolean](https://create.roblox.com/docs/luau/booleans)
```lua
WzLib.MathFunc.CheckIfOdd(3) -- Returns true
WzLib.MathFunc.CheckIfOdd(6) -- Returns false
```
###
###



###
### `____(___)`
`Parameters:`
* ___: []()

`returns:`
* []()
###
###