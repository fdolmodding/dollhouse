# `DHObject` 对象变量

[English](dhobject.md)

有些变量无法在脚本里直接写出名字，例如蓝图中声明的变量。`DHObject` 可以按名称读写它们，从加载器 `1.6.0` 起可用。如果脚本本来就能直接访问某个变量，请直接访问，这样编译器能帮你检查。

```angelscript
bool DHObject::Has(UObject Object, const FName& Property);

bool DHObject::GetBool(UObject Object, const FName& Property, bool bFallback = false);
float64 DHObject::GetNumber(UObject Object, const FName& Property, float64 Fallback = 0.0);
FName DHObject::GetName(UObject Object, const FName& Property);
FString DHObject::GetString(UObject Object, const FName& Property, const FString& Fallback = "");
UObject DHObject::GetObject(UObject Object, const FName& Property);
FVector DHObject::GetVector(UObject Object, const FName& Property);
FRotator DHObject::GetRotator(UObject Object, const FName& Property);
FLinearColor DHObject::GetColor(UObject Object, const FName& Property);

bool DHObject::SetBool(UObject Object, const FName& Property, bool bValue);
bool DHObject::SetNumber(UObject Object, const FName& Property, float64 Value);
bool DHObject::SetName(UObject Object, const FName& Property, const FName& Value);
bool DHObject::SetString(UObject Object, const FName& Property, const FString& Value);
bool DHObject::SetObject(UObject Object, const FName& Property, UObject Value);
bool DHObject::SetVector(UObject Object, const FName& Property, const FVector& Value);
bool DHObject::SetRotator(UObject Object, const FName& Property, const FRotator& Value);
bool DHObject::SetColor(UObject Object, const FName& Property, const FLinearColor& Value);
```

## 选择函数

按变量类型选用对应的一组函数。

| 读取和写入函数 | 变量类型 | 读取失败时的返回值 |
| --- | --- | --- |
| `GetBool`、`SetBool` | 布尔值 | 你给的后备值，默认为 `false` |
| `GetNumber`、`SetNumber` | 单精度、双精度、整数、字节和枚举 | 你给的后备值，默认为 `0.0` |
| `GetName`、`SetName` | `FName` | `NAME_None` |
| `GetString`、`SetString` | `FString` | 你给的后备值，默认为空字符串 |
| `GetObject`、`SetObject` | 对象引用和类引用 | `nullptr` |
| `GetVector`、`SetVector` | `FVector` | 零向量 |
| `GetRotator`、`SetRotator` | `FRotator` | 零旋转 |
| `GetColor`、`SetColor` | `FLinearColor` | 所有分量为零 |

`Has` 只检查对象有没有这个名称的变量，不管类型。其他函数在变量缺失或类型不符时会写入日志，同一个模组的同一条消息只记录一次。

目前不支持 `FText`、`FColor`、数组、映射、其他结构体，以及弱引用和软引用。也不能访问结构体内部的成员，或调用蓝图函数。

## 写入变量

写入成功时返回 `true`。返回 `false` 时，变量保持原值。对整数变量，`SetNumber` 会拒绝小数和超出范围的值。`SetObject` 会检查对象或类的类型是否合适，传入 `nullptr` 可以清空变量。

写入函数只改变量本身，游戏平时修改这个值时附带运行的代码不会执行。如果 Actor 会在出现时读取变量，就在延迟生成的 `SpawnActor` 和 `FinishSpawningActor` 之间设好。

```angelscript
AActor SpawnFountain(UClass FountainClass, FVector Location, FRotator Rotation)
{
    AActor Fountain = SpawnActor(FountainClass, Location, Rotation, NAME_None, true);
    if (!IsValid(Fountain))
        return nullptr;

    if (!DHObject::SetNumber(Fountain, n"SpawnRate", 0.35)
        || !DHObject::SetColor(Fountain, n"WaterColor", FLinearColor(0.2f, 0.5f, 1.0f, 1.0f)))
    {
        Fountain.DestroyActor();
        return nullptr;
    }

    FinishSpawningActor(Fountain, FTransform(Rotation, Location));
    return Fountain;
}
```

这个例子假设蓝图类里有名为 `SpawnRate` 的数值变量和名为 `WaterColor` 的线性颜色变量。请使用蓝图里的准确变量名，包括其中的空格。

[脚本 API 入门](README.zh-Hans.md)
