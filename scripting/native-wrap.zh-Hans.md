# 用 `NativeWrap` 包装原生函数

[English](native-wrap.md)

游戏脚本调用的许多函数是用 C++ 写的，没有脚本方法体，[`Wrap`](wrap.zh-Hans.md) 无法修补。`[NativeWrap("Function")]` 会在脚本调用这个函数的每一处先执行你的处理函数，其他模组的脚本也包括在内。需要加载器 `1.6.0` 或更新版本。

如果目标是方法，就在 `[Patch("NativeClass")]` 中填写原生类名。如果是全局函数，就在同名的命名空间上写 `[Patch]`。处理函数沿用目标函数的参数和返回类型。遇到重载时，在标签里写出完整签名。

用 `Original(...)` 以你选好的参数运行 C++ 函数。你可以修改结果、多调用几次，也可以跳过。在方法的处理函数里，`CalledObject` 是脚本调用该方法时的对象，这里没有 `this`。

针对原生类的补丁类只能包含 `NativeWrap` 处理函数和不带标签的辅助函数。它不能声明字段，状态请保存在普通子系统里。

### 原始类

这个例子里，`UTicketPrinter` 是 C++ 类，`Print` 是它的方法。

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

### 补丁文件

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

### 应用后的等效行为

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

现在两处调用都会多打印五张票，其他脚本调用时也一样。如果只想改 `FinishRound` 里的那一处，请用 [`WrapCall`](wrap-call.zh-Hans.md)。

## 修补全局函数

命名空间里的处理函数用法相同，只是没有 `CalledObject`。下面的例子用另一个函数的值替换游戏 `PH_PluginBP::GetTimestamp()` 的结果。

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

## 处理函数能拦到哪些调用

- C++ 函数本身不会改变。来自游戏 C++ 代码、蓝图和网络消息的调用不会经过你的处理函数。
- 多个模组包装同一个函数时，排在前面的模组在外层。调用处的 `WrapCall` 等补丁在所有这些包装的外层。
- 在同一个补丁里直接按名称调用该函数，会直接运行 C++ 函数，跳过处理函数。
- 返回引用的函数不能包装。在游戏里，返回字符串或结构体的方法也不能包装，返回字符串或结构体的全局函数则可以。
- 如果没有任何脚本调用该函数，Dollhouse 会写入一条日志。

[脚本补丁入门](README.zh-Hans.md)
