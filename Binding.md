`Binding` design pattern is just a fancy way of naming `MonoBehaviour`s which only serve to "bind" code and assets (textures, models, prefabs, scene objects, etc...).

It follows several rules:

* No methods carrying logic are allowed. The script is purely for holding data.
* Because of that, all fields can be `public` for simplicity. We know that `Binding`s are just meant as data holders and the fields are never meant to be set.

Generally it looks something like this:

```csharp
public class PlayUIBinding : MonoBehaviour {
  [NotNull] public ParticleSystem decorationParticles;
  [NotNull] public Text username, password;
  [NotNull] public Button loginButton;
  [NotNull, NonEmpty] public List<Transform> lights;
}
```

Usually you attach this binding to a prefab, setting the field values in Unity Editor.

Then you can use it in some other script:

```csharp
public class PlayController {
  readonly PlayUIBinding binding;

  public PlayController(PlayUIBinding prefab) {
    binding = prefab.clone();
  }

  public void play() {
    // Set initial values on binding here.
    binding.gameObject.SetActive(true);
  }

  public void stopPlaying() {
    // Clean up binding.
    binding.gameObject.SetActive(false);
  }
}
```

We usually just nest bindings one into another, until you hit a main script, which starts the game:

```csharp
public class UIsBinding : MonoBehaviour {
  [NotNull] public PlayUIBinding playUI;
  [NotNull] public LevelSelectUIBinding levelSelect;
}

public class GameBinding : MonoBehaviour {
  [NotNull] public UIsBinding uis;
  [NotNull] public WorldsBinding worlds;
}

public class Main : MonoBehaviour, IMB_Start {
  [NotNull] public GameBinding gameData;

  public void Start() {
    // Game entry point
  }
}
```