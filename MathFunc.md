# About
This library provides math functions that Roblox itself doesn't provide or simplifies large chuncks of code that involve numbers or division.

# Functions

### Flip(SuccessChance:number)
returns `boolean`
> `SuccessChance` represents the winnable % of returning `true`. The minimum value you can input is 0 and maximum value is 1. if no argument is passed, a value of .5 is set.

### TableMin(Numbers:{})
returns `number`
> takes a table full of numbers and it will pick the smallest possible number from it. Will ignore any value that isn't a number. 

### TableMax(Numbers:{})
returns `number`
> takes a table full of numbers and it will pick the largest possible number from it. Will ignore any value that isn't a number. 

```lua
print("hello")
```