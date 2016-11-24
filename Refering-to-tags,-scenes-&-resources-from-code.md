A usual mistake we see is hardcoded tag, scene or resource names scattered all over the code.

For example:

```csharp
   void OnTriggerEnter2D(Collider2D other) {
        switch (other.tag) {
            case "pacdot":
                // Code omitted
            break;
            case "Enemy":
                // Code omitted
            break;
            case "bonus":
                // Code omitted
        }
    }
```

> By the way, `gameObject.tag` summons a `string` into managed land, creating a short-lived heap object which immediately becomes garbage for the [[Garbage Collection]]. Use `gameObject.CompareTag()` instead.

What happens when someone renames the tag in Unity? Silent code breakage, that's what. In a small project this can be noticed quickly, but in a large one, with tens of people working on it, this becomes hell.

Our solution to this is an excellent [TypeSafe](https://www.assetstore.unity3d.com/en/#!/content/35903) plugin for Unity, which should be built-in, but as many things in Unity - is not.

If you can't afford the plugin, the least you can do is keep all the strings in one place:

```csharp
public static class UnityConsts {
  const string
    TAG_DOT = "pacdot",
    TAG_ENEMY = "Enemy",
    TAG_BONUS = "bonus";

  // The same for scene, resource, layer names...
}
```

And then just refer to them.

```csharp
   void OnTriggerEnter2D(Collider2D other) {
     if (other.CompareTag(UnityConsts.TAG_DOT)) {
       // Code omitted
     }
     else if (other.CompareTag(UnityConsts.TAG_ENEMY)) {
       // Code omitted
     }
     else if (other.CompareTag(UnityConsts.TAG_BONUS)) {
       // Code omitted
     }
    }
```