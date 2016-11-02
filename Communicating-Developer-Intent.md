Work In Progress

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