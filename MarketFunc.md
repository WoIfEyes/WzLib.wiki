# About
This library provides math functions that Roblox itself doesn't provide or simplifies large chuncks of code that involve numbers or division.

```lua
-- Require library
local WzLib = require(game:GetService("ReplicatedStorage"):WaitForChild("WzLib"))
```

# Functions
* 
* 



###
### `PromptGamePass(plr, GamePassID)`
`Parameters:`
* plr: [Player]()
* GamePassID: [number]()

`returns:`
* [boolean]()
```lua
local plr = game:GetService("Players").localPlayer
WzLib.MarketFunc.PromptGamePass()
```
###
###



###
### `PromptProduct(plr, ProductID)`
`Parameters:`
* plr: [Player]()
* ProductID: [number]()


`returns:`
* [boolean]()
```lua
WzLib.MarketFunc.PromptProduct()
```
###
###



###
### `PromptAsset(plr, AssetID)`
`Parameters:`
* plr: [Player]()
* AssetID: [AssetID]()

`returns:`
* [boolean]()
```lua
WzLib.MarketFunc.PromptAsset()
```
###
###



###
### `PromptBundle(plr, BundleID)`
`Parameters:`
* plr: [Player]()
* BundleID: [number]()

`returns:`
* [boolean]()
```lua
WzLib.MarketFunc.PromptBundle()
```
###
###



###
### `PromptPremium(plr)`
`Parameters:`
* plr: [Player]()

`returns:`
* [boolean]()
```lua
WzLib.MarketFunc.PromptPremium()
```
###
###



###
### `HasGamePass(plr, GamePassID)`
`Parameters:`
* plr: [Player]()
* GamePassID: [number]()

`returns:`
* [boolean]()
```lua
WzLib.MarketFunc.HasGamePass()
```
###
###



###
### `GetProductInfo(AssetID)`
`Parameters:`
* AssetID: [number]()

`returns:`
* [{ }]()
```lua
WzLib.MarketFunc.GetProductInfo()
```
###
###