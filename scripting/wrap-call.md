# Wrap an inner call with `WrapCall`

[简体中文](wrap-call.zh-Hans.md)

Sometimes you only want to change one call inside a method. With `[WrapCall("Method", target = "Callee")]`, the first argument names the method you’re patching, and `target` names the function it calls. Use the full signature for an overloaded outer method. A call on the same class can use a short name like `"GetBase"`. If the call belongs to another class or namespace, qualify it with `"Class::Callee"` or `"Namespace::Callee"`.

When there’s more than one match, add `index = 0` for the first call, `index = 1` for the second, and so on. With no `index`, Dollhouse wraps all matching calls, provided they have compatible receiver and call layouts. The target has to match at least one call in the original compiled method.

Give the handler the called function’s parameters and return type. Inside the handler, `this` still means the object running the outer method. For a method call, you can also use `CalledObject` to get the object the selected call would run on. A global function call has no `CalledObject`.

Call `Original(...)` with the arguments you want to pass along to the next layer at that spot. It uses the original receiver automatically. You can call it again or skip it and supply a result yourself. An [inner `after` injection](inject.md) at the same spot runs even if you skip the original call. You can’t currently wrap a method call that returns text or a struct. Some engine functions take a world that the game fills in. Include it in your handler’s parameters, but expect the call to use the game’s world whatever you pass to `Original(...)`.

To change every script call to a C++ function at once, use [`NativeWrap`](native-wrap.md).

### Original class

```angelscript
class A_Arcade : AActor
{
    int GetBase(int Tokens)
    {
        return Tokens * 10;
    }

    int Score(int Tokens)
    {
        int Base = GetBase(Tokens);
        return Base + 1;
    }
}
```

### Patch file

```angelscript
[Patch("A_Arcade")]
class BonusBase
{
    [WrapCall("Score", target = "GetBase")]
    int AddBonus(int Tokens)
    {
        return Original(Tokens) + 5;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int GetBase(int Tokens)
    {
        return Tokens * 10;
    }

    int Score(int Tokens)
    {
        int Base = GetBase(Tokens) + 5;
        return Base + 1;
    }
}
```

Here, `GetBase(2)` gives `20` and the wrapper bumps it up to `25`. `Score` carries on with that value, adds `1`, and returns `26`.

[Script patching introduction](README.md)
