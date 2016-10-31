`Try<A>` is a functional way to handle exceptions. `Try` can either have a value in it, with `Success(someValue)` representation or be aborted with an exception with `Error(someException)` representation.

## Usage

```csharp
// Wrap a value into Try
Try<int> tInt = F.scs(1);

// Wrap an exception into Try
Try<char> tChar = F.err<char>(new Exception("some exception"));

// Run a computation that might throw an exception.
Try<double> potentiallyDangerous = 
  F.doTry(() => runMethod(1, "foo")) // Try<string>, exceptions are caught automatically
  .map(str => str.Substring(10)) // Try<char>, exceptions are caught automatically
  .flatMap(str => {
    // If string is not long enough, this will throw an exception 
    // which will be automatically caught.
    var charValue = str[10];
    // This method returns Try<double>
    return runMethodReturningTry(charValue, "baz");
  });
```

### Extraction

One of following methods: `fold`, `voidFold`, `isSuccess`, `isError`, `value`, `exception`, `getOrThrow`, `__unsafeGet`, `__unsafeException`.