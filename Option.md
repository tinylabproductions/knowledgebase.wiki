Options are a typesafe way to declare that there may not be a value. Traditionally nulls have been used for this reason, but nulls have some serious drawbacks.

* You never know if some code will return a null. Take ```public Player findPlayer(int id) { ... }```. Will findPlayer always return a player? Or will it return null sometimes? You simply don't know without looking at the code.
* [Value types](Garbage Collection) are non-nullable. That means that if you want to return a value type, you have to box it to heap, creating garbage. This is how it looks like: ```public Vector3? findTarget() { ... }```

In fact null pointers have no good reason to exist! The creator of null pointers have said it was his [billion dollar mistake](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare).

There are several solutions to that, we use `Option<A>` type. It is composable, lightweight (only takes one more bool in memory) & fast.

What exactly is Option type? It's just a thing that can be None (meaning no value) or Some(value).

So how would our `findPlayer` look like? Simple! ```public Option<Player> findPlayer(int id) { ... }```. Now we explicitly know that player can be not found.

## Creation

```csharp
var opt_s1 = F.some("surely not null");
var opt_s2 = "surely not null".some();
var opt_n1 = F.none<string>();
var opt_n2 = Option<string>.None;
var opt_1 = F.opt(mayBeNullObject);
var opt_2 = mayBeNullObject.opt();
```

## Usage

When you only need to do something when you have the value.

```csharp
var opt = F.some("foo");

// Way 1
foreach (var s in opt) runWith(s);

// Way 2 - be careful with this.
if (opt.isDefined) runWith(s.get);
// If you make a mistake, this will throw an exception. For example:
if (opt.isDefined || mightReturnTrue()) 
  // BOOM!
  runWith(s.get);
```

When you need to transform the value:

```csharp
var upperOpt = opt.map(s => s.ToUpper());

// Perhaps the transformation returns option as well?
public Option<int> parseInt(string s) { ... }

// The type is Option<int>.
// None becomes None.
// Some(a) -> None becomes None.
// Some(a) -> Some(b) becomes Some(b).
var intOpt = opt.flatMap(parseInt);
```

You can also OR options, but they have to be the same type.

```csharp
var aOpt = Option<string>.None;
var bOpt = "foo".some();

// The result is Some("foo").
var cOpt = aOpt || bOpt;
```

There is a bunch of useful methods on option - check them out!