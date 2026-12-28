# Introduction to script patching

[简体中文](README.zh-Hans.md)

Put your AngelScript files in your mod’s `Script/` folder and save them as UTF-8 `.as` files. You can write new script code, patch existing game methods, or do both in the same mod. Make sure you’ve set up the rest of your [mod package](../modding/README.md) before trying your first patch.

When you need to read a setting, check a key press, or log a message from your script, see the [Dollhouse script API](api/README.md).

If you need to find a game class or confirm a method signature, start with [reading the game’s AngelScript](../assets/scripts.md).

## Write your first patch

To start patching a class, declare a class with a name of your choice and put `[Patch("GameClass")]` above it, using the name of the game class you want to change. Leave out the base class and any Unreal class annotations.

A tagged function inside your patch class is called a *handler*. Inside a handler, `this` is the game object, so you can read and change its script members, including private and protected ones. A method’s own access rules can still limit what you can call. If you add an untagged helper, give it a name the game class and its bases don’t already use.

If you’re patching a global function in a game namespace, declare a namespace with the same name and add `[Patch]` on its own.

The first argument to a handler tag is the method or function you want to patch. The name is enough unless there are overloads. In that case, give the full signature, such as `"void Play(const int)"`, using the game’s spelling for types, qualifiers, and reference directions. Leave parameter names out of the signature and feel free to choose your own in the handler. Tag and argument names are case-sensitive.

Use `[Side("client")]` when a patch should run in the game client, or `[Side("server")]` when it should run on the **Simulated players** server. Put it beside `[Patch]` to apply it to the whole class or namespace, or beside a handler tag to apply it just to that handler. Without a side tag, Dollhouse tries the patch on both sides. It skips patches for the other side before looking up their targets.

In this example, the client counts two rounds every time `StartRound()` runs.

### Original class

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;

    void StartRound()
    {
        Rounds += 1;
    }
}
```

### Client-only patch

```angelscript
[Patch("A_Arcade")]
[Side("client")]
class DoubleRounds
{
    [Wrap("StartRound")]
    void CountTwice()
    {
        Original();
        Original();
    }
}
```

### Equivalent behavior in the client

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;

    void StartRound()
    {
        Rounds += 1;
        Rounds += 1;
    }
}
```

On the Simulated players server, `StartRound()` still adds one round. To try this pattern in your mod, put the patch in `Script/` and start the game. The equivalent class above is there to show what the patch does.

## Choose a handler

| Tag | Use |
| --- | --- |
| [`Wrap`](wrap.md) | Control when the next layer runs, what arguments it receives, and what result comes back. |
| [`Inject`](inject.md) | Run code before or after a method, call, or field access. |
| [`Replace`](replace.md) | Supply a new body for the method. |
| [`WrapCall`](wrap-call.md) | Control one call made inside the method. |
| [`NativeWrap`](native-wrap.md) | Control every script call to a C++ function. |
| [`ModifyArg`](modify-arg.md) | Transform a single argument at a call inside the method. |
| [`ModifyConstant`](modify-constant.md) | Transform a numeric constant inside the method. |
| [`ModifyField`](modify-field.md) | Transform a field value read or written by the method. |
| [`Local`](local.md) | Read or change a local variable in an offline test. |

## How patches compose

When two mods patch the same method, think of the earlier mod as the first one the call reaches. Its `Original(...)` hands off to the next mod, and the innermost layer reaches the game’s method or a replacement. Calling the method by name starts again at the first mod. Within one mod, Dollhouse orders handlers by script path and then by where they appear in each file.

Each layer gets its own copy of value arguments, while reference arguments are shared. If a script throws an exception, it leaves the call chain and skips the `after` handlers.

Patches inside a method all look for their calls, field accesses, or constants in the same original method, so one mod won’t shift another mod’s `index`. At a shared spot, `before` handlers run in launcher order, call and value changes start with the earliest mod on the outside, and `after` handlers run in reverse order. Replacing the whole method bypasses those patches and logs a conflict.

## Target and runtime limits

- Patch script methods with bodies. For a C++ function, use [`NativeWrap`](native-wrap.md). Constructors and class defaults are unavailable as targets. A subclass inherits a patch to an inherited method and keeps any override of its own.
- Use `Original(...)` inside wrappers. A patched method cannot be called through `Super::` from a patch. A patch class cannot be instantiated or used in casts, delegates, or `StaticClass()`. Put new `UFUNCTION` callbacks in ordinary script classes.
- The game binding refuses inner patches on methods with `try` and `catch`. A PAK that replaces the script cache can change matching positions.
- Keep new mod state in an ordinary script type, such as a subsystem. The game currently rejects fields declared in a patch class.
- Startup code that runs in a global initializer or a class default may run before the patches take effect. If a script fails to load, look in `runtime.log` for the client or `server-runtime.log` for the Simulated players server.
