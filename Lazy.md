`Lazy<A>` is basically just a computation that is delayed until it is first accessed and then cached.

```csharp
var l = F.lazy(() => {
  Log.info("Computing the lazy value!");
  return 3;
});
// Nothing is printed at this point.

// Let's access the value.
var a = l.get;
// "Computing the lazy value!" is printed to the console, a = 3;
var b = l.get;
// Nothing is printed, b = 3;
```

## Use Cases

### Making a field readonly in MonoBehavior

Lets say you want to set a readonly field upon the creation of MonoBehavior. You want it readonly, so you would be sure it can't be changed later accidentally.

```csharp
public class Enemy : MonoBehavior {
  public readonly Vector3 startingPoint;

  Enemy() {
    startingPoint = transform.position;
  }
}
```

However, you can not do that, because MonoBehavior constructors are called from a loading thread and you can't access Unity APIs from it.

So what do you do? You could just constructor code to `Awake()`.

```csharp
public class Enemy : MonoBehavior, IMB_Awake {
  public Vector3 startingPoint { get; private set; }

  public void Awake() {
    startingPoint = transform.position;
  }
}
```

But now you can not be sure that `startingPoint` will not be changed later on. More over, if your code assumes that this field won't change and someone else modifies `Enemy` class in such a way that `startingPoint` is changed, subtle bugs can occur. In short, [intent is not clearly communicated](Communicating Developer Intent) when the field is not readonly.

Good thing you can use lazy to fix this!

```csharp
public class Enemy : MonoBehavior, IMB_Awake {
  readonly Lazy<Vector3> _startingPoint = F.lazy(() => transform.position);
  public Vector3 startingPoint => _startingPoint.value;

  public void Awake() {
    // Access the field here first time to get its value cached.
    //
    // We use method version of .get, because C# does not allow 
    // accessing fields without assigning them.
    _startingPoint.getM();
  }
}
```

Now the intent is clear and we are sure `startingPoint` will not be changed after it is initialized.