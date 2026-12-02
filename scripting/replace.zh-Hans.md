# 用 `Replace` 替换方法

[English](replace.md)

> **慎用 `Replace`。** 它会接管整个方法。原方法体和其中的补丁都不会再执行，原来需要保留的检查和副作用就得由你的模组负责。游戏更新后新增的逻辑也不会自动进入替换体。如果只想调整结果或某次调用，可以先试试改动范围更小的补丁。[看看如何保留原方法。](../modding/good-mod-practices.zh-Hans.md#只改需要改的地方)

只有确定需要换掉整个方法时，才给接手的处理函数加上 `[Replace("Method")]`。遇到重载时填完整签名，并保留原来的返回类型和参数列表，即使有些参数用不上。像写普通方法一样返回结果即可。调用链到替换体就结束了，所以这里没有 `Original(...)`。

### 原始类

```angelscript
class A_Arcade : AActor
{
    int TicketPrice(int Quantity)
    {
        return Quantity * 4;
    }
}
```

### 补丁文件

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

### 应用后的等效行为

```angelscript
class A_Arcade : AActor
{
    int TicketPrice(int Quantity)
    {
        return 12;
    }
}
```

这个例子改成了固定价格，两张票也只收 `12`。不论替换模组在启动器里排在哪里，其他模组仍可包装这个替换体，或在它前后执行代码。如果两个模组都想替换同一个方法，排在前面的会生效，另一个模组仍保持启用，冲突会写进日志。原方法体已不会运行，所以指向其内部指令的补丁也会被跳过并记为冲突。

[脚本补丁入门](README.zh-Hans.md)
