`Subject<A>` is `IObservable<A>` and `IObserver<A>` at the same time.

Usually it is used when you want to emit events locally and publish a read only API for users of you class.

```csharp
  public class Player : MonoBehaviour, IMB_OnCollisionEnter, IMB_OnDestroy {
    // We can push events using this.
    readonly Subject<Collision> _onCollision = new Subject<Collision>();
    // These events then can be subscribed to from outside using this.
    public IObservable<Collision> onCollision => _onCollision;

    public void OnCollisionEnter(Collision collision) {
      // Do the actual push
      _onCollision.push(collision);
    }

    public void OnDestroy() {
      // Signal that no more events will be coming out.
      _onCollision.finish();
    }
  }
```

### `ReplaySubject<A>`

Replay subject stores all the event information in a buffer and replays all events to every subscriber.

One usage is to provide sane APIs for libraries, where you must immediately provide an event handler upon library initialization.

```csharp
  public class LocalNotifications {
    readonly Manager instance;

    // Events will be stored in this replay subject.
    readonly ReplaySubject<ReceivedNotification> _receivedNotifications = 
      new ReplaySubject<ReceivedNotification>();
    // Consumers can subscribe to this observable whenever they want, not 
    // only before creation of LocalNotifications, thus decoupling the code.
    public IObservable<ReceivedNotification> receivedNotifications => 
      _receivedNotifications;

    public LocalNotifications() {
      instance = Manager.Instance;
      // Needs to go before initialize, because events will be fired upon init.
      instance.OnNotificationClicked += _receivedNotifications.push;
      instance.Initialize(willHandleReceivedNotifications: true);
    }
  }
```