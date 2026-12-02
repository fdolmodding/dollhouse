# Change a call argument with `ModifyArg`

[简体中文](modify-arg.zh-Hans.md)

When you want to change just one argument before a call, use `[ModifyArg("Method", target = "Callee", arg = 0)]`. Start with the outer method and work your way in.

- Start with the enclosing method’s name, or its full signature if it’s overloaded.
- Use `target` to name the call inside it. A short name like `"GetBase"` works for the same class. For calls on a different class or namespace, use the qualified name.
- Count the callee’s declared parameters from zero. `arg = 0` changes the first one.
- If the original compiled method calls it more than once, `index = 0` picks the first match, `index = 1` the second, and so on. Leave `index` out to change every match with compatible call layouts. The target must match at least one call.

When the game reaches the call, Dollhouse evaluates the argument and passes it to your handler. Take one value and return the same type, as in `int Transform(int Value)`. The callee gets what you return, while the variable in the outer method keeps its original value.

Use [`WrapCall`](wrap-call.md) if you need to change several arguments together or work with `&out` or `&inout`. `ModifyArg` currently can’t patch a method call that returns text or a struct.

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
class DoubleTokens
{
    [ModifyArg("Score", target = "GetBase", arg = 0)]
    int ScaleTokens(int Value)
    {
        return Value * 2;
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
        int Base = GetBase(Tokens * 2);
        return Base + 1;
    }
}
```

In this example, `Score(2)` still has `Tokens = 2`, but it passes `4` to `GetBase`. That produces `40`, and `Score` adds `1` before returning.

[Script patching introduction](README.md)
