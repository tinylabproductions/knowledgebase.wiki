Data structs are immutable structs with ToString and equality defined. They are quite handy in packing several values together or can be even used with one field, adding more type safety.

## Example struct

This struct packs two ints into one structure. 

Data structs should have:
* Implemented equality. Otherwise structs are being compared as objects by reflecting their fields in the runtime. This puts pressure on the GC. **Always put equality region right below or above the constructor, so that a developer would not forget to change the equality implementation if fields change!** You can generate equality implementation from the fields by pressing `Alt+Ins` in ReSharper & selecting "Equality members".
* Implemented `ToString()`. This allows to quickly view structs contents by printing it into the console.

```csharp
  public struct Size : IEquatable<Size> {
    public readonly int width, height;

    public Size(int width, int height) {
      this.width = width;
      this.height = height;
    }

    #region Equality

    public bool Equals(Size other) {
      return width == other.width && height == other.height;
    }

    public override bool Equals(object obj) {
      if (ReferenceEquals(null, obj)) return false;
      return obj is Size && Equals((Size) obj);
    }

    public override int GetHashCode() {
      unchecked { return (width * 397) ^ height; }
    }

    public static bool operator ==(Size left, Size right) { return left.Equals(right); }
    public static bool operator !=(Size left, Size right) { return !left.Equals(right); }

    #endregion

    public override string ToString() => $"{nameof(Size)}[{width}x{height}]";
  }
```

## Benefits of single value structs

Imagine having these methods:

```csharp
// levelId - starts from 0
public static void doA(int levelId) { ... }
// levelNumber - starts from 1, has different meaning from levelId.
public static void doB(int levelNumber) { ... }
```

It is very easy to do a mistake:
```csharp
foo.doA(level.number); // compiles, but is a bug!
```

Wrapping such plain ints into data structs provides the needed type safety with no runtime overhead.

So if we have:

```csharp
  /** Level Id, starts from 0. */
  public struct LevelId : IEquatable<LevelId> {
    public readonly int value;

    #region Equality

    public bool Equals(LevelId other) => value == other.value;

    public override bool Equals(object obj) {
      if (ReferenceEquals(null, obj)) return false;
      return obj is LevelId && Equals((LevelId) obj);
    }

    public override int GetHashCode() => value;

    public static bool operator ==(LevelId left, LevelId right) => left.Equals(right);
    public static bool operator !=(LevelId left, LevelId right) => !left.Equals(right);

    #endregion

    public LevelId(int value) { this.value = value; }

    public override string ToString() => $"{nameof(LevelId)}({value})";

    public static implicit operator LevelNumber(LevelId ln) => new LevelNumber(ln.value + 1);
  }

  /** Level number that starts from 1. */
  public struct LevelNumber : IEquatable<LevelNumber> {
    public readonly int value;

    #region Equality

    public bool Equals(LevelNumber other) => value == other.value;

    public override bool Equals(object obj) {
      if (ReferenceEquals(null, obj)) return false;
      return obj is LevelNumber && Equals((LevelNumber) obj);
    }

    public override int GetHashCode() => value;

    public static bool operator ==(LevelNumber left, LevelNumber right) => left.Equals(right);
    public static bool operator !=(LevelNumber left, LevelNumber right) => !left.Equals(right);

    #endregion

    public LevelNumber(int value) { this.value = value; }

    public LevelNumber next => new LevelNumber(value + 1);

    public override string ToString() => $"{nameof(LevelNumber)}({value})";

    public static implicit operator LevelId(LevelNumber ln) => new LevelId(ln.value - 1);
  }
```

And some code that uses them:

```csharp
// levelId - starts from 0
public static void doA(LevelId levelId) { ... }
// levelNumber - starts from 1, has different meaning from levelId.
public static void doB(LevelNumber levelNumber) { ... }
```

It becomes impossible to do a mistake:
```csharp
// compiles and works correctly due to implicit operator converting from LevelNumber to LevelId
foo.doA(level.number); 
```