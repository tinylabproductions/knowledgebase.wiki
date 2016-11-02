In C# you can use [`var` in method scope when declaring variables](https://msdn.microsoft.com/en-us/library/bb383973.aspx).

You could be wondering - isn't declaring types explicitly better? After all - you can immediately see what type the variable is!

```csharp
Player player = manager.findPlayer("steve");
// vs
var player = manager.findPlayer("steve");
```

However this brings several problems.

1. Type information is duplicated twice. `Player player` and `manager.findPlayer` essentially say the same thing.
2. You are hardcoding types into usage sites, thus refactoring is harder. If you hardcoded `Player` type everywhere in declarations and change `findPlayer` to return `Option<Player>` instead, now you have to go through all the usage sites and change it there as well.
3. Code gets messy with complex types. Take a look at this:

```csharp
Dictionary<UnitId, Dictionary<UnitProperty, List<PropertyModifier>>> units = manager.units;
// vs
var units = manager.units;
```

If the only tool we had was a simple text editor with no intellisense, then using explicit types would make sense. With Resharper you're one `Ctrl+Q` away from knowing the type of a variable, so it does not make sense to type them explicitly, given the drawbacks of the approach.