# 用 `Inject` 插入代码

[English](inject.md)

想在方法前后做点事，或者只在方法里的某个位置插入代码，可以用 `Inject`。先填方法名或完整签名，再指定处理函数在哪儿运行。处理函数返回 `void`，参数可以从目标方法的第一个开始按需取用，也可以一个都不要。用到的参数应保留原有类型、限定符和引用方向。

| 参数 | 含义 |
| --- | --- |
| `at` | 必填，填写 `"before"` 或 `"after"`。 |
| `target` | 可选的调用名称，例如 `"GetBase"` 或 `"Scoring::GetBase"`。 |
| `field` | 可选的字段名称，例如 `"Count"` 或 `"A_Counter::Count"`。`target` 和 `field` 最多填写一个。 |
| `on` | 字段访问类型，默认为 `"read"`。用 `"write"` 匹配写入，包括直接复合赋值和自增。 |
| `index` | 按原始编译方法中的顺序选一处调用或字段访问，从 `0` 开始数。省略时使用全部匹配位置，但至少要有一处匹配。 |

## 整方法注入

如果想在整个方法的前后加代码，就省略 `target` 和 `field`。进入这一层时会先运行 `before`，里面的代码正常返回后才会运行 `after`。

如果想在 `before` 里提前结束调用，写 `Return(value);`。目标返回 `void` 时写 `Return();`。这样会结束当前处理函数，并跳过这一层里面的所有代码。小写的 `return;` 只会结束处理函数，调用仍会继续。如果需要读取结果，或者方法返回引用，就用 [`Wrap`](wrap.zh-Hans.md)。整方法的 `after` 无法读取或更换结果，而提前 `Return(value)` 只能返回能复制的值。

修改值参数只会改到当前处理函数的副本，但修改共享的 `&inout` 参数可以影响目标方法或调用方。如果想在调用后检查 `&out` 参数，用 `Wrap` 更合适。

### 原始类

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;
    int LastScore = 0;

    int Play(int Tokens)
    {
        Rounds += 1;
        return Tokens * 10;
    }
}
```

### 补丁文件

```angelscript
[Patch("A_Arcade")]
class TrackPlay
{
    [Inject("Play", at = "before")]
    void CheckTokens(int Tokens)
    {
        if (Tokens < 0)
            Return(0);
    }

    [Inject("Play", at = "after")]
    void RecordPlay(int Tokens)
    {
        LastScore = Tokens * 10;
    }
}
```

### 应用后的等效行为

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;
    int LastScore = 0;

    int Play(int Tokens)
    {
        if (Tokens < 0)
            return 0;

        Rounds += 1;
        int Result = Tokens * 10;
        LastScore = Tokens * 10;
        return Result;
    }
}
```

试试 `Play(-1)`，`before` 会直接返回 `0`，两个字段都不会变。执行 `Play(2)` 时，方法先累计一轮，随后 `after` 将上次得分记为 `20`，调用方也会收到 `20`。

## 方法内部注入

如果想在一次调用前后运行代码，就用 `target`。`after` 会赶在外层方法使用结果之前执行，即使 `WrapCall` 跳过了原调用也一样。想在字段读写时运行代码，则用 `field`。像 `Count += 1` 这样的表达式会先读取再写回，因此两种访问都能匹配。

处理函数的参数仍取自外层方法。要处理选中调用的结果，可以用 [`WrapCall`](wrap-call.zh-Hans.md)。

调用或字段属于当前补丁的目标类时，通常写名字就够了。如果属于其他类或命名空间，就加上限定名称。若调用名称匹配到不同重载，用 `index` 选中你想要的那一次。

在方法内部，`before` 和 `after` 都可以用 `Return(...)` 结束外层方法，但只能在游戏可以安全清理仍在使用的值的位置这么做。字符串或结构体这类通过栈返回的结果，可以用 [`Wrap`](wrap.zh-Hans.md) 控制。

### 原始类

```angelscript
class A_Arcade : AActor
{
    int Calls = 0;
    int LastCount = 0;
    int Count = 0;

    int GetBase(int Tokens)
    {
        return Tokens * 10;
    }

    int Score(int Tokens)
    {
        int Base = GetBase(Tokens);
        Count += 1;
        return Base + 1;
    }
}
```

### 补丁文件

```angelscript
[Patch("A_Arcade")]
class TrackScore
{
    [Inject("Score", at = "after", target = "GetBase", index = 0)]
    void CountCalls()
    {
        Calls += 1;
    }

    [Inject("Score", at = "after", field = "Count", on = "write")]
    void RecordCount()
    {
        LastCount = Count;
    }
}
```

### 应用后的等效行为

```angelscript
class A_Arcade : AActor
{
    int Calls = 0;
    int LastCount = 0;
    int Count = 0;

    int GetBase(int Tokens)
    {
        return Tokens * 10;
    }

    int Score(int Tokens)
    {
        int BaseResult = GetBase(Tokens);
        Calls += 1;
        int Base = BaseResult;
        Count += 1;
        LastCount = Count;
        return Base + 1;
    }
}
```

[脚本补丁入门](README.zh-Hans.md)
