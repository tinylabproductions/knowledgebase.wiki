Immutable collections are just collections that cannot be changed after creation.

For example, if you have a regular list:

```csharp
var l1 = new List<int>();
l1.Add(1);
l1.asStringEnum(); // => [1]
var l2 = l1;
l2.Add(2);
l2.asStringEnum(); // => [1, 2]
l1.asStringEnum(); // => [1, 2]
```

Both references point to the same list and we mutate it. If we pass this list to some method, we cannot be sure that it will not be changed and that can break code for us. Thus if we want to make sure, we need to duplicate the list (`someMethod(new List<int>(l1))`), which is an expensive operation.

With immutable data structures, we do not have this problem:

```csharp
// Empty lists are cached, so it is never expensive to just return an empty list.
var l1 = ImmutableList<int>.Empty;
var l1 = l1.Add(1); // New list instance is created.
l1.asStringEnum(); // => [1]
var l2 = l1; // Just a reference assignment.
var l2 = l2.Add(2); // New list is created, l1 stays intact.
l2.asStringEnum(); // => [1, 2]
l1.asStringEnum(); // => [1]
```

Now we can safely pass the list without any copying and be sure that our copy will not get messed up: `someMethod(l1)`.

Pros:
* We can be sure nobody will change our lists, so we can make them public without any copying.

Cons:
* Every operation creates a new object. If you do a lot of operations at once, this will be slow. This can be mitigated using the `Builder` pattern:

```csharp
      var lb = l.ToBuilder();
      for (var i = 0; i < 1000; i++) lb.Add(i);
      l = lb.ToImmutable();
```

## When to use

Use immutable data structures when you have create-once, read many times lists, like reading configuration, lists of things in bindings or creating a non-changing list of worlds in game.

## Types

* [`ImmutableArray<A>`](https://msdn.microsoft.com/en-us/library/system.collections.immutable.immutablearray(v=vs.111).aspx) is backed by a fixed-size array. Every `Add` increases the array by 1, so use `Builder` if you need to add more elements. It is also a struct. Use when it is unlikely that anything more than indexing will be required.
* [`ImmutableList<A>`](https://msdn.microsoft.com/en-us/library/system.collections.immutable.immutablelist(v=vs.111).aspx) is a general purpose immutable list class.
* `ImmutableDictionary<A>` doesn't work in Unity on Android for some reason :( Use standard dictionaries for now.

[More on MSDN](https://msdn.microsoft.com/en-us/library/mt452182(v=vs.111).aspx).