# Replace a method with `Replace`

[简体中文](replace.zh-Hans.md)

> **Use `Replace` sparingly.** It takes over the entire method. The original body and any patches inside it stop running, so your mod takes responsibility for every check and side effect that still needs to happen. A game update can add behavior your replacement will never pick up. If you only need to adjust a result or a call, start with a narrower patch. [See an example of keeping the original method.](../modding/good-mod-practices.md#keep-patches-as-narrow-as-you-can)

When the whole method really does need to change, put `[Replace("Method")]` on the handler that will take over. Use the full signature for an overloaded method and keep the original return type and parameter list, even if you don’t use every parameter. Return your result as you would in any method. The replacement is where the call chain ends, so `Original(...)` is unavailable here.

### Original class

```angelscript
class A_Arcade : AActor
{
    int TicketPrice(int Quantity)
    {
        return Quantity * 4;
    }
}
```

### Patch file

```angelscript
[Patch("A_Arcade")]
class FlatRate
{
    [Replace("TicketPrice")]
    int FlatTicketPrice(int Quantity)
    {
        return 12;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int TicketPrice(int Quantity)
    {
        return 12;
    }
}
```

In the example, the price is always `12`, even for two tickets. Other mods can still wrap the replacement or run code before and after it, whatever its position in the launcher. If two mods replace the same method, the earlier one wins. Dollhouse logs that conflict and leaves the other mod enabled. It also logs a conflict for any patch aimed at an instruction inside the old method, since that code no longer runs.

[Script patching introduction](README.md)
