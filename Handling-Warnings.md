Common sources of warnings and how to fix them.

### Private serializable fields

Unity serializes fields if they are public or tagged with `SerializeField` attribute like this:

```csharp
public class Player : MonoBehavior {
  [SerializeField] Text _hp;
}
```

However this will issue [compiler warning 649](https://msdn.microsoft.com/en-us/library/03b5270t.aspx) as it looks to the compiler that the following field is never set.

Unity does in fact set those fields when initializing `GameObject` via reflection, so we need to tell compiler that everything is fine:

```csharp
public class Player : MonoBehavior {
#pragma warning disable 649
  [SerializeField] Text _hp;
#pragma warning restore 649
}
```