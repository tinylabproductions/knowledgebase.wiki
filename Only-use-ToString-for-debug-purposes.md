Having `Object#ToString`, `Object#GetHashCode` and `Object#Equals` is one of the fundamental C# mistakes. Not every object has those things and it is a common source of bugs.

Read 'toString considered harmful' ([part 1](http://conscientiousprogrammer.com/blog/2013/12/23/tostring-considered-harmful-part-1/), [part 2](http://conscientiousprogrammer.com/blog/2013/12/26/tostring-considered-harmful-part-2/), [part 3](http://conscientiousprogrammer.com/blog/2013/12/27/tostring-considered-harmful-part-3/)).

We had this bug in our code as well, where:

```csharp
public class QueryString {
  public static string build(IEnumerable<Tpl<string, string>> qsParams)
}
```

was replaced by:


```csharp
public class QueryString {
  public static QueryString build(IEnumerable<Tpl<string, string>> qsParams)
}
```

and `QueryString#ToString` wasn't the same thing, but the compiler happily accepted it.

## Solution

* `ToString()` is only meant for debugging representation. For example for `QueryString` it would be `QueryString[url=http://foo.bar]` and not just `http://foo.bar`.
* When using objects where `ToString()` would be implicitly called (like in string interpolation), use the following:

```csharp
// Instead of
new Uri($"{url}?{fetchUrlQs}")

// Use
using static com.tinylabproductions.TLPLib.Data.typeclasses.Str;
new Uri($"{s(url)}?{s(fetchUrlQs)}")
// Or
new Uri(s(url) + "?" + s(fetchUrlQs))
```

Another use case is converting from other types to string parameters:

```csharp
    public IDictionary<string, string> flurryParams() =>
      FlurryEvent.createEmptyParams()
        .addAnd("network", network.name())
        .addAnd("success", s(success));
```

It does not look as nice, but is a lot more safer and the compiler will catch a bug if you change out `string` with some other type which might not have a sensible string representation. 

`s` static method has overloads for all the primitive types, objects implementing `IStr` interface (structs can safely implement it without boxing, thanks to the special opcode, see wiki contents) or custom objects for which `Str<A>` [[typeclass]] is provided.