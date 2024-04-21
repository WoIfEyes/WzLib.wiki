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
A game of chance, a coin flip! if no value is passed, a default value of .5 is passed. `SuccessChance` represents the percentage of success of returning true.

`Parameters:`
* SuccessChance: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [boolean](https://create.roblox.com/docs/luau/booleans)
```lua
WzLib.MathFunc.Flip(.5) -- .5 = 50% chance of returning true.
```
###
###



###
### `TableMin(Numbers)`
Returns the lowest available number passed from an [array](https://create.roblox.com/docs/luau/tables#arrays).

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
Returns the highest available number passed from an [array](https://create.roblox.com/docs/luau/tables#arrays).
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
Returns the average between multiple numbers provided from an [array](https://create.roblox.com/docs/luau/tables#arrays) using the equation: A = Sum/Count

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
Returns provided number into percentage, useful for decimals. multiplies provided number by 100 and adds a "%" at the end.

`Parameters:`
* Num: [number](https://create.roblox.com/docs/luau/numbers)

`returns:`
* [string](https://create.roblox.com/docs/luau/strings)
```lua
WzLib.MathFunc.ToPercent(.65) -- Returns 65%
WzLib.MathFunc.ToPercent(14) -- Returns 1400%
```
###
###



###
### `SecToMinute(Num)`
Returns seconds to minutes, the leftover seconds if there are any are left alone.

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
Changes the provided number from negative to positive and vice versa.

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
Returns an [array](https://create.roblox.com/docs/luau/tables#arrays) with multiple arrays containing instances.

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
Returns an [array](https://create.roblox.com/docs/luau/tables#arrays) with multiple arrays containing instances.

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
This function is used to get the amount of items in a [dictionary](https://create.roblox.com/docs/luau/tables#dictionaries) since # and [table.getn()](https://create.roblox.com/docs/reference/engine/libraries/table#getn) return 0.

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
Simply check if the number is Odd, aka if it can't be divided by 2.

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