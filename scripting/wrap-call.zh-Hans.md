# 用 `WrapCall` 包装内部调用

[English](wrap-call.md)

有时只想改方法里的某一次调用。这时可以写 `[WrapCall("Method", target = "Callee")]`，第一个参数是要修改的方法，`target` 是它调用的函数。外层方法有重载时才需要写完整签名。调用同一个类的方法时，像 `"GetBase"` 这样写名字就够了。调用属于别的类或命名空间时，再写成 `"Class::Callee"` 或 `"Namespace::Callee"`。

如果匹配到多处，可以用 `index = 0` 选第一处，`index = 1` 选第二处，以此类推。省略 `index` 时，只要各处的接收对象和调用布局兼容，Dollhouse 就会把它们都包装起来。原来的编译方法中至少要有一处匹配。

处理函数沿用被调用函数的参数和返回类型。函数里的 `this` 仍指向执行外层方法的对象。如果选中的是方法调用，还可以用 `CalledObject` 获取原本要接收调用的对象。全局函数调用没有 `CalledObject`。

用 `Original(...)` 把你选好的参数传给这个位置上的下一层，它会自动沿用原来的接收对象。你可以多调用几次，也可以跳过并自己给出结果。同一位置如果还有[内部 `after` 注入](inject.zh-Hans.md)，跳过原调用时它也会执行。目前还不能包装返回字符串或结构体的方法调用。有些引擎函数带有由游戏自动填入的世界参数。处理函数要声明它，但不管传给 `Original(...)` 什么，调用时用的都是游戏填入的世界。

想一次改掉脚本对某个 C++ 函数的所有调用，请用 [`NativeWrap`](native-wrap.zh-Hans.md)。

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
class BonusBase
{
    [WrapCall("Score", target = "GetBase")]
    int AddBonus(int Tokens)
    {
        return Original(Tokens) + 5;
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
        int Base = GetBase(Tokens) + 5;
        return Base + 1;
    }
}
```

这个例子里，`GetBase(2)` 得出 `20`，包装函数把它加到 `25`。`Score` 接着用这个值，再加 `1`，最后返回 `26`。

[脚本补丁入门](README.zh-Hans.md)
