# Wrap a native function with `NativeWrap`

[简体中文](native-wrap.zh-Hans.md)

Many functions that game scripts call are written in C++, so they have no script body for [`Wrap`](wrap.md) to patch. `[NativeWrap("Function")]` puts your handler in front of one wherever a script calls it, including scripts from other mods. You’ll need mod loader `1.6.0` or newer.

For a method, put the native class in `[Patch("NativeClass")]`. For a global function, use `[Patch]` on a namespace with the same name. Give the handler the function’s parameters and return type, and use the full signature in the tag if it’s overloaded.

Call `Original(...)` to run the C++ function with the arguments you choose. You can change its result, call it again, or skip it. In a method handler, `CalledObject` is the object the script called the method on. There’s no `this`.

A patch class for a native class can only contain `NativeWrap` handlers and untagged helpers. Fields aren’t allowed, so keep any state in an ordinary subsystem.

### Original class

In this example, `UTicketPrinter` is a C++ class and `Print` is one of its methods.

```angelscript
class A_Arcade : AActor
{
    UTicketPrinter Printer;

    int FinishRound(int Score)
    {
        return Printer.Print(Score * 2);
    }

    int GiveConsolation()
    {
        return Printer.Print(1);
    }
}
```

### Patch file

```angelscript
[Patch("UTicketPrinter")]
class BonusTickets
{
    [NativeWrap("Print")]
    int PrintBonus(int Tickets)
    {
        return Original(Tickets + 5);
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    UTicketPrinter Printer;

    int FinishRound(int Score)
    {
        return Printer.Print(Score * 2 + 5);
    }

    int GiveConsolation()
    {
        return Printer.Print(1 + 5);
    }
}
```

Both calls now print five extra tickets, and so would a call from any other script. To change only the call in `FinishRound`, use [`WrapCall`](wrap-call.md) instead.

## Patch a global function

A namespace handler works the same way, without `CalledObject`. This one replaces the result of the game’s `PH_PluginBP::GetTimestamp()` with the value of another function.

```angelscript
[Patch]
namespace PH_PluginBP
{
    [NativeWrap("GetTimestamp")]
    int64 GetRealTime()
    {
        return Common::GetTimestamp();
    }
}
```

## What the handler sees

- The C++ function itself stays the same. Calls from the game’s C++ code, from Blueprints, and from incoming network messages don’t reach your handler.
- If several mods wrap the same function, the earlier mod is on the outside. A `WrapCall` or another patch at the calling spot runs outside all of them.
- Calling the function by name inside the same patch runs the C++ function directly and skips the handlers.
- Functions that return a reference can’t be wrapped. In the game, neither can methods that return text or a struct. Global functions that return text or a struct work.
- If no script calls the function, Dollhouse writes a message to the log.

[Script patching introduction](README.md)
