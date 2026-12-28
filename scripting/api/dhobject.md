# `DHObject`

[简体中文](dhobject.zh-Hans.md)

Some variables can’t be named in script, such as the ones declared in a Blueprint. `DHObject` reads and writes them by name instead. It’s available from mod loader `1.6.0`. If script code can already access a variable directly, use that, since the compiler can check it for you.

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

## Choosing a function

Pick the pair that matches the variable’s type.

| Getter and setter | Variable types | Getter result on failure |
| --- | --- | --- |
| `GetBool`, `SetBool` | Boolean | Your fallback, or `false` |
| `GetNumber`, `SetNumber` | Float, double, whole numbers, byte, and enum | Your fallback, or `0.0` |
| `GetName`, `SetName` | `FName` | `NAME_None` |
| `GetString`, `SetString` | `FString` | Your fallback, or an empty string |
| `GetObject`, `SetObject` | Object and class references | `nullptr` |
| `GetVector`, `SetVector` | `FVector` | Zero vector |
| `GetRotator`, `SetRotator` | `FRotator` | Zero rotator |
| `GetColor`, `SetColor` | `FLinearColor` | All components zero |

`Has` tells you whether the object has a variable with that name, whatever its type. The other functions write a message to the log when the variable is missing or has a different type. Each distinct message appears once per mod.

`FText`, `FColor`, arrays, maps, other structs, and weak or soft references aren’t supported. You also can’t reach a member inside a struct or call a Blueprint function.

## Setting values

A setter returns `true` once the value is written. If it returns `false`, the variable keeps its old value. `SetNumber` refuses fractions and out-of-range values for whole-number variables. `SetObject` checks that the object or class is of the right kind, and `nullptr` clears the variable.

Setters write the variable and nothing else, so any code the game normally runs when it changes that value won’t run. For an actor that reads its variables when it appears, set them between a deferred `SpawnActor` and `FinishSpawningActor`.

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

This example expects a Blueprint class with a number called `SpawnRate` and a linear color called `WaterColor`. Use the exact variable names from your Blueprint, including any spaces.

[Script API introduction](README.md)
