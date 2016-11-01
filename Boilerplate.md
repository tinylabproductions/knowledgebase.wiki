[Wikipedia](https://en.wikipedia.org/wiki/Boilerplate_code) defines boilerplate as:
> In computer programming, boilerplate code or boilerplate refers to sections of code that have to be included in many places with little or no alteration.

We tend to add additional meaning to the term: 
> Boilerplate is code that does not add additional meaning to the codebase.

## Examples of Boilerplate

```csharp
// BAD: type information is duplicated, we can see the types from the passed arguments.
var tpl = new Tpl<int, string, char>(1, "1", '1');
// GOOD: type information is inferred from arguments.
var tpl = F.t(1, "1", '1');

public class Boilerplatey {
  // BAD: multiple repeated declarations of the same thing.
  [SerializeField] protected float speed = 10;
  [SerializeField] protected float height = 20;
  [SerializeField] protected float weight = 30;

  // GOOD: less visual noise
  [SerializeField] protected float 
    speed = 10, 
    height = 20, 
    weigth = 30;

  // BAD: explicit private modifier doesn't give additional information
  private string secretCode;
  // GOOD: less visual noise
  string secretCode;
}
```

## C# limitations

In C# if you have a generic type, calling it's constructor requires explicitly listing all the type arguments, even if all of them can be inferred.

If you have a tuple defined like this:

```csharp
public struct Tpl<A1, A2> {
  public readonly A1 _1;
  public readonly A2 _2;

  public Tpl(A1 a1, A2 a2) {
    _1 = a1;
    _2 = a2;
  }
}
```

You will need to explictly list all the type arguments even they are just visual noise.

```csharp
var tpl = new Tpl<int, string>(1, "1");
```

Thankfully we can use a following workaround to eliminate this problem.

```csharp
public static class Tpl {
  // a is short for apply, because we're applying the arguments to create a new object.
  //
  // Unfortunately this is boilerplate as itself, essentially being a copy of the 
  // constructor, but better to have one instance of boilerplate code here than through
  // out the whole codebase.
  public Tpl<A1, A2> a<A1, A2>(A1 a1, A2 a2) => new Tpl<A1, A2>(a1, a2);
}

// And now we can use it like this
var tpl = Tpl.a(1, "1");
```

This pattern is used throughout the library, so if you'll see a constructor that takes a lot of generic types, look for the static `a` method in the companion static class.