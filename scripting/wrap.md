# Wrap a method with `Wrap`

[简体中文](wrap.zh-Hans.md)

Reach for `Wrap` when you want to change what goes into a method, what comes out, or when it runs. In `[Wrap("Method")]`, give the game method’s name, or its full signature if it’s overloaded. Write your handler with the same return type and parameters in the same order, including their qualifiers and reference directions.

Inside your handler, `Original(...)` hands the arguments you give it to the next layer, which might be another mod. You can skip it, call it once, or call it again if you want the work and its side effects to happen again. Use `return` to send your result to the caller. For a `void` method, `Original(...);` can stand on its own. If you call the patched method by name, you’ll start the whole chain again and may call your own handler recursively.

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
class BonusScore
{
    [Wrap("Score")]
    int ScoreWithBonus(int Tokens)
    {
        return Original(Tokens + 1) + 5;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int Score(int Tokens)
    {
        return (Tokens + 1) * 10 + 5;
    }
}
```

When you call `Score(2)`, the handler passes `3` to the original, then adds `5` to the score for a total of `35`. If two mods wrap `Score` and each calls `Original` once, the earlier mod gets the first say on the way in and the last say on the way out. If there’s a winning [`Replace`](replace.md), that replacement runs at the center of the chain.

[Script patching introduction](README.md)
