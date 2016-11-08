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

Also, if you assign a default value to the field, ReSharper will gladly tell you that the field can be converted to readonly field or constant, which we know is not true.

```csharp
public class Player : MonoBehavior {
#pragma warning disable 649
  [SerializeField] Text _hp;
  // This can be changed via Unity editor, but ReSharper doesn't know that.
  [SerializeField] int hp = 10;
#pragma warning restore 649
}
```

For that it is best to just [define a surround template in ReSharper](https://www.jetbrains.com/help/resharper/2016.2/Creating_a_Surround_Template.html)

```
#region Unity Serialized Fields

#pragma warning disable 649
// ReSharper disable FieldCanBeMadeReadOnly.Local, ConvertToConstant.Local
$SELECTION$
// ReSharper enable FieldCanBeMadeReadOnly.Local, ConvertToConstant.Local
#pragma warning restore 649

#endregion
```

And then [use that](https://www.jetbrains.com/help/resharper/2016.2/Templates__Applying_Templates__Surrounding_Code_Fragments_with_Templates.html).