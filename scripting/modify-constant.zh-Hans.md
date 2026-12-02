# 用 `ModifyConstant` 修改数值常量

[English](modify-constant.md)

假设一个方法会把得分乘以 `10`，而你想把这个倍率调高。给处理函数加上 `[ModifyConstant("Method", value = 10)]`，方法有重载时就填完整签名。`value` 必填，可以是 `10`、`-2` 或 `0.5` 这样的数值。如果同一个值和类型匹配到多处，就用 `index = 0` 选第一处，以此类推。省略 `index` 时会修改所有匹配位置。

处理函数接收原来的常量，返回表达式要使用的新值。输入和返回值使用同一个类型，可以是 `int`、`int64`、`float` 或 `double`。Dollhouse 靠这个类型来区分整数 `10` 和浮点数 `10`。

这个数值至少要在编译后的指令里出现一次。如果编译器已经简化了表达式，源码里看得见的数值可能已经消失，或者被合并到另一个值里。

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
class HigherMultiplier
{
    [ModifyConstant("Score", value = 10)]
    int ChangeMultiplier(int Value)
    {
        return Value + 5;
    }
}
```

### 应用后的等效行为

```angelscript
class A_Arcade : AActor
{
    int Score(int Tokens)
    {
        return Tokens * 15;
    }
}
```

这里每次执行表达式时，处理函数都会给倍率加 `5`，所以 `Score(2)` 用的是 `15`，最后返回 `30`。

[脚本补丁入门](README.zh-Hans.md)
