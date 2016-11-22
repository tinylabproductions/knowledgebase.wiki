Sometimes it is very convenient to create a local closure over some values that shouldn't be accessible outside of it, but we are in a local scope. Because C# doesn't have a local scope feature that could returns values, we can use this workaround:

```csharp
    static readonly Act<UnityEventBase> m_RebuildPersistentCallsIfNeeded =
      ((object) null).locally(() => {
        var m = typeof(UnityEventBase).GetMethod(
          "RebuildPersistentCallsIfNeeded",
          BindingFlags.Instance | BindingFlags.NonPublic
        );
        var args = new object[0];
        return (Act<UnityEventBase>) (ue => m.Invoke(ue, args));
      });
```