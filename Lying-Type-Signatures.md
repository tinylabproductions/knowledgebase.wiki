Here is a piece of code that fetches all keys from sentry management console, does some logic and puts them into a data structure.

```csharp
    public Either<ManagementAPI.Error, SentryKeysForBuild> fetchBuildKeys() {
      var self = this;
      return fetchKeys().mapRight(allKeys => {
        var thisBuildKeys = allKeys.collect(key =>
          BuildSpec.extractVersionFromFilename(key.name, self.shortName, self.nameSuffix).
          map(ver => F.t(ver, key))
        ).ToList();
        var partitioned = thisBuildKeys.partition(_ => _._1 == self.bundleVersion);
        var otherVerKeys = partitioned.falses;
        var currentVerKey = partitioned.trues.headOption().map(_ => _._2);
        return new SentryKeysForBuild(currentVerKey, otherVerKeys);
      });
    }
```

This code is not testable, because it does side-effects (connects to external service, which raises problems if you have no internet or service is down). The task was to add extra logic and test it. That meant we needed to refactor this into two parts: side-effects and [pure processing logic](Functional Programming) so that logic part could be tested.

Developer wrote this:

```csharp
    public Either<ManagementAPI.Error, SentryKeysForBuild> fetchBuildKeys() {
      // self reference was needed because we are in a struct and accessed code from a closure.
      // Now it can be safely removed.
      var self = this;
      return parseKeys(fetchKeys(), self.shortName, self.bundleVersion, self.nameSuffix);
    }

    public static Either<ManagementAPI.Error, SentryKeysForBuild> parseKeys(
      Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>> keys, string shortName, 
      string bundleVersion, Option<string> nameSuffix
    ) {
      return keys.mapRight(allKeys => {
        var thisBuildKeys = allKeys.collect(key =>
          BuildSpec.extractVersionFromFilename(key.name, shortName, nameSuffix).
          map(ver => F.t(ver, key))
        ).ToList();
        var partitioned = thisBuildKeys.partition(_ => 
          _._1 == bundleVersion
          && BuildSpec.extractSuffixFromFilename(_._2.name, shortName, bundleVersion) == nameSuffix
        );
        var otherVerKeys = partitioned.falses;
        var currentVerKey = partitioned.trues.headOption().map(_ => _._2);
        return new SentryKeysForBuild(currentVerKey, otherVerKeys);
      });
    }
```

What is wrong with that code?

Think about what `parseKeys` does. It takes a list of keys and parses them into `SentryKeysForBuild`. Take a look at its type signature.

```csharp
    public static Either<ManagementAPI.Error, SentryKeysForBuild> parseKeys(
      Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>> keys, string shortName, 
      string bundleVersion, Option<string> nameSuffix
    )
```

It takes `Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>> keys` as a parameter - either an error or a list of keys. What does the method do with the error case? It just returns it. More over - having this parameter forces us to have a return signature of `Either<ManagementAPI.Error, SentryKeysForBuild>` as well.

How do tests look for this method then?

```csharp
    [Test]
    public void ParseKeysWhenGood() {
      var parsed = SentryUpdater.parseKeys(
        Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>>.Right(keys), "fkr-tropic", "2.13", F.none<string>()
      );
      parsed.shouldBeRight();
      parsedCurrentNameOpt(parsed).shouldBeSome("fkr-tropic-2.13");

      var parsed2 = SentryUpdater.parseKeys(
        Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>>.Right(keys), "fkr-tropic", "2.15", "dev".some()
      );
      parsed2.shouldBeRight();
      parsedCurrentNameOpt(parsed2).shouldBeSome("fkr-tropic-2.15-dev");

      BuildSpec.extractSuffixFromFilename("fkr-candy-2.10-dev", "fkr-candy", "2.10").shouldBeSome("dev");
    }

    [Test]
    public void ParseKeysWhenBad() {
      var parsed = SentryUpdater.parseKeys(
        Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>>.Right(keys), "fkr-tropic", "2.11", F.none<string>()
      );
      parsed.shouldBeRight();
      parsedCurrentNameOpt(parsed).shouldBeNone();

      var parsed2 = SentryUpdater.parseKeys(
        Either<ManagementAPI.Error, List<ManagementAPI.ClientKey>>.Right(keys), "fkr-tropic", "2.13", "dev".some()
      );
      parsed2.shouldBeRight();
      parsedCurrentNameOpt(parsed).shouldBeNone();

      BuildSpec.extractSuffixFromFilename("fkr-candy-2.10", "fkr-candy", "2.10").shouldBeNone();
    }
```

Have you noticed that not a single test case has used `Left` either? That is because the type signature of the method does not match what the method does.

Type signatures are like business cards for code. It has a method name, parameters and return type. A good type signature allows you to know or at least assume what the method does without looking into documentation or source code.

For example:
* `void add<A>(this IList<A> l, A a)`. Adds an element to the list.
* `bool add<A>(this ISet<A> s, A a)`. Adds an element to the set. What does `bool` mean? Probably if the operation was successful. Add can only fail if same element is in the set. Thus true = new element added, false = element already existed.

Our type signature should have been:

```csharp
    public static SentryKeysForBuild parseKeys(
      IEnumerable<ManagementAPI.ClientKey> keys, 
      string shortName, string bundleVersion, Option<string> nameSuffix
    )
```

From this type signature we know:
* This operation needs any enumerable of keys, it doesn't have to be a list.
* It will not fail - it will always parse the keys into `SentryKeysForBuild`.

So where does the `Either` go in this case? To its logical position - a place where the actual errors happen.

```csharp
    public Either<ManagementAPI.Error, SentryKeysForBuild> fetchBuildKeys() {
      var self = this;
      return fetchKeys().mapRight(keys => 
        parseKeys(keys, self.shortName, self.bundleVersion, self.nameSuffix)
      );
    }
```