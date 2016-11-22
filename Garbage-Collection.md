C# manages memory automatically with [garbage collection](https://msdn.microsoft.com/en-us/library/0xy59wtx(v=vs.110).aspx). Unity actually uses Mono or IL2CPP, both of which has their own garbage collectors, but the principle stands: you do not manage memory explicitly and GC manages it for you.

The problem with GC in games is that GC can take a lot of time (tens or hundreds of milliseconds). And if we're running a game in 60 FPS, we only have 16.6(6)ms for each frame in which we have to run all scripts, calculate physics and render graphics. For now all Unity GC implementations run in one frame, so if GC kicks in your frame processing time can jump from 10ms to 40ms. And 40ms is ~2.5 frames not rendered, which is a visible stutter in otherwise smooth gameplay.

General philosophy here is: when writing code, avoid unnecessary allocations if that does not mean that you would need to write not-so-correct or long and tedious code. It is quite common in software engineering projects to not have one particular performance or garbage bottleneck in one place, but to have the problem spread out all over the codebase, so by having "don't waste allocations" mindset, we avoid this problem.

C# has [value types](https://msdn.microsoft.com/en-us/library/s1ax56ch.aspx) and [reference types](https://msdn.microsoft.com/en-us/library/490f96s2.aspx) that are managed by GC differently.

In a nutshell:
* Value types are not managed by GC. They are either on stack or a part of another object in the heap. They are copied when being passed around.
* Reference types are allocated on heap and are managed by GC. Unused object in a heap becomes garbage, which GC has to collect. More garbage = longer collection time.

## Tools

[Resharper Heap Allocations Viewer](https://resharper-plugins.jetbrains.com/packages/ReSharper.HeapView) plugin helps to see where heap objects are allocated.

## Common mistakes

Take a look at this code (real code written by a junior programmer). How many allocations does it do?

```csharp
    IEnumerator flicker() {
      var opt = gameObject.GetComponentInChildren<SpriteRenderer>().opt();
      foreach (var op in opt) {
        // this assumes that all the sprites are of the same color, which is a bug.
        var originalColor = op.color;

        for (var i = 0; i < ammountOfFlickers; i++) {
          // 1
          setAllSpritesColor(flickeringColor);
          // 1
          yield return new WaitForSeconds(flickeringRate);

          // 1
          setAllSpritesColor(originalColor);
          // 1
          yield return new WaitForSeconds(flickeringRate);
        }
      }
      enabled = false;
    }

    void setAllSpritesColor(Color color) {
      // 1 for the created array.
      // wrapping this into option does not even make sense, because you always get back an array
      // but the guy did it.
      var opt = gameObject.GetComponentsInChildren<SpriteRenderer>().opt();
      foreach (var sprites in opt) {
        foreach (var sprite in sprites) sprite.color = color;
      }
    }
```

So in total it will allocate from 0 to `ammountOfFlickers * 4` elements. They are short lived and will have to be collected after the method is done.

This can be improved.

```csharp
    IEnumerator flicker() {
      // 1
      var sprites = gameObject.GetComponentsInChildren<SpriteRenderer>();
      if (sprites.nonEmpty()) {
        var originalColor = sprites[0].color;
        // 1
        var wait = yield return new WaitForSeconds(flickeringRate);

        for (var i = 0; i < ammountOfFlickers; i++) {
          foreach (var sprite in sprites) sprite.color = flickeringColor;
          yield return wait;

          foreach (var sprite in sprites) sprite.color = originalColor;
          yield return wait;
        }
      }
      enabled = false;
    }
```

Now this code allocates from 1 to 2 objects, which is a lot less. Of course if we fix the bug, then it looks like:


```csharp
    IEnumerator flicker() {
      // 1
      var sprites = gameObject.GetComponentsInChildren<SpriteRenderer>();
      if (sprites.nonEmpty()) {
        // 1
        var originalColors = sprites.map(_ => _.color);
        // 1
        var wait = yield return new WaitForSeconds(flickeringRate);

        for (var i = 0; i < ammountOfFlickers; i++) {
          foreach (var sprite in sprites) sprite.color = flickeringColor;
          yield return wait;

          for (var spriteIdx = 0; spriteIdx < sprites.Length; spriteIdx++)
            sprites[spriteIdx].color = originalColors[spriteIdx];
          yield return wait;
        }
      }
      enabled = false;
    }
```

Which adds 1 additional allocation, but we can live with that given that the code is correct.

### Object pooling

TBD