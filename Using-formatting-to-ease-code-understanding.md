Some people argue that it doesn't matter how code is formatted, as long as it compiles and runs.

The truth is that [code is read more than it is written](http://stackoverflow.com/questions/3455488/code-is-read-more-than-it-is-written). It will be read at least once by a person that is reviewing your merge request. It will be read by people who will try to figure out how to modify something you've created or use it in different contexts. It will be read by you 12 months from now wondering "what was this idiot thinking writing this code?".

For example, can you easily, from a glance, tell what this does?

```csharp
var buyBoxButton=gameData.currencyModule.lotteryButton.clone(parent:additionalButtonsPanel).init(gameState.gameCoins.rx,gameConfig.coins.lottery.boxPrice,gameState.gameFreeBoxes.rxBoxes);
```

Probably not. Well, maybe that it will create a `buyBoxButton`. But it is extremely hard to read. Yet this code compiles and runs.

Now if we format the same code:

```csharp
      var buyBoxButton =
        gameData.currencyModule.lotteryButton         // Using this object
        .clone(parent: additionalButtonsPanel)        // Do action 1
        .init(                                        // Do action 2
          gameState.gameCoins.rx,                     // 1 argument per line
          gameConfig.coins.lottery.boxPrice, 
          gameState.gameFreeBoxes.rxBoxes
        );
```

It is a lot easier to read, even without the comments.

And it doesn't have to be a mess like before to be hard to read. What about this?
 
```csharp
       var dailyRewards =
        gameData.currencyModule.dailyRewards.clone(parent: screens.transform)
          .init(gameState.dailyRewardsModel, gameCoinsView,
            gameState.gameCoins, gameState.gameFreeBoxes,
            buyBoxButton
         );
```

And then we clean up the formatting a bit:

```csharp
      var dailyRewards =
        gameData.currencyModule.dailyRewards
        .clone(parent: screens.transform)
        .init(
          gameState.dailyRewardsModel, 
          gameCoinsView,
          gameState.gameCoins, 
          gameState.gameFreeBoxes,
          buyBoxButton
        );
```

Which one is easier to read?

Or 

```csharp
    public DailyReward getDailyRewardByDay(int day) {
      return day % 5 == 0 ? 
        new DailyReward(Either<DailyReward.CoinReward, DailyReward.BoxReward>.Right(new DailyReward.BoxReward(day / 5))) :
        new DailyReward(Either<DailyReward.CoinReward, DailyReward.BoxReward>.Left(new DailyReward.CoinReward(75*day)));
    }
```

vs:

```csharp
    public DailyReward getDailyRewardByDay(int day) => new DailyReward(
      day % 5 == 0 
        ? Either<DailyReward.CoinReward, DailyReward.BoxReward>.Right(
          new DailyReward.BoxReward(day / 5)
        ) 
        : Either<DailyReward.CoinReward, DailyReward.BoxReward>.Left(
          new DailyReward.CoinReward(75 * day)
        )
    );
```

Next time you are writing code - ask yourself: is not sparing 5 extra seconds for formatting a block of code really worth all the hassles it is going to cause? For my reviewer, which will write comments on my merge request; for my peers, which will have to read the code and reformat it to make it more understandable.

Write pretty code. Don't be a bastard.