# Change a numeric constant with `ModifyConstant`

[简体中文](modify-constant.zh-Hans.md)

Suppose a method multiplies a score by `10` and you’d like to bump that multiplier up. Put `[ModifyConstant("Method", value = 10)]` on a handler, using the method’s full signature if there’s an overload. The required `value` can be a number like `10`, `-2`, or `0.5`. If the same value and type match in several spots, use `index = 0` for the first and count up from there. Without `index`, every match is patched.

The handler takes the original constant and returns the value the expression should use. Give it the same type on both sides, using `int`, `int64`, `float`, or `double`. Dollhouse uses that type to tell, for example, an integer `10` from a floating-point `10`.

The number has to appear at least once in the compiled instructions. If the compiler simplified an expression before the game was built, a number you see in the source may be gone or folded into another value.

### Original class

```angelscript
class A_Arcade : AActor
{
    int Score(int Tokens)
    {
        return Tokens * 10;
    }
}
```

### Patch file

```angelscript
[Patch("A_Arcade")]
class HigherMultiplier
{
    [ModifyConstant("Score", value = 10)]
    int ChangeMultiplier(int Value)
    {
        return Value + 5;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int Score(int Tokens)
    {
        return Tokens * 15;
    }
}
```

Here the handler adds `5` to the multiplier whenever the expression runs, so `Score(2)` uses `15` and returns `30`.

[Script patching introduction](README.md)
