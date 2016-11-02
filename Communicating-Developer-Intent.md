# !!! Work In Progress !!!

[John Woods once wrote](http://www.goodreads.com/quotes/248194-always-code-as-if-the-guy-who-ends-up-maintaining):

> Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live.

Truth be told, that violent psychopath might be you, looking at the code after a year or two.

Always write code with this principle in mind: **code should directly express what are you trying to do**.

### Do not confuse other developers

Take a look at this [[Data Struct]]:

```csharp
  public struct ReferenceError {
     public readonly ErrorType errorType;
     public readonly Tpl<string, Object> message;

     public ReferenceError(ErrorType errorType, Tpl<string, Object> message) {
       this.errorType = errorType;
       this.message = message;
     }
   }
```

The immediate question is, why `message` is a tuple? Is it used somewhere as a tuple and this is for performance reasons? Why you can't pass `ReferenceError` then instead?

Turns out it is not used as a tuple after all. It was used as a tuple before, but programmer refactoring the code into [[Data Struct]] made a mistake.

That code does not make logical sense. If you look at data structs as tuples with names, then it is using `Tpl<ErrorType, Tpl<string, Object>>` instead of `Tpl<ErrorType, string, Object>`. Why would you do that? You probably wouldn't.

Write code so your intentions are clear. If a confusing piece of code exists - write a comment justifying its existence and if you can't write a proper comment, that code probably needs to be refactored into something more sensible.

```csharp
  public struct ReferenceError {
     public readonly ErrorType errorType;
     public readonly string message;
     public readonly Object context;

     public ReferenceError(ErrorType errorType, string message, Object context) {
       this.errorType = errorType;
       this.message = message;
       this.context = context;
     }
   }
```

Now this is just a simple, no frills, [[Data Struct]] which does not raise additional questions.

### Do not leave fields public just because Unity serializes them

Unity serializes all public fields of `ScriptableObject` and `MonoBehavior`.

```csharp
public class Player : MonoBehavior {
  public Text hp;
  public Gun gun;
  public List<Helper> helpers;
}
```

Should all fields be public in this class? First, lets see what we can do we a public field:
* We can read its value (and if the value is mutable, then change it).
* We can change its value.

The question is - should we be able to do it? If we get a `Player` reference somewhere in the code and do `player.gun = new RocketLauncher();` - will this work fine or will something break? What about if we do `player.helpers.Remove(0);`? This is the problem with mutability - exposing internal structures can wreak havoc if someone decides to mess with them in runtime.

If your philosophy when writing code is to use public fields everywhere, you are going to have a hard time knowing whether something is meant to be manipulated or stuff will break (perhaps in subtle ways) after you change it.

Therefore it is always better to only expose the API we intend to use (unless we're writing a [[Binding]]):

```csharp
public class Player : MonoBehavior {
  // Compiler doesn't know that Unity will populate this private field
  // via reflection, so we need to disable the warnings.
#pragma warning disable 649
  // Not meant to be accessed directly
  [SerializeField] Text _hp;

  // This list is only initialized when object is created and won't change,
  // but we can access internals of helpers freely.
  [SerializeField] List<Helper> _helpers;
  readonly Lazy<ImmutableList<Helper>> _helpersL = F.lazy(() => ImmutableList.CreateRange(_helpers));
  public ImmutableList<Helper> helpers => _helpersL.get;
#pragma warning restore 649

  // Can be changed during runtime, both the whole Gun or its properties.
  public Gun gun;

  // This is the only operation we allow to do with HP text.
  public void setHp(int hp) => _hp.text = hp.ToString();
}
```

This is more code, but now when we get a reference to `Player` we know what we can do and what we can not.

The allowed operations are:
* Setting the HP text.
* Swapping the `Gun` or changing its properties.
* Operating with `Helper`s, but not changing their list. This is enforced using [[Immutable Collections]].

We are sure not to break something when working with `Player` object. 

And if we need to do something that this class does not support currently, we go and change it, having in mind that we're doing changes that might break something, so we are extra careful.