When calling methods that take `bool` parameters, consider naming them in the call site if you provide `true` or `false` values to them.

For example instead of:

```csharp
new LocalNotifications(false, true, invadeEarth, annoyUsers);
```

Do:

```csharp
new LocalNotifications(
  enableEvents: false, 
  repeatNotifications: true, 
  invadeEarth, 
  annoyUsers
);
```

When reading code, usually you can infer at least some meaning about the parameter being passed from variable name or its type. With literal bool values, no such meaning is passed.

Pros:
* It is easier to read the code without the help of the IDE. This is useful in code reviews.

Cons:
* It is a bit more verbose to type.