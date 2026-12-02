# 用 `ModifyArg` 修改调用参数

[English](modify-arg.md)

只想在调用前改一个参数时，可以写 `[ModifyArg("Method", target = "Callee", arg = 0)]`。先找外层方法，再选里面的调用和参数。

- 先填外层方法名，遇到重载时再写完整签名。
- 用 `target` 指定里头那次调用。同一个类的方法可以直接写 `"GetBase"`，属于其他类或命名空间时再写限定名称。
- 被调用函数的参数从 `0` 开始数，因此 `arg = 0` 会修改第一个参数。
- 如果原始编译方法里有多处匹配，`index = 0` 选第一处，`index = 1` 选第二处，以此类推。省略时会修改所有匹配位置，前提是调用布局兼容。至少要匹配到一处调用。

执行到调用时，Dollhouse 会先算出原参数值，再交给处理函数。处理函数接收一个值，并返回同样的类型，例如 `int Transform(int Value)`。被调用函数收到你返回的值，外层方法里的变量仍保留原值。

如果要一起改多个参数，或者要处理 `&out` 或 `&inout`，可以用 [`WrapCall`](wrap-call.zh-Hans.md)。目前 `ModifyArg` 不能用于返回字符串或结构体的方法调用。

### 原始类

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

### 补丁文件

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

### 应用后的等效行为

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

这个例子中，`Score(2)` 里的 `Tokens` 仍是 `2`，传给 `GetBase` 的却是 `4`。`GetBase` 返回 `40`，`Score` 再加 `1` 后返回。

[脚本补丁入门](README.zh-Hans.md)
