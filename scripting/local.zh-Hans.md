# 用 `Local` 捕获局部变量

[English](local.md)

`[Local(slot)]` 让[方法内部的 `Inject`](inject.zh-Hans.md) 处理函数可以读取或修改外层方法的局部变量。你可以在离线测试里试用。游戏的预编译脚本缺少 Dollhouse 所需的局部变量信息，所以要在游戏里运行的模组暂时不能用这个标签。

把想捕获的变量声明写在处理函数开头。名字可以自己取，类型要与这个位置上的局部变量一致，并在 `[Local(...)]` 里填上非负的槽位编号。给这个变量赋值时，改到的就是原方法里的局部变量。

编译器可能在不同位置复用同一个槽位。如果补丁匹配了多处，就得确保这个槽位在每处都存放正确类型的变量。若槽位或类型对不上，只要有相关信息，报错就会列出可用的局部变量。也可以加 `index`，只选择其中一处。

### 原始类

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

### 补丁文件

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

### 应用后的等效行为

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

这个例子里，调用 `Record` 时 `Base` 在槽位 `1`。执行 `Score(2)` 时，`Record` 先收到 `20`，处理函数随后给 `Base` 加 `5`，最后方法返回 `26`。

[脚本补丁入门](README.zh-Hans.md)
