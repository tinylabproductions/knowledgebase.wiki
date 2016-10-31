Numeric is a [[Typeclass]] that provides methods for manipulating generic values as numeric values.

For example we might write a generic method to manipulate any `Ref<A>` for any A with `Numeric<A>` typeclass.

```csharp
    public void registerNumeric<A>(string name, Ref<A> a, Numeric<A> num, A step) {
      register($"{name}?", () => a.value);
      register($"{name} += {step}", () => a.value = num.add(a.value, step));
      register($"{name} -= {step}", () => a.value = num.subtract(a.value, step));
    }
```

Then we do not have to write overloads for `int`, `uint`, `float`, `double`:

```csharp
registerNumeric("example int", Ref.a(3), Numeric.integer, 1);
registerNumeric("example double", Ref.a(3.0), Numeric.dbl, 1.5);
```

Or we can even implement `Numeric<Person>` for example.

```csharp
public class Person {
  public readonly int age;

  public Person(int age) { this.age = age; }

  public static readonly Numeric<Person> numeric = new Numeric();
  class Numeric : Numeric<Person> {
    public Person add(Person a1, Person a2) => new Person(a1.age + a2.age);
    public Person subtract(Person a1, Person a2) => new Person(a1.age - a2.age);
    public Person fromInt(Person i) => new Person(i);
 
    // other methods may follow in the newer versions of Numeric
  }
}

registerNumeric("example person", Ref.a(new Person(18)), Person.numeric, new Person(1));
```
