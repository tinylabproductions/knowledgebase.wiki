When accessing Material/Animator/Shader properties by name:

```csharp
material.SetColor("_Color", Color.white);
animator.SetTrigger("attack");
```

Internally `"_Color"` and `"attack"` are hashed into integers. If you are running this code multiple times, you might want to cache them:

```csharp
readonly int PROP_color = Shader.PropertyToID("_Color");
readonly int PROP_attack = Animator.StringToHash("attack");

material.SetColor(PROP_color, Color.white);
animator.SetTrigger(PROP_attack);
```