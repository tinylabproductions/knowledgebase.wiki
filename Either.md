`Either<A, B>` is a data structure which can hold `A` or `B` value, but not both. If you want that, look at [[These]].

The two options are represented by `Left(A)` and `Right(B)` instances.

## Use cases

Usually it is used to signify that an operation can fail. There are 3 ways to handle errors in code:

### Exceptions

Exceptions are sneaky. Take `public int addMoney(int amount)`. Can this fail? You have no idea. It might, it might not. Therefore exceptions should really be only used for end-of-the-world scenarios like out of memory or for when the function is clearly used in a wrong way. For example what should `Option#get` do if the `Option` is `None`? The only sensible thing is to throw an exception, because you should check if the [[Option]] is defined beforehand.

### Tuples

Tuples in form of (error_value, result_value). Google Go is very fond of this. This has two problems.

First - you can freely access both tuple members, so you can forget to check for error. And what happens if function errored out and you access `result_value`? Nobody knows. The only sensible thing would be to throw an exception.

Secondly, your code looks like this:

```csharp
// We assume we return Tpl<string, A>
var op1E = doOp1();
if (op1E._1 != null) return F.t(op1E._1, default(YourReturnType));
var op2E = doOp2(op1E._2);
if (op2E._1 != null) return F.t(op2E._1, default(YourReturnType));
...
return F.t(null, opXE._2);
```

As you can see this is very verbose and error prone. Not a good option.

### Either

Eithers have a benefit, that they can be `map`-ed and `flatMap`-ed over.

Previous example rewritten with eithers would look like this:

```csharp
return 
  doOp1()
  .flatMapRight(doOp2)
  .flatMapRight(value => {
    // Or you can process something here.
    // ... more code here ...
    return doOp3(value);
  })
  .flatMapRight(...);
```

## Usage

### Creation

```csharp
new Either<string, int>("a"); // Left("a")
new Either<string, int>(1);   // Right(1)
// This fails when both types are the same:
new Either<int, int>(1);      // Compilation error

Either<string, int>.Left("a"); // Left("a")
Either<string, int>.Right(1);  // Right(1)

"a".left().r<int>();   // Either<string, int> Left("a")
1.right().l<string>(); // Either<string, int> Right(1)
```

### Consumption

You can extract a value from `Either` safely by using `foreach`, `#fold`, `#voidFold`.

```csharp
// When you just need to do something if the Either is Right
foreach (var rightSide in returnEither()) {
  // Do something with rightSide.
}

// When you need to compute a value and need to handle both cases.
var value = returnEither().fold(leftSide => 100, rightSide => 9000);
// When you just need to execute a side-effect on both cases.
returnEither().voidFold(
  leftSide => doSomething(leftSide), 
  rightSide => doSomethingElse(rightSide)
);
```

If you need more performance you can use:

* `isLeft` or `isRight` and `leftOrThrow` or `rightOrThrow`. These methods throw exceptions if you're trying to operate on wrong side of either.

```csharp
var e = returnEither();
if (e.isRight) {
  var rightValue = e.rightOrThrow;
  doSomething(rightValue);
}
else {
  var leftValue = e.leftOrThrow;
  doSomethingElse(leftValue);
}
```

* `isLeft` or `isRight` and `__unsafeGetLeft` or `__unsafeGetRight`. These methods *return default values for the types* if you're trying to operate on wrong side of either, but do not do any checking, thus are more performant.

```csharp
var e = returnEither();
if (e.isRight) {
  var rightValue = e.__unsafeGetRight;
  doSomething(rightValue);
}
else {
  var leftValue = e.__unsafeGetLeft;
  doSomethingElse(leftValue);
}
```

### Casting Eithers

When writing high-performance code in the imperative fashion, you come up with this pattern:

```csharp
var op1E = doOp1(); // returns Either<string, bool>
if (op1E.isLeft) return Either<string, MyType>.Left(op1E.__unsafeGetLeft);
var op2E = doOp2(op1E.__unsafeGetRight); // returns Either<string, int>
if (op2E.isLeft) return Either<string, MyType>.Left(op2E.__unsafeGetLeft);
return Either<string, MyType>.Right(new MyType(op2E.__unsafeGetRight));
```

This is quite common and can be rewritten into:

```csharp
var op1E = doOp1(); // returns Either<string, bool>
if (op1E.isLeft) return op1E.__unsafeCastRight<MyType>();
var op2E = doOp2(op1E.__unsafeGetRight); // returns Either<string, int>
if (op2E.isLeft) return op2E.__unsafeCastRight<MyType>();
return Either<string, MyType>.Right(new MyType(op2E.__unsafeGetRight));
```

Which is a bit nicer and less noisy.