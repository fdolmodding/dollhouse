# `DHNiagara` 粒子曲线

[English](dhniagara.md)

想让粒子效果更大、更亮或更快，又不想附带修改过的资源，可以用 `DHNiagara` 缩放效果里的曲线。需要加载器 `1.6.0` 或更新版本。

```angelscript
UObject DHNiagara::FindCurve(UObject Asset, const FString& Emitter, const FString& Name, const FString& Script = "UpdateScript");
bool DHNiagara::SetCurveScale(UObject Curve, float64 Scale);
float64 DHNiagara::GetCurveScale(UObject Curve);
```

| 函数 | 行为 |
| --- | --- |
| `FindCurve(Asset, Emitter, Name, Script)` | 按发射器、脚本和曲线对象的名称，在已加载的 Niagara 系统中查找曲线。任何一项找不到都会返回 `nullptr`。 |
| `SetCurveScale(Curve, Scale)` | 将曲线的原始值乘以 `Scale`。如果对象不是带采样值的曲线，或倍率不大于零，会返回 `false` 并在日志中写明原因。 |
| `GetCurveScale(Curve)` | 返回当前生效的倍率，没有改动过的曲线返回 `1.0`。 |

倍率始终以原始值为基准，所以设两次 `2.0`，结果仍是原来的两倍。传入 `1.0` 可以撤回你的模组设定的倍率。多个模组缩放同一条曲线时，倍率会相乘，`GetCurveScale` 返回相乘后的结果。

曲线属于资源本身，所以使用这个资源的所有效果都会跟着变化。改动会保留到游戏卸载该资源为止。如果之后重新加载，需要再设一次。对于向量和颜色曲线，所有分量都会缩放，包括透明度。

```angelscript
void EnlargeSparks(UNiagaraSystem Sparks)
{
    UObject Curve = DHNiagara::FindCurve(Sparks, "Sparks", "NiagaraDataInterfaceCurve_0");
    if (IsValid(Curve))
        DHNiagara::SetCurveScale(Curve, 2.5);
}
```

把 `"Sparks"` 和 `"NiagaraDataInterfaceCurve_0"` 换成目标资源里的发射器和曲线名称，可以通过[浏览游戏 PAK](../../assets/paks.zh-Hans.md) 查找。模拟玩家服务器不绘制粒子，所以 `SetCurveScale` 在那里不做任何改动，并返回 `true`。

[脚本 API 入门](README.zh-Hans.md)
