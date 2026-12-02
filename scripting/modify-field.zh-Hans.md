# 用 `ModifyField` 修改字段访问

[English](modify-field.md)

如果想让方法读到不同的字段值，或在写入时改掉算好的结果，可以用 `ModifyField`。在 `[ModifyField("Method", field = "Count")]` 里先填方法名或完整签名，再用必填的 `field` 指定字段。如果字段属于另一个类，就写成 `"A_Counter::Count"` 这样的限定名称。

默认修改读取，想改写入就加 `on = "write"`。只想改一处时，用 `index = 0` 选原始编译方法中这种访问的第一个位置，以此类推。省略 `index` 会修改所有匹配位置，但至少要匹配到一处。

处理函数的参数和返回值都沿用字段的类型，支持数值、布尔值和枚举。读取时，原表达式会用你返回的值。写入时，处理函数拿到方法原本准备存下的值，可以换成另一个值再写入。

直接赋值、复合赋值和自增都可以写入字段。更新 `Location.X`、调用 `List.Add(...)` 或把字段作为引用传递，都不算写入字段本身。

### 原始类

```angelscript
class A_Counter : AActor
{
    int Count = 2;

    void Tick()
    {
        Count += 1;
    }
}
```

### 补丁文件

```angelscript
[Patch("A_Counter")]
class DoubleRead
{
    [ModifyField("Tick", field = "Count", on = "read")]
    int ScaleCount(int Value)
    {
        return Value * 2;
    }
}
```

### 应用后的等效行为

```angelscript
class A_Counter : AActor
{
    int Count = 2;

    void Tick()
    {
        Count = Count * 2 + 1;
    }
}
```

假设 `Count` 从 `2` 开始。这里的读取补丁会把 `Tick()` 读到的值翻倍，于是 `4` 加 `1` 后写入 `5`。如果改用 `on = "write"`，`Tick()` 会先算出 `3`，处理函数再把它翻倍成 `6`。

[脚本补丁入门](README.zh-Hans.md)
