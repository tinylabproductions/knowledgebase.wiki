If you come from object oriented programming, you may be used to partial object initialization (POI) and not realize how it is shortening your life.

What is POI? It is a design flaw where objects are not usable once they are created.

For example:

```csharp
public class Person {
  public int age;
  public List<Person> siblings;

  public bool isOldestSibling => !siblings.Any(s => s.age > age);
}
```

What is wrong with this class? You can initialize it with `new Person()` and it will be completely useless.
* `age` is 0, which does not really make sense;
* `siblings` is null, so accessing it will throw an exception.
* same for `isOldestSibling`

It is only when you initialize the class with values it becomes useful. More over - when you receive a `Person` instance, you do not know whether it is initialized or not and thus you have to either write brittle code that might explode with exceptions or write a bunch of error-handling everywhere where `Person` is used.

It is very simple to fix this:

```csharp
public class Person {
  public int age;
  // Does it make sense to make `siblings` null? Then remove the option to do so.
  public List<Person> siblings { get; private set; }

  // Just provide a constructor!
  public Person(int age, IEnumerable<Person> siblings) {
    this.age = age;
    this.siblings = new List<Person>(siblings);
  }

  public bool isOldestSibling => !siblings.Any(s => s.age > age);
}
```

This class is perfectly safe to use. No matter what you do, you will not get a `NullReferenceException` here. 

It is fully initialized on construction. Therefore you never have to worry if the instance you received was fully initialized and is safe to use.

### Singletons

One of the reasons why singletons are bad is that it is impossible to avoid POI on a singleton. Because you must ensure that there is only one instance of singleton you expose `instance` method. But if your initialization requires parameters, there is a state where your singleton is not initialized.

```csharp
// Is EnemyManager initialized at this point?
var enemy = EnemyManager.instance.spawnEnemy();
```

Who knows? That is why you should avoid using singletons and just initialize something first time you need it and pass it around with references.

```csharp
var enemyManager = new EnemyManager(waves: 100, enemiesPerWave: 10);
runTheGame(enemyManager);
```

### MonoBehaviors

See [[MonoBehavior.Init]].

### But sometimes you NEED partial initialization!

Not really. There are always solutions to it. Usually there are two scenarios.

#### Cyclical references

```csharp
public class Human {
  public readonly Dog dog;

  public Human(Dog dog) { this.dog = dog; }
}

public class Dog {
  public readonly Human owner;

  public Dog(Human owner) { this.owner = owner; }
}
```

You can't create a `Human` without a `Dog`, but you can't create a `Dog` without a `Human`. What to do? If the data structures were mutable, you could do this:

```csharp
var human = new Human(null);
var dog = new Dog(human);
human.dog = dog;
```

But now `Human` has POI and more over if you never should change the dog of a human (because dogs are for life, obviously), now you have [miscommunication of intent](Communicating Developer Intent).

The technique is called "Tying the Knot" and is quite simple. You just make one reference [[Lazy]]!

```csharp
Human human = null;
var dog = new Dog(F.lazy(() => human));
human = new Human(dog);
```

Yes, you have a bit of a mess in the creation site, but your usage sites are clear and simple.

#### Partial object construction

TBD