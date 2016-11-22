```C#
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
```

#### Use empty lines to signify logical groups

Bad:

```csharp
    public FKRsStateModel(IRxVal<bool> incentivizedAdAvailable, TLPAnalytics analytics) {
      gameCoins = new GameCoinsModel(incentivizedAdAvailable);

      dailyRewardsModel = new DailyRewardsModel(analytics);

      gameFreeBoxes = new GameFreeBoxesModel();

      DConsole.instance.onShow += dc => {
        var r = dc.registrarFor(nameof(FKRsStateModel));
        r.register("Add coins", () => gameCoins.coins += 2500);
        r.register("Remove Coins", () => gameCoins.coins -= 2500);
      };
    }
```

Good:

```csharp
    public FKRsStateModel(IRxVal<bool> incentivizedAdAvailable, TLPAnalytics analytics) {
      // Assigning readonly fields
      gameCoins = new GameCoinsModel(incentivizedAdAvailable);
      dailyRewardsModel = new DailyRewardsModel(analytics);
      gameFreeBoxes = new GameFreeBoxesModel();

      // Setting up DConsole.
      DConsole.instance.onShow += dc => {
        var r = dc.registrarFor(nameof(FKRsStateModel));
        r.register("Add coins", () => gameCoins.coins += 2500);
        r.register("Remove Coins", () => gameCoins.coins -= 2500);
      };
    }
```

#### Explicitly group logical groups

```csharp
        if (
          fi.IsPublic && !fi.hasAttribute<NonSerializedAttribute>()
          || fi.IsPrivate && fi.hasAttribute<SerializeField>()
        )
```

Is equivalent to:

```csharp
        if (
          (fi.IsPublic && !fi.hasAttribute<NonSerializedAttribute>())
          || (fi.IsPrivate && fi.hasAttribute<SerializeField>())
        )
```

But the latter is clearer and you don't have to do mental gymnastics with operator precedence in your head to figure out what is going on.