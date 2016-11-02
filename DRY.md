From [Wikipedia](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself):

> In software engineering, don't repeat yourself (DRY) is a principle of software development, aimed at reducing repetition of information of all kinds, especially useful in multi-tier architectures.

> The DRY principle is stated as "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system".

Take a look at this simple class:

```csharp
  public static class ControllerIsConnected {
    static readonly IRxRef<bool> _isConnected = RxRef.a(InputManager.Devices.Count != 0);
    public static IRxVal<bool> isConnected => _isConnected;

    static ControllerIsConnected() {
      InputManager.OnDeviceAttached += _ => _isConnected.value = InputManager.Devices.Count != 0;
      InputManager.OnDeviceDetached += _ => _isConnected.value = InputManager.Devices.Count != 0;
      InputManager.OnActiveDeviceChanged += _ => _isConnected.value = InputManager.Devices.Count != 0;
    }
  }
```

Is it DRY? No. Lets improve it.

```csharp
  public static class ControllerIsConnected {
    // One responsibility is to know whether we have devices connected.
    static bool hasDevices => InputManager.Devices.Count != 0;
    // Second responsibility is to update the reactive reference with latest state.
    static void updateIsConnected() => _isConnected.value = hasDevices;

    static readonly IRxRef<bool> _isConnected = RxRef.a(hasDevices);
    public static IRxVal<bool> isConnected => _isConnected;

    static ControllerIsConnected() {
      // Each event uses a different delegate, so this code is DRY.
      InputManager.OnDeviceAttached += _ => updateIsConnected();
      InputManager.OnDeviceDetached += _ => updateIsConnected();
      InputManager.OnActiveDeviceChanged += _ => updateIsConnected();
    }
  }
```

After the changes we have no code repetition. The code is simpler to understand and change as you don't have to wonder where else some responsibility is defined.

The biggest DRY benefit is **that once you've found a place that handles things you can be sure that it is the only place you need to worry about**.

If it wasn't the case, you or other developer would probably forget about other places where the same thing is handled and not change them. This would lead to bugs, because the behavior would differ depending which implementation is called.

So stay DRY, kids!