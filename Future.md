`Future<A>` is a container that **might** provide a value of type `A` some time in the future.

Futures are excellent in modelling asynchronous operations and untangling event callback spaghetti.

Event based code that looks like this:

```csharp
public class EventBased {
  void runA(Action act) { 
    // ... do something ...
    act();
  }
  void runB(Action<int> act) {
    // ... do something ...
    act(someInt);
  }
  void runC(Action<string> act) {
    // ... do something ...
    act(someString);
  }

  public void run(Act<string> whenDone) {
    // See the pattern here? Now imagine this split between different methods & types.
    runA(() => 
      runB(i => 
        runC(i, 
          s => whenDone(s.Substring(10))
        )
      )
    );
  }
}
```

Would become:

```csharp
public class FutureBased {
  Future<Unit> runA() => Future<Unit>.async(promise => {
    // ... do something ...
    promise.complete(F.unit);
  });
  Future<int> runB() => Future<int>.async(promise => {
    // ... do something ...
    promise.complete(someInt);
  });
  Future<string> runC(int i) => Future<string>.async(promise => {
    // ... do something ...
    promise.complete(someString);
  });

  public Future<string> run() =>
    runA()
    .flatMap(_ => runB())
    .flatMap(runC)
    .map(s => s.Substring(10));
}
```

While `#runA`, `#runB` & `#runC` methods look fairly similar, `#run` is vastly simpler. One immediate difference is that in event/action based code you have these "[matryoshkas](https://en.wikipedia.org/wiki/Matryoshka_doll)" of delegates, where as in futures based code each future is an entity on its own.

This is very important when you want to split the control flow non-linearly like this:

```
        ------ B1
 ----- B
A       ------ B2
 |
  ---- C ----- C1
      
```

This is easily achievable using futures:

```csharp
// Assume everything returns Future<Unit>
var a = runA();
var b = a.flatMap(_ => runB());
var b1 = b.flatMap(_ => runB1());
var b2 = b.flatMap(_ => runB2());
var c = a.flatMap(_ => runC()).flatMap(_ => runC1());
```

## Usage

Future can be in one of 2 states: `unfulfilled` and `completed`.

You can always take a look at what state it is currently by looking into `#value` which returns `Option<A>` with `None` if future is `unfulfilled` and `Some(value)` if it is `completed`.

### Creation

When creating futures you have one of three cases:
* You never intend to complete the future and just need a type. Use specially optimized `Future<A>.unfulfilled` for that.
* You already have the value and just need to wrap it into future. Use specially optimized `Future.successful(value)` for that.
* You want to create a future now and complete it some time in the future.

For the last scenario, you need to understand how future works.

Future is an object in the heap that holds a list of callbacks. The same object implements two interfaces: `Future<A>` and `Promise<A>`.

Future is the read-only, consumer facing part. It is what you give you the caller of your method.

Promise is the write-only, producer facing part. It has only two methods: `#complete` and `#tryComplete` with the difference being that `#tryComplete` returns `false` if the future is already completed and `#complete` will throw an exception.

Given that, you have two options:

#### Creating with an action

```csharp
var future = Future<int>.async(promise => {
  // ... do something ...
  promise.complete(value);
});
```

This is preferred option, as it wraps the whole future body in one place.

However if you're restricted by performance or code architecture, you have a second option.

#### Creating with out

```csharp
  public class Foo : MonoBehaviour, IMB_OnCollisionEnter {
    public Future<GameObject> firstCollision;
    readonly Promise<GameObject> promise;

    Foo() {
      firstCollision = Future<GameObject>.async(out promise);
    }

    public void OnCollisionEnter(Collision collision) {
      promise.tryComplete(collision.gameObject);
    }
  }
```

### Operations

You can `#map` a future, to execute an `Fn<A, B>` when future is completed. This is useful when you want to transform the value you got from some other method.

You can also `#flatMap` a future to execute an `Fn<A, Future<B>>` when future is completed. This is very useful in chaining asynchronous operations together (think A, then B, then C, etc.).

There's a bunch of useful methods on future instances and in `Future` static class, so make sure to check them out.

### Consumption 

At the end - futures are meant to be consumed. There are also two ways do that.

#### Running something when future completes

You just provide a handler that will be executed once the future completes. You can attach as many handlers as you want.

```csharp
firstCollision.onComplete(gameObject => gameObject.SetActive(false));
```

#### Extracting the value now

Sometimes you need to do something right now. Imagine getting to a point where an ad must be shown in the game. However ad subsystem depends on the configuration it fetches from the network, the ad itself might not be loaded and the future might not be completed for some reason. 

In such case, just get the current value from the future via `#value`.

```csharp
public void onRaceComplete() {
  foreach (var ad in adFuture.value) ad.show();
  // Otherwise - just don't show the ad.
}
```

## Threading & error handling

Contrary to other future implementations, futures we have in tlplib do not handle errors at all.

Other implementations automatically catch errors and this is what we used to do (having `void onComplete(Act<Try<A>> act)`, `void onSuccess(Act<A> act)` and `void onFailure(Act<Exception> act)`). However this introduces problems:
* Because all futures handle errors you never know if the future can error out and you are supposed to handle it or not. It's basically [[Either]] all over again.
* We noticed that usually we are only worried about success cases and only used `#onSuccess` and errors went silently ignored.
* We then tried to add some kind of automagical error handling to the futures where errors were unhandled, but ultimately it is very hard to do - what exactly should be done?

So now if error occurs, you get an exception thrown in your main thread. That's it. If you want it handled gracefully, have a `Future<Try<A>>` and `Future<Either<A, B>>`. This has a benefit of explicitly [communicating to other developers](Communicating Developer Intent) that this future might fail and they should handle it. We even defined `#onSuccess` and `#onFailure` for those types.

Another difference from other future implementations is that **we don't handle threading at all**. This is due to the fact that most of the time your code runs on the main Unity thread and you are expected to handle threading by yourself if you use it. 

Most of the time it is as easy as using `ASync.OnMainThread`.