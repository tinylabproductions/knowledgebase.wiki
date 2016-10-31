Our namespace naming convention does not match .NET world.

Directories in the filesystem and namespaces in code should be `snake_cased`.

So do not do this:
```csharp
namespace Foo.Bar {}
namespace Foo {
  // Duplicate definition of Bar
  public class Bar { }
}
```

Instead do this:
```csharp
namespace foo.bar { }
namespace foo { 
  public class Bar { }
}
```

## Examples

Following names makes sense for both namespace and a type inside of it:
* Log
* TLPGame
* Config
* Utils