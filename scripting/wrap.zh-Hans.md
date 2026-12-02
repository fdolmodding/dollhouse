# 用 `Wrap` 包装方法

[English](wrap.md)

想调整传给方法的参数、拿到的结果，或决定何时执行方法，就可以用 `Wrap`。在 `[Wrap("Method")]` 里填游戏方法名，有重载时再写完整签名。处理函数沿用原方法的返回类型和参数顺序，也要保留限定符和引用方向。

处理函数里的 `Original(...)` 会把你传入的参数交给下一层，那里可能还有另一个模组。你可以跳过它、调用一次，或再调用几次，让相应操作和副作用重新发生。用普通 `return` 把结果交回调用方。如果方法返回 `void`，直接写 `Original(...);` 就可以。按名称调用被修补的方法会从头进入调用链，有可能再次回到你自己的处理函数。

### 原始类

```angelscript
class A_Arcade : AActor
{
    int Score(int Tokens)
    {
        return Tokens * 10;
    }
}
```

### 补丁文件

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

### 应用后的等效行为

```angelscript
class A_Arcade : AActor
{
    int Score(int Tokens)
    {
        return (Tokens + 1) * 10 + 5;
    }
}
```

执行 `Score(2)` 时，处理函数先把 `3` 传给原方法，再给分数加 `5`，所以结果是 `35`。如果两个模组都包装了 `Score`，而且各调用一次 `Original`，排在前面的模组会最先进入、最后返回。有生效的 [`Replace`](replace.zh-Hans.md) 时，调用链的最内层会运行那个替换体。

[脚本补丁入门](README.zh-Hans.md)
