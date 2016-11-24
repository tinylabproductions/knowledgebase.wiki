### Work In Progress

There are multiple ways to communicate between scripts and objects in Unity 3D. Most of them suck.

## Terrible ways to do that

```csharp
GameObject.Find("Red").GetComponent<GhostController>().scaretimer = time + Time.time;
```

1. What happens if someone renames the game object?
2. What happens if someone changes game object hierarchy?
3. What happens if someone creates another object with name "Red" which does not have `GhostController`?
4. What happens if there are several objects named "Red"?

## How we do it

We use [[Binding]]s. 

In the terrible case where we can't know statically about the thing we need, we use [`GameObject.FindWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) and then use `GetComponent` or use static fields. 

This usually happens when you load a scene. Because scenes do not have a root game object and you can't store references to them (thanks Unity!), this is the only way.

However this shouldn't be your go-to solution. If possible - refer to objects statically. You'll thank me in the future.