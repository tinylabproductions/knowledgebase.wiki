Ideally `MonoBehaviour`s are standalone. That means they can work without needing any external dependencies.

However, most of the time, that is not the case. For example a `Creature` might need a reference to the `CreatureSpawner` that has spawned it, to coordinate with other creatures from that spawner. Or a tank that gets its projectile from somewhere else.

Usually that looks like this.

```c#
public class MainTank : MonoBehaviour {
  [SerializeField] Rigidbody2D tank;

  TagPrefabGameObject projectilePrefab;

  public void init(TagPrefabGameObject projectilePrefab) {
    this.projectilePrefab = projectilePrefab;
    // We can safely use this object now, as it has all of it's dependencies.
  }
  ...
}
```

The problem is that if we get a reference to `MainTank` we have no idea at compile time whether it has been initialized or not.

```c#
public class MainTankController {
  public void doStuff(MainTank tank) {
    // Is tank initialized or not?
  }
}
```

To solve this, we can structure our code a bit differently. We want a static guarantee that the object is initialized. What must be run before an object is created? Its constructor. Therefore, we need to add initialization code to the objects constructor. But you can't initialize `MonoBehaviour`s yourself!

Therefore we use something we call the **Init** pattern. In our `MonoBehaviour`, we create an inner class.

```c#
public class MainTank : MonoBehaviour {
  [SerializeField] Rigidbody2D tank;
	
  public class Init {
    // Because Init is an inner class, it can access private fields on MainTank.
    readonly MainTank backing;
    readonly GameObject projectile;
		
    public Init(MainTank backing, GameObject projectile) {
      this.backing = backing;
      this.projectile = projectile;
    }
  ....
  }
}
```

Now when we want to use `MainTank` we use `MainTank.Init` instead.

```c#
public class MainTankController {
  public void doStuff(MainTank.Init tank) {
    // Tank is initialized, as there is no way to create an instance without running the constructor!
  }
}
```

Now, when we use _projectile_ in our code, we can be sure that it won't throw `NullReferenceException` because the only way to create __Init__ object is through constructor and constructor demands `GameObject projectile`.

One more thing we need to do is create an event for every __Unity event__ that we want to use. For example, if we were using two Unity methods, `Update()` and `FixedUpdate()`, in our MainTank like so:

```c#
public class MainTank : MonoBehaviour {
  ...
  
  void Update() => updateMoveDirection(); 
  
  void FixedUpdate() => move();
  
  ...
}
```

we instead write: 


```c#
public class MainTank : MonoBehaviour {
  [SerializeField] Rigidbody2D tank;
  
  event Action onUpdate, onFixedUpdate;
  public void Update() => onUpdate?.Invoke();
  public void FixedUpdate() => onFixedUpdate?.Invoke();
  
  public class Init {
    readonly MainTank backing;
    readonly GameObject projectile;
		
    public Init(Maintank backing, GameObject projectile) {
      this.backing = backing;
      this.projectile = projectile;
      
      backing.onUpdate += () => updateMoveDirection;
      backing.onFixedUpdate += () => move;
    }
  ....
  }
}
```

Note that:
* `event Action onUpdate, onFixedUpdate` creates one event for every Unity event that we use
* `backing.onUpdate += () => updateMoveDirection;` subscribes to the event
* `public void Update() => onUpdate?.Invoke();` states, that, if not null, call onUpdate event every time Update event occurs

Also, __MainTank__ class now only contains its fields and events, but all the logic and code goes into __Init__ class.