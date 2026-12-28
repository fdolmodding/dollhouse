# 脚本补丁入门

[English](README.md)

把 AngelScript 文件放进模组的 `Script/` 目录，并保存为 UTF-8 编码的 `.as` 文件。你可以写自己的脚本，也可以修改游戏现有的方法，两者还能放在同一个模组里。第一次尝试前，可以先按[模组入门](../modding/README.zh-Hans.md)准备好其他文件。

想在脚本里读取设置、检测按键，或写条日志？这些功能都能在 [Dollhouse 脚本 API](api/README.zh-Hans.md) 中找到。

如果需要查找游戏类或确认方法签名，可以先看[如何读取游戏的 AngelScript](../assets/scripts.zh-Hans.md)。

## 写第一个补丁

要修改一个游戏类，先声明一个类，名字自己取，再在它上方写 `[Patch("GameClass")]`，用你想修改的游戏类名替换 `GameClass`。这里可以省略基类声明和 Unreal 类注解。

补丁类中带标签的函数叫作**处理函数**。里面的 `this` 就是游戏对象，私有和受保护的脚本成员也可以读取或修改，不过方法自身的访问规则仍然适用。你也可以加不带标签的辅助方法，取名时避开游戏类和基类已有的成员。

如果要修改游戏命名空间中的全局函数，就声明一个同名的命名空间，并在上方写不带参数的 `[Patch]`。

处理函数标签的第一个参数就是你想修改的方法或函数。通常只写名称就够了，遇到重载时才需要写出完整签名，例如 `"void Play(const int)"`。类型名、限定符和引用方向要沿用游戏中的写法，签名里省略参数名，处理函数里的参数名则可以自己取。标签名和命名参数区分大小写。

如果补丁只该在游戏客户端运行，就加 `[Side("client")]`。如果只想在**模拟玩家**服务器上运行，就用 `[Side("server")]`。把它写在 `[Patch]` 旁边会限制整个类或命名空间，写在处理函数的标签旁边则只限制该函数。不写时两端都会尝试应用补丁。Dollhouse 会先跳过属于另一端的补丁，再查找目标。

下面的例子让客户端每次调用 `StartRound()` 时都累计两轮。

### 原始类

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;

    void StartRound()
    {
        Rounds += 1;
    }
}
```

### 仅客户端补丁

```angelscript
[Patch("A_Arcade")]
[Side("client")]
class DoubleRounds
{
    [Wrap("StartRound")]
    void CountTwice()
    {
        Original();
        Original();
    }
}
```

### 客户端中的等效行为

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;

    void StartRound()
    {
        Rounds += 1;
        Rounds += 1;
    }
}
```

在模拟玩家服务器上，`StartRound()` 仍然只加一轮。要在自己的模组里试试这种写法，把补丁放进 `Script/`，然后启动游戏。上面的等效代码方便你对照补丁做了什么。

## 选择处理函数标签

| 标签 | 用途 |
| --- | --- |
| [`Wrap`](wrap.zh-Hans.md) | 控制何时运行下一层、传入哪些参数以及返回什么结果。 |
| [`Inject`](inject.zh-Hans.md) | 在方法、调用或字段访问的前后执行代码。 |
| [`Replace`](replace.zh-Hans.md) | 为方法提供新的方法体。 |
| [`WrapCall`](wrap-call.zh-Hans.md) | 控制方法内部的一处调用。 |
| [`NativeWrap`](native-wrap.zh-Hans.md) | 控制脚本对某个 C++ 函数的所有调用。 |
| [`ModifyArg`](modify-arg.zh-Hans.md) | 转换方法内部某次调用的一个参数。 |
| [`ModifyConstant`](modify-constant.zh-Hans.md) | 转换方法内部的数值常量。 |
| [`ModifyField`](modify-field.zh-Hans.md) | 转换方法读取或写入的字段值。 |
| [`Local`](local.zh-Hans.md) | 在离线测试中读取或修改局部变量。 |

## 多个补丁如何组合

如果两个模组修改同一个方法，调用会先进入启动器里排在前面的模组。它的 `Original(...)` 会把调用交给下一个模组，最内层才会执行游戏方法或替换体。直接按方法名调用会从第一个模组重新开始。同一个模组里的处理函数先按脚本路径排序，再按它们在文件中出现的顺序执行。

每一层都有自己的值参数副本，引用参数则由各层共享。脚本抛出异常时，调用链会退出，`after` 处理函数也会被跳过。

方法内部的补丁都在同一份原始方法中查找调用、字段访问或常量，所以一个模组不会改变另一个模组的 `index`。多个补丁选中同一处时，`before` 按启动器顺序执行，调用和值转换由排在前面的模组包在外层，`after` 则倒序执行。替换整个方法会跳过这些内部补丁，日志里会记下冲突。

## 目标和运行限制

- 目标须是有方法体的脚本方法。C++ 函数请用 [`NativeWrap`](native-wrap.zh-Hans.md)。构造函数和类默认值不能作为目标。子类会继承对继承方法的补丁，子类自行重写的方法会保留。
- 在包装处理函数中使用 `Original(...)`。补丁中不能用 `Super::` 调用已修补的方法。补丁类不能实例化，不能用于类型转换、委托或 `StaticClass()`。新增的 `UFUNCTION` 回调应放在普通脚本类中。
- 游戏绑定拒绝修补含 `try` 和 `catch` 的方法内部。替换脚本缓存的 PAK 可能改变匹配位置。
- 如果模组需要保存自己的状态，可以用子系统之类的普通脚本类型。目前游戏会拒绝补丁类里新增的字段。
- 全局初始化代码或类默认值可能在补丁生效之前运行。脚本加载失败时，客户端看 `runtime.log`，模拟玩家服务器看 `server-runtime.log`。
