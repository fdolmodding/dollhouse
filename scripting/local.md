# Capture a local with `Local`

[简体中文](local.zh-Hans.md)

`[Local(slot)]` lets an [inner `Inject`](inject.md) handler read or change a local variable in the outer method. You can try it in offline tests. The game’s precompiled scripts don’t include the local variable information Dollhouse needs, so leave this tag out of mods you plan to run in the game.

At the top of your handler, declare a variable for each local you want to capture. Give it any name you like, use the local’s type at this spot, and put its nonnegative slot number in `[Local(...)]`. Assigning to your variable changes the original local.

Think of the slot as a location the compiler can reuse. If your patch matches more than one spot, the slot has to hold the right type at every match. If it doesn’t, the error lists the available locals when that information is present. You can add `index` to narrow the patch to one spot.

### Original class

```angelscript
class A_Arcade : AActor
{
    int LastRecorded = 0;

    void Record(int Value)
    {
        LastRecorded = Value;
    }

    int Score(int Tokens)
    {
        int Base = Tokens * 10;
        Record(Base);
        return Base + 1;
    }
}
```

### Patch file

```angelscript
[Patch("A_Arcade")]
class AdjustBase
{
    [Inject("Score", at = "after", target = "Record")]
    void Adjust()
    {
        [Local(1)] int Base;
        Base += 5;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int LastRecorded = 0;

    void Record(int Value)
    {
        LastRecorded = Value;
    }

    int Score(int Tokens)
    {
        int Base = Tokens * 10;
        Record(Base);
        Base += 5;
        return Base + 1;
    }
}
```

Here, `Base` is in slot `1` at the call to `Record`. With `Score(2)`, `Record` gets `20` before the handler runs. The handler then adds `5` to `Base`, so the method returns `26`.

[Script patching introduction](README.md)
