```csharp
using UnityEngine;

// brackets are on the same line
// namespace beginning in game project does not really matter.
// Usually it's what Resharper suggests by default, which is Assets.CodeSubdirectory
namespace Assets.Code.menus {
  // Indentation is 2 spaces
  public class Foo : Bar, IOne, ITwo, IThree {
    public GameObject publicObj;
    // We do not use explicit private modifier.
    GameObject privateObj;

    public string name => "some string";
    // We'd use $"today my name is {DateTime.Now}", but github syntax highlighter 
    // goes bonkers
    public string calculateName() => "today my name is " + DateTime.Now;

    public string reallyLongMethod(
      string stringArgument, int integerArgument, Baz bazArgument,
      IDictionary<int, ImmutableList<Foo>> brothers
    ) {
      // Short delegates are inlined.
      var result1 = bazArgument.methodThatTakesADelegate(i => i * i);
      // Long delegates look like this.
      var result2 = bazArgument.methodThatTakesADelegate(i => {
        // ... complex calculations ...
        return i * 2;
      });
      // Ignored arguments are named _, __, ___ and so forth.
      var result3 = bazArgument.methodThatTakesADelegate(_ => 42);
      // ... do things ...
      return "moo";
    }
    // Closing braces and parenthesis are positioned at the same 
    // indentation level as their opening line
  }
}
``